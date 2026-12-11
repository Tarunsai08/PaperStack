---
id: famous-algos-paxos
kind: concept
subject: famous-algos
slug: paxos
title: The Algorithm That Teaches Untrusting Computers to Agree
subtitle: How Paxos turns unreliable networks and competing servers into rock-solid consensus
track: fa-distributed
track_order: 11
priority: P1
prerequisites:
- famous-algos-raft
difficulty: intermediate
read_minutes: 9
topics:
- distributed systems
- consensus
- paxos
- fault tolerance
glossary:
- term: Proposer
  definition: A node that advocates for a client value by attempting to get acceptors to agree on it.
- term: Acceptor
  definition: A node that acts as the memory and voter of the protocol, granting promises and accepting proposals.
- term: Learner
  definition: A node that observes when a majority of acceptors have accepted a proposal to execute the agreed decision.
- term: Quorum
  definition: A strict majority of nodes required to validate any phase of the protocol.
- term: Proposal Number
  definition: A globally unique, monotonically increasing number that establishes priority between competing proposals.
- term: Prepare Phase
  definition: Phase 1 of Paxos, where a proposer seeks a promise from a quorum to ignore older proposals and learns of any previously accepted values.
- term: Accept Phase
  definition: Phase 2 of Paxos, where a proposer asks a quorum of acceptors to commit to a specific value.
- term: Livelock
  definition: A scenario where two or more proposers repeatedly leapfrog each other's proposal numbers without either reaching a final decision.
quiz:
- q: Why does a proposer in Phase 1 adopt the value of the highest proposal number returned by acceptors instead of proposing its own value?
  options:
  - To minimize network latency by reusing an already-transmitted value
  - Because an earlier value may have already achieved quorum, and overwriting it would violate safety
  - Because acceptors automatically crash if forced to change values
  - To elect the node with the highest proposal number as a permanent leader
  answer: 1
  explain: If an earlier proposal reached a quorum, adopting the value with the highest accepted proposal number guarantees that the chosen value is never overwritten.
- q: What is the minimum number of acceptors needed to tolerate the crash failure of any 2 nodes while maintaining consensus?
  options:
  - '3'
  - '4'
  - '5'
  - '6'
  answer: 2
  explain: To tolerate f failures, a cluster needs 2f + 1 nodes. For f = 2, you need 2(2) + 1 = 5 nodes so that any majority of 3 nodes still overlaps with every other majority.
- q: What happens if an acceptor receives an Accept(n, v) request where n is smaller than a proposal number it already promised to in a Prepare request?
  options:
  - It accepts the value anyway because Phase 2 overrides Phase 1
  - It updates its promise counter down to n and accepts v
  - It rejects or ignores the request, enforcing its earlier promise
  - It shuts down to prevent state corruption
  answer: 2
  explain: Acceptors must honour their promises. If they promised to ignore proposals numbered below a certain threshold, they must reject any Accept request below that threshold.
cover_seed: paxos
generated_by: gemini-gemini-flash-latest
generated_at: '2026-12-11'
importance_score: 0.95
---

## The hook

In 1990, computer scientist Leslie Lamport submitted a paper describing distributed consensus disguised as an archaeological report on an ancient parliament on the Greek island of Paxos. Referees thought it was an elaborate joke and asked him to strip the fiction. Lamport refused, and the manuscript sat unpublished for eight years until ACM Transactions on Computer Systems finally published it in 1998.

Today, that exact protocol serves as the mathematical bedrock for high-availability systems across the entire computing industry. 

When you write data to a distributed database, how do multiple machines agree on which write came first? Packets get delayed, routers crash, and messages arrive scrambled out of order. Paxos solves this puzzle with a set of rules so bulletproof that even if half the network disconnects, the remaining nodes will never commit two conflicting decisions.

## Where you meet it every day

- **Google Chubby:** Google's distributed lock manager, which powers core infrastructure like Bigtable and Google File System, runs directly on Paxos clusters.
- **Google Spanner:** The global database that powers Google's ad systems and credit card transactions uses Paxos groups to replicate data shards across continents.
- **Apache ZooKeeper:** While its consensus protocol is called Zab, Zab is an engineered variant of Paxos adapted for high-throughput primary-backup logs.
- **CockroachDB:** Uses consensus algorithms rooted in Paxos and [Raft](article:famous-algos-raft) to ensure serializable distributed transactions without data corruption.

