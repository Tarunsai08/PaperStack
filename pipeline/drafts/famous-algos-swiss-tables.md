<!-- Rejected 2027-01-01: quality score 6.0 below threshold 8.0: Contract breach (Rule 1): The hook has 4 paragraphs instead of the mandated 1 to 3 paragraphs.; Contract breach (Rule 1): The hook does not end on the question the article answers (it ends with a declarative sentence about Rust adopting the design).; Contract breach (Rule 8): Mathematical symbols are introduced without plain-word explanations right after the formula (e.g. $\alpha$, $N$, and $M$ in the load factor section, and $G_k$, $G_0$, $k$, and $M$ in the quadratic probing formula).; Contract breach (Rule 9): For DSA/algorithms tracks, the contract mandates pseudocode followed by compact, compilable C++17 code in a ```cpp fence; only pseudocode was provided.; Contract breach (Rule 10): Mermaid diagram labels violate label formatting rules by inclu -->

---
id: famous-algos-swiss-tables
kind: concept
subject: famous-algos
slug: swiss-tables
title: Why Your Hash Table Stopped Using Linked Lists
subtitle: How CPU caches and SIMD instructions made Swiss tables the fastest map in software
track: fa-storage
track_order: 5
priority: P1
prerequisites:
- dsa-hashing-patterns
difficulty: intermediate
read_minutes: 11
topics:
- hash-tables
- open-addressing
- simd
- performance
glossary:
- term: Open addressing
  definition: A collision resolution strategy where all key-value pairs live directly inside a single array without external linked lists.
- term: Linear probing
  definition: An open addressing method that searches consecutive array slots one by one when a collision occurs.
- term: Swiss table
  definition: A hash table design that pairs key-value slots with a compact one-byte metadata array queried using vector instructions.
- term: SIMD
  definition: Single Instruction, Multiple Data, hardware instructions that run the same operation on several data bytes at the same time.
- term: Tombstone
  definition: A marker left in an open-addressed slot after a deletion so later searches continue probing past the gap.
- term: Robin Hood hashing
  definition: An open-addressing insertion technique where elements with longer probe distances take slots from elements with shorter distances.
quiz:
- q: Why did modern programming languages move away from separate chaining with linked lists?
  options:
  - Linked lists cannot grow dynamically
  - Dereferencing node pointers causes frequent CPU cache misses
  - Chaining cannot resolve hash collisions
  - Hash functions became too fast for linked lists
  answer: 1
  explain: A modern CPU fetches 64 bytes at a time into cache. Traversing linked-list nodes scattered across memory stalls the CPU on memory latency.
- q: What role does the 1-byte metadata array play in a Swiss table?
  options:
  - It stores the full 64-bit hash of each key
  - It stores encryption keys for safe lookups
  - It stores control flags and a 7-bit hash fingerprint scanned 16 slots at a time via SIMD
  - It stores the length of each key string
  answer: 2
  explain: 'The metadata array holds an 8-bit entry per slot: empty, deleted, or a 7-bit hash fingerprint. SIMD compares 16 fingerprints simultaneously.'
- q: What happens if you replace a deleted element in open addressing with an EMPTY slot instead of a tombstone?
  options:
  - The table automatically rehashes
  - Memory is immediately freed to the operating system
  - Subsequent lookups for items placed after that slot may falsely report not found
  - The hash function produces incorrect hashes
  answer: 2
  explain: Linear probing stops when it hits an empty slot. If you wipe a deleted slot to empty, probes for keys inserted past it will stop early.
cover_seed: swiss-tables
generated_by: gemini-gemini-flash-latest
generated_at: '2027-01-01'
importance_score: 0.88
---

## The hook

In your first computer science class, hash tables looked simple: an array of buckets, where each bucket holds a linked list. When two keys collide, you append the new one to the list. The textbook called this separate chaining, proved an average lookup time of $O(1)$, and called it a day.

Then hardware changed. Fetching a random memory address today takes roughly 200 CPU cycles, while comparing two values inside a register takes less than one cycle. That linked list of heap-allocated nodes, bouncing your CPU from one random address to another, became a bottleneck.

Ditching pointers for flat arrays sounds like an obvious win. But open addressing hides a bizarre paradox: deleting a single entry can quietly cause unrelated keys to vanish from your table, unless you leave a phantom marker behind. We will see why that phantom is necessary in a moment.

In 2017, Google replaced the core hash table across their production systems. The replacement, called a [[Swiss table]], ran more than twice as fast as `std::unordered_map` and cut memory overhead in half. Shortly after, Rust ripped out its standard library table to adopt the exact same design.

## Where you meet it every day

- **The Rust Standard Library:** Since Rust 1.36, `std::collections::HashMap` is an implementation of `hashbrown`, a direct port of Google's Swiss table.
- **Google Abseil:** The open-source C++ library backing Google's production infrastructure provides `absl::flat_hash_map`, the original Swiss table implementation.
- **Python's dictionary:** Python 3.6 reworked its dict into an open-addressed compact layout that cut memory usage by over 20 percent and made iteration preserve insertion order.
- **Analytical databases:** ClickHouse, DuckDB, and Meta's Velox use Swiss tables or related flat tables to process billions of hash-joins and aggregations per second.

## The intuition

:::analogy
Picture a car park where you take the next free spot.

In a textbook chaining table, every car has a single reserved bay. If someone else is already parked in your bay, you hook your bumper to their car with a tow rope, and the next person hooks onto you. Finding your car means trudging through a winding chain of ropes across the tarmac.

In an open-addressed car park, every vehicle parks directly between painted lines in a single bay. If your assigned bay is occupied, you do not tow anything. You simply drive forward to the very next bay, and the next, until you find an open spot.
:::

The car park analogy reveals why modern processors prefer [[open addressing]]: driving forward to the next painted bay means reading consecutive memory addresses.

When your CPU fetches a single byte from RAM, it brings along an entire 64-byte chunk called a **cache line**. If your table stores its slots sequentially, that single fetch pulls in several neighbouring slots for free.

## How it works

To see why Swiss tables are so fast, we need to trace where classic open addressing succeeds and where it breaks down.

### Chaining vs open addressing

In separate chaining, your main array holds pointers to linked list nodes allocated on the heap.

In open addressing, there are no pointers and no extra allocations. The table is one flat array of slots where every key and value sits directly inside the array.

```mermaid
flowchart TD
  subgraph Chaining[Separate Chaining]
    A0[Slot 0] --> N0[Node: Dog]
    A1[Slot 1] --> N1[Node: Cat] --> N2[Node: Cow]
    A2[Slot 2: null]
  end
  subgraph OpenAddr[Open Addressing]
    B0[Slot 0: Dog]
    B1[Slot 1: Cat]
    B2[Slot 2: Cow]
  end
