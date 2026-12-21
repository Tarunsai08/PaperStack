<!-- Rejected 2026-12-21: validator, lint or compile errors: Sections must be these "## " headings in order: The hook | Where you meet it every day | The intuition | How it works | Walk through an example | The code | Why it is clever | Where it falls short | Key takeaways. Missing: The hook. -->

---
id: famous-algos-sliding-window-limits
kind: concept
subject: famous-algos
slug: sliding-window-limits
title: Stopping the Rush When the Clock Strikes Twelve
subtitle: How sliding windows kill the boundary burst without blowing up memory
track: fa-networking
track_order: 3
priority: P1
prerequisites:
- famous-algos-token-bucket
difficulty: intermediate
read_minutes: 8
topics:
- rate limiting
- networking
- distributed systems
- algorithms
glossary:
- term: Fixed window
  definition: A rate-limiting approach that tallies requests within rigid clock intervals and resets to zero at each boundary.
- term: Boundary burst
  definition: A sudden traffic spike that slips past a rate limiter by straddling the boundary between two adjacent time windows.
- term: Sliding log
  definition: An exact rate-limiting method that stores the timestamp of every request in a sorted set to count events over a rolling window.
- term: Sliding window counter
  definition: A memory-efficient approximation that estimates rolling traffic by blending weighted counts from the current and previous fixed windows.
quiz:
- q: What is the boundary burst problem in a fixed window rate limiter set to 100 requests per minute?
  options:
  - The server crashes when the minute ends.
  - A client can send 100 requests at 11:59:59 and 100 at 12:00:01, totaling 200 requests across two seconds.
  - Requests sent at the exact turn of the minute are dropped.
  - The counter drifts due to clock skew.
  answer: 1
  explain: Because each clock minute resets the tally to zero, a user can pack the end of one minute and the start of the next, doubling the intended throughput across the boundary.
- q: Why is a sliding log risky when defending against a distributed denial-of-service attack?
  options:
  - It has a 50% error rate.
  - It requires a separate lock for every user.
  - It stores a timestamp for every single request, allowing attackers to exhaust server memory.
  - It cannot be implemented with sorted sets.
  answer: 2
  explain: A sliding log writes a record for every request. If an attacker sends millions of requests, the memory required to store those timestamps explodes.
- q: In a sliding window counter with a 60-second window, 80 requests occurred in the previous minute and 30 have occurred 15 seconds into the current minute. What is the estimated request count?
  options:
  - 110 requests
  - 90 requests
  - 70 requests
  - 50 requests
  answer: 1
  explain: The previous window overlaps with the rolling 60-second frame for 45 seconds (75%). The weighted estimate is 80 * 0.75 + 30 = 60 + 30 = 90.
cover_seed: sliding-window-limits
generated_by: gemini-gemini-flash-latest
generated_at: '2026-12-21'
importance_score: 0.88
---

Your API advertises a strict rule: 100 requests per minute. You track requests with an integer counter per user, wiping it clean at the turn of every clock minute.

At 11:59:59, a client fires 100 requests, and your counter increments to 100. Two seconds later, at 12:00:01, the clock has rolled over, resetting the counter to zero. The client fires another 100 requests, and the server gladly lets them in.

To your wall clock, both minutes were well behaved. To your database, 200 requests smashed into your tables across two seconds: double the allowed rate. How do you measure traffic across any rolling minute without running out of memory?

## Where you meet it every day

- **Cloudflare and AWS WAF:** Edge security proxies use sliding window counters to throttle DDoS attacks and brute-force password guessing without storing billions of timestamps.
- **GitHub API:** Personal access tokens face a rolling 60-minute cap, preventing users from exhausting shared runners right before the hour turns.
- **Stripe and payment gateways:** Webhook deliveries and checkout endpoints enforce sliding rate limits so merchants do not accidentally flood card processors during flash sales.

Whenever an API must guarantee that traffic stays under a ceiling across *any* rolling interval, a sliding window is doing the work.

## The intuition

:::analogy
Picture a bridge patrol counting cars in the last minute rather than since the clock struck.

Suppose an old bridge can safely carry at most 10 cars a minute. If the guard resets his tally sheet every time the village clock chimes a new minute, 10 cars can zoom across at 11:59:50, and 10 more can cross at 12:00:10. To the wall clock, each minute saw exactly 10 cars. To the bridge asphalt, 20 cars crossed in 20 seconds, risking a collapse.

To protect the bridge, the guard cannot care when the village clock chimes. He must look backward from right now across a 60-second tape measure, counting cars in the last minute rather than since the clock struck.
:::

A [[fixed window]] anchors itself to the clock on the wall. That split-second handover at the boundary invites a dangerous rush: the [[boundary burst]]. A sliding window anchors itself to the arrival time of the request.

```mermaid
flowchart TD
  A[Minute 1 ends with 100 requests] --> B[Wall clock resets count to zero]
  B --> C[Minute 2 begins with 100 requests]
  C --> D[Resulting spike is 200 requests across two seconds]
```

