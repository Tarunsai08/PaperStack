---
id: famous-algos-crdts
kind: concept
subject: famous-algos
slug: crdts
title: The Data Structures That Merge Themselves
subtitle: How distributed nodes edit concurrently and converge on truth without a coordinator or locks
track: fa-distributed
track_order: 12
priority: P1
prerequisites:
- famous-algos-vector-clocks
difficulty: intermediate
read_minutes: 9
topics:
- distributed systems
- concurrency
- crdt
- eventual consistency
glossary:
- term: Strong Eventual Consistency
  definition: A guarantee that replicas that have received the same set of updates are in identical states, without needing coordination round-trips.
- term: Join-semilattice
  definition: A mathematical set equipped with a partial order and a join operator that is commutative, associative, and idempotent.
- term: Idempotence
  definition: A property where applying an operation multiple times produces the exact same result as applying it once.
- term: G-Counter
  definition: A grow-only counter represented as an array of non-decreasing counts per node, merged by taking pairwise maximums.
- term: PN-Counter
  definition: A positive-negative counter that pairs two G-counters to support increments and decrements without losing monotonicity.
- term: OR-Set
  definition: An Observed-Remove Set where each added element gets a unique tag, and deletions only remove tags observed locally so far.
- term: Tombstone
  definition: A marker left behind when an item is deleted to prevent delayed network messages from accidentally resurrecting it.
quiz:
- q: Why must the merge operation of a state-based CRDT be idempotent?
  options:
  - To prevent memory overflow when numbers get large
  - So duplicated network packets do not change the merged outcome
  - To ensure deletes always override inserts
  - To force nodes to process updates in strict creation order
  answer: 1
  explain: If merge(x, x) = x, receiving the same update message twice produces the exact same state as receiving it once, making network retries safe.
- q: How does a PN-counter handle decrements while preserving monotonic growth?
  options:
  - It subtracts directly from the node's main counter slot
  - It pairs two grow-only counters, using one for additions and one for subtractions
  - It asks a Raft leader to execute a compare-and-swap
  - It clears all historical increments on every negative step
  answer: 1
  explain: 'A PN-counter holds two G-counters: P tracks additions and N tracks subtractions. Both always grow, and the value is P minus N.'
- q: What is the primary hidden cost of an uncompacted OR-Set or text CRDT?
  options:
  - Reads become non-deterministic over time
  - Metadata such as tombstones and unique tags accumulates in memory
  - Nodes can no longer merge concurrently
  - Commutativity fails after a few hundred operations
  answer: 1
  explain: Every deletion leaves behind tombstone metadata or voided tag history. Without garbage collection, memory usage grows indefinitely even if the set is empty.
cover_seed: crdts
generated_by: gemini-gemini-flash-latest
generated_at: '2026-12-13'
importance_score: 0.88
---

## The hook

Two engineers open the same project document on their laptops while boarding separate flights across the Atlantic. For six hours, with zero internet connection, both type paragraphs, cross out tasks, and reorder bullet points.

When their planes touch down and both connect to airport Wi-Fi, their changes meld cleanly into one document. Not a single "merge conflict" modal appears, no words disappear, and no central coordinator had to arbitrate who typed first.

Traditional systems prevent conflicts with locks or resolve them through a single master node using consensus protocols. How can two completely disconnected machines update the same state at the same time and guarantee that, once their packets arrive, both sides reach the exact same answer?

## Where you meet it every day

- **Collaborative design tools:** Figma uses CRDT-inspired techniques to keep multi-user canvas sessions in sync without laggy server round-trips.
- **Active-active distributed databases:** Redis Enterprise relies on CRDTs to let globally distributed database instances accept writes locally and reconcile asynchronously across regions.
- **Distributed key-value stores:** Riak implemented CRDT counters, sets, and maps so cluster nodes could heal divergence after temporary network partitions.
- **Note-taking apps:** Modern offline-first note tools use CRDT engines to merge edits across your phone, tablet, and laptop without asking you which version to keep.

