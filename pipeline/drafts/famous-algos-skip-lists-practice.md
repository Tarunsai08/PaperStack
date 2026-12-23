<!-- Rejected 2026-12-23: quality score 7.0 below threshold 8.0: Hook breach (Rule 1): The hook must end on the central question the article answers. It currently ends with a declarative sentence: 'In 1990, a computer scientist realized that flipping coins was enough to make it work.' Move the question to the very end of the hook.; Analogy placement breach (Rule 2): The central analogy must be introduced in a :::analogy block within the first two sections. It currently appears in section 3 ('## The intuition').; Missing C++17 implementation (Rule 9): For DSA/CP articles in famous-algos, the contract requires pseudocode first in a ```pseudo fence, followed by a compact, self-contained C++17 implementation in a ```cpp fence with a small main() verifying the example.; Curiosity loop missing (Rule 5a): While predict-th -->

---
id: famous-algos-skip-lists-practice
kind: concept
subject: famous-algos
slug: skip-lists-practice
title: Why Redis Chose Coin Flips Over Balanced Trees
subtitle: How probabilistic express lanes deliver O(log n) lookups without tree rebalancing
track: fa-storage
track_order: 3
priority: P1
prerequisites:
- famous-algos-lsm-trees
difficulty: intermediate
read_minutes: 9
topics:
- skip-lists
- data-structures
- redis
- storage-engines
glossary:
- term: Skip list
  definition: A probabilistic data structure composed of stacked linked lists that provides O(log n) search, insertion, and deletion.
- term: Express lane
  definition: A higher-level linked list containing a sparse subset of items that lets searches leap over large spans of elements.
- term: Level
  definition: The number of forward pointer tracks assigned to an individual node, determined by coin flips during insertion.
- term: Redis ZSET
  definition: A Redis sorted set implemented using a hash table paired with a skip list for fast rank and range queries.
- term: Memtable
  definition: An in-memory sorted write buffer used in LSM-tree engines to ingest updates without global locks.
quiz:
- q: Why did Salvatore Sanfilippo choose a skip list over a red-black tree for Redis Sorted Sets?
  options:
  - Skip lists consume strictly less memory in all scenarios
  - Skip lists make range queries trivial pointer walks and avoid complex rebalancing code
  - Skip lists guarantee worst-case O(1) searches
  - Red-black trees cannot store duplicate scores
  answer: 1
  explain: A skip list makes range scans as simple as following next pointers along the base level, while avoiding the complex rotation cases of balanced trees.
- q: What is the theoretical worst-case search time in a skip list of n elements?
  options:
  - O(1)
  - O(log n)
  - O(n)
  - O(n log n)
  answer: 2
  explain: If every single coin flip fails and no node is promoted above level 1, the skip list degrades into a plain singly linked list with O(n) search time.
- q: When searching downwards through a skip list, when do you step down to the next lower level?
  options:
  - When the current node matches the target key
  - When the next node key is smaller than the target
  - When the next pointer is null or points to a key larger than the target
  - Only after examining log n nodes at the current level
  answer: 2
  explain: If advancing horizontally would overshoot the target or run off the end of the list, you drop down one level at the current node.
cover_seed: skip-lists-practice
generated_by: gemini-gemini-flash-latest
generated_at: '2026-12-23'
importance_score: 0.88
---

## The hook

Binary search on a sorted array takes $O(\log n)$ time, but inserting a fresh item forces an $O(n)$ shuffle to clear space. A linked list makes insertion instant once you hold the pointer, but finding that spot requires trudging through every preceding node one by one.

For decades, the standard escape from this dilemma was the balanced binary search tree: red-black trees or AVL trees. But balancing a tree requires rigid invariants, complex node rotations, and multi-node locks that choke concurrent writes.

What if you could keep the simplicity of a linked list, get the $O(\log n)$ speed of a balanced tree, and ditch the rebalancing code entirely? In 1990, a computer scientist realized that flipping coins was enough to make it work.

