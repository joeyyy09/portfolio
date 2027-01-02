---
title: "the index that deleted itself on every deploy"
date: "2027-01-02"
excerpt: "a deploy that failed on clickhouse error 517, and a schema sync that had quietly stripped the skip index from billions of rows, one pair of brackets at a time."
url: ""
doodles: [database, bug, gear, wrench, branch, bulb]
---

## A deploy that would not finish

A routine deploy failed after waiting out a 15 minute timeout twice. The retry then died with ClickHouse error 517, `CANNOT_ASSIGN_ALTER`, on a table nobody had touched in that release. Eight tenant databases failed the same step.

The deploy failure was the loud part. The quiet part was worse: for one large customer, about 1.05 billion rows in one table and 1.42 billion rows in another had no skip index data at all. Our own schema sync had been deleting and re-adding the same indexes on every deploy, 621 `DROP INDEX` mutations for that one customer alone, and each re-add left every old row unindexed.

## How the schema sync works

Every ClickHouse table is described in code as a model: its columns, and its skip indexes with type and granularity. On each deploy, a sync step compares each model with what the live table reports and writes the `ALTER` statements to close the gap.

1. Read the live indexes from `system.data_skipping_indices` (name, expression, type, granularity).
2. Build a definition string for each, like `(id) TYPE bloom_filter(0.001) GRANULARITY 1`.
3. Compare it with the definition string built from the model.
4. Missing index: `ADD INDEX`. Different definition: `DROP INDEX`, then `ADD INDEX`.
5. Run the statements with `alter_sync = 2` and `mutations_sync = 2`, so the deploy waits for each change to finish.

The whole design leans on step 3. If two definitions that mean the same thing are not the same string, the sync believes the index changed.

## The hunt

The failing table had no change in the release, so the first question was what the deploy was even doing to it.

- **What the deploy waited on.** Not a migration and not a merge, but a mutation. The sync had issued a `DROP INDEX` on a table with over a billion rows, and with `mutations_sync = 2` the deploy sat waiting for it.
- **Why the retry failed.** Two 15 minute timeouts later, the retry sent a new `ALTER` while the old mutation still held the table. That is exactly what error 517 means.
- **The clue: the mutation history.** `system.mutations` showed the same `DROP INDEX` on the same tables, over and over, one burst per deploy. A sync that works should issue nothing on a table whose model has not changed.

The sync never logged the `ALTER` statements it ran, only that it started and finished each database. The mutation log was the only place the loop was visible.

Lining up two strings from that table made it plain:

| Source | Definition string |
| --- | --- |
| Model | `(id) TYPE bloom_filter GRANULARITY 1` |
| Live table, as rebuilt by the sync | `((id)) TYPE bloom_filter GRANULARITY 1` |

## Root cause: one pair of brackets

The sync built the live definition as `(${expr}) TYPE ... GRANULARITY ...`, adding brackets around whatever expression ClickHouse reported. But ClickHouse does not report the expression the same way every time. Tables made by an old `CREATE TABLE` stored `id`. Indexes re-added later through `ALTER` stored `(id)`, brackets included. Wrapping that again gave `((id))`, which never equals the model.

So the loop fed itself:

1. The strings differ, so the sync drops the index and adds it back.
2. The re-added index is now stored with brackets.
3. Next deploy, the strings differ again. Repeat forever.

Even the bracket form was not stable. In one live check, a fresh `ADD` stored the expression without brackets, though earlier rows on the same table had them. Any fix had to accept both.

A second loop ran on another table in every tenant database. Its text index was declared with `GRANULARITY 3`, but ClickHouse stores text indexes with `GRANULARITY 100000000`. Same result: drop and re-add on every deploy.

### Why every loop erased data

In ClickHouse, `ADD INDEX` only builds the index for parts written after it. Existing parts stay unindexed until someone runs `MATERIALIZE INDEX`. The sync never did. Each drop threw away the index on all old parts, and each add only covered new ones. After enough deploys, nearly every part of the busiest tables had zero bytes of skip index data.

| Table (one large customer) | Rows with no skip index data |
| --- | --- |
| Largest table | 1.049B of 1.049B |
| Its event table | 1.418B of 1.418B |
| A smaller table | 10.6M of 11.2M |

A bloom filter that covers no parts filters nothing. Point lookups by id quietly became scans.

## The fix

The fix is shipped. It has four parts.

**1. Compare meaning, not spelling.** The live row now yields two candidate strings, with and without brackets, and the index counts as unchanged if the model matches either one. Whitespace is collapsed on both sides first.

```ts
function liveIndexDefinitions(index: { expr: string; type: string; granularity: number }) {
  const rest = `TYPE ${index.type} GRANULARITY ${index.granularity}`
  return [`(${index.expr}) ${rest}`, `${index.expr} ${rest}`]
}

const changed = !liveIndexDefinitions(live).some(
  (def) => normalize(def) === normalize(desired.def)
)
```

**2. Declare what ClickHouse stores.** The text index model now says `GRANULARITY 100000000`, the value ClickHouse keeps, so there is nothing to "fix" on each run.

**3. Never add an index without building it.** Every `ADD INDEX` the sync runs is now followed by `MATERIALIZE INDEX ... SETTINGS mutations_sync = 0`. The rebuild runs in the background, so the deploy does not wait on a billion row mutation. If queueing it fails, the sync logs it and moves on.

**4. Repair the damage once.** A one time post deploy migration queues `MATERIALIZE INDEX` for the indexes the loop had emptied. Its dry run on the busiest cluster covered about 2.6 billion rows.

Before shipping, the new compare ran against real system rows from three affected databases. The old code planned 25 drops on the worst one; the new code planned zero. A test now syncs a model twice and expects no index `ALTER` the second time.

## Lessons worth stealing

- **A sync must be a no-op on its second run.** Run it twice in a test and assert the second run plans nothing. That one test would have caught both loops.
- **Databases rewrite what you give them.** ClickHouse adds brackets, normalises function names and changes text index granularity. Compare against what the engine stores, or normalise both sides, never raw strings.
- **In ClickHouse, `ADD INDEX` is half a job.** Old parts stay unindexed until `MATERIALIZE INDEX` runs. Pair every add with a rebuild, and use `mutations_sync = 0` on big tables so a deploy does not wait on it.
- **Log the statements your automation runs.** The sync only logged "started" and "finished". The loop was visible only in `system.mutations`. Watching that table for the same mutation repeating is a cheap alarm.
- **Check index health, not just index presence.** The index existed in the schema the whole time. Only `system.parts` showed zero bytes of skip index data on the old parts.