:::analogy
Picture two roommates building a shared grocery list on separate sticky notes without calling each other. Instead of writing over each other's lines, each person writes only on their own slip of paper. When they meet in the kitchen, they stick both slips onto the fridge side-by-side. Nobody has to argue over whose slip is the single version of truth.
:::

## The intuition

In normal software engineering, updating state looks like overwriting a variable: `x = x + 1`. If two nodes do that concurrently on copies of `x = 5`, both compute `6`. When they exchange updates, one overwrite replaces the other, and the total ends up as `6` instead of `7`.

The obvious fix is sending operations rather than states: send `+1`. But over real networks, packets arrive out of order, get duplicated, or drop. If node A applies `+1` twice because of a retry, the counter drifts again.

:::history
In 2011, computer scientist Marc Shapiro and his colleagues published a formal foundation for **Conflict-free Replicated Data Types (CRDTs)**. They asked: what mathematical properties must a data structure's merge function satisfy so that order of delivery, packet duplication, and network delays cannot cause disagreement?
:::

The answer rests on three properties:
1. **Commutativity:** $A \star B = B \star A$ (order of arrival does not matter).
2. **Associativity:** $(A \star B) \star C = A \star (B \star C)$ (grouping of packet batches does not matter).
3. **[[Idempotence]]:** $A \star A = A$ (duplicate messages do no harm).

Any mathematical system with these three properties forms a [[Join-semilattice]]. If your data structure's state moves strictly upward through such a lattice, your replicas achieve [[Strong Eventual Consistency]]: the moment any two replicas have seen the same set of updates, they are guaranteed to sit in identical states.

```mermaid
flowchart TD
  A[Node A edits locally] --> G1[Gossip state payload]
  B[Node B edits locally] --> G2[Gossip state payload]
  G1 --> M[Element-wise Join Merge]
  G2 --> M
  M --> C[Identical converged state on all nodes]
```

## How it works

Let's see how this plays out across three core data structures, moving from simple counting to complex collections.

### The G-Counter: Grow-only numbers

Suppose you want a distributed counter that only goes up, like a page-view counter. A single shared integer fails because concurrent additions overwrite each other.

Instead, a [[G-Counter]] gives every node its own dedicated slot in an array. Recall our **grocery list analogy**: Alice counts only the apples she personally adds, and Bob counts only the apples he adds. Alice never modifies Bob's column.

- To increment, a node increments its own slot.
- To read the value, sum all slots in the array.
- To merge two arrays, take the **pairwise maximum** of each slot.

```
merge([2, 5, 1], [3, 4, 1]) = [max(2,3), max(5,4), max(1,1)] = [3, 5, 1]
```

Maximum is commutative (`max(a, b) = max(b, a)`), associative, and idempotent (`max(a, a) = a`). No matter whose packet arrives first, every node arrives at `[3, 5, 1]`.

### The PN-Counter: Adding decrements

What happens when we need to subtract?

Predict what happens if Alice tries to decrement her slot in a simple G-counter from 5 down to 4, and then syncs with Bob, who still holds Alice's previous value of 5. Bob's node computes `max(5, 4) = 5`. Alice's subtraction is instantly wiped out, resurrecting the old number as if nothing happened!

Because the merge function uses `max()`, numbers can only ever climb. A raw subtraction breaks monotonicity.

The fix is clever: use two G-counters packaged together. A [[PN-Counter]] holds a counter $P$ for increments and a counter $N$ for decrements.

Returning to our **grocery list analogy**, instead of crossing out an item on your addition list, you pull out a second sticky note dedicated entirely to cross-offs. When Bob crosses off two items, he adds 2 to his column on the cross-off note.

The net value is always:

$$\text{Value} = \sum P_i - \sum N_i$$

Both $P$ and $N$ only ever grow. Decrementing simply means incrementing your personal slot in $N$.

### The OR-Set: Removing items without losing concurrent adds

Counters are neat, but what about a shopping basket where users add and remove items like "milk"?

If node A adds "milk" while node B deletes "milk", who wins? In an [[OR-Set]] (Observed-Remove Set), an add wins over a concurrent delete.

