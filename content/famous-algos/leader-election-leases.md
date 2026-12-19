---
id: famous-algos-leader-election-leases
kind: concept
subject: famous-algos
slug: leader-election-leases
title: How to Stop a Zombie Leader from Corrupting Storage
subtitle: Why time-bound locks fail after GC pauses and how monotonic fencing tokens save your data
track: fa-distributed
track_order: 15
priority: P1
prerequisites:
- famous-algos-raft
difficulty: intermediate
read_minutes: 8
topics:
- distributed systems
- concurrency
- consensus
- storage
glossary:
- term: Lease
  definition: A time-bound lock granted by a coordinator that automatically expires unless refreshed by the holder.
- term: Zombie Leader
  definition: A deposed leader node that continues issuing operational commands because it does not yet know it lost leadership.
- term: Fencing Token
  definition: A strictly monotonically increasing number issued with every lock acquisition, used by downstream storage to reject stale requests.
- term: Stop-the-World GC Pause
  definition: A garbage collection phase that suspends all application execution threads, freezing the process's awareness of time.
- term: Clock Drift
  definition: The variance in ticking speed between independent hardware oscillators, causing physical clocks across servers to diverge.
quiz:
- q: Why is checking 'now() < lease_expiry' on a leader right before issuing a write insufficient?
  options:
  - Hardware clocks always run backwards during network partitions
  - A GC pause or thread stall can occur between the time check and the write arriving at storage
  - Leases cannot be bounded by physical time in distributed algorithms
  - Consensus engines do not maintain system time
  answer: 1
  explain: A process can freeze right after checking its clock. By the time the message leaves the network card, the lease has expired and another leader has taken over.
- q: What must downstream storage do to enforce a fencing token?
  options:
  - Call the consensus cluster via RPC on every incoming write
  - Verify that the token matches the current Unix timestamp in seconds
  - Track the highest token seen so far and reject any write carrying a strictly smaller token
  - Send a cancellation packet to the node that issued the token
  answer: 2
  explain: Storage only needs to remember the highest token it has committed. Any request bearing an older token is immediately rejected as a stale write.
- q: How do consensus protocols like Raft or Paxos naturally generate fencing tokens?
  options:
  - By generating random 128-bit UUIDs for every heartbeat
  - Through monotonically increasing Term numbers or Ballot numbers
  - By querying GPS-synchronized atomic clocks on every write
  - By counting round-trip TCP handshakes
  answer: 1
  explain: Raft terms and Paxos ballots are strictly increasing counters agreed upon by a quorum, making them natural fencing tokens.
cover_seed: leader-election-leases
generated_by: gemini-gemini-flash-latest
generated_at: '2026-12-19'
importance_score: 0.88
---

## The hook

Your primary database node has just frozen solid during a 45-second [[Stop-the-World GC Pause]]. After ten seconds of silence, the cluster assumes the primary is dead, elects a replacement, and begins writing fresh customer payments.

Then the old primary wakes up. It has no idea forty-five seconds elapsed; its local clock says it was leader just a moment ago. 

It flushes a pending write to disk, blindly overwriting the new leader's updates. How do you prevent a [[Zombie Leader]] from returning from the dead to corrupt your data?

## Where you meet it every day

- **Google Chubby:** Google's lock service hands out sequential identifiers called *sequencers* with every lock grant so downstream storage can reject delayed RPCs.
- **Apache Kafka:** When a partition leader changes, brokers increment the *Leader Epoch* and discard produce requests stamped with an older epoch number.
- **HDFS NameNode HA:** Hadoop failover fences the old active NameNode using hardware power cuts or transaction log fencing before activating the standby.
- **Kubernetes Controllers:** Control plane components maintain time-based lease objects in etcd to guarantee that only one controller replica reconciles resources at a time.

:::analogy
Think of a leader lock like a library book with a due date and a numbered checkout receipt. 

Your receipt has a strict due date. If you fall asleep in your armchair past the due date, your borrowing privileges quietly vanish. The library issues receipt 34 to a new patron, voiding your old receipt 33.

If you wake up, rush to the reference desk, and present receipt 33, the clerk inspects the number, sees that receipt 34 was already assigned, and confiscates the book. The clerk ignores your watch; receipt 33 is dead.
:::

## The intuition

A lock without a receipt relies entirely on the borrower's honesty. You assume the client knows what time it is, realizes its turn is up, and willingly stops writing.

Distributed systems cannot afford courtesy. A stalled process does not know it was stalled. 

The fix pairs two mechanisms. A [[Lease]] grants a leader temporary authority so it does not have to ping a consensus cluster for every single operation. A [[Fencing Token]] gives storage an ironclad receipt number to slam the door on anyone holding an expired ticket.

## How it works

Let us see why physical time betrays distributed locks, and how tokens enforce safety.

