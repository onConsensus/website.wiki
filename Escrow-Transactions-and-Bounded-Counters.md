A service has twelve available training slots spread across two regions. Both regions should admit work during a network partition, while the total number admitted must remain within capacity. Reading a replicated count of twelve and independently accepting twelve jobs in each region would violate that requirement.

Escrow allocates authority over quantities before concurrent work consumes them. O'Neil's [The Escrow Transactional Method](https://ics.uci.edu/~cs223/papers/p405-o_neil.pdf) uses knowledge of permitted updates to allow concurrency while preserving tested constraints across possible transaction commits and aborts. Reserving a quantity and finally using it are distinct steps, with corresponding recovery obligations.

## Allocate the ability to decrement

Balegas and colleagues adapt escrow to a [bounded-counter CRDT](https://arxiv.org/abs/1503.09052). For a lower bound K, rights represent how far the counter may decrease before reaching K. A replica can decrement only when it holds sufficient rights. Incrementing creates additional rights; transferring rights changes their ownership while leaving the counter's value unchanged.

Assume correct replicas, stable replica identities, durable state, and serialized local updates. A replica owns its update components and must check and consume rights atomically. This model does not tolerate two independent writers spending the same replica's allocation after a state fork.

For the example, K = 0 and twelve initial rights are assigned once: seven to region A and five to B. Admission consumes one right per slot. A completed job can restore a right through an appropriately recorded increment.

## Worked trace across a partition

The table shows the logical effect of each operation. Transfer receipt is explicit because an unreceived allocation cannot yet support the recipient's local admission.

| Event | A's usable rights | B's usable rights | Remaining capacity |
|---|---:|---:|---:|
| Initial allocation | 7 | 5 | 12 |
| A admits six slots | 1 | 5 | 6 |
| B admits three slots | 1 | 2 | 3 |
| B durably transfers one right; A has not received it | 1 | 1 | 3 |
| A receives that transfer state | 2 | 1 | 3 |
| A admits two slots | 0 | 1 | 1 |

During the transfer gap, usable rights sum to two while remaining capacity is three. One right is allocated to A but has not become visible there. The gap reduces availability without creating excess authority.

If the regions now become partitioned, A must reject or defer another one-slot admission despite one slot remaining globally. B can admit it using its remaining right. An application that requires every region to consume all globally unused capacity cannot obtain that behavior from a fixed allocation during a partition.

## Merge accounting without minting rights

The bounded counter records cumulative increments, decrements, and transfers in components that only their designated replica updates. Components merge by taking their maximum. Replaying the same replicated state therefore does not repeat a transfer. Incoming information can reveal additional rights; stale remote information cannot excuse spending more than the locally justified allocation. These rules are specified in the [bounded-counter construction](https://arxiv.org/abs/1503.09052), section III.

For this deployment, keep transfer state durable before permitting the recipient to spend it. A sender cannot reclaim an unacknowledged transfer merely because a timer expires: the recipient may already have received it. Recovery or reassignment needs an ownership protocol that prevents both holders from spending.

The numeric bound covers the counter's defined operations. If admission also creates a job record or consumes another resource, define how those effects commit together. A bounded counter alone does not make an arbitrary multi-object workflow atomic.

## Exercise

B's cumulative transfer component for A advances from zero to one. A receives that same component value twice. How many rights should A gain? Does this also deduplicate a client retry of the admission request?

**Answer.** A gains one right: merging `max(1, 1)` leaves the component at one. This handles repeated state delivery. A repeated application request is a separate issue and needs an operation identity or equivalent deduplication rule to avoid admitting two jobs unintentionally.

Related reading · [CRDTs and Coordination Avoidance](https://github.com/onConsensus/website/wiki/CRDTs-and-Coordination-Avoidance) · [Atomic Cross Shard Transactions](https://github.com/onConsensus/website/wiki/Atomic-Cross-Shard-Transactions) · [Transaction Commit and Consensus](https://github.com/onConsensus/website/wiki/Transaction-Commit-and-Consensus)
