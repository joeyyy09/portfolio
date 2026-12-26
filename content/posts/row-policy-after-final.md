---
title: "the security filter that turned off our fast path"
date: "2026-12-26"
excerpt: "a per-tenant row filter quietly pushed our filters behind a merge step, and one customer's reads grew from megabytes to 131 gb per scan."
url: ""
doodles: [database, shield, gauge, warning, server, bulb]
---

## Thirteen minutes to take down a cluster

A per-tenant security filter in our columnar database quietly switched off the one trick that keeps our reads small, and one customer's queries grew from megabytes to tens of gigabytes.

We recently moved a large customer's reads from our old document store to the columnar database. Within about thirteen minutes, every scan in one background job was reading between 28 and 131 GB. The cluster hit its 17.7 GiB memory limit and all three servers restarted. We moved the customer back to the old path 26 minutes after the switch, and it recovered.

The same queries ran fine for other customers. They ran fine when we tested them by hand, too. That second fact turned out to be the whole story.

## How the read path works

Three ideas meet in this bug: FINAL, PREWHERE and row policies.

**FINAL.** Our tables use a replacing merge engine. An update writes a new copy of the row, and old copies stay on disk until a background merge. Reading with `FINAL` merges copies at query time, so you only see the latest one.

**PREWHERE.** The database can read the small filter columns first, throw away rows that fail, and only then read the wide columns for the rows that are left. When the filter is tight, the heavy columns are barely touched.

**Row policies.** A row policy is a filter the server adds to every query for a given user. The new read path connects as a per-tenant user, and each one gets a policy of `tenant_id = '<its id>'`. It is a safety net: even a buggy query cannot see another tenant's rows.

| | Old read path | New read path |
| --- | --- | --- |
| Connects as | shared admin user | one user per tenant |
| Row policy | none | `tenant_id = '<id>'` |
| Database | shared, `tenant_id` first in the sort key | big tenants have their own database, `tenant_id` not in the sort key |

The last row matters most. Big customers get a database of their own, and since every row in it belongs to one tenant, its tables do not sort by `tenant_id`.

## The hunt

The clue was that the same query behaved differently depending on who ran it.

The first suspects were the usual ones:

- **Too much data.** This customer is big, but each scan only looks at a two minute window of updates. With the filter applied early, it keeps a few thousand rows, not gigabytes.
- **A missing filter.** The query already filtered on the sort key, and `optimize_move_to_prewhere_if_final` was on, so the tight conditions should have moved to PREWHERE.
- **The customer alone.** Other tenants on the new path ran the same code without trouble, so the query shape could not be the whole answer.

Run by hand as the shared admin user, the query was fast. Run as the customer's own tenant user, in the same window, it blew up. The admin user has no row policy. That pointed straight at the policy.

One trap while measuring: wrapping a query in `SELECT count() FROM (...)` lets the database skip columns you do not use, so the wide columns never get read and the problem hides. Run the real query with `FORMAT Null` instead. It reads everything and throws the output away.

## Root cause: the policy ran after FINAL

Our server version defaults `apply_row_policy_after_final` to 1, and on a table whose sort key does not hold `tenant_id`, that pushes both the row policy and PREWHERE to after the FINAL merge.

The reason is correctness. FINAL picks the latest copy of each row by sort key. If a filter on some other column runs first, it can drop the newest copy and let an older one win. So the database waits: it merges first, then filters. And because PREWHERE is part of that filtering, it waits too.

Waiting means FINAL has to merge every row in every granule the query touches, with every selected column decoded. This customer was the worst case on two counts:

- Updates were spread across many granules, so a two minute window touched 230k to 580k rows.
- One wide column held about 16.7 KB per row.

Other tenants paid the same tax, but their scans selected only 58 to 2.8k rows, so nobody noticed.

| Same query, tenant user, back to back | `apply_row_policy_after_final = 1` | `apply_row_policy_after_final = 0` |
| --- | --- | --- |
| Time | hit a 3 GB test memory limit after 5.7 s | 0.64 s |
| Rows read in the main stage | every selected row | 3.9k of 279k |
| Result | none, killed | same checksum as the admin user |

## The fix (planned, not yet shipped)

The fix is one setting, `apply_row_policy_after_final = 0`, sent with every tenant query. It is written and up for review but not merged, so the customer stays on the old path until it ships and the numbers are checked again.

```ts
// client settings sent with every read
optimize_move_to_prewhere_if_final: 1,
apply_row_policy_after_final: 0,
```

Why it is safe here: the correctness worry only applies when the policy could drop the newest copy of a row. In a database that holds one tenant, the policy `tenant_id = '<id>'` is true for every row (we counted zero other-tenant rows out of 239M), so filtering before or after FINAL gives the same answer. The A/B run above confirms it: same checksum. Shared databases already sort by `tenant_id` first, so they were never affected.

Once it ships, the check is simple: compare rows read in the main stage against rows selected, then move the customer back.

## Lessons worth stealing

1. **Test as the user production uses.** An admin user with no row policy runs a different plan. Our hand tests looked fine because they skipped the exact thing that broke.
2. **Security filters are part of the query plan.** A row policy is not free decoration. Where it runs, before or after FINAL, can change bytes read by orders of magnitude.
3. **Check what server defaults mean for your table layout.** This default is a sane choice for correctness. It only hurts when the policy column is outside the sort key, which was exactly our per-tenant database layout.
4. **Measure with `FORMAT Null`, not `count()`.** Count wrappers prune columns and hide wide-column cost.
5. **Watch rows read against rows selected.** When the two are equal on a filtered FINAL query, PREWHERE is not doing its job.
6. **Average tenants hide plan bugs.** The same tax was there for everyone. It took the customer with scattered updates and 16.7 KB rows to make it visible.