## How it works

There are two primary ways to make a window slide: the exact way (a log of timestamps) and the compact way (a weighted counter).

### Option 1: The sliding log

The direct way to look backward is to remember every arrival. Maintain a sorted list of timestamps for each user:

1. When a request arrives at timestamp $t$, drop all entries older than $t - W$, where $W$ is the window length.
2. Count the remaining entries.
3. If the count is below the limit, append $t$ and allow the request. Otherwise, reject it.

This approach never suffers from a boundary burst. It measures the exact rolling interval. But there is a catch.

Predict what happens if an attacker floods an endpoint with 100,000 invalid requests in five seconds.

If you use a [[sliding log]], your cache must store 100,000 timestamps for that IP address. The rate limiter itself becomes the denial-of-service vector by exhausting memory.

### Option 2: The sliding window counter

Instead of saving every timestamp, what if we keep only two numbers?

This is the [[sliding window counter]]. Divide time into fixed chunks (say, one minute each). Track:
- $C_{\text{prev}}$: requests made in the previous fixed minute.
- $C_{\text{curr}}$: requests made in the current fixed minute.

When a request arrives at elapsed time $t_{\text{elapsed}}$ into the current minute of total duration $W$:

```mermaid
flowchart TD
  A[Previous minute count] --> B[Multiply by remaining overlap fraction]
  C[Current minute count] --> D[Add active requests directly]
  B --> E[Sum gives estimated rolling count]
  D --> E
  E --> F[Compare against limit]
```

The rolling window of size $W$ covers the last $W - t_{\text{elapsed}}$ seconds of the previous minute and all $t_{\text{elapsed}}$ seconds of the current minute.

We approximate the rolling count by weighting the previous minute:

$$\text{Count} = C_{\text{prev}} \times \left(\frac{W - t_{\text{elapsed}}}{W}\right) + C_{\text{curr}}$$

Here:
- $W$ is the total length of the window (such as 60 seconds).
- $t_{\text{elapsed}}$ is how many seconds have passed in the current fixed window.
- $\frac{W - t_{\text{elapsed}}}{W}$ is the fraction of the previous window that overlaps our rolling frame.

If $\text{Count} < \text{Limit}$, increment $C_{\text{curr}}$ by 1 and accept the request.

Wait, why does an approximation work here? Because traffic is usually distributed across time. Remember our bridge patrol counting cars in the last minute rather than since the clock struck: if the guard does not log every car's exact arrival millisecond, knowing how many cars crossed in the prior minute and scaling that tally by the remaining time window still stops the stampede.

## Walk through an example

Let the limit be 100 requests per minute ($W = 60\text{ s}$).

Assume:
- In the minute from 11:59:00 to 12:00:00, the user made 80 requests ($C_{\text{prev}} = 80$).
- We are now at 12:00:15 ($t_{\text{elapsed}} = 15\text{ s}$).
- In the first 15 seconds of this minute, the user made 30 requests ($C_{\text{curr}} = 30$).

A new request arrives at 12:00:15. Do we allow it?

First, compute the overlap ratio from the previous minute:

$$\text{Overlap} = \frac{60 - 15}{60} = \frac{45}{60} = 0.75$$

Next, calculate the estimated requests in the rolling 60-second window:

$$\text{Count} = 80 \times 0.75 + 30 = 60 + 30 = 90$$

Since $90 < 100$, the request passes. $C_{\text{curr}}$ becomes 31.

Now, predict what happens 30 seconds later at 12:00:45 if $C_{\text{curr}}$ had already hit 40. Will the user be blocked, or does time create room?

Let us recompute at $t_{\text{elapsed}} = 45\text{ s}$:
- Overlap factor drops to $\frac{60 - 45}{60} = \frac{15}{60} = 0.25$.
- Estimated count is $80 \times 0.25 + 40 = 20 + 40 = 60$.

The user is not blocked at all. Even though they made 40 requests in the current minute, the old spike from the previous minute faded from weight 60 down to 20. The request is accepted.

| Time | $t_{\text{elapsed}}$ | $C_{\text{prev}}$ | $C_{\text{curr}}$ | Overlap factor | Estimated count | Decision |
|---|---|---|---|---|---|---|
| 12:00:15 | 15s | 80 | 30 | 0.75 | $80 \times 0.75 + 30 = 90$ | Allow ($C_{\text{curr}} \to 31$) |
| 12:00:15 | 15s | 80 | 39 | 0.75 | $80 \times 0.75 + 39 = 99$ | Allow ($C_{\text{curr}} \to 40$) |
| 12:00:15 | 15s | 80 | 40 | 0.75 | $80 \times 0.75 + 40 = 100$ | Reject |
| 12:00:45 | 45s | 80 | 40 | 0.25 | $80 \times 0.25 + 40 = 60$ | Allow ($C_{\text{curr}} \to 41$) |

