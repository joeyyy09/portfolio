---
title: "the 15 second lambda stall: what a vpc taught us about new connections"
date: "2026-12-23"
excerpt: "200 ms requests that sometimes took exactly 16 seconds, with no errors. how a lost syn, the kernel's retry timer, and a missing connect timeout explained it."
url: ""
doodles: [server, network, gauge, cloud, terminal, warning]
---

## A request that takes 200 ms, except when it takes 16 seconds

In October 2026 our Lambda duration alarms started firing in two regions for requests that should never be slow. A public transaction API call, an event ingestion call, and our console JWT authorizer each did about 200 ms of real work. Most of the time they finished in 200 ms. A handful of times a week, they took 15.6 to 16.1 seconds.

There were no errors, no retries in our logs, no spike in traffic, and no slow database query. The request just sat there, doing nothing, and then finished normally. This post is about how we found out why, and why the exact number on the clock was the best clue we had.

## How our Lambdas reach the outside world

Most of our backend runs as Lambda functions inside a VPC, so they can reach our databases over private networking. Anything not reachable privately, such as some AWS service APIs or a third party auth provider, goes out through a NAT gateway.

Every outbound call follows the same path:

1. The function picks a socket from its HTTP agent, or opens a new TCP connection if none is free.
2. The new connection does a TCP handshake (SYN, SYN-ACK, ACK) and then a TLS handshake.
3. The actual request goes over that connection.

On a warm Lambda, step 1 usually hands back a socket that is already open, because our shared clients use `keepAlive: true`. Steps 2 and 3 are skipped or cheap. The trouble lives in step 2, on the rare call that needs a brand new connection.

## The hunt: the slow calls were never 5 or 10 seconds

We first chased the usual suspects, and each one fell away:

- **A slow query or a slow service.** The real work in each slow call still took about 200 ms. Everything else was waiting.
- **Errors and retries.** None were logged, and the calls returned normal responses.
- **NAT gateway limits.** `PacketsDropCount` and `ErrorPortAllocation` on the NAT gateway were both zero for the whole week.
- **One bad tenant or one bad route.** The pattern showed up in three different functions across two regions.

The clue that broke it open was the shape of the durations. In one region the authorizer had 7 slow calls in a week, and all 7 sat between 15.6 and 16.1 seconds. A few other calls in the other regions sat near 7 seconds. Nothing landed at 5, 10 or 12 seconds.

A slow database or an overloaded service gives you a smear of latencies. A fixed set of exact values means a timer, and something was waiting for that timer to fire.

The second clue was what the slow calls had in common. Each one was the first call to a host on a fresh connection:

- The authorizer built a new STS client and called `AssumeRole` on every request, so every request opened a new TLS connection to STS through the NAT gateway. That region had no STS VPC endpoint.
- The ingestion calls stalled inside a DynamoDB read that only runs when a tenant has no cached config, which is also the moment a new socket gets opened.

## Root cause: a lost SYN and a kernel that waits politely

When a client opens a TCP connection, it sends a SYN packet and waits for a reply. If that packet or its reply is lost somewhere on the path, the client does not give up. The Linux kernel resends the SYN after 1 second, then waits 2 more, then 4, then 8, doubling each time.

Add those waits up and you get the exact numbers we saw:

| Lost handshake packets | Kernel wait before success | What we saw |
| --- | --- | --- |
| 3 | 1 + 2 + 4 = 7 s | calls near 7 s |
| 4 | 1 + 2 + 4 + 8 = 15 s | calls at 15.6 to 16.1 s |

The extra 0.6 to 1.1 seconds on top of 15 is the TLS handshake plus the real work. The stall was not our code being slow. It was the kernel sitting on its retry timer for a connection that was quietly failing to set up.

We never proved which hop dropped the packets. The NAT counters stayed at zero, so the loss was likely further along the path. But we did not need to know the hop to fix it. The real bug was on our side: **nothing in our code was allowed to give up early.** In Lambda, our AWS SDK clients ran with no `connectionTimeout` at all, so a stuck handshake could only end when the kernel’s own retries ran out or succeeded.

Two habits turned a rare network hiccup into a visible problem:

- **New clients per request.** The authorizer created a fresh `STSClient` on every call, so it paid for a new TCP and TLS handshake every time instead of reusing a warm socket.
- **No upper bound on connect.** With no connection timeout, one lost packet meant one 15 second request, and the caller had no chance to retry on a new connection.

## The fix: reuse connections, and give up fast when one sticks

The fix has four parts. None of them touch the network itself; they make our code stop trusting a single handshake.

1. **Create clients once, at module level.** A client built outside the handler lives as long as the warm container, and its keep-alive agent hands back open sockets. Fewer new connections means fewer chances to lose a SYN.
2. **Set a short `connectionTimeout`.** One to two seconds is plenty inside a region. A stuck handshake then fails fast, the SDK retry kicks in on a new socket, and the request costs about 1 extra second instead of 15.
3. **Add a VPC endpoint for chatty AWS APIs.** STS traffic from the authorizer should not go through the NAT gateway at all. An interface endpoint keeps it on the private network, with a shorter and more predictable path.
4. **Share third party clients too.** Our auth provider’s JWKS client is already a module level singleton with caching on, so it fetches signing keys rarely. Every auth path should work the same way.

The shape of change 1 and 2 for STS:

```typescript
const sts = new STSClient({
  region: process.env.AWS_REGION,
  requestHandler: new NodeHttpHandler({
    connectionTimeout: 2000,
    httpsAgent: new Agent({ keepAlive: true }),
  }),
})

export async function getTenantScopeCredentials(/* ... */) {
  return sts.send(new AssumeRoleCommand({ /* ... */ }))
}
```

The trade off is small. A 2 second connect timeout can fail a handshake that would have finished at 3 seconds, but the retry on a fresh socket almost always lands in milliseconds. Waiting 15 seconds on a broken connection is the worse deal.

## Lessons worth stealing

- **Read the shape of the latency, not just the average.** A smear means load. A handful of exact values (3, 7, 15, 31 seconds) means a retry timer. Memorise the TCP SYN series: 1, 3, 7, 15, 31.
- **“No errors” is not “no problem.”** A handshake that eventually succeeds leaves no trace in error logs. Only duration alarms caught it.
- **Every network call needs a connect timeout.** Library defaults are often “wait forever,” and inside Lambda that means the function timeout is your only guard.
- **A client per request is a connection per request.** Build SDK clients and HTTP agents once per container and let keep-alive do its job.
- **Keep AWS traffic on VPC endpoints when you can.** Each hop through a NAT gateway is one more place for a packet to go missing, and one more line on the bill.
- **You do not always need to find the dropped packet.** We never learned which hop lost it. Making the client resilient fixed the symptom for every hop at once.

Next time a duration alarm shows a request stuck at about 16 seconds with nothing in the logs, check for a fresh connection before anything else.