## Where you meet it every day

- **[[Redis ZSET|Redis Sorted Sets]] (ZSET):** When you run a live gaming leaderboard or query scores with `ZRANGEBYSCORE`, Redis is using a skip list under the hood paired with a hash table.
- **Storage engine [[memtable|memtables]]:** Fast write paths in RocksDB and LevelDB buffer incoming writes into an in-memory skip list before flushing them to disk as seen in [LSM-trees](article:famous-algos-lsm-trees).
- **Java's `ConcurrentSkipListMap`:** When multi-threaded applications need a sorted map without global lock contention, the standard library reaches for a skip list instead of a red-black tree.

Whenever high-throughput systems need sorted data with fast range scans and simple concurrency, the [[skip list]] is almost always the quiet engine behind them.

## The intuition

:::analogy
Picture a local subway line that stops at every single station in the city. If your stop is sixty stations away, you must wait through fifty-nine platform stops.

Now imagine building an elevated track directly above it: an express train that stops only at every tenth station. Even higher up, you build a super-express track that stops only at every thirtieth station.

To reach station 47, you board the top-level express train, bypass thirty stations in one hop, step down to the semi-express platform at station 30, ride it to station 40, and finally drop down to the local platform to visit stations 41 through 47. You reach your destination in twelve stops instead of forty-seven.
:::

In 1990, William Pugh published "Skip Lists: A Probabilistic Alternative to Balanced Trees." Pugh was frustrated by how difficult balanced trees were to teach and implement correctly. He proved that choosing node heights by flipping a coin produces near-perfect logarithmic search depth without any tree rotations.

A skip list is simply that stacked subway system implemented with forward pointers. The bottom track, Level 1, contains every single element in sorted order. Higher tracks serve as [[express lane|express lanes]] that let you fly past vast swaths of smaller values.

## How it works

Every node in a skip list holds a key and an array of forward pointers. The size of that pointer array is the node's [[level|height]].

The bottom row (Level 1) is a standard sorted linked list containing every element. When you insert a new key, you do not recalculate global tree balance. Instead, you assign the node's height by flipping a coin.

The node always enters Level 1. You then flip a coin with promotion probability $p$ (typically $1/2$ or $1/4$). If it lands heads, the node grows to Level 2 and you flip again; if tails, promotion stops.

```mermaid
flowchart TD
  H2[Head Level 2] --> N12L2[Node 12]
  N12L2 --> Tail2[NIL]
  H1[Head Level 1] --> N7L1[Node 7]
  N7L1 --> N12L1[Node 12]
  N12L1 --> N25L1[Node 25]
  N25L1 --> Tail1[NIL]
```

### Searching the express tracks

Searching is a greedy two-step dance:
1. **Move right:** At your current level, look at the next node. If its key is less than or equal to your target, hop forward to it.
2. **Drop down:** If the next node's key is strictly greater than your target (or points to `NIL`), advancing would overshoot. Step down one level at your current node and repeat.

You start at the highest active level at the dummy `Head` node and terminate when you either find the target or fall off the bottom level into `NIL`.

### Wait, why does a coin flip give $O(\log n)$?

If each level promotes elements with probability $p = 1/2$, roughly half the nodes reach Level 2, one quarter reach Level 3, and one eighth reach Level 4.

Predict what the average height of a list with $n$ elements will be. If half the nodes disappear at each successive level, the total number of populated levels hovers right around $\log_2 n$.

Because each level cuts the remaining search space roughly in half, searching from the top level downwards takes $O(\log n)$ steps on average, matching binary search without touching an array.

## Walk through an example

Let us trace a search for key **19** through a 3-level skip list containing keys: `[3, 7, 12, 19, 25, 31]`.

The tower heights are:
- Node 12 has height 3 (Levels 1, 2, 3)
- Nodes 7 and 25 have height 2 (Levels 1, 2)
- Nodes 3, 19, and 31 have height 1 (Level 1 only)