```

When an insertion finds its preferred slot occupied, it follows a probe sequence to find an empty slot. The simplest sequence is [[linear probing]]: inspect index $i$, then $i+1$, then $i+2$, wrapping around at the end of the array.

### The danger: primary clustering

Linear probing is cache-friendly, but it suffers from a feedback loop called **primary clustering**.

Predict this: if a table has several clusters of three or four full slots in a row, what happens to the next inserted item?

A new key whose hash lands anywhere inside or directly beside an existing cluster must probe past the entire group. It then lands right at the end of that cluster, making the cluster one slot longer. Long clusters act like magnets, attracting more collisions and growing faster than the rest of the table.

```mermaid
flowchart TD
  C0[Slot 0: Full] --> C1[Slot 1: Full]
  C1 --> C2[Slot 2: Full]
  C2 --> C3[Slot 3: Full]
  C3 --> C4[Slot 4: Empty target]
  H[New Hash lands at Slot 1] -. Probes through cluster .-> C4
```

### Robin Hood hashing

Before Swiss tables, engineers tried to solve clustering with [[Robin Hood hashing]].

The rule is intuitive: take from the rich and give to the poor. As you insert a key, you track its **probe distance**: how far it has travelled from its preferred hash slot.

If your incoming key has travelled further than the key already sitting in a slot, you swap them. The newcomer takes the slot, and the displaced key continues probing forward to find a new home.

Robin Hood hashing shrinks the variance in probe lengths. Nobody gets stuck with an unlucky probe distance of 40 while everyone else has 1.

Yet Robin Hood hashing still forces the CPU to inspect full key-value pairs during probing. If a key is an 80-byte string, reading each slot to check for equality stalls the CPU pipeline.

### The Swiss table leap: SIMD metadata

:::history
In September 2017 at CppCon, Google engineer Matt Kulukundis unveiled Swiss tables (implemented as `absl::flat_hash_map`). Google replaced almost all internal hash maps with this design, documenting substantial latency reductions across search and advertising fleets.
:::

Swiss tables solve the probing bottleneck with two core ideas:

1. **Split control from data:** Instead of interleaving flags with keys and values, Swiss tables use two parallel arrays. One array holds keys and values. The other holds **metadata**: exactly one byte (called a control byte) per slot.
2. **Scan 16 slots at once using SIMD:** Because metadata is one byte per slot, 16 slots take exactly 16 bytes. Modern processors have [[SIMD]] registers that can compare 16 independent byte values against a target byte in a single clock cycle.

```mermaid
flowchart TD
  H[64-bit Hash] --> H1[H1: 57 bits pick Group index]
  H --> H2[H2: 7 bits act as fingerprint]
  H1 --> G[Group of 16 Control Bytes]
  H2 --> S[SIMD matches H2 against 16 bytes in parallel]
  S --> M[Bitmask of matching candidate slots]
  M --> K[Inspect only matching keys in Data Array]
