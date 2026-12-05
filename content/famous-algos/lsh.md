---
id: famous-algos-lsh
kind: concept
subject: famous-algos
slug: lsh
title: The Hash Function Designed to Collide
subtitle: How locality-sensitive hashing turns an impossible all-pairs search into sub-linear lookup
track: fa-sketches
track_order: 7
priority: P1
prerequisites:
- famous-algos-minhash
difficulty: intermediate
read_minutes: 9
topics:
- hashing
- nearest-neighbors
- sketches
- search
glossary:
- term: Locality-Sensitive Hashing
  definition: An algorithmic family of hash functions where the probability of collision is proportional to the similarity of the inputs.
- term: Banding
  definition: The technique of splitting signature vectors into groups of rows to combine AND and OR conditions.
- term: S-curve
  definition: The step-shaped curve showing how collision probability changes sharply around a chosen similarity threshold.
- term: Candidate pair
  definition: Two items that collide in at least one hash bucket and are flagged for exact verification.
- term: False positive
  definition: Two dissimilar items that collide by pure chance, requiring an unnecessary distance calculation.
- term: False negative
  definition: Two genuinely similar items that fail to collide in every bucket and are missed.
quiz:
- q: If you increase the rows per band r while keeping bands b constant, what happens?
  options:
  - Recall drops and precision rises because items must match more rows to collide
  - Recall rises and precision drops because items collide more easily
  - Both precision and recall rise together
  - The collision probability never changes
  answer: 0
  explain: More rows in a band act as a stricter AND condition, requiring items to match across more coordinates before colliding.
- q: Why cannot standard cryptographic hashes like SHA-256 work for LSH?
  options:
  - They are restricted to 256 bits
  - Their avalanche effect scatters even nearly identical inputs to completely different digests
  - They cannot hash string inputs
  - They only run on GPU hardware
  answer: 1
  explain: 'Cryptographic hash functions deliberately maximize chaos: changing one bit changes about half the output bits.'
- q: In the banding equation 1 - (1 - s^r)^b, what does (1/b)^(1/r) approximate?
  options:
  - The total memory required in bytes
  - The maximum false positive rate
  - The similarity threshold s where collision probability is roughly 0.5
  - The number of hash buckets needed
  answer: 2
  explain: The term (1/b)^(1/r) marks the inflection point of the S-curve, where the collision probability reaches 50 percent.
cover_seed: lsh
generated_by: gemini-gemini-flash-latest
generated_at: '2026-12-05'
importance_score: 0.88
---

## The hook

Every standard hash function treats collisions as an existential threat. Flip a single character in a gigabyte file, and [cryptographic hashing](article:famous-algos-cryptographic-hashing) flings the output digest to the opposite end of the universe.

Now imagine indexing 10 billion web pages to find mirrored duplicates. Checking every pair takes roughly 50 quintillion comparisons, which would tie up a server for thousands of years.

You cannot compare everything. What if, instead of scattering similar items across the universe, your hash function intentionally tossed near-duplicates into the exact same bucket?

:::history
In 1998, Piotr Indyk and Rajeev Motwani inverted the foundational rule of computer science hashing in their STOC paper. They introduced [[Locality-Sensitive Hashing]] (LSH), demonstrating that deliberately engineering collisions can defeat the curse of dimensionality.
:::

## Where you meet it every day

- **Web-scale deduplication:** Google and the Internet Archive crawl billions of URLs and use LSH to filter mirrored news stories and plagiarized pages before indexing.
- **Music identification:** Services like Shazam break audio into spectrogram fingerprints and apply LSH families to match noisy bar recordings against studio tracks in milliseconds.
- **Large-scale recommendation:** Pinterest and Uber Eats match user preference vectors with millions of items or ads without performing exhaustive dot products.
- **Copyright enforcement:** YouTube's Content ID indexes video and audio segments so re-uploaded clips trigger instant matches even after resizing or re-encoding.

```mermaid
flowchart TD
  Doc[Billions of Documents] --> Sig[Signatures via MinHash]
  Sig --> Bands[LSH Banding Engine]
  Bands --> Buckets[Sparse Hash Buckets]
  Buckets --> Cand[Tiny Pool of Candidate Pairs]
  Cand --> Verify[Exact Distance Verification]
  Verify --> Dups[True Near-Duplicates]
```