Here is how the **grocery list analogy** handles this: every time Alice writes "milk" on a slip, she stamps it with a unique serial number, say `(Alice, 1)`. When Bob removes "milk", he does not just shout "no milk". He looks at the slips currently on the fridge, notes down the serial numbers he can see, and adds those specific serial numbers to a cancellation pile.

If Alice concurrently added another slip for "milk" with tag `(Alice, 2)` while Bob was offline, Bob never saw tag `(Alice, 2)`. Bob's cancellation pile voids only `(Alice, 1)`. When their states merge, `(Alice, 2)` survives. "Milk" stays in the basket.

## Walk through an example

Let's trace a three-node cluster ($A$, $B$, $C$) running a G-counter. Every node tracks an array of length 3: `[count_A, count_B, count_C]`.

Initial state across all three nodes: `[0, 0, 0]`.

Now, three actions happen concurrently while the network drops all packets:
1. Node $A$ increments twice: $A$'s state becomes `[2, 0, 0]`.
2. Node $B$ increments once: $B$'s state becomes `[0, 1, 0]`.
3. Node $C$ increments three times: $C$'s state becomes `[0, 0, 3]`.

Predict: what happens when $A$ syncs with $B$, then $B$ syncs with $C$, and finally $A$ receives a duplicate message?

| Step | Sending Node | Receiving Node | Receiver State Before | Payload Received | Operation | Receiver State After | Read Value (Sum) |
|---|---|---|---|---|---|---|---|
| 1 | $A$ | $B$ | `[0, 1, 0]` | `[2, 0, 0]` | Pairwise max | `[2, 1, 0]` | $2 + 1 + 0 = 3$ |
| 2 | $B$ | $C$ | `[0, 0, 3]` | `[2, 1, 0]` | Pairwise max | `[2, 1, 3]` | $2 + 1 + 3 = 6$ |
| 3 | $C$ | $A$ | `[2, 0, 0]` | `[2, 1, 3]` | Pairwise max | `[2, 1, 3]` | $2 + 1 + 3 = 6$ |
| 4 | $C$ | $A$ (duplicate) | `[2, 1, 3]` | `[2, 1, 3]` | Pairwise max | `[2, 1, 3]` | $2 + 1 + 3 = 6$ |

Look at step 4. The network delivered $C$'s payload to $A$ a second time. Because `max(x, x) = x`, the duplicate packet changed nothing. The state remained `[2, 1, 3]`.

:::try-this
On paper, simulate an OR-set across two replicas.
1. Replica 1 adds "bread" with tag `(R1, 101)`.
2. Concurrently, Replica 2 adds "bread" with tag `(R2, 201)`.
3. Replica 1 executes `remove("bread")`. It has only observed tag `(R1, 101)`, so its tombstone set voids `(R1, 101)`.

Now merge Replica 1 and Replica 2. Does "bread" remain in the set or disappear?
*(Answer: "bread" remains. Replica 1 only removed tag `(R1, 101)`. Tag `(R2, 201)` was never observed by Replica 1, so it survives the merge.)*
:::

## The code

Here is a readable implementation of a state-based G-counter and PN-counter.

```pseudo
class GCounter:
    constructor(node_id, cluster_size):
        this.node_id = node_id
        this.counts = array of size cluster_size, filled with 0

    increment():
        this.counts[this.node_id] = this.counts[this.node_id] + 1

    value():
        total = 0
        for each count in this.counts:
            total = total + count
        return total

    merge(remote_state):
        for i from 0 to length(this.counts) - 1:
            this.counts[i] = max(this.counts[i], remote_state.counts[i])


class PNCounter:
    constructor(node_id, cluster_size):
        this.P = new GCounter(node_id, cluster_size)
        this.N = new GCounter(node_id, cluster_size)

    increment():
        this.P.increment()

    decrement():
        this.N.increment()

    value():
        return this.P.value() - this.N.value()

    merge(remote_pn):
        this.P.merge(remote_pn.P)
        this.N.merge(remote_pn.N)
```

Look at `decrement()` in the PN-counter. It calls `this.N.increment()`. Both internal arrays move strictly forward, preserving mathematical convergence.