### The flaw in time-bound locks

A [[Lease]] is a time-bound promise from a coordinator: "You are the leader until $T_{\text{start}} + \Delta t$." If the leader wants to stay in power, it must renew the lease before time runs out.

Physical time fails in two ways:
1. **[[Clock Drift]]:** Motherboard crystal oscillators tick at slightly different rates. If the leader's clock ticks slower than the coordinator's, the leader believes it still has time after the coordinator has already declared the lease expired.
2. **Process pauses:** A garbage collection sweep, an OS page fault storm, or a hypervisor migration can suspend a process for seconds. 

Predict what happens if a node executes `if (now() < lease_expiry)` and freezes for twenty seconds right on the next line. 

You might hope the operating system cancels the pending write. It does not. The check succeeded, so the moment the thread unpauses, it sends the write across the network, completely unaware that its lease expired nineteen seconds ago.

```mermaid
sequenceDiagram
  participant N1 as Node 1
  participant C as Coordinator
  participant N2 as Node 2
  participant S as Storage
  N1->>C: Acquire Lease
  C-->>N1: Grant Lease Token 33
  Note over N1: Enters GC Pause
  Note over C: Lease expires
  N2->>C: Acquire Lease
  C-->>N2: Grant Lease Token 34
  N2->>S: Write B with Token 34
  S-->>N2: Accept Write B
  Note over N1: Unpauses from GC
  N1->>S: Write A with Token 33
  S-->>N1: Reject Token 33
```

### Enforcing the receipt

To prevent split-brain writes, the coordinator attaches a strictly increasing integer called a **fencing token** to every lease. 

Every time a lease is granted or renewed for a new leader, the coordinator increments its counter and issues $(E, \text{lease})$. The leader must stamp this token $E$ on every write request it sends downstream.

Storage enforces a simple rule: it stores $E_{\max}$, the highest token number it has ever processed.

When a write arrives with token $E_{\text{req}}$, storage compares the values. If $E_{\text{req}} \ge E_{\max}$, storage updates $E_{\max} \leftarrow E_{\text{req}}$ and commits the write. If $E_{\text{req}} < E_{\max}$, storage rejects the write immediately.

Just like our library book with a due date and a numbered checkout receipt, the desk clerk at the reference desk turns away anyone holding a number lower than the highest one seen today.

## Walk through an example

Trace a cluster with two nodes competing for shared storage. The coordinator starts with counter $E = 32$.

| Time | Event | Coordinator state | Node 1 state | Node 2 state | Storage ($E_{\max}$) | Outcome |
|---|---|---|---|---|---|---|
| $t = 0\text{ s}$ | Node 1 requests lease | $E = 33$, expires $t=10$ | Holds Token 33 | Idle | $0$ | Node 1 is Leader |
| $t = 2\text{ s}$ | Node 1 writes `Set Balance=100` | $E = 33$ | Active | Idle | $33$ | **Committed** ($33 \ge 0$) |
| $t = 5\text{ s}$ | Node 1 enters GC pause | $E = 33$ | **Frozen** | Idle | $33$ | Node 1 stops |
| $t = 10\text{ s}$ | Lease 33 expires | $E = 33$, expired | Frozen | Idle | $33$ | Coordinator frees lock |
| $t = 11\text{ s}$ | Node 2 requests lease | $E = 34$, expires $t=21$ | Frozen | Holds Token 34 | $33$ | Node 2 is Leader |
| $t = 12\text{ s}$ | Node 2 writes `Set Balance=200` | $E = 34$ | Frozen | Active | $34$ | **Committed** ($34 \ge 33$) |
| $t = 25\text{ s}$ | Node 1 wakes up | $E = 34$ | Resumes | Active | $34$ | Thinks it is still $t=5\text{ s}$ |
| $t = 26\text{ s}$ | Node 1 writes `Set Balance=50` | $E = 34$ | Sends Token 33 | Active | $34$ | **Rejected!** ($33 < 34$) |

Predict what storage does at $t=26\text{ s}$ if it only checks network identity rather than the fencing token.

It would overwrite the balance with 50, wiping out Node 2's payment update. But because storage tracks $E_{\max} = 34$, Node 1's write carrying token 33 is dropped on the spot.

:::try-this
Storage holds $E_{\max} = 42$. Three requests arrive in this network order:
1. `(token: 45, write: "Set Key=X")`
2. `(token: 41, write: "Set Key=Y")`
3. `(token: 45, write: "Set Key=Z")`

Which writes commit, and what is $E_{\max}$ after each?

*(Answer: Request 1 commits, setting $E_{\max} = 45$. Request 2 is rejected because $41 < 45$; $E_{\max}$ stays 45. Request 3 commits because $45 \ge 45$; Key becomes Z and $E_{\max}$ remains 45.)*
:::

## The code