## The intuition

:::analogy
Picture a warehouse containing millions of printed photographs. Finding look-alikes by comparing every photograph by hand would take a lifetime. 

Instead, you set out cardboard boxes labelled by rough dominant colour: one for sunset-orange, one for ocean-blue, one for forest-green. You drop each photo into the matching box. 

Photos in different boxes never get compared. To find look-alikes for a sunset picture, you open only the sunset-orange box and inspect the dozen photos inside with a magnifying glass.
:::

Standard hashing wants every photograph in the warehouse to get a distinct serial number. LSH does the opposite: it sorts items into rough cardboard boxes so that similar items crowd into the same box, while dissimilar items end up far apart.

Predict what goes wrong if you use only one cardboard box rule, say dominant colour.

A photo of a blazing red sports car lands in the sunset box. That is a [[False positive]]: dissimilar photos dumped into the same container. Worse, an underexposed sunset picture lands in the dark-brown box instead of the orange box. You miss it completely. That is a [[False negative]].

The trick of LSH is using multiple independent sorting rules at once to crush both errors simultaneously.

## How it works

LSH builds on compact fingerprints, such as the MinHash signatures you met in [Spotting Near-Duplicates Without Comparing Them](article:famous-algos-minhash).

Suppose each document has an integer signature vector of length $n$ (for example, $n = 100$ MinHash values). Recall that for MinHash, the probability that two documents share the same hash value at coordinate $i$ equals their exact Jaccard similarity $s$:

$$P(\text{sig}_1[i] = \text{sig}_2[i]) = s$$

If similarity $s = 0.8$, each coordinate has an 80% chance of matching. If $s = 0.2$, each coordinate has a 20% chance. 

A linear 80% collision rate is not good enough for search. You do not want an 80% chance of inspecting a pair; you want a near-100% guarantee for true duplicates, and close to a 0% chance for weak matches.

Enter **[[Banding]]**.

### Slicing signatures into bands

Take the signature of length $n$ and partition it into $b$ bands, where each band contains $r$ rows, such that:

$$n = b \times r$$

For each band, treat the $r$ integers as a single combined key, and hash that $r$-tuple into a hash table dedicated to that band.

Two documents become a [[Candidate pair]] if they collide in **at least one** band's hash table.

### The math of the S-curve

Let us compute the exact probability that two documents with similarity $s$ collide in at least one band.

1. **All rows in one band match (AND step):**
   Within a single band of $r$ rows, two items collide only if all $r$ coordinates match identically.
   $$P(\text{band match}) = s^r$$

2. **A band fails to match:**
   $$P(\text{band mismatch}) = 1 - s^r$$

3. **All $b$ bands fail to match:**
   For the items to never collide anywhere, all $b$ independent bands must fail:
   $$P(\text{no collision in any band}) = (1 - s^r)^b$$

4. **At least one band collides (OR step):**
   Subtract that failure rate from 1:
   $$P(\text{candidate collision}) = 1 - (1 - s^r)^b$$

Predict what happens to two documents with moderate similarity $s = 0.5$ when $b = 20$ and $r = 5$. Does the collision chance stay at 50%?

Look at the arithmetic: $s^r = 0.5^5 = 0.03125$. The failure probability across 20 bands is $(1 - 0.03125)^{20} \approx 0.5255$. That gives a collision chance of $1 - 0.5255 = 47.45\%$. 

Now test what happens when similarity climbs slightly to $s = 0.7$: the collision chance does not rise gently; it leaps to 97.49%. A flat linear slope has bent into an [[S-curve]].

| Similarity $s$ | $s$ alone (no LSH) | $b=20, r=5$ collision chance |
|---|---|---|
| **0.10** | 10% | 0.02% |
| **0.30** | 30% | 4.74% |
| **0.50** | 50% | 47.45% |
| **0.70** | 70% | 97.49% |
| **0.90** | 90% | 99.99% |

```mermaid
flowchart TD
  Sig[Signature of n rows] --> Band[Split into b bands of r rows]
  Band --> AndFilter[All r rows in band must match]
  Band --> OrFilter[Any band match triggers candidate]
  AndFilter --> LowFP[Suppresses false positives]
  OrFilter --> LowFN[Rescues false negatives]
  LowFP --> SCurve[Sharp S curve threshold]
  LowFN --> SCurve
```