```

Wait, why split the hash into two pieces?

A 64-bit hash contains plenty of entropy. Swiss tables split it into:
- **H1 (top 57 bits):** The group index. It selects which group of 16 slots to inspect first.
- **H2 (bottom 7 bits):** A 7-bit fingerprint, stored directly inside the control byte.

The control byte uses its 8 bits with precision:
- `0b11111111` ($0xFF$): Slot is empty.
- `0b10000000` ($0x80$): Slot holds a [[tombstone]] (deleted element).
- `0b0xxxxxxx` ($0$ to $127$): Slot is full, storing the 7-bit H2 fingerprint.

When searching for a key, the CPU loads 16 control bytes into a vector register and broadcasts the 7-bit fingerprint across another register. One SIMD comparison instruction outputs a 16-bit bitmask showing which of the 16 slots matched.

Instead of reading 16 bulky keys from RAM, the CPU evaluates 16 candidate slots simultaneously without touching the key-value array.

## Walk through an example

Let us trace how a Swiss table handles searches inside a group of 8 slots (we use 8 slots for illustration; production Swiss tables use 16).

Our table has 8 slots. Each slot has a control byte and a data slot:

| Slot | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| **Control** | `0x1F` | `0xFF` | `0x42` | `0xFF` | `0x1F` | `0x80` | `0xFF` | `0xFF` |
| **Status** | Full (`0x1F`) | Empty | Full (`0x42`) | Empty | Full (`0x1F`) | Deleted | Empty | Empty |
| **Key** | "apple" | - | "banana" | - | "grape" | [Tombstone] | - | - |

Now, we look up the key `"orange"`.

1. Hash `"orange"`. Suppose its 64-bit hash yields an H2 fingerprint of `0x1F`, and H1 routes us to this group.
2. Broadcast `0x1F` across all control bytes in one vector instruction.
3. The comparison checks: which control bytes equal `0x1F`?
4. Slots 0 and 4 match. Slots 1, 2, 3, 5, 6, and 7 do not.

Notice what was skipped:
- Slot 2 ("banana") was skipped without fetching its string.
- Slot 5 (the tombstone) was ignored without reading memory.
- The lookup only touches the data array for Slot 0 and Slot 4.

First, compare `"orange"` with Slot 0's key `"apple"`. No match.
Next, compare `"orange"` with Slot 4's key `"grape"`. No match.

Are there empty slots in this group? Yes, slots 1, 3, 6, and 7 are empty (`0xFF`). Because an empty slot exists in this group, we know for certain that `"orange"` was never pushed past it. The search terminates immediately and reports not found.

:::try-this
Suppose we search for a key whose fingerprint is `0x33`. Looking at the control bytes: `0x1F, 0xFF, 0x42, 0xFF, 0x1F, 0x80, 0xFF, 0xFF`. How many times does the CPU read the key-value array to check string equality?

(Answer: Exactly zero times. The SIMD comparison against all control bytes yields zero matches, so the table knows the key is absent without touching the key-value array.)
:::

## The code

Here is the lookup and insertion logic in readable steps. In production, the vector operations map directly to vector instructions (`_mm_cmpeq_epi8` on x86, `vceqq_u8` on ARM NEON).

```pseudo
GROUP_SIZE = 16
EMPTY = 0xFF
DELETED = 0x80

