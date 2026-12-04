**A consensus algorithm is one component of a service. These four cases show how the surrounding API changes what an application can safely assume.**

Read [Raft](https://github.com/onConsensus/website/wiki/Raft), [Consistency and CAP](https://github.com/onConsensus/website/wiki/Consistency-and-CAP), and [Transaction commit and consensus](https://github.com/onConsensus/website/wiki/Transaction-Commit-and-Consensus) first. This page studies documented designs, not an onConsensus deployment or a performance comparison. All scenarios below are original teaching examples; they are not reported incidents.

## Questions to take into each case

| Case | Question to investigate | Application decision to make explicit |
| --- | --- | --- |
| etcd | Does this particular read or watch expose the guarantee I need? | Which operation authorizes an action? |
| ZooKeeper | How do sessions, versions, and notifications affect coordination? | How is a proposed update checked against current state? |
| Spanner | Which layer handles replication, atomic commit, and real-time ordering? | Which records must change in one transaction? |
| FoundationDB | Where does a transaction travel through the architecture? | Which failure and recovery paths belong in validation? |

## 1. etcd: choose the operation, then state the guarantee

The etcd v3.6 specification distinguishes default linearizable KV operations, optional `serializable` reads that may be stale, and watches that are not linearizable. A client timeout leaves the operation's outcome uncertain. These distinctions matter even when the underlying replicated service is healthy. [Source: etcd API guarantees](https://etcd.io/docs/v3.6/learning/api_guarantees/).

**Teaching scenario.** A deployment controller stores `release=42`. Another process records `release=43`, receives success, and then asks the controller to verify the rollout. Assume no later writes. The controller must first decide what its answer means:

- “This is the latest completed release setting” requires a read contract that respects the completed write.
- “This is the last revision my local cache observed” describes the cache, not a current authorization decision.
- “I received a notification” establishes receipt of that notification, not completion of every downstream action.

Suppose the controller reads `42` from a deliberately stale-read path and starts an older deployment. Calling that a consensus failure misidentifies the problem: the application chose an observation with a weaker contract than its decision required. Conversely, a default linearizable read returning `42` in this exact history would contradict the stated read contract.

For a review, draw separate boundaries around the KV request, cache update, deployment command, and deployment acknowledgment. Attach an operation identifier to the deployment command. This makes an ambiguous retry a concrete state-reconciliation problem rather than a guess based on elapsed time.

## 2. ZooKeeper: coordination includes client rules

The 2010 ZooKeeper paper describes a coordination service with ordered updates, per-client FIFO execution, and reads served locally. Zab orders state changes; the entire API should not be treated as an undifferentiated linearizable register. [Source: Hunt et al., 2010](https://www.usenix.org/legacy/event/atc10/tech/full_papers/Hunt.pdf).

The 3.9.4 programmer's guide documents version-checked updates, ephemeral nodes tied to sessions, and the ordinary one-shot watch mechanism. It also documents persistent watches separately. Choose the mechanism deliberately: a notification is not a stored queue of every business event. [Source: ZooKeeper programmer's guide](https://zookeeper.apache.org/doc/r3.9.4/zookeeperProgrammers.html).

**Teaching scenario.** Two schedulers read a coordination record for `task-17`, both at version 8. Each proposes a different owner and submits an update conditional on version 8. After one update succeeds, the other must handle a version conflict and reconsider its decision. Repeating the rejected write without its condition would discard the protection the application intended.

Now let the winning scheduler lose its session while paused. A successor may be selected, but that event cannot physically stop the paused process from later sending an old command to an external worker. A complete design must specify how the worker recognizes obsolete authority—for example, a monotonically increasing generation it checks before accepting work. That is an application protocol requirement, not a property established by merely naming a coordination service.

Continue with [Viewstamped Replication and Zab](https://github.com/onConsensus/website/wiki/Viewstamped-Replication-and-Zab) for the replication mechanisms.

## 3. Spanner: several mechanisms compose

The original Spanner design combines Paxos replication within groups with two-phase commit for transactions spanning groups. TrueTime exposes clock uncertainty; commit wait helps place committed transactions consistently with real-time precedence. These mechanisms serve different obligations. Accurate clocks alone do not replicate data or make a multi-participant transaction atomic. [Source: Corbett et al., OSDI 2012](https://www.usenix.org/conference/osdi12/technical-sessions/presentation/corbett).

**Teaching scenario.** A reservation transaction updates an inventory record and an order record stored in different groups. A later transaction starts after the first has successfully returned. Its result must be explainable by a transaction order respecting that completion. The review needs three separate questions:

1. How does each group preserve its state across replica failures?
2. How do all participants agree whether the reservation transaction commits?
3. How does the chosen transaction order respect real-time precedence?

Consider changing the requirement to a report at a deliberately selected older snapshot. The report is now answering a historical question. An older answer is not, by itself, a violation of a contract that explicitly requested that snapshot. Write the read's requested timestamp semantics into the example before evaluating it.

The inference for system design is straightforward: a database can provide one user-facing transaction while several internal protocols establish different parts of its contract. Do not infer those parts from a single algorithm label.

## 4. FoundationDB: follow the roles and recovery

The 2021 FoundationDB paper separates transaction management, logging, storage, and configuration. It describes Active Disk Paxos for configuration metadata and a different replication/recovery structure for transaction data, with optimistic concurrency control and multiversion storage. It also describes deterministic simulation of the database code under injected faults. Calling every write “a Paxos operation” would hide this architecture. [Source: Zhou et al., SIGMOD 2021](https://www.foundationdb.org/files/fdb-paper.pdf).

**Teaching scenario.** You are reviewing a two-key invariant: every accepted booking decreases available inventory and creates a corresponding reservation. Start with the transaction's reads, conflict checks, writes, durable acknowledgment, and recovery evidence. Then ask what happens when a process fails between each pair of steps. A three-box drawing labeled “replicas” cannot answer those questions unless it shows the relevant roles.

A useful proposed experiment records a random seed, requests, injected failures, and the invariant checker result. Replay should reproduce the same modeled failure. A successful replay validates that particular test; it does not prove that the model includes every operating-system or hardware behavior. Pair simulation with the other evidence described in [Formal verification and model checking](https://github.com/onConsensus/website/wiki/Formal-Verification-and-Model-Checking).

## Check your understanding

**Does a shared protocol family imply identical read semantics?** No. Compare the exact client operations, implementation version, and configuration. The protocol name alone leaves that question unanswered.

**Can a coordinator safely retry a timed-out external action?** Only after defining the receiver's deduplication, status-query, or reconciliation contract. A timeout does not establish that the earlier action had no effect.

**Which system is fastest?** This page supplies no comparable measurement. Define workload, topology, durability, contention, failures, and acknowledgment point before designing that experiment.

## Sources and next steps

- [etcd API guarantees, v3.6](https://etcd.io/docs/v3.6/learning/api_guarantees/).
- [Hunt et al., ZooKeeper, USENIX ATC 2010](https://www.usenix.org/legacy/event/atc10/tech/full_papers/Hunt.pdf); [ZooKeeper programmer's guide, 3.9.4](https://zookeeper.apache.org/doc/r3.9.4/zookeeperProgrammers.html).
- [Corbett et al., Spanner, OSDI 2012](https://www.usenix.org/conference/osdi12/technical-sessions/presentation/corbett). Treat the original architecture as a historical design account; consult current product documentation for deployment details.
- [Zhou et al., FoundationDB, SIGMOD 2021](https://www.foundationdb.org/files/fdb-paper.pdf). Section 2 explains architecture; section 4 describes simulation.

Use the [Protocol design worksheet](https://github.com/onConsensus/website/wiki/Protocol-Design-Worksheet) to turn one of these lessons into a reviewable design.
