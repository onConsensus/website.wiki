**Pick a question, follow a short sequence, and test your understanding before moving on.**

These **32 study routes** are a suggested curriculum for the wiki. Reading times are planning estimates; working through papers or exercises will take longer. No prior cryptocurrency knowledge is required for the beginner route.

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

## Route 10 — From a shared key to a verifiable release

Imagine three maintainers must approve a software release and a new user wants to check the download.

1. Generate a two-of-three example key on paper with [Distributed key generation](https://github.com/onConsensus/website/wiki/Distributed-Key-Generation). Change one contributor’s status and check whether the recipients still hold points on the same polynomial.
2. Follow the interrupted session in [Threshold signatures and FROST](https://github.com/onConsensus/website/wiki/Threshold-Signatures-and-FROST). List the exact release bytes covered by the completed signature. Then use [Merkle trees and transparency logs](https://github.com/onConsensus/website/wiki/Merkle-Trees-and-Transparency-Logs) to show where its manifest appears in a growing archive.
3. Use [Polynomial commitments and KZG](https://github.com/onConsensus/website/wiki/Polynomial-Commitments-and-KZG) to open one table entry. In [SNARKs and STARKs](https://github.com/onConsensus/website/wiki/SNARKs-and-STARKs), write down what the warehouse verifier must check about every intermediate balance. Consider which proof you would want for each of those two jobs.
4. Use [Post-quantum digital signatures](https://github.com/onConsensus/website/wiki/Digital-Signatures-for-Quantum-Resistance) to calculate the size of a checkpoint containing three signatures. Count the participating identities when one maintainer signs with two different keys.

**Checkpoint.** Give a new user the evidence needed to answer three questions independently. Who could authorize these bytes? Was the manifest added without rewriting the archive? What does a proof about a calculation reveal about its private inputs?

## Route 11 — How four algorithms reach a decision

Start with [Fault models and quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums). For each protocol, write the earliest event that lets a participant act on a decision and the assumption it needs to keep going.

| Read | Try this |
| --- | --- |
| [Flexible Paxos](https://github.com/onConsensus/website/wiki/Flexible-Paxos) | Remove three of five acceptors. Compare the existing leader’s ability to write with a new leader’s ability to take over. |
| [HotStuff and quorum certificates](https://github.com/onConsensus/website/wiki/HotStuff-and-Quorum-Certificates) | Mark what a prepare certificate proves. Follow the certified parent links in the chained version and identify which ancestor can be committed. |
| [Avalanche and repeated sampling](https://github.com/onConsensus/website/wiki/Avalanche-and-Repeated-Sampling) | Change one poll in the five-poll example. Recompute the validator’s local streak and say what a remote observer knows. |
| [Asynchronous consensus and HoneyBadgerBFT](https://github.com/onConsensus/website/wiki/Asynchronous-Consensus-and-HoneyBadgerBFT) | Give two archives different first arrivals. Trace how they still print the same receipt IDs in the same order. |

**Checkpoint.** Compare two algorithms of your choice. Name the fault model, what information participants exchange, how they know they can decide, and what could delay progress. Attach a concrete observation from each worked example.

## Route 12 — What a light client can establish

A client receives a payment receipt, some block data, and a header from a peer. Follow the evidence back to something the client already trusts.

1. Trace a directory revision through [Gossip and epidemic dissemination](https://github.com/onConsensus/website/wiki/Gossip-and-Epidemic-Dissemination). Count distinct recipients and identify which acknowledgments you would need to establish a particular peer received it.
2. Draw three distinct positions in [Erasure coding and data availability sampling](https://github.com/onConsensus/website/wiki/Erasure-Coding-and-Data-Availability-Sampling). Explain what three successes mean under the fixed-withholding example, and which assumptions that calculation needs.
3. Use [Light clients and verification](https://github.com/onConsensus/website/wiki/Light-Clients-and-Verification) to verify the two voting-power tallies in the Tendermint example. Then explain what cumulative work contributes to the Bitcoin example.
4. Follow a separate membership transition in [Reconfiguration and joint consensus](https://github.com/onConsensus/website/wiki/Reconfiguration-and-Joint-Consensus). Enumerate a set of responders that forms a majority of five machines but fails the joint rule.

**Checkpoint.** Record what supports each claim in the receipt. Distinguish inclusion in a block, acceptance of the header, and the ability to reconstruct the data. Identify which pieces remain unknown when a peer supplies only a valid Merkle path.

## Route 13 — Computing with private inputs

Two organisations want to collaborate. Begin by writing down who supplies the inputs, who performs the computation, and who receives which result.

1. Reconstruct the regional total in [Secure multiparty computation](https://github.com/onConsensus/website/wiki/Secure-Multiparty-Computation) using two servers’ column sums. List what changes if two servers pool their individual shares.
2. In [Homomorphic encryption](https://github.com/onConsensus/website/wiki/Homomorphic-Encryption), compute the score for three categories using public weights. Work out what the recipient learns if the archive also publishes a subtotal.
3. In [Private set intersection](https://github.com/onConsensus/website/wiki/Private-Set-Intersection), write down three possible permissions for the same two library catalogs — see matching editions, see their count, or see the number of copies held for those matches.

**Checkpoint.** Choose the least revealing output that still answers the libraries’ shipping question. Explain what the result recipient can infer using its own holdings, even if the cryptography works exactly as designed.

## Route 14 — Evidence for a decision

A missing message, an undecided marker, and a published random bit tell a participant different things. Follow an operation from proposal to decision in each example.

1. In [Fast Paxos](https://github.com/onConsensus/website/wiki/Fast-Paxos), reconstruct the two possible sets of missing votes. Identify the case in which the next coordinator must carry a particular value forward.
2. In [Practical Byzantine Fault Tolerance (PBFT)](https://github.com/onConsensus/website/wiki/Practical-Byzantine-Fault-Tolerance), use the four-replica dispatch trace to compare a replica’s prepared record, its local commit, and the client’s matching execution replies.
3. In [Ben-Or’s randomized consensus](https://github.com/onConsensus/website/wiki/Randomized-Consensus-with-Private-Coins), give one station an undecided marker and one concrete proposal. Decide whether the station can choose, adopt an estimate, or toss a private coin.
4. Compare this with [Common coins and randomness beacons](https://github.com/onConsensus/website/wiki/Common-Coins-and-Randomness-Beacons). Record who can learn the public draw and at what point the agreement algorithm needs randomness to become available.

**Checkpoint.** Draw a four-column table for two of these protocols. Record an observation, its sender, the conclusion it permits, and the conclusion that still requires another message. Include a row for a participant that hears a reply twice.

## Route 15 — What a storage client can observe

A service promises to keep a value readable across failures, to show users the consequences of their own updates, and to order transactions that touch several partitions. Examine each promise in a different model.

1. Follow one interrupted write through [Atomic registers and ABD](https://github.com/onConsensus/website/wiki/Atomic-Registers-and-ABD). Identify which quorum communication lets a later reader preserve a value another reader has returned.
2. Use [Causal consistency and session guarantees](https://github.com/onConsensus/website/wiki/Causal-Consistency-and-Session-Guarantees) to follow a client across replicas. Decide which prior reads and writes constrain the answer at its new location.
3. In [Deterministic transaction ordering](https://github.com/onConsensus/website/wiki/Deterministic-Transaction-Ordering), trace two transactions that contend for a record. Compare their agreed input order, the data each transaction needs, and the point when a client can learn its result.

**Checkpoint.** Describe three histories: one that would violate a register’s real-time ordering, one that would violate a session guarantee after a replica switch, and one in which an agreed transaction order still leaves a participant waiting for data.

## Route 16 — From a gradient to private and verifiable inference

Start here if you know what a prediction is and want to see exactly which calculation each technique protects.

1. Take the forward pass and one training step in [Neural networks and gradient descent](https://github.com/onConsensus/website/wiki/Neural-Networks-and-Gradient-Descent). Record the input, weights, output, and measured training target.
2. In [Federated learning and secure aggregation](https://github.com/onConsensus/website/wiki/Federated-Learning-and-Secure-Aggregation), change the set of participating print shops. Recalculate the update and identify what the coordinator learns. In [Differentially private deep learning](https://github.com/onConsensus/website/wiki/Differentially-Private-Deep-Learning), clip the example gradient and specify whether the protected unit is a trip or a rider.
3. Follow one scan through [Neural network inference on encrypted data](https://github.com/onConsensus/website/wiki/Neural-Network-Inference-on-Encrypted-Data) and [Zero-knowledge proofs for machine learning](https://github.com/onConsensus/website/wiki/Zero-Knowledge-Proofs-for-Machine-Learning). In one design a party holds a decryption key. In the other a verifier knows a commitment and a statement. For each, list the data the client supplies and the evidence it gets back.

**Checkpoint.** Describe a service whose inputs stay confidential and a service whose inference can be verified. State the extra evidence needed to combine both properties and to assess predictive accuracy.

## Route 17 — Distributed training and agreement on releases

1. Use [Distributed training and AllReduce](https://github.com/onConsensus/website/wiki/Distributed-Training-and-AllReduce) to calculate a gradient when two workers have unequal minibatches. In [Decentralized learning and gossip SGD](https://github.com/onConsensus/website/wiki/Decentralized-Learning-and-Gossip-SGD), follow the same model coordinate over two mixing rounds and measure disagreement separately from prediction error.
2. Work through [Byzantine-robust learning](https://github.com/onConsensus/website/wiki/Byzantine-Robust-Learning). Change the number of available workers by one. Check the rule’s assumptions and consider whether the less common workshops are well represented in the evaluation data.
3. In [Consensus for model registries](https://github.com/onConsensus/website/wiki/Consensus-for-Model-Registries), trace two requests to promote different versions from the same starting generation. Compare the committed alias with what the warehouse has actually loaded. Revisit [Raft](https://github.com/onConsensus/website/wiki/Raft) for the replicated-log mechanism.

**Checkpoint.** Hand a reviewer evidence showing how training workers combined their results, which version was approved, and which version served a specific prediction. Describe the failure that each piece could reveal.

## Route 18 — Defensive AI system design

1. Draw the identities and operations in [Threat modeling an AI service](https://github.com/onConsensus/website/wiki/Threat-Modeling-an-AI-Service). Carry a draft through an edit, an approval, and a rollback. Identify the component that is allowed to send it.
2. In [Model provenance and supply-chain integrity](https://github.com/onConsensus/website/wiki/Model-Provenance-and-Supply-Chain-Integrity), find the evaluated bundle. In [Confidential computing and attested inference](https://github.com/onConsensus/website/wiki/Confidential-Computing-and-Attested-Inference), match the approved workload, model, fresh evidence, and channel key to the client’s intended recipient.
3. In [Retrieval-augmented generation and access control](https://github.com/onConsensus/website/wiki/Retrieval-Augmented-Generation-and-Access-Control), rank only the documents that an editor is allowed to use. Repeat the exercise after the editor’s role changes and explain how the answer cache should behave.

**Checkpoint.** For each control, name its policy owner, the time of the check, and the component that enforces it. Show which decision must be revisited when a model version or a person’s access changes.

## Route 19 — Researching a security detector

1. Design a paired test in [Reproducible experiments for secure machine learning](https://github.com/onConsensus/website/wiki/Reproducible-Experiments-for-Secure-Machine-Learning). Fix the held-out cases, denominator, model bundle, and metrics before inspecting results. Keep representation differences separate from protected execution costs.
2. In [Evaluating machine learning for intrusion detection](https://github.com/onConsensus/website/wiki/Evaluating-Machine-Learning-for-Intrusion-Detection), calculate precision and review demand once with common incidents and once with rarer ones. In [Security monitoring for model drift](https://github.com/onConsensus/website/wiki/Security-Monitoring-for-Model-Drift), recompute the combined alert rate after the client mix changes.
3. Run the six-session Python example in the [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab). Compare one available review slot with three. Then use the larger evidence packet to decide whether the candidate meets the release policy.

**Checkpoint.** Write a one-paragraph decision including the policy, one numerical result, one missing piece of evidence, and the next measurement that would change the decision.

## Route 20 — From logs to uncertainty

Start with the information a security detector can observe, then examine what its predictions justify.

1. Use [Data curation and label quality](https://github.com/onConsensus/website/wiki/Data-Curation-and-Label-Quality-for-Security-Research) to distinguish confirmed negatives from uninvestigated sessions. Design a review sample for the missing labels.
2. Calculate the three attention weights in [Attention and transformers for log analysis](https://github.com/onConsensus/website/wiki/Attention-and-Transformers-for-Log-Analysis). Decide whether your task predicts during a session or reviews it after completion; choose inputs that respect that timing.
3. Recalculate the two score groups in [Calibration of security models](https://github.com/onConsensus/website/wiki/Calibration-of-Security-Models). Explain how a correct overall average can conceal misleading probabilities.
4. Construct the label sets in [Conformal prediction and abstention](https://github.com/onConsensus/website/wiki/Conformal-Prediction-and-Abstention). Compare overall coverage, errors among automatically accepted predictions, and review demand.

**Checkpoint.** Write a proposed evaluation with a labeling policy, a time-respecting split, a calibration procedure, and a review budget. State which observations would invalidate the intended deployment claim.

## Route 21 — Privacy and cryptographic evidence

Choose a protocol by the information it protects and the evidence its verifier receives.

1. Follow the private AND function in [Oblivious transfer and garbled circuits](https://github.com/onConsensus/website/wiki/Oblivious-Transfer-and-Garbled-Circuits). Identify what Bob learns from the output. Compare it with the private index and noncollusion assumption in [Private information retrieval](https://github.com/onConsensus/website/wiki/Private-Information-Retrieval).
2. Use [Key establishment and ML-KEM](https://github.com/onConsensus/website/wiki/Key-Establishment-and-ML-KEM) to count key-distribution and encapsulation traffic. Name the additional protocol decisions needed to authenticate the parties and bind the intended operation.
3. Check the weighted validator example in [BLS aggregate signatures](https://github.com/onConsensus/website/wiki/BLS-Aggregate-Signatures). Separate signature verification from the committee's approval rule.
4. Verify the classroom equation in [Verifiable delay functions](https://github.com/onConsensus/website/wiki/Verifiable-Delay-Functions). Explain which additional assumptions would be needed to interpret a valid result as a time delay in a consensus protocol.

**Checkpoint.** Create a table with one row per mechanism: protected information, permitted output, adversary assumption, and a claim the mechanism alone cannot establish.

## Route 22 — Model lifecycle, commitment, and recovery

Follow a training authorization from its resource checks through historical recovery and later removal of data.

1. In [Atomic cross-shard transactions](https://github.com/onConsensus/website/wiki/Atomic-Cross-Shard-Transactions), trace the dataset permit, compute permit, and output authorization. Pause after one shard prepares and explain what the observer can conclude.
2. In [Deterministic replay and event sourcing](https://github.com/onConsensus/website/wiki/Deterministic-Replay-and-Event-Sourcing), rebuild the review state from a snapshot. Compare replaying a recorded flag with rerunning today's classifier.
3. Count cumulative retraining work in [Machine unlearning and deletion evidence](https://github.com/onConsensus/website/wiki/Machine-Unlearning-and-Deletion-Evidence). Extend the deletion manifest when the record appears in a second shard.
4. Connect the replacement model to [Consensus for model registries](https://github.com/onConsensus/website/wiki/Consensus-for-Model-Registries) and [Model provenance](https://github.com/onConsensus/website/wiki/Model-Provenance-and-Supply-Chain-Integrity). Record the approved artifact, the version actually served, and the evidence for retiring its predecessor.

**Checkpoint.** Produce an incident timeline with the transaction outcome, replay position, affected training records, replacement artifact, and serving transition. For each item, state the durable evidence that supports it.

## Route 23 — Encryption, passwords, and private tokens

Follow three different interfaces used by a research service: encrypted storage, account authentication, and token-based access.

1. In [Authenticated encryption and nonce management](https://github.com/onConsensus/website/wiki/Authenticated-Encryption-and-Nonce-Management), trace two archive writers and a restored snapshot. State the invariant that must survive retries and recovery, and list the fields authenticated alongside each object.
2. Follow [Password-authenticated key exchange and OPAQUE](https://github.com/onConsensus/website/wiki/Password-Authenticated-Key-Exchange-and-OPAQUE) through registration and the three authentication messages. Explain why a context mismatch should fail and why the application still needs account-recovery and authorization rules.
3. Work the RSA arithmetic in [Blind signatures and Privacy Pass](https://github.com/onConsensus/website/wiki/Blind-Signatures-and-Privacy-Pass). Identify what the issuer and verifier can observe. Decide how a service would implement an intended one-redemption policy.

**Checkpoint.** Produce a three-row table covering the protected information, authenticated context, persistent state, and recovery behavior of each interface. Include one case in which cryptography verifies correctly while the application still must reject the request.

## Route 24 — Messages, waits, and bounded resources

Use this route to distinguish dissemination guarantees, progress problems, and the authority to perform a local update.

1. Trace the four participants in [Reliable broadcast and Byzantine dissemination](https://github.com/onConsensus/website/wiki/Reliable-Broadcast-and-Byzantine-Dissemination). Count distinct ECHO and READY senders, including self-messages where the example permits them. Explain why two broadcasts can be delivered in different orders.
2. Compare the AND and OR cases in [Distributed deadlocks and wait-for graphs](https://github.com/onConsensus/website/wiki/Distributed-Deadlocks-and-Wait-For-Graphs). Reconstruct the causal sequence that creates a phantom cycle when observations are combined incorrectly.
3. Transfer one right in [Escrow transactions and bounded counters](https://github.com/onConsensus/website/wiki/Escrow-Transactions-and-Bounded-Counters). Account for the interval when the sender has relinquished it but the recipient cannot yet use it. Distinguish repeated state delivery from repeated client admission requests.
4. Revisit [Atomic cross-shard transactions](https://github.com/onConsensus/website/wiki/Atomic-Cross-Shard-Transactions) when an admission must also consume another resource or create a job record. Identify the boundary of the counter's guarantee.

**Checkpoint.** For each mechanism, describe one safe outcome that leaves work waiting. Identify the exact evidence or authority needed to make further progress.

## Route 25 — Learning representations and testing improvements

Plan an experiment that connects model design to defensible operational evidence.

1. Calculate a neighborhood update in [Graph neural networks for security analysis](https://github.com/onConsensus/website/wiki/Graph-Neural-Networks-for-Security-Analysis) and a loss term in [Contrastive learning for security telemetry](https://github.com/onConsensus/website/wiki/Contrastive-Learning-for-Security-Telemetry). State which edges, events, and transformations your proposed task permits before the prediction deadline.
2. In [Knowledge distillation and private teacher ensembles](https://github.com/onConsensus/website/wiki/Knowledge-Distillation-and-Private-Teacher-Ensembles), soften a teacher target and examine a separate noisy vote. Identify the transfer inputs, protected unit, and release interface for any privacy claim.
3. Use [Active learning and human review](https://github.com/onConsensus/website/wiki/Active-Learning-and-Human-Review) to allocate a labeling budget while preserving an independent audit. Recalculate the difference between the reviewed-sample error and the estimated pool error.
4. In [Causal inference for security experiments](https://github.com/onConsensus/website/wiki/Causal-Inference-for-Security-Experiments), distinguish a detector comparison from a claim that an intervention prevented incidents. Check how the changing population mix affects the worked example.
5. Use [Sequential testing and alert evaluation](https://github.com/onConsensus/website/wiki/Sequential-Testing-and-Alert-Evaluation) to predeclare the permitted analysis times and error budget. Explain why repeatedly using a fixed-sample threshold changes the evidence.

**Checkpoint.** Write a research brief with an independent test population, a simple baseline, the information available at prediction time, a label-sampling design, an operational outcome, and a stopping rule. Keep the privacy argument and measured prediction performance explicit.

## Route 26 — Governance foundations and collective decisions

Understand how a community defines authority and turns a proposal into a decision.

1. Start with [Governance models and constitutions](https://github.com/onConsensus/website/wiki/Governance-Models-and-Constitutions). Map membership, mandates, review rights, and amendment rules. Explain why technical approval cannot substitute for spending authority.
2. Trace a proposal through [Proposal lifecycles and decision records](https://github.com/onConsensus/website/wiki/Proposal-Lifecycles-and-Decision-Records). Identify the approved revision, unresolved objections, executable payload, and superseded authorizations.
3. Reallocate the fictional balances in [Token voting and delegation](https://github.com/onConsensus/website/wiki/Token-Voting-and-Delegation). Distinguish ownership, active delegated weight, snapshot timing, and transitive delegation.
4. Recalculate the examples in [Quorum rules and voting power](https://github.com/onConsensus/website/wiki/Quorum-Rules-and-Voting-Power). State which abstentions count, which denominator approval uses, and why nominal weight differs from a coalition power index.
5. Compare preference intensity and resource allocation in [Quadratic voting and public-goods funding](https://github.com/onConsensus/website/wiki/Quadratic-Voting-and-Public-Goods-Funding). Reconcile the finite matching budget and identify the assumptions behind distinct participation.

**Checkpoint.** Write a fictional decision charter and a complete tally specification. Explain who may propose, decide, challenge, execute, and amend the rules. Identify two affected groups whose interests might not be captured by the chosen voting units.

## Route 27 — Treasury, execution, and emergency response

Follow an authorized decision into its operational consequences and possible failure modes.

1. Reconcile the ledger in [Treasury governance and grant accountability](https://github.com/onConsensus/website/wiki/Treasury-Governance-and-Grant-Accountability). Separate commitments, milestone acceptance, payments, and later outcomes.
2. Build the timing budget in [Timelocks and governance execution](https://github.com/onConsensus/website/wiki/Timelocks-and-Governance-Execution). Include discovery, review, authorization, and transaction inclusion; inspect alternate administrator paths.
3. Compare token, agenda, custody, and execution authority in [Governance attacks and capture resistance](https://github.com/onConsensus/website/wiki/Governance-Attacks-and-Capture-Resistance). Explain why increasing turnout cannot constrain an unrelated administrator.
4. Apply [Emergency powers and recovery](https://github.com/onConsensus/website/wiki/Emergency-Powers-and-Recovery). Define the permitted scope, expiration, renewal rule, service state at expiry, and evidence needed for restoration.
5. Examine [Forks, exit, and dispute resolution](https://github.com/onConsensus/website/wiki/Forks-Exit-and-Dispute-Resolution). Identify the appeal mandate, replay domains, and external assets or services that a state copy cannot duplicate.

**Checkpoint.** Produce an authority map and a tabletop incident timeline. Show which approved action can still execute, who can stop it, and what happens if recovery takes longer than the emergency authorization.

## Route 28 — AI oversight and governance evidence

Connect model research, deployment authority, and evaluation of the decision process.

1. Use [AI governance and model approval](https://github.com/onConsensus/website/wiki/AI-Governance-and-Model-Approval) to define a release decision, its evidence, its owner, and the application behavior it permits. Explain why changing tool access can reopen approval without changing model weights.
2. Revisit [Consensus for model registries](https://github.com/onConsensus/website/wiki/Consensus-for-Model-Registries) and the [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab). Separate agreement on a recorded model from evidence that deploying it satisfies an operating requirement.
3. Calculate turnout and concentration in [Measuring governance health](https://github.com/onConsensus/website/wiki/Measuring-Governance-Health). Keep eligible weight, delegated weight, cast weight, holder addresses, and decision-making delegates distinct.
4. Use [Causal inference for security experiments](https://github.com/onConsensus/website/wiki/Causal-Inference-for-Security-Experiments) when evaluating a process intervention. Specify the proposed outcome, comparison, and alternative explanations before interpreting a before-and-after change.

**Checkpoint.** Prepare a model-approval record and a governance evaluation plan. Include failure conditions, review triggers, unresolved evidence, and a route for affected participants to challenge either the data or the decision.

## Route 29 — Choosing proposals, committees, and projects

1. Construct the three pairwise comparisons from eleven rankings, then trace the path that resolves the majority cycle. [Ranked ballots and Condorcet cycles](https://github.com/onConsensus/website/wiki/Ranked-Ballots-and-Condorcet-Cycles)
2. Run the seven-voter experiment. Trace a profile with two possible instant-runoff winners by hand, and explain the denominator used for the reported percentage. [Voting rule experiment lab](https://github.com/onConsensus/website/wiki/Voting-Rule-Experiment-Lab)
3. Compare approval totals with the scores of all two-seat committees. Identify the effect of electing a second approved representative for the same voter. [Approval voting and proportional committees](https://github.com/onConsensus/website/wiki/Approval-Voting-and-Proportional-Committees)
4. Reconstruct a panel lottery from invitation through to selection. Calculate each volunteer’s chance within their region, then identify what you would need to estimate each resident’s chance before invitations go out. [Sortition and citizens’ assemblies](https://github.com/onConsensus/website/wiki/Sortition-and-Citizens-Assemblies)
5. Reconcile the virtual balances of six voters after each funded project. Explain why the basic rule can stop while the treasury still has enough total funds for another project. [Participatory budgeting and Equal Shares](https://github.com/onConsensus/website/wiki/Participatory-Budgeting-and-Equal-Shares)

**Checkpoint.** A cooperative wants a review panel, one software upgrade, and a portfolio of grants. Specify a decision rule for each output. Record the admission rule, available ballot information, tie or vacancy procedure, and the evidence another person needs to reproduce the outcome.

## Route 30 — Eligibility, ballot secrecy, and audit evidence

1. Trace two proposals that use the same frozen electorate. Identify the accepted roster, the scope of a nullifier, and the rule used when a member retries a submission. [Anonymous membership and scoped nullifiers](https://github.com/onConsensus/website/wiki/Anonymous-Membership-and-Scoped-Nullifiers)
2. Follow a challenged ballot and the voter’s fresh cast ballot. Identify the records that support intent, inclusion, and the public tally. [End-to-end verifiable voting](https://github.com/onConsensus/website/wiki/End-to-End-Verifiable-Voting)
3. Calculate the probability of five A ballots under a true tie. Change the stopping rule to four and determine whether the proposed risk limit still holds. [Risk-limiting audits](https://github.com/onConsensus/website/wiki/Risk-Limiting-Audits)

**Checkpoint.** Describe the evidence needed for three distinct complaints. A member was excluded from the roster, a confirmation code is missing, or an electronic tally disagrees with voter-verifiable paper records. Say who can examine each complaint while protecting members’ secret choices.

## Route 31 — Trace an approved release to the downloaded bytes

For release engineers, validator operators, and model reviewers. Allow two study sessions, including the exercises.

| Step | Read | Practice |
| --- | --- | --- |
| 1 | [Secure software updates with TUF](https://github.com/onConsensus/website/wiki/Secure-Software-Updates-with-TUF) | Decide whether a returning client may use an authentic but expired timestamp. |
| 2 | [Build authorization with in-toto](https://github.com/onConsensus/website/wiki/Build-Authorization-with-in-toto) | Follow a source digest from reviewers to the builder and an archive digest to the local verifier. |
| 3 | [Reproducible builds and independent rebuilders](https://github.com/onConsensus/website/wiki/Reproducible-Builds-and-Independent-Rebuilders) | Decide which reports establish that two organizations independently rebuilt the distributed archive. |
| 4 | [Content-addressed model bundles](https://github.com/onConsensus/website/wiki/Content-Addressed-Model-Bundles) | Identify the evidence needed to approve a new label map when the weights stay fixed. |

**Apply it.** Write a release record in which the names of the reviewer, builder, artifact, and evaluation are all unambiguous. Explain which record would have to change if the model's tokenizer were replaced between approval and deployment.

## Route 32 — Compare witnesses and the organizations that control them

For readers studying cryptography, distributed systems, or governance. Allow one reading session and one short Python experiment.

| Step | Read | Practice |
| --- | --- | --- |
| 1 | [Key transparency and CONIKS](https://github.com/onConsensus/website/wiki/Key-Transparency-and-CONIKS) | Distinguish evidence of conflicting directory roots from evidence about a user's key recovery. |
| 2 | [Witness cosigning and collective authority](https://github.com/onConsensus/website/wiki/Witness-Cosigning-and-Collective-Authority) | Find the common witnesses in two certificates and state what an honest witness remembers. |
| 3 | [Release witness quorum experiment](https://github.com/onConsensus/website/wiki/Release-Witness-Quorum-Experiment) | Reproduce the counts for every single-organization failure and explain the result for the largest operator. |

**Apply it.** Sketch a four-organization roster for a release board. For each key, name its operator and its recovery authority. Work out which organizations must cooperate to make a release possible during an outage.

## A reusable study method

Before reading, write one question. During reading, record each unfamiliar term in the [glossary](https://github.com/onConsensus/website/wiki/Glossary). After reading, close the page and explain the mechanism with a concrete example. Reopen it to check the assumptions you omitted. The questions and answer notes on the protocol pages provide a quick self-check.

[Return to the wiki home](https://github.com/onConsensus/website/wiki/Home).