Whenever a distributed system claims zero downtime and absolute consistency despite server crashes, Paxos or one of its descendants is usually running the engine.

## The intuition

:::analogy
Imagine a group of friends trying to pick a dinner venue by exchanging numbered index cards with sealed promises. We call this the dinner cards analogy.

Nobody is the permanent boss. Anyone can propose a restaurant at any time, but they must follow two strict rules. First, before you can suggest a restaurant on card #5, you must ask a majority of friends: "Promise me you will ignore cards lower than #5, and tell me if you have already voted for a restaurant on an earlier card." 

Second, if anyone replies, "I already voted for Sushi on card #3," you must surrender your personal preference. You cross out your own choice and propose Sushi on card #5 instead.
:::

Why would you surrender your own choice? Because the rest of the group might have already finalized Sushi while you were looking away. By forcing every new proposal to adopt the group's highest existing vote, the dinner cards analogy guarantees that once the group picks a restaurant, no later proposal can ever overwrite it.

## How it works

A classic Paxos round agrees on a single value through three distinct roles:

1. **[[Proposer]]:** Advocates for a client value by attempting to get acceptors to agree on it.
2. **[[Acceptor]]:** Acts as the memory and voter of the protocol. Acceptors grant promises and store accepted values.
3. **[[Learner]]:** Observes when a majority of acceptors have accepted a proposal so it can apply the result.

In production systems, a single server typically plays all three roles simultaneously.

```mermaid
flowchart TD
  P[Proposer] -->|1. Prepare with proposal number n| A[Acceptor Quorum]
  A -->|2. Promise not to accept proposals less than n| P
  P -->|3. Accept with proposal number n and value v| A
  A -->|4. Accepted event| L[Learners]
```

### The Proposal Number

Every proposal gets a unique, strictly increasing [[Proposal Number]] formatted as `(round, node_id)`. If Node 1 and Node 2 both try to start round 5, Node 1 creates `5.1` and Node 2 creates `5.2`. Since `5.2 > 5.1`, every node agrees on who has higher priority without needing synchronized wall clocks, using the same ordering intuition behind [Lamport clocks](article:famous-algos-lamport-clocks).

### Phase 1: The Prepare Phase

Before a proposer can suggest a value, it must survey the field to make sure it is not accidentally overwriting history through the [[Prepare Phase]].

- **Phase 1a (Prepare):** The proposer picks a unique proposal number $n$ and broadcasts `Prepare(n)` to a [[Quorum]] (a strict majority) of acceptors.
- **Phase 1b (Promise):** When an acceptor receives `Prepare(n)`:
  - If $n$ is greater than any proposal number it has previously seen, the acceptor replies with `Promise(n)`.
  - It promises never to accept any future proposal numbered less than $n$.
  - It also attaches the highest proposal number it has *already accepted* ($n_{accepted}$) and its associated value ($v_{accepted}$), if any.

### Phase 2: The Accept Phase

Once the proposer hears back from a majority of acceptors, it moves to the [[Accept Phase]].

- **Phase 2a (Accept):** The proposer needs to pick a value $v$ to broadcast in an `Accept(n, v)` message:
  - **The Golden Rule:** If any acceptor reported a previously accepted value in Phase 1b, the proposer **must** set $v$ to the value associated with the *highest* proposal number returned.
  - If no acceptor reported an existing value, the proposer is free to propose its own desired value.
- **Phase 2b (Accepted):** When an acceptor receives `Accept(n, v)`:
  - **Predict:** What happens if the acceptor receives `Accept(3, Pizza)` after having already returned `Promise(5)` to a different proposer?
  - **Reveal:** It rejects the message. An acceptor must honour its promise to ignore any proposal numbered below $5$.
  - Otherwise, it accepts $(n, v)$ and notifies learners.

A value is **chosen** the exact moment a strict majority of acceptors accepts it.

## Walk through an example

Let us trace a race condition. We have three acceptors ($A_1, A_2, A_3$). Two proposers try to decide dinner at the same moment:
- Proposer 1 ($P_1$) wants **Pizza** using proposal number $1$.
- Proposer 2 ($P_2$) wants **Tacos** using proposal number $2$.