Remember our cardboard photo boxes? Requiring $r$ rows to match inside a band is like demanding that two photos match both sky colour and silhouette shape before sharing a box. That eliminates random mismatches.

Giving items $b$ different bands is like trying $b$ independent sorting tables. If one photo was slightly overexposed on table 1, table 2 still catches it.

:::try-this
Suppose you choose $b = 5$ bands and $r = 2$ rows. Two documents have Jaccard similarity $s = 0.8$. What is the probability that LSH flags them as a candidate pair?

*(Answer: In one band, $s^r = 0.8^2 = 0.64$. Failure probability is $1 - 0.64 = 0.36$. Across 5 bands, failure probability is $0.36^5 \approx 0.006$. Collision chance is $1 - 0.006 = 0.994$, or 99.4%.)*
:::

### The inflection point

Where does the S-curve switch from rejecting pairs to accepting them? The inflection threshold $s^*$ sits where the slope is steepest, roughly at:

$$s^* \approx \left(\frac{1}{b}\right)^{1/r}$$

If you want anything above $70\%$ similarity ($s = 0.7$) to be treated as a near-duplicate, you choose $b$ and $r$ such that $(1/b)^{1/r} \approx 0.7$.

## Walk through an example

Let us trace four documents: $D_1, D_2, D_3, D_4$. 
We compute a 6-row MinHash signature for each ($n = 6$), split into $b = 3$ bands of $r = 2$ rows each.

| Row | $D_1$ | $D_2$ | $D_3$ | $D_4$ |
|---|---|---|---|---|
| **0** (Band 1) | **1** | **1** | 2 | 8 |
| **1** (Band 1) | **4** | **4** | 5 | 8 |
| **2** (Band 2) | **2** | 3 | **2** | 0 |
| **3** (Band 2) | **7** | 8 | **7** | 1 |
| **4** (Band 3) | **5** | **5** | 6 | 3 |
| **5** (Band 3) | **9** | **9** | 1 | 2 |

Let us inspect each band one by one.

### Band 1 (Rows 0 and 1)
- $D_1$ has key `(1, 4)`
- $D_2$ has key `(1, 4)`
- $D_3$ has key `(2, 5)`
- $D_4$ has key `(8, 8)`

$D_1$ and $D_2$ collide in bucket `Table1["1,4"]`. 
**Candidate pairs so far:** $\{ (D_1, D_2) \}$.

### Band 2 (Rows 2 and 3)
- $D_1$ has key `(2, 7)`
- $D_2$ has key `(3, 8)`
- $D_3$ has key `(2, 7)`
- $D_4$ has key `(0, 1)`

$D_1$ and $D_3$ collide in bucket `Table2["2,7"]`. 
**Candidate pairs added:** $\{ (D_1, D_3) \}$.

### Band 3 (Rows 4 and 5)
- $D_1$ has key `(5, 9)`
- $D_2$ has key `(5, 9)`
- $D_3$ has key `(6, 1)`
- $D_4$ has key `(3, 2)`

$D_1$ and $D_2$ collide again in bucket `Table3["5,9"]`. They are already in our candidate pool.

### Final candidate pool
Exhaustive pairwise search would require $\binom{4}{2} = 6$ comparisons. 
LSH produced only two candidate pairs:
1. $(D_1, D_2)$
2. $(D_1, D_3)$

Notice $D_4$. It never collided in any band. We pruned $D_4$ from all verification checks without evaluating a single distance function.

Now, and only now, you pull the original full documents for $\{ (D_1, D_2) \}$ and $\{ (D_1, D_3) \}$ from disk and calculate their true Jaccard similarity.

## The code

Here is the indexing and candidate generation pipeline in plain steps.

```pseudo
class LSHIndex:
    init(num_bands b, rows_per_band r):
        self.b = b
        self.r = r
        // One hash table per band
        self.tables = list of b separate hash maps

    insert(doc_id, signature):
        for band_idx from 0 to self.b - 1:
            start_row = band_idx * self.r
            end_row = start_row + self.r
            band_key = tuple(signature[start_row : end_row])
            
            // Hash the sub-vector to a bucket
            self.tables[band_idx][band_key].append(doc_id)

    find_candidates(query_signature):
        candidates = set()
        for band_idx from 0 to self.b - 1:
            start_row = band_idx * self.r
            end_row = start_row + self.r
            band_key = tuple(query_signature[start_row : end_row])
            
            if band_key exists in self.tables[band_idx]:
                for doc_id in self.tables[band_idx][band_key]:
                    candidates.add(doc_id)
                    
        return candidates
```