## Why it is clever

Traditional consistency models treat concurrent writes as a collision that must be arbitrated. Someone has to lock the record, or a cluster leader running Paxos or Raft must dictate an order. That means network partitions halt writes.

:::insight
CRDTs eliminate coordination by designing the data structure's state space as a join-semilattice. When every merge is commutative, associative, and idempotent, conflict is not resolved—it is mathematically impossible.
:::

Because order no longer matters, nodes can synchronize their states using cheap, uncoordinated gossip protocols like [How Rumours Keep a Thousand Servers in Sync](article:famous-algos-gossip-protocols). Packets can arrive out of order, be split into chunks, or loop through redundant hops. Once the messages eventually land, the math guarantees that every node computes the exact same truth.

## Where it falls short

CRDTs sound like magic, which leads to a dangerous trap.

:::warning
Common misconception: "CRDTs give you distributed conflict resolution for free with zero storage overhead." In reality, deletions do not erase data. They create metadata that grows indefinitely unless pruned.
:::

- **Metadata bloat:** When you delete an element from an OR-Set or a collaborative text editor, you cannot just free the memory. You must retain a [[Tombstone]] (or a set of voided tag IDs). If you threw the tombstone away, an old, delayed packet from another node would treat the deleted item as a fresh insertion and resurrect it.
- **Garbage collection is hard:** Cleaning up tombstones safely requires knowing that *every single node* in the cluster has seen the deletion. That brings back the very coordination CRDTs were designed to avoid.
- **State payload size:** In state-based CRDTs, sending the full array or set on every change consumes heavy bandwidth. Practical systems use delta-CRDTs, transmitting only recent changes.
- **Semantic limits:** Not every business rule fits a semilattice. Consider an e-commerce inventory count that must never drop below zero. Two nodes with `balance = 1` could both concurrently decrement locally to `0`. Both look valid locally, but their merged state is `-1`, violating the invariant. Invariants requiring global bounds still require consensus locks.

### Interview follow-ups

**"Why can't a simple G-counter slot be decremented directly?"**
If a node drops its slot from 5 to 4, merging with another node holding the old value 5 uses `max(5, 4) = 5`. The decrement is ignored. CRDT merges must be monotonic; a PN-counter solves this by tracking decrements as positive additions in a second G-counter.

**"What is the difference between state-based (CvRDT) and operation-based (CmRDT) CRDTs?"**
State-based CRDTs send their entire state (or state deltas) and merge using a join function; they require only that the network delivers packets eventually, with no ordering guarantees. Operation-based CRDTs send operations (like `add(item, tag)`) and require the underlying transport layer to guarantee causal, exactly-once delivery.

**"How does collaborative rich text (like Google Docs or Figma) use CRDTs?"**
Text is treated as an ordered sequence of characters, where each character receives a globally unique, immutable position identifier between its left and right neighbors. When two users type at the same index simultaneously, their unique fractional identifiers order them deterministically, avoiding text interleaving.

**"What happens if node membership changes dynamically in a G-counter?"**
A naive G-counter assumes a fixed array size indexed by node ID. If nodes join and leave frequently, the vector must become a dynamic map of node IDs to counts. Unused node entries must eventually be pruned using vector clock stabilization techniques, or the map size will grow indefinitely.

## Key takeaways

- CRDTs achieve strong eventual consistency without centralized locks, master nodes, or coordination round-trips.
- The foundation is the join-semilattice: merges must be commutative (order-independent), associative (batch-independent), and idempotent (retry-safe).
- A G-counter counts upward using per-node slots merged via pairwise maximums, while a PN-counter enables subtractions by pairing two monotonic G-counters.
- Sets handle deletions via unique observation tags (OR-Sets) or tombstones, ensuring concurrent additions are never silently wiped out at the cost of growing metadata.
- When an application cannot accept eventual convergence and requires immediate, globally linearizable decisions across nodes, trade conflict-free data structures for leader-based consensus in [How Five Servers Agree on One Truth](article:famous-algos-raft).