:::try-this
At 12:00:30, $C_{\text{prev}} = 60$ and $C_{\text{curr}} = 65$. The limit is 100 requests per minute. Does a new request pass or fail?
(Answer: $t_{\text{elapsed}} = 30$, so overlap is $(60-30)/60 = 0.5$. The estimated count is $60 \times 0.5 + 65 = 30 + 65 = 95$. Since $95 < 100$, it passes.)
:::

## The code

Here is how both variants look in practice.

### 1. Sliding log (exact, high memory)

```pseudo
allow_request_log(user_id, limit, window_size):
    now = current_time()
    log = get_sorted_set(user_id)

    // Remove timestamps that fell outside the rolling window
    log.remove_range_by_score(-infinity, now - window_size)

    if log.cardinality() < limit:
        log.add(score=now, value=now)
        return true
    else:
        return false
```

### 2. Sliding window counter (approximate, $O(1)$ memory)

```pseudo
allow_request_counter(user_id, limit, window_size):
    now = current_time()
    current_bucket = floor(now / window_size)
    previous_bucket = current_bucket - 1

    c_curr = get_counter(user_id + ":" + current_bucket) or 0
    c_prev = get_counter(user_id + ":" + previous_bucket) or 0

    elapsed = now % window_size
    weight = (window_size - elapsed) / window_size
    estimated_count = (c_prev * weight) + c_curr

    if estimated_count < limit:
        increment_counter(user_id + ":" + current_bucket)
        return true
    else:
        return false
```

In Redis, `increment_counter` is an `INCR` command with an expiry set to $2 \times \text{window\_size}$, guaranteeing clean-up without background jobs.

## Why it is clever

:::insight
The sliding window counter trades negligible precision for massive scale: it replaces an unbounded list of timestamps with two integers, eliminating the boundary burst using basic arithmetic.
:::

Think back to the bridge patrol counting cars in the last minute rather than since the clock struck. Instead of recording license plates on an endlessly growing roll of paper, the guard keeps two chalk marks: cars that crossed during the prior minute, and cars that crossed so far in this one. A quick proportion calculation gives an immediate, safe estimate.

Cloudflare tested this approximation across billions of real HTTP requests. Even under severe traffic spikes, the error rate between the counter approximation and a true sliding log stayed well under 0.05%.

## Where it falls short

:::warning
The sliding window counter assumes traffic in the previous window was distributed evenly. If a client sent all 80 previous requests in the final two seconds of the previous minute, the formula spreads them across the whole minute, slightly underestimating traffic. Conversely, if all 80 arrived in the first two seconds, the formula overestimates traffic and throttles slightly early.
:::

- **Memory trap of sliding logs:** Under heavy abuse, storing raw timestamps can exhaust cache memory, turning rate limiters into crash points.
- **Atomic updates require synchronization:** In distributed systems, reading two keys ($C_{\text{prev}}$ and $C_{\text{curr}}$) and incrementing one requires an atomic transaction or a Redis Lua script to prevent race conditions.
- **Not suited for bursting:** Unlike the [Token Bucket](article:famous-algos-token-bucket), sliding windows do not cleanly support intentional burst credits that accumulate during idle periods.

### Interview follow-ups

**"How does a sliding window counter compare to a token bucket?"**
Token bucket tracks an available balance that regenerates over time, making it ideal for allowing legitimate bursts while enforcing an average rate. Sliding window counter enforces a hard cap across any rolling interval, which is better for protecting third-party APIs with contractual limits.

**"What happens if an attacker spams an endpoint protected by a sliding log?"**
Each spam attempt inserts a new entry into the sorted set. Even if the requests return HTTP 429, the log retains timestamps for the duration of the window, leading to memory exhaustion. A sliding window counter is immune to this attack because it only increments an integer.

**"How do you implement the sliding window counter atomically in Redis?"**
Run the check and increment inside a Lua script. Redis executes Lua scripts as a single atomic operation, preventing race conditions where two simultaneous requests both read $99$, calculate the same estimate, and both increment to $101$.

**"Can you reduce the approximation error of the counter?"**
Yes, by using smaller sub-windows. Instead of one 60-second bucket, split the window into six 10-second buckets. Sum the last five completed buckets and weight the active sixth bucket. This reduces error while using only six integers.

When rate-limited callers get rejected, they often retry immediately and flood the system again. To see how clients back off cleanly without coordinating, continue to [Why Your App Waits a Random Moment Before Retrying](article:famous-algos-exponential-backoff).

## Key takeaways

- Fixed window limiters suffer from boundary bursts, permitting up to double the rate limit across the turn of a clock interval.
- A sliding log tracks every request timestamp, giving exact precision but consuming $O(N)$ memory, which attackers can exploit.
- A sliding window counter approximates rolling traffic by blending the current window count with a time-weighted fraction of the previous window.
- The sliding counter uses only $O(1)$ memory per user and curbs boundary bursts with less than 5% estimation error in practice.
- To prevent race conditions in distributed environments, the sliding counter calculation and increment must run atomically.