Here is how the coordinator, leader, and storage engine coordinate safely without shared physical clocks.

```pseudo
class Coordinator:
    current_token = 0
    lease_owner = null
    lease_expiry = 0

    acquire_lease(node_id, duration):
        now = monotonic_time()
        if now < lease_expiry and lease_owner != node_id:
            return (null, 0)
        
        current_token += 1
        lease_owner = node_id
        lease_expiry = now + duration
        return (lease_owner, current_token)

class LeaderNode:
    my_token = null

    campaign():
        (owner, token) = coordinator.acquire_lease(self.id, 10.0)
        if owner == self.id:
            self.my_token = token

    write_data(storage, key, value):
        // Checking local time here is unsafe.
        // A GC pause or page fault can strike on the very next line.
        storage.put(key, value, self.my_token)

class StorageService:
    highest_token = 0
    records = {}

    put(key, value, token):
        if token < self.highest_token:
            raise StaleTokenError("Stale token rejected")
        
        self.highest_token = token
        self.records[key] = value
        return "OK"
```

The storage service executes an $O(1)$ integer comparison. It never calls the coordinator over the network to verify the leader on each write.

## Why it is clever

:::insight
A leader cannot be trusted to police its own death. Distributed safety requires the underlying storage service to actively reject writes bearing stale epoch numbers.
:::

Fencing tokens eliminate the impossible requirement of synchronized clocks. 

Physical time across different machines is subjective and easily distorted by network jitter and execution pauses. Monotonic integers, by contrast, are absolute. 

Recalling our library book with a due date and a numbered checkout receipt, the coordinator is just the lending desk issuing incremented receipt numbers. Even if a patron falls asleep past the due date, the reference desk clerk catches the stale receipt without needing to check the library's master clock. 

Leases deliver speed during normal operation because leaders write freely without round-trip consensus votes. Fencing tokens guarantee safety when nodes inevitably freeze.

## Where it falls short

:::warning
Common misconception: "If my lease duration is 10 seconds and NTP keeps my servers synchronized to within 2 milliseconds, my leader will never write after its lease expires."

NTP synchronizes clocks; it does not prevent application threads from stalling. If a garbage collection pause freezes execution for 15 seconds after the time check passes, the write packet leaves the network card long after the lease expired.
:::

Fencing tokens protect storage, but they have distinct limits:

- **Storage must participate:** Fencing fails if the downstream system cannot validate tokens. A bare S3 bucket, a standard network disk, or a raw SQL table will overwrite data unless you explicitly implement version checking in your schema.
- **Side effects cannot be fenced:** If a leader sends an email, dispatches a drone, or calls an external payment gateway, a fencing token cannot roll back the action. External operations must be idempotent.
- **Client retry storms:** When a deposed leader unpauses and receives rejection errors from storage, poorly implemented clients may flood the network with retries instead of voluntarily stepping down.

### Interview follow-ups

**"Why can't storage just ping the lock coordinator to check if the leader is valid?"**  
That turns the lock manager into a single point of failure and a throughput bottleneck. Checking with the coordinator on every write doubles network round-trips and kills write latency. Fencing tokens allow storage to make a local $O(1)$ decision in memory.

**"What happens if network reordering delays a write from the new leader?"**  
If Leader 34 sends Write A and then Write B, but Write B arrives first, storage records $E_{\max} = 34$. When Write A arrives later, $34 \ge 34$, so storage accepts it out of order. Production systems pair the fencing token with an internal per-leader sequence counter, like `(token: 34, seq: 1)` and `(token: 34, seq: 2)`, to enforce ordering within a term.

**"How does Raft provide fencing tokens naturally?"**  
In [Raft](article:famous-algos-raft), the `currentTerm` is a built-in fencing token. Every log entry and AppendEntries RPC carries this term number. Followers reject any command stamped with an older term, stopping partitioned leaders from committing entries.

**"Can a leader refresh its lease during a GC pause?"**  
No. In a stop-the-world pause, all application threads freeze, including background heartbeat timers. The heartbeat fails to send, the coordinator's lease timer expires, and the coordinator safely grants a new token to a standby node.

## Key takeaways

- Leases allow a leader to serve requests quickly without consulting a consensus cluster on every operation.
- Measuring lease time on the leader is unsafe because GC pauses, thread stalls, and clock drift can silently invalidate the lease.
- A [[Zombie Leader]] will eventually wake up and issue commands, unaware that it has been deposed.
- Fencing tokens are strictly increasing numbers issued with each lease that convert ambiguous physical time into objective logical ordering.
- Downstream storage must actively enforce safety by remembering the highest token seen and rejecting any write stamped with an older value.

To see how distributed systems order events without trusting physical wall clocks at all, continue to [Ordering Events Without Trusting Any Clock](article:famous-algos-lamport-clocks).