function find(key):
    h = hash(key)
    h1 = h >> 7            // Group selection
    h2 = h & 0x7F          // 7-bit fingerprint
    
    group_idx = h1 % num_groups
    
    loop:
        ctrl_group = load_16_bytes(metadata[group_idx])
        
        // SIMD: compare 16 control bytes in parallel against h2
        match_mask = simd_match_byte(ctrl_group, h2)
        
        // Test only the slots where fingerprints matched
        for slot in bits_set_in(match_mask):
            if data[group_idx * 16 + slot].key == key:
                return data[group_idx * 16 + slot].value
                
        // If the group contains ANY empty slot, the probe chain ends
        empty_mask = simd_match_byte(ctrl_group, EMPTY)
        if empty_mask != 0:
            return NOT_FOUND
            
        // Move to next group via group probing
        group_idx = (group_idx + 1) % num_groups

function insert(key, value):
    h = hash(key)
    h1 = h >> 7
    h2 = h & 0x7F
    group_idx = h1 % num_groups
    
    first_candidate_slot = -1
    
    loop:
        ctrl_group = load_16_bytes(metadata[group_idx])
        
        // 1. Check if key is already present
        match_mask = simd_match_byte(ctrl_group, h2)
        for slot in bits_set_in(match_mask):
            idx = group_idx * 16 + slot
            if data[idx].key == key:
                data[idx].value = value
                return
                
        // 2. Track first usable slot (empty or tombstone) for insertion
        if first_candidate_slot == -1:
            avail_mask = simd_match_empty_or_deleted(ctrl_group)
            if avail_mask != 0:
                first_candidate_slot = group_idx * 16 + first_set_bit(avail_mask)
                
        // Stop probing when an empty slot is encountered
        empty_mask = simd_match_byte(ctrl_group, EMPTY)
        if empty_mask != 0:
            break
            
        group_idx = (group_idx + 1) % num_groups
        
    data[first_candidate_slot] = {key, value}
    metadata[first_candidate_slot] = h2
    size += 1
