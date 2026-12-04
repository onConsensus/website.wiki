Viewstamped Replication (VR) and ZooKeeper Atomic Broadcast (Zab) make leader changes preserve a service's history. Their most useful lesson is that **selecting a new primary and establishing what that primary may safely do are separate obligations**. This page follows an acknowledged operation across a failure and explains why a collection of apparently healthy replicas is not enough.

**Prerequisites:** [Fault Models and Quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums) and [Raft](https://github.com/onConsensus/website/wiki/Raft). **After reading:** distinguish normal replication, leadership recovery, process recovery, and client-visible consistency.

## Model and boundaries

VR's basic configuration has `2f + 1` replicas and requires `f + 1` for a quorum. Replicas follow the protocol or crash; arbitrary malicious behavior is outside its model. Progress needs a communicating quorum and sufficiently stable leadership. A view identifies an interval of primary authority. The 2012 presentation provides a separate reconfiguration protocol; changing membership is not simply changing a network address list. [Liskov and Cowling, sections 2–3 and 7](https://dspace.mit.edu/entities/publication/80846d94-fcd3-40e6-87fb-8d91fe99a5d1).

Zab's paper models crash recovery with stable storage and a predefined intersecting quorum system. Progress requires a quorum that remains up and communicates for sufficiently long. Its channel abstraction preserves message order within an iteration. These assumptions must be included when comparing it with protocols that tolerate arbitrary message reordering directly. [Junqueira, Reed and Serafini, section II](https://www.cs.cornell.edu/courses/cs6452/2012sp/papers/zab-ieee.pdf).

For either design, use a partition as a thought experiment: a primary's continuing execution does not prove that it can still obtain the evidence necessary to commit.

## VR: order, prepare, commit

The primary assigns an operation number and sends `Prepare`. Backups accept operations in sequence and acknowledge with `PrepareOK`. After receiving acknowledgements from `f` backups, the primary can commit, execute, and return the result. Its own copy supplies the additional quorum member. The commit number communicates the prefix eligible for execution.

During a view change, the new primary collects quorum information. Log selection considers the most recent normal view before comparing log lengths; choosing the longest log without its view context is insufficient. Client identifiers and request numbers support duplicate-request handling. [Liskov and Cowling, section 4](https://dspace.mit.edu/entities/publication/80846d94-fcd3-40e6-87fb-8d91fe99a5d1).

Keep three questions separate when reading an execution: Who stores the request? Who knows it is committed? Who has applied it? These sets need not be identical at each instant.

## Worked trace: a lost primary, two different outcomes

This original teaching example uses five replicas, A–E, so `f = 2`. Assume crash-stop failures during the trace, a common log through operation 62, and A as primary in view 7.

| Event | Consequence |
| --- | --- |
| A receives request `reserve(seat=9, client=K, request=12)` | A assigns operation 63 |
| A, B and C store the request; B and C acknowledge | A has the required three-replica evidence |
| A commits 63, executes it, and returns success | K may rely on the reservation |
| A assigns operation 64 to another request but only A stores it | That local suffix has no commitment evidence |
| A crashes; the next view assigns D as primary | Naming D does not finish recovery |
| D gathers view-change information from B, D and E | B supplies operation 63; all three report view 7 as their last normal view |
| The new view installs the selected prefix | Operation 63 survives; operation 64 can disappear |

The sets `{A,B,C}` and `{B,D,E}` intersect at B. The protocol's history-selection rules make that intersection useful: B carries information that the new primary must respect. A bare set intersection would accomplish nothing if participants discarded their state or the leader ignored it.

Now change only the client response: A commits 63 but its reply is lost. K's timeout cannot establish whether the seat was reserved. Retrying as a new business operation risks a second effect; retrying request 12 allows the service's request-tracking rules to recognize the attempt. This is an inference from the trace, not evidence of a failed commit.

## Zab: preserve dependent state changes

Zab supports primary-backup replication in which the primary generates incremental state changes. Suppose one change creates a record and the next modifies it. Keeping the modification while dropping its prerequisite would produce an invalid recovered state.

Its primary-order guarantees address this dependency across primary changes. A transaction identifier, or `zxid`, combines an epoch and counter. The protocol's discovery and synchronization phases establish a compatible history before the new primary broadcasts fresh changes. [Zab paper, sections III–IV](https://www.cs.cornell.edu/courses/cs6452/2012sp/papers/zab-ieee.pdf).

Apache's internals describe proposal acknowledgement after persistent recording, ordered commits, and synchronization before leader activation. Some uncommitted proposals can be retained and later committed; others can be discarded. “Not yet acknowledged to my client” is therefore not a reliable classification of which proposals recovery preserves. [ZooKeeper 3.8 internals](https://zookeeper.apache.org/doc/r3.8.0/zookeeperInternals.html).

## Two boundaries that are easy to miss

**Replication does not determine every read guarantee.** ZooKeeper can serve reads from local replicas, so different clients can observe different freshness. Its official documentation distinguishes ordered writes from potentially stale reads. The 3.8 internals also qualify the common `sync`-then-read pattern: `sync` alone is not an unconditional substitute for a quorum operation. Specify the actual read path when evaluating consistency. [ZooKeeper 3.8 consistency discussion](https://zookeeper.apache.org/doc/r3.8.0/zookeeperInternals.html).

**Diskless recovery needs its own proof.** VR Revisited describes persistence through replication without normal-operation disk writes. Later research identified a flaw in its published diskless recovery mechanism: overlapping crashes and recoveries can invalidate the promises inferred from ordinary quorum replies. Study that counterexample before treating the 2012 recovery sketch as an implementation recipe. [Michael et al., 2017, section 6](https://www.microsoft.com/en-us/research/wp-content/uploads/2018/03/recovery-disc17.pdf).

The practical review question is: what prevents a restarted replica from forgetting its earlier commitments? Record the answer in [State Machine Replication in Practice](https://github.com/onConsensus/website/wiki/State-Machine-Replication-in-Practice).

## Check your understanding

**Would B and D alone form the required quorum in the five-replica example?** No; three are required.

**Must every uncommitted proposal disappear after failover?** No. Recovery can retain a safe suffix, but an individual pending request has no blanket survival guarantee.

**Does a longer log automatically identify the right new primary history?** No. The protocol's epoch or view information and selection rules matter.

## Continue and primary sources

Compare service semantics in [Consistency and CAP](https://github.com/onConsensus/website/wiki/Consistency-and-CAP), and distinguish replication from transaction completion in [Transaction Commit and Consensus](https://github.com/onConsensus/website/wiki/Transaction-Commit-and-Consensus).

- [Liskov and Cowling — Viewstamped Replication Revisited (2012)](https://dspace.mit.edu/entities/publication/80846d94-fcd3-40e6-87fb-8d91fe99a5d1)
- [Junqueira, Reed and Serafini — Zab (2011)](https://www.cs.cornell.edu/courses/cs6452/2012sp/papers/zab-ieee.pdf)
- [Apache ZooKeeper — Version 3.8 internals](https://zookeeper.apache.org/doc/r3.8.0/zookeeperInternals.html)
- [Michael et al. — Recovering Shared Objects Without Stable Storage (2017)](https://doi.org/10.4230/LIPIcs.DISC.2017.36)
- [van Renesse, Schiper and Schneider — Vive la Différence (2015 journal version)](https://www.cs.cornell.edu/fbs/publications/vivaLaDifference.pdf), for a formal comparison using refinement mappings.