| Step | Current Position | Level | Next Node Key | Decision |
|---|---|---|---|---|
| 1 | Head | 3 | 12 | $12 \le 19$: Advance to Node 12 |
| 2 | Node 12 | 3 | NIL | Next is NIL: Drop down to Level 2 |
| 3 | Node 12 | 2 | 25 | $25 > 19$: Over-shoot! Drop down to Level 1 |
| 4 | Node 12 | 1 | 19 | $19 = 19$: Advance to Node 19. Target found! |

Notice what happened in Step 1. By taking the top-level express train straight to station 12, you skipped over keys 3 and 7 without examining either of them. The entire search finished in four pointer comparisons instead of walking the full list.

:::try-this
Assume a coin-flip promotion probability of $p = 1/2$. What is the exact probability that a freshly inserted node has a total height of exactly 3 (appearing on levels 1, 2, and 3, but failing promotion to level 4)?

*(Answer: It is always on Level 1 with probability 1. It promotes to Level 2 with probability $1/2$, promotes to Level 3 with probability $1/2$, and fails promotion to Level 4 with probability $(1 - 1/2) = 1/2$. Total probability: $1 \times \frac{1}{2} \times \frac{1}{2} \times \frac{1}{2} = \frac{1}{8}$ or 12.5%.)*
:::

## The code

To insert or search, we track an `update` array. As we descend the express tracks, `update[i]` records the last node visited at level `i` before dropping down. These are the exact nodes whose forward pointers must be spliced when inserting a new tower.

```pseudo
search(target):
    curr = head
    for level from max_level down to 1:
        while curr.forward[level] != NIL and curr.forward[level].key < target:
            curr = curr.forward[level]
    curr = curr.forward[1]
    if curr != NIL and curr.key == target:
        return curr.value
    return NOT_FOUND

insert(key, value):
    update = array of size max_level
    curr = head
    for level from max_level down to 1:
        while curr.forward[level] != NIL and curr.forward[level].key < key:
            curr = curr.forward[level]
        update[level] = curr

    // Determine random height by flipping coins
    new_level = random_level()

    new_node = create_node(key, value, new_level)
    for level from 1 to new_level:
        new_node.forward[level] = update[level].forward[level]
        update[level].forward[level] = new_node

random_level():
    lvl = 1
    while random() < P and lvl < MAX_LEVEL:
        lvl = lvl + 1
    return lvl
```

## Why it is clever

Balanced search trees like AVL or red-black trees are rigid structures. When you insert a key into a red-black tree, the addition can violate invariant rules about color distribution. To fix it, the tree performs cascading rotations that propagate up toward the root, modifying parent and child pointers across multiple distant subtrees.

:::insight
Instead of paying heavy computational and locking costs to enforce rigid geometric balance, rolling dice independently at each insertion produces near-perfect logarithmic height with high probability and purely local pointer updates.
:::

Returning to our subway analogy: when a city opens a new local station, it does not re-center the entire transit network or rebuild existing transfer hubs. It simply decides whether this single station gets an express platform.

This local property gives skip lists three immense advantages over balanced trees:

### 1. Trivial range queries
Once you reach the lower bound of a range using the express tracks, scanning the range is just walking the normal Level 1 linked list: `curr = curr.forward[1]`. There is no tree traversal, no stack of parent pointers, and no in-order tree walking.

### 2. Painless concurrent writes
In a red-black tree, a single insert might rotate the root, requiring a global lock on the entire structure. In a skip list, inserting a node only mutates its immediate predecessors (`update[i]`) and successors. Concurrent skip lists use simple Compare-And-Swap (CAS) operations on forward pointers, allowing multiple threads to insert into different parts of the list simultaneously without blocking each other.

### 3. Configurable memory footprint
With balanced binary trees, every node must have left, right, and parent pointers (plus color or balance bits). A skip list lets you tune the branching probability $p$. Redis uses $p = 1/4$ instead of $1/2$. 