```

## Why it is clever

:::insight
Swiss tables make unsuccessful lookups almost free. By checking 16 one-byte fingerprints in a single instruction, the algorithm confirms whether a key is absent without fetching its actual memory.
:::

In our car park analogy, imagine every parking bay has a small coloured LED light on the ceiling indicating whether the bay is occupied and which company permit parked there. 

Instead of walking up to every car in the car park to read its registration plate on the bumper, you look down the corridor and glance at 16 LEDs at the same instant.

If none of the 16 lights match your permit colour, you do not walk down that row at all.

This layout transforms hash table performance across three dimensions:

First, cache locality is preserved. Sixteen control bytes consume only 16 bytes of memory, fitting inside one-quarter of a single 64-byte L1 cache line.

Second, negative lookups become extremely fast. In compilers or caches, checking for non-existent keys is frequent; Swiss tables rule them out with zero data array accesses over 99% of the time.

Third, the table accommodates high load factors. Classic linear probing degrades past 50% capacity, but Swiss tables operate smoothly at an 87.5% load factor (7/8ths full), saving significant memory.

## Where it falls short

Open addressing is not without drawbacks. Removing linked lists creates trade-offs that every engineer must consider.

### The trap of tombstones

Remember the mystery from the hook: how can deleting a single item cause other keys to vanish?

Predict this: if you simply clear a deleted slot back to `EMPTY`, what happens to subsequent searches for items stored after that slot?

In our car park analogy, imagine a car parked in bay 10 leaves, and maintenance repaints bay 10 as pristine and untouched. A driver searching for a car parked in bay 12 arrives at bay 10, sees an empty bay, assumes no cars were parked past that point, and gives up.

When linear probing searches for a key and encounters an `EMPTY` slot, it assumes the key was never inserted and terminates. If you reset a deleted slot to `EMPTY`, you sever the probe chain. Every key pushed past that spot becomes unreachable.

:::warning
Deleting an entry cannot simply set the slot to empty. It must write a **tombstone** (`0x80`). Tombstones tell searches to continue probing while allowing insertions to reclaim the slot.
:::

If your program performs alternating bursts of insertions and deletions, tombstones accumulate. Eventually, probe chains grow long, forcing searches to sift through ghost entries until a full rehash cleans the table.

### Large values pollute the array

Because open addressing stores keys and values inline in a single array, storing large value structs degrades cache locality during verification.

When values are hundreds of bytes wide, production systems often store pointers to the values, or place keys and values in separate, parallel arrays.

### Hardware dependence

Swiss tables rely on vector instructions to hit their target throughput. 

On embedded architectures or older microcontrollers lacking 128-bit SIMD registers, simulating 16-way byte matches with bit-twiddling tricks works, but it loses a major share of its speed advantage.

### Interview follow-ups

**"Why does chaining tolerate high load factors better than open addressing?"**
In separate chaining, a load factor $\alpha > 1.0$ is completely functional. If $N = 2M$, each bucket simply averages 2 elements on its linked list. In open addressing, a load factor $\alpha \ge 1.0$ is physically impossible: the array is full, and insertions loop infinitely. Open addressing tables must resize before reaching 100% capacity.

**"What is the probe sequence in a Swiss table after the first group fails?"**
Swiss tables do not probe slot-by-slot ($i+1, i+2$). They probe **group-by-group** ($G_0, G_1, G_2 \dots$). Implementations often use quadratic probing across groups ($G_k = G_0 + \frac{k^2 + k}{2} \pmod M$) to avoid secondary clustering of entire 16-slot blocks.

**"Why do Swiss tables use 7 bits for the fingerprint instead of all 8 bits?"**
The highest bit acts as a sentinel. If the high bit is set (`1xxxxxxx`), the byte marks a special state: empty (`0xFF`) or deleted (`0x80`). If the high bit is zero (`0xxxxxxx`), the slot is guaranteed full, and the remaining 7 bits store the fingerprint. This allows SIMD masks to filter empty and deleted slots without extra branch instructions.

**"When should you still choose separate chaining?"**
Separate chaining provides **pointer stability**: inserting or deleting other elements never moves an existing key or value in memory. In open addressing, rehashing allocates a new array and moves every element, invalidating all pointers and references to entries inside the table.

Swiss tables solved the in-memory lookup bottleneck by aligning metadata directly with CPU cache lines. But when datasets grow too massive to fit in RAM, hardware bottlenecks shift from CPU cycles to disk seek latency. To see how storage systems adapt when tables must live on disk, turn to [Why Modern Databases Write So Fast](article:famous-algos-lsm-trees).

## Key takeaways

- Modern CPU architectures penalise pointer chasing across heap memory, making traditional linked-list hash tables inefficient.
- Open addressing stores all keys and values in a single contiguous array, leveraging 64-byte hardware cache lines for fast linear scanning.
- Swiss tables isolate a compact metadata array of 1-byte control markers from the main key-value payload.
- Using 128-bit SIMD instructions, Swiss tables scan 16 candidate slots simultaneously, eliminating data array memory accesses for misses.
- Deletions in open addressing require tombstones to prevent breaking probe chains, which can degrade query performance until the table is cleaned and rehashed.
