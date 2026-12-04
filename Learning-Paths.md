**Pick a question, follow a short sequence, and test your understanding before moving on.**

These routes are a suggested curriculum for the wiki. Reading times are planning estimates; working through papers or exercises will take longer. No prior cryptocurrency knowledge is required for the beginner route.

## Route 1 — First principles

**Audience:** curious readers and students. **Suggested pace:** two or three short study sessions.

| Step | Read | Practice |
| --- | --- | --- |
| 1 | [Consensus fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals) | Explain how two servers could disagree about which buyer reserved the last ticket |
| 2 | [Fault models and quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums) | List all three-node quorums in a five-node cluster; identify their smallest intersection |
| 3 | [Raft](https://github.com/onConsensus/website/wiki/Raft) | Trace one command through proposal, replication, commitment, and application |
| 4 | [Protocol comparison](https://github.com/onConsensus/website/wiki/Protocol-Comparison) | Name the assumptions you would check before calling a protocol fault tolerant |
| 5 | [Consistency and CAP](https://github.com/onConsensus/website/wiki/Consistency-and-CAP) | Place a read and a write in a legal history; identify what a partition makes impossible |

**Checkpoint:** explain why a temporary halt can preserve safety, and why seeing an entry on one node is insufficient evidence that the entry is committed.

Complete exercises 1 and 2 in [Exercises and solutions](https://github.com/onConsensus/website/wiki/Exercises-and-Solutions), then explain why a timeout is evidence of uncertainty.

## Route 2 — Reliable distributed services

**Audience:** developers who understand basic networking and persistent storage.

1. Read [Raft](https://github.com/onConsensus/website/wiki/Raft), including its leader-change example.
2. Read [Paxos](https://github.com/onConsensus/website/wiki/Paxos) and compare a ballot with a Raft term. Use each protocol's actual rules; similar names do not make their transitions interchangeable.
3. Read [Transaction commit and consensus](https://github.com/onConsensus/website/wiki/Transaction-Commit-and-Consensus), then trace the two distinct layers in the [Spanner case study](https://github.com/onConsensus/website/wiki/Consensus-Case-Studies).
4. Study [State-machine replication in practice](https://github.com/onConsensus/website/wiki/State-Machine-Replication-in-Practice) and quorum changes in [Governance and upgrades](https://github.com/onConsensus/website/wiki/Governance-and-Upgrades).
5. Complete exercises 3, 4, and 6 in [Exercises and solutions](https://github.com/onConsensus/website/wiki/Exercises-and-Solutions). Use [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) to plan a reproducible partition or retry experiment.

**Deliverable:** a one-page design describing persistent state, client acknowledgments, read guarantees, duplicate-request handling, membership changes, and recovery. Add one failure trace that would disprove your design's central guarantee.

Use the [Protocol design worksheet](https://github.com/onConsensus/website/wiki/Protocol-Design-Worksheet) for a template and a completed fictional example.

For a source-led progression, read the Raft paper's sections on replication and safety, then Lamport's *Paxos Made Simple*. Bibliographic links and reading cautions are in the [research library](https://github.com/onConsensus/website/wiki/Research-Library).

## Route 3 — Blockchains and settlement

**Audience:** readers asking when a transaction can be trusted and what a validator actually does.

1. [Proof of work](https://github.com/onConsensus/website/wiki/Proof-of-Work): work, competing histories, and confirmation depth.
2. [Byzantine consensus](https://github.com/onConsensus/website/wiki/Byzantine-Consensus): voting evidence and the rules connecting rounds.
3. [Proof of stake and finality](https://github.com/onConsensus/website/wiki/Proof-of-Stake-and-Finality): stake-weighted participation, fork choice, and finality checkpoints.
4. [Data availability and rollups](https://github.com/onConsensus/website/wiki/Data-Availability-and-Rollups): distinguish a sequencer acknowledgment, a verified state transition, and settlement on another chain.
5. [Tendermint and CometBFT](https://github.com/onConsensus/website/wiki/Tendermint-and-CometBFT), followed by [DAG-based consensus](https://github.com/onConsensus/website/wiki/DAG-Based-Consensus): compare weighted certificates, locking, data dissemination, and ordering.

**Checkpoint:** explain a transaction's journey without using “confirmed” for every stage. State which participant, proof, data source, and protocol rule justify each stage.

Complete exercises 5 and 8 in [Exercises and solutions](https://github.com/onConsensus/website/wiki/Exercises-and-Solutions). Check the attack assumptions against [Consensus security and threat models](https://github.com/onConsensus/website/wiki/Consensus-Security-and-Threat-Models).

## Route 4 — Cryptography and research

**Audience:** readers comfortable with basic mathematical notation who want to assess a paper rather than repeat its abstract.

Begin with [Cryptography and zero knowledge](https://github.com/onConsensus/website/wiki/Cryptography-and-Zero-Knowledge). Choose one paper from the [research library](https://github.com/onConsensus/website/wiki/Research-Library). Write down the statement being proved, the adversary's powers, and the assumptions required for the proof. Then use the reporting template in [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) to describe how you would test an implementation.

**Deliverable:** a research note with four separate headings: theorem, implementation, measurement, and unresolved question. A result belongs under the heading its evidence actually supports.

Continue with [Formal verification and model checking](https://github.com/onConsensus/website/wiki/Formal-Verification-and-Model-Checking). Complete exercise 9 in [Exercises and solutions](https://github.com/onConsensus/website/wiki/Exercises-and-Solutions), explaining exactly what a finite model-checker run establishes.

## Route 5 — Editorial and project contributors

Read [Contributing](https://github.com/onConsensus/website/wiki/Contributing), then [Website development](https://github.com/onConsensus/website/wiki/Website-Development). Pick one small improvement: clarify a term, supply a missing primary citation, correct an assumption, or add a reproducible example.

**Deliverable:** a focused change with its reason, evidence, and review instructions. Use an issue for a proposed correction when you cannot directly edit the wiki.

## Route 6 — Time, authority, and operational safety

**Audience:** engineers reviewing failure handling or an existing service integration.

1. Read [Time, clocks, and failure detectors](https://github.com/onConsensus/website/wiki/Time-Clocks-and-Failure-Detectors). Separate causality, clock uncertainty, and failure suspicion.
2. Read [State-machine replication in practice](https://github.com/onConsensus/website/wiki/State-Machine-Replication-in-Practice), focusing on recovery and the point at which a reply is safe.
3. Study [Consensus security and threat models](https://github.com/onConsensus/website/wiki/Consensus-Security-and-Threat-Models). Identify every entity that can violate a critical assumption.
4. Compare the [etcd and ZooKeeper case studies](https://github.com/onConsensus/website/wiki/Consensus-Case-Studies), then complete exercise 7 in [Exercises and solutions](https://github.com/onConsensus/website/wiki/Exercises-and-Solutions).

**Deliverable:** a failure trace involving a paused former owner, a retry, and an external receiver. State which component rejects stale authority and what evidence it uses.

## Route 7 — Advanced protocol comparisons

**Audience:** readers already comfortable with quorums and a replicated log.

Compare [Viewstamped Replication and Zab](https://github.com/onConsensus/website/wiki/Viewstamped-Replication-and-Zab) with [Raft](https://github.com/onConsensus/website/wiki/Raft). Then compare [Tendermint and CometBFT](https://github.com/onConsensus/website/wiki/Tendermint-and-CometBFT) with [DAG-based consensus](https://github.com/onConsensus/website/wiki/DAG-Based-Consensus). Use the [research library](https://github.com/onConsensus/website/wiki/Research-Library) to find the specific original paper or versioned specification behind each mechanism.

**Deliverable:** a comparison table covering participant weights, failures, timing, decision evidence, leader changes, data availability, recovery, and omitted concerns. Leave a cell unresolved when the selected source does not establish the answer.

## Route 8 — Coordinating replicated data

You run a booking service in two regions. They can lose contact, change storage owners, and receive messages in different orders. Work through one failure at a time.

1. Start with [CRDTs and coordination avoidance](https://github.com/onConsensus/website/wiki/CRDTs-and-Coordination-Avoidance). Compare a counter of booking requests with a promise that one customer holds the last seat. For each, write down what a region may acknowledge while disconnected.
2. Use [Consistent hashing and replication](https://github.com/onConsensus/website/wiki/Consistent-Hashing-and-Replication) to move a key to a new server. Mark the moment the new server has every acknowledged write. Then use [Leases and fencing tokens](https://github.com/onConsensus/website/wiki/Leases-and-Fencing-Tokens) to identify the moment a delayed request from the old owner becomes harmless.
3. Read [Distributed snapshots and consistent cuts](https://github.com/onConsensus/website/wiki/Distributed-Snapshots-and-Consistent-Cuts). Draw a cut through a transfer between regions. Account for the unit at its source, at its destination, or on the channel.
4. Read [Atomic broadcast and group communication](https://github.com/onConsensus/website/wiki/Atomic-Broadcast-and-Group-Communication) and [Leaderless consensus and EPaxos](https://github.com/onConsensus/website/wiki/Leaderless-Consensus-and-EPaxos). Classify three operations — count a visit, reserve seat 12, and read the holder of seat 12 — according to which pairs need an agreed order. Explain how the reply returned by each operation affects your classification.

**Checkpoint.** Trace a request that timed out, moved to a new owner, and was retried. Indicate who can accept the retry, where duplicate effects are detected, and what ordering guarantee a later reader needs.

## Route 9 — Validator trust and selection

Start with [Fault models and quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums), then compare two ways to decide whose messages count.

1. In [Federated Byzantine agreement](https://github.com/onConsensus/website/wiki/Federated-Byzantine-Agreement), enumerate the quorums from the four configured validators’ slices. Remove one validator at a time and record whether the others can still form a quorum.
2. In [Verifiable randomness and leader selection](https://github.com/onConsensus/website/wiki/Verifiable-Randomness-and-Leader-Selection), verify the weight of a participant with two units of stake in the example committee. Explain what another participant could infer before the proof was published.
3. Return to [Proof of stake and finality](https://github.com/onConsensus/website/wiki/Proof-of-Stake-and-Finality). Choose a protocol and identify the additional evidence a reader needs before treating a block as decided.

**Checkpoint.** Explain why an unavailable validator’s identity matters in the slice example and why an expected committee size does not tell an observer how many votes arrived in a particular round.

## A reusable study method

Before reading, write one question. During reading, record each unfamiliar term in the [glossary](https://github.com/onConsensus/website/wiki/Glossary). After reading, close the page and explain the mechanism with a concrete example. Reopen it to check the assumptions you omitted. The questions and answer notes on the protocol pages provide a quick self-check.

[Return to the wiki home](https://github.com/onConsensus/website/wiki/Home).