Here is how the messages unfold:

| Step | Sender | Message | Recipient | State after message |
|---|---|---|---|---|
| 1 | $P_1$ | `Prepare(n=1)` | $A_1, A_2$ | $A_1$ and $A_2$ promise to ignore proposals $< 1$. Neither has accepted anything yet. |
| 2 | $P_1$ | `Accept(1, Pizza)` | $A_1$ | $A_1$ accepts `(1, Pizza)`. But $P_1$'s message to $A_2$ is delayed in the network. |
| 3 | $P_2$ | `Prepare(n=2)` | $A_2, A_3$ | $A_2$ and $A_3$ promise to ignore proposals $< 2$. Neither has accepted a value yet, so both return empty promises. |
| 4 | $P_1$ | `Accept(1, Pizza)` | $A_2$ | **Predict:** Will $A_2$ accept Pizza? **Reveal:** No. $A_2$ promised in Step 3 to ignore any proposal $< 2$. It rejects $P_1$. |
| 5 | $P_2$ | `Accept(2, Tacos)` | $A_2, A_3$ | $P_2$ received promises with no prior values, so it sends `Accept(2, Tacos)` to $A_2$ and $A_3$. |
| 6 | $A_2, A_3$ | `Accepted(2, Tacos)` | Learners | Both $A_2$ and $A_3$ accept `(2, Tacos)`. A majority ($2/3$) has accepted Tacos. Consensus is reached. |

Wait, why was $P_1$'s value discarded safely? Because Pizza only reached $A_1$. It never reached a majority, so it was never committed. 

What if $P_1$ *had* reached a majority before $P_2$ ran?

:::try-this
Suppose $A_1$ and $A_2$ had both accepted `(1, Pizza)` before $P_2$ sent `Prepare(n=2)` to $A_2$ and $A_3$. 
What would $A_2$ report in its promise back to $P_2$, and what value would $P_2$ be forced to send in its `Accept` phase? 

*(Answer: $A_2$ must report that it already accepted `(1, Pizza)`. Following the Golden Rule, $P_2$ must discard Tacos and broadcast `Accept(2, Pizza)`. Pizza survives.)*
:::

## The code

Here is the core logic for single-decree Paxos in plain steps:

```pseudo
class Acceptor:
    promised_n = -1
    accepted_n = -1
    accepted_val = null

    receive_prepare(n):
        if n > promised_n:
            promised_n = n
            reply_promise(ok=true, max_n=accepted_n, max_val=accepted_val)
        else:
            reply_promise(ok=false)

    receive_accept(n, v):
        if n >= promised_n:
            promised_n = n
            accepted_n = n
            accepted_val = v
            broadcast_accepted(n, v)
        else:
            reply_reject()

class Proposer:
    propose(my_val, n, acceptors):
        // Phase 1: Prepare
        broadcast prepare(n) to acceptors
        wait for majority of promises
        
        // Find if any acceptor already voted
        highest_n = -1
        chosen_val = my_val
        for promise in received_promises:
            if promise.max_n > highest_n and promise.max_val != null:
                highest_n = promise.max_n
                chosen_val = promise.max_val  // surrender to existing history

        // Phase 2: Accept
        broadcast accept(n, chosen_val) to acceptors
        wait for majority of accepts
        if majority achieved:
            return "Consensus decided: " + chosen_val
        else:
            retry with higher proposal number
```

Notice how clean the Acceptor state is. An acceptor does not care about the grand scheme of the cluster; it only remembers two numbers (`promised_n`, `accepted_n`) and one value (`accepted_val`).

## Why it is clever

:::insight
Because any two majorities must overlap by at least one node, the past can never be erased without the future finding out.
:::

Think back to the dinner cards analogy. If you have five friends, any majority requires three people. If you take any group of three people, and take another group of three people, they *must* share at least one person in common:

$$\{A, B, C\} \cap \{C, D, E\} = \{C\}$$

Because that shared node $C$ participated in the previous vote, it holds the index card with the previous decision. When the new proposer asks for promises in Phase 1, that shared node speaks up and reveals what was already decided. 

The protocol does not require locks, central clocks, or a permanent coordinator to preserve consistency. The overlapping arithmetic of majorities guarantees safety on its own.

