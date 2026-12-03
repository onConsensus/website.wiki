Consensus lets computers agree on a decision despite incomplete information and failures. The useful question is precise: **which computers must agree, on what, under which failures, and when must they finish?** This page gives you the vocabulary to read a protocol without confusing its guarantees with its ambitions.

**Prerequisites:** none. **After reading:** you should be able to separate agreement from progress, explain why ordering matters, and identify a protocol's assumptions.

## Start with a problem

Imagine three replicas of a booking service. There is one seat remaining. Alice asks to reserve it through replica A; Bob asks through replica B. Each request looks valid against the initial state. If the replicas independently approve both requests, copying their answers around afterward cannot make both promises true.

An ordered decision could instead be:

| Log position | Command | Deterministic result |
| --- | --- | --- |
| 41 | Reserve seat for Alice if available | Success; available seats become zero |
| 42 | Reserve seat for Bob if available | Rejected; available seats remain zero |

Reversing the order gives Bob the seat. Either order can satisfy the business rule; all replicas must apply the same chosen order. This is an original teaching example, not a performance result or a description of a particular reservation system.

## From one decision to a replicated service

Single-instance consensus selects one value. A replicated log uses a sequence of decisions to order commands. A deterministic state machine then applies those commands to the same starting state. Replicas may temporarily be at different log positions while agreeing on the committed prefix. Determinism matters: reading a local clock, drawing fresh randomness, or calling an external API independently during execution can produce different results even when the input log agrees. Such inputs need an explicit design. See [Schneider's state-machine tutorial, sections 1–3](https://www.cs.cornell.edu/fbs/publications/SMSurvey.pdf).

This explains why “the messages arrived” is weaker than “the state is correct.” Communication, ordering, execution, and client responses are separate responsibilities.

## What a consensus specification promises

Specifications differ, so read the exact definition of validity and which participants it covers. Common requirements include:

| Property | What to ask |
| --- | --- |
| Agreement | Can two correct participants decide different values for the same instance? |
| Validity | Which proposed values are eligible to be decided? |
| Integrity | Can a participant decide twice or invent a decision? |
| Termination | Under the stated conditions, must correct participants eventually decide? |

Agreement is a **safety** concern: a forbidden outcome must never occur. Termination is a **liveness** concern: progress must eventually occur. A service that stops forever can preserve agreement while failing its purpose. A fast service that returns conflicting decisions fails safety. See [Dwork, Lynch, and Stockmeyer, introduction](https://courses.csail.mit.edu/6.897/fall04/papers/Dwork/consensus-in-ps.pdf).

## Why time is difficult

A missing reply could mean a crash, a delayed message, an overloaded process, or a partition. A timeout supplies suspicion; it does not establish which explanation is true. Logical clocks can help express causal ordering, but a timestamp alone does not prove that a decision is committed. See [Lamport, *Time, Clocks, and the Ordering of Events in a Distributed System*](https://lamport.azurewebsites.net/pubs/time-clocks.pdf).

The FLP result shows that deterministic consensus cannot guarantee termination in every admissible execution of a fully asynchronous message-passing system that allows even one process to crash. It does not say deployed consensus is useless. Protocols can preserve safety during uncertainty and obtain progress under additional timing or other model assumptions. [FLP, technical-report version](https://groups.csail.mit.edu/tds/papers/Lynch/MIT-LCS-TR-282.pdf).

## Agreement is not the whole API contract

**Linearizability** requires operations to behave as if they took effect one at a time, with each operation taking effect between invocation and response, preserving real-time ordering of non-overlapping operations. A replicated log helps, but a service also needs an appropriate read path and client protocol. [Herlihy and Wing, 1990](https://www.cs.columbia.edu/~wing/publications/HerlihyWing90.pdf).

CAP concerns a different question: for a replicated read/write service, arbitrary network partitions prevent a general guarantee of both linearizable behavior and a successful response to every request at a non-failing node. It is not a general instruction to “pick any two” product features. [Gilbert and Lynch, *Perspectives on the CAP Theorem*](https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer2.pdf).

## Read every protocol with five questions

1. **Decision:** one value, a log entry, a block, or a checkpoint?
2. **Participants:** a configured set, stake-weighted validators, or open participation?
3. **Faults:** crashes, lost durable state, equivocation, or coordinated attacks?
4. **Evidence:** what makes a decision committed, and who can verify it?
5. **Recovery:** what happens after a partition, restart, or membership change?

Record answers before comparing throughput. Two systems can have identical transaction rates while promising very different behavior when something fails.

## Check your understanding

**If two replicas have different uncommitted entries, has agreement necessarily failed?** No. Inspect the protocol's decision boundary; provisional states may differ.

**If every replica agrees on an invalid transfer, did consensus validate the business logic?** No. Agreement and application validity need separate rules.

**Can a timeout prove a peer is dead?** No. It can trigger a recovery mechanism whose safety must tolerate mistaken suspicion.

## Continue

Next: [Fault Models and Quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums). Then study [Raft](https://github.com/onConsensus/website/wiki/Raft) or [Paxos](https://github.com/onConsensus/website/wiki/Paxos). The [Research Library](https://github.com/onConsensus/website/wiki/Research-Library) collects the primary works linked above.

## Primary sources

- [Schneider — State-machine replication tutorial (1990)](https://www.cs.cornell.edu/fbs/publications/SMSurvey.pdf)
- [Fischer, Lynch, and Paterson — Consensus impossibility (1982 technical report)](https://groups.csail.mit.edu/tds/papers/Lynch/MIT-LCS-TR-282.pdf)
- [Dwork, Lynch, and Stockmeyer — Partial synchrony (1988)](https://courses.csail.mit.edu/6.897/fall04/papers/Dwork/consensus-in-ps.pdf)
- [Lamport — Time and ordering (1978)](https://lamport.azurewebsites.net/pubs/time-clocks.pdf)
- [Herlihy and Wing — Linearizability (1990)](https://www.cs.columbia.edu/~wing/publications/HerlihyWing90.pdf)
- [Gilbert and Lynch — Perspectives on CAP (2012)](https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer2.pdf)