The algorithm performs an exact set union over the matching buckets. In production, candidate pairs are streamed directly into an exact distance verification filter.

## Why it is clever

:::insight
Grouping signature coordinates into bands converts a weak, linear similarity signal into a sharp step function. The AND condition within each band filters false alarms, while the OR condition across bands saves near-matches from being lost.
:::

Look at the geometry of this solution.

In high-dimensional spaces, traditional tree indexes like k-d trees degrade until they perform worse than a linear brute-force scan. This breakdown is known as the curse of dimensionality: as dimensions grow, every point becomes roughly equidistant from every other point.

LSH bypasses the curse by transforming the search problem:
1. It swaps an exact search for an **approximate** search with provable failure bounds.
2. It trades $O(N)$ comparisons per query for $O(b)$ hash table lookups followed by a tiny handful of candidate verifications.

Like sorting photos into cardboard boxes, instead of measuring pixel distances against millions of images across a hundred shelves, you inspect only the photos sharing a box.

## Where it falls short

:::warning
LSH is strictly an approximate nearest neighbour algorithm. It never guarantees that it will find the absolute closest item. Items with similarity well above your threshold still have a tiny non-zero probability of missing every bucket.
:::

- **Storage amplification:** You must maintain $b$ distinct hash tables. If $b = 50$, each document ID is stored in 50 separate tables, multiplying index memory.
- **Hyperparameter sensitivity:** If you choose $b$ and $r$ poorly, performance collapses. Too many rows ($r$) and your candidate pool empties out. Too many bands ($b$) and every item collides with everything.
- **Metric constraints:** Standard banding works cleanly for Jaccard distance with MinHash. Other metrics require different LSH families: Random Hyperplane LSH (SimHash) for cosine distance, or projections onto random $p$-stable lines for Euclidean distance.

### Interview follow-ups

**"How do you tune $b$ and $r$ when total signature length $n$ is fixed?"**  
Calculate your target similarity threshold $s^* \approx (1/b)^{1/r}$. If false negatives are dangerous (such as copyright infringement), lower the threshold by increasing $b$ and decreasing $r$. If verification is expensive and you need high precision, raise $r$ to make each bucket match stricter.

**"What happens if one bucket receives millions of items?"**  
Popular or empty documents (like blank web pages) can create massive buckets, causing a sudden candidate explosion. Systems enforce bucket caps: if a bucket exceeds a max item threshold, it is ignored during candidate pairing or split with secondary hash salt.

**"Can LSH be used directly on dense vector embeddings from deep learning?"**  
Yes, typically via Random Projection LSH (SimHash) for angular cosine similarity, or $p$-stable LSH for Euclidean distance. However, for dense neural embeddings, graph-based indices like HNSW (Hierarchical Navigable Small World) frequently offer better recall-to-latency trade-offs in modern vector stores.

**"What is the difference between MinHash and LSH?"**  
MinHash is a dimensionality reduction sketch: it compresses large sets into short signature vectors while preserving Jaccard similarity. LSH is the indexing mechanism: it groups those signatures into hash tables with banding so you do not have to perform pairwise signature comparisons.

Once LSH has purged duplicates and clustered near-identical pages, your search engine still needs to locate which documents contain a specific query term in milliseconds. For that, you need to turn the entire library inside out with [The Index at the Back of Every Search Engine](article:famous-algos-inverted-index).

## Key takeaways

- Locality-Sensitive Hashing makes similar inputs collide into the same bucket with high probability.
- Slicing signatures into $b$ bands of $r$ rows bends a linear collision probability into an adjustable S-curve threshold.
- The parameter $r$ acts as an AND filter to eliminate false positives, while $b$ acts as an OR filter to eliminate false negatives.
- The inflection threshold $s^* \approx (1/b)^{1/r}$ lets you place the similarity boundary wherever your system requires.
- LSH changes nearest-neighbour lookup from an impossible $O(N)$ scan into an $O(1)$ candidate retrieval followed by exact verification.