Predict what happens to memory when $p = 1/4$. On average, each node only needs:
$$\sum_{i=1}^{\infty} \left(\frac{1}{4}\right)^{i-1} = \frac{1}{1 - 1/4} = 1.33 \text{ pointers}$$

That is barely more overhead than a plain singly linked list, yet it delivers $O(\log n)$ search times.

## Where it falls short

:::warning
Common misconception: "Because skip lists rely on random coin flips, an unlucky run of tails might lose a key or return incorrect results." 

Randomness only governs search speed, never correctness. Every element is unconditionally linked into the base Level 1 track. Even in the worst imaginable scenario where every coin flip lands on tails, all data remains intact; searches simply slow down to $O(n)$.
:::

- **Worst-case guarantees are probabilistic:** While the probability of a skip list degrading to $O(n)$ is mathematically negligible on large datasets, it is not an absolute mathematical guarantee like an AVL tree's worst-case bounds.
- **Cache unfriendliness:** Like all pointer-based linked structures, nodes are scattered across the heap. Following forward pointers incurs CPU cache misses compared to cache-conscious structures like B-Trees or sorted flat arrays.
- **Memory overhead at $p=1/2$:** With $p = 1/2$, each node averages 2 pointers. If you do not tune $p$ down to $1/4$ (as Redis does), pointer overhead can exceed that of compact binary trees.

### Interview follow-ups

**"Why did Redis use a skip list instead of a red-black tree for sorted sets?"**
Salvatore Sanfilippo (Antirez) cited three reasons: range queries like `ZRANGEBYSCORE` are simple linked list traversals along Level 1; skip lists use less memory per node when configured with $p = 1/4$ (averaging 1.33 pointers vs 3 pointers for a parent-linked tree); and the implementation is far simpler to write, debug, and maintain.

**"How does a skip list support rank queries like ZRANK in $O(\log n)$?"**
Standard skip lists only store forward pointers. Redis extends each forward pointer with a `span` field: the number of Level 1 elements skipped by that pointer. To find an element's rank, you traverse the express lanes, summing the `span` of every pointer you traverse until you reach the target.

**"What happens if many coin flips produce max-level towers?"**
If many nodes hit the maximum level, the top level becomes crowded, increasing horizontal traversal times at that level. However, because coin flips are independent events with geometric decay, the probability of clustering diminishes exponentially ($p^k$).

**"Why do storage engines like LevelDB use skip lists for their memtables instead of trees?"**
Memtables handle high-velocity concurrent writes. Balancing trees requires global node rotations that need exclusive locks across multiple levels of the tree. A skip list can be made lock-free using CAS operations because inserting a node only modifies pointers on immediate neighbors.

**"How do you choose the maximum level?"**
Set $\text{max\_level} = \log_{1/p} N$, where $N$ is the maximum expected number of elements. For $p = 1/2$ and $2^{32}$ elements, 32 levels suffice. Redis uses 32 levels (and 64 in newer versions), which comfortably handles billions of keys without exceeding the top track.

## Key takeaways

- A skip list layers sparse linked lists over a complete base list, turning an otherwise slow sequential search into $O(\log n)$ express hops.
- Independent coin flips at insertion time replace the rigid invariants and cascading rotations of balanced binary search trees.
- Redis Sorted Sets use skip lists because range scans are trivial linear walks along the base level and average pointer overhead drops to 1.33 pointers per node at $p = 1/4$.
- LSM-tree storage engines rely on concurrent skip lists for in-memory write buffers because pointer updates are strictly local, enabling non-blocking writes.
- Randomness affects only the execution speed of the search path, never the correctness or durability of the stored keys.

Now that you understand how in-memory writes stay sorted without locks, see how systems ensure those writes survive sudden power loss by recording them first with [Write It in the Ledger Before You Hand Over the Cash](article:famous-algos-write-ahead-log).