## Where it falls short

Paxos is famous for its mathematical elegance, but implementing it in production is notorious for edge cases.

:::warning
Common misconception: Paxos guarantees that a cluster will always make fast progress. 

Paxos guarantees **safety** (it will never decide two different values), but it does not guarantee **liveness** (it might never finish). In a purely asynchronous network, two competing proposers can block each other forever.
:::

### Dueling Proposers (Livelock)

Imagine Proposer 1 sends `Prepare(1)`. The acceptors promise. 
Before Proposer 1 can send `Accept(1)`, Proposer 2 sends `Prepare(2)`. The acceptors overwrite their promises to ignore anything below 2. 
When Proposer 1's `Accept(1)` arrives, it gets rejected. 

Proposer 1 immediately retries with `Prepare(3)`. Now Proposer 2's upcoming `Accept(2)` gets rejected! 

This infinite ping-pong is called [[Livelock]]. In terms of our dinner cards analogy, think of two overly eager friends running between tables. Just as one friend gets three cards stamped for round 1, the second friend runs by and hands out cards stamped for round 2, nullifying the first friend's votes before any restaurant is chosen. 

This is not a flaw unique to Paxos; the famous **FLP Impossibility Theorem** (proven by Fischer, Lynch, and Paterson in 1985) proved that in an asynchronous network, no deterministic consensus protocol can guarantee both safety and termination if even a single node can crash. Real implementations break this livelock by injecting [exponential backoff](article:famous-algos-exponential-backoff) with random jitter or electing a distinguished leader.

### Latency and Multi-Paxos

Basic Paxos takes two full network round trips (Prepare followed by Accept) to agree on a single value. Running two rounds for every single database row write would destroy throughput.

Real systems implement **Multi-Paxos**. In Multi-Paxos, the cluster runs Phase 1 once to elect a stable leader. As long as that leader stays alive, it skips Phase 1 for all subsequent log entries, reducing steady-state writes to a single round trip (Phase 2 only).

### Interview follow-ups

**"Why use proposal numbers instead of wall-clock timestamps?"** Physical machine clocks drift, skew, and can jump backward during NTP syncs. A backward clock jump could cause a node to issue a smaller proposal number than an already-committed round, violating the safety guarantee. Paxos requires strictly monotonic identifiers like `(round, node_id)` so ordering is deterministic.

**"What happens if an acceptor crashes after promising in Phase 1?"** Acceptors must persist their state (`promised_n`, `accepted_n`, `accepted_val`) to non-volatile disk using a [write-ahead log](article:famous-algos-write-ahead-log) before replying. If an acceptor rebooted and forgot its promise, it might accept an older proposal it previously promised to reject, causing two different values to achieve quorums.

**"Can Paxos handle Byzantine faults (malicious nodes)?"** No. Standard Paxos assumes a crash-recovery model: nodes may crash or delay messages, but they never lie or forge data. Tolerating malicious or corrupted messages requires Byzantine Paxos (PBFT), which requires at least $3f + 1$ nodes instead of $2f + 1$ and cryptographic signatures.

**"Why does the proposer pick the value with the highest accepted proposal number instead of the value accepted by the most acceptors?"** An earlier value might have already achieved quorum even if only one surviving node in your current sample remembers it. For example, three nodes might have accepted $(1, \text{Pizza})$, but two of them went offline. If one node reports $(1, \text{Pizza})$ and another reports an uncommitted $(2, \text{Tacos})$, the higher proposal number ($2$) represents the latest round that successfully gathered promises. Adopting the highest accepted proposal number guarantees you converge forward toward whatever decision was closest to completion.

## Key takeaways

- Paxos allows a cluster of untrusted, asynchronous servers to agree on a single value without split-brain decisions.
- Any two majorities overlap by at least one node, ensuring that past decisions are always discovered by future proposals.
- In the Prepare and Accept phases, a proposer discovers prior decisions, surrenders its own preference if an older value was already accepted, and commits the chosen value.
- Paxos guarantees safety under all asynchronous network conditions, but requires leader election or randomized backoff to avoid livelock.
- To see how engineers repackaged the complex mechanics of Multi-Paxos into a cleaner, human-friendly state machine, continue to [How Five Servers Agree on One Truth](article:famous-algos-raft).
