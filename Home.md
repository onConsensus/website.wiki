**Understand how distributed systems agree, what their guarantees mean, and where those guarantees stop.**

Welcome to the onConsensus learning wiki. It brings together explanations, worked examples, protocol comparisons, research papers, and practical study exercises. Its AI research and cybersecurity guides apply those ideas to distributed training, private inference, and operating a model-backed service. Its governance guides examine participation, decision rights, execution authority, and accountability. You can start without a distributed-systems background and follow the links into the original literature.

**Start here:** [Learning paths](https://github.com/onConsensus/website/wiki/Learning-Paths) · [Consensus fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals) · [Glossary](https://github.com/onConsensus/website/wiki/Glossary)

## Verifying releases and their witnesses

| Start with a question | Follow the evidence |
| --- | --- |
| Which release can a returning validator install, and how can it trace that file back to reviewed source? | [Secure software updates with TUF](https://github.com/onConsensus/website/wiki/Secure-Software-Updates-with-TUF) · [Build authorization with in-toto](https://github.com/onConsensus/website/wiki/Build-Authorization-with-in-toto) · [Reproducible builds and independent rebuilders](https://github.com/onConsensus/website/wiki/Reproducible-Builds-and-Independent-Rebuilders) |
| What exactly did a vote approve when the model consists of weights, a tokenizer, labels, and a runtime? | [Content-addressed model bundles](https://github.com/onConsensus/website/wiki/Content-Addressed-Model-Bundles) |
| Can two clients be shown different keys or release histories? | [Key transparency and CONIKS](https://github.com/onConsensus/website/wiki/Key-Transparency-and-CONIKS) · [Witness cosigning and collective authority](https://github.com/onConsensus/website/wiki/Witness-Cosigning-and-Collective-Authority) |
| What changes when one organization controls three witness keys? | Run the [Release witness quorum experiment](https://github.com/onConsensus/website/wiki/Release-Witness-Quorum-Experiment) in Python and compare both signing rules. |

## Governance, institutions, and accountability

The first twelve guides cover community decisions about protocols, shared resources, and AI services. They include original worked examples, solved exercises, and primary sources. Begin with [Governance and upgrades](https://github.com/onConsensus/website/wiki/Governance-and-Upgrades) for the relationship between social authority and protocol agreement. The examples are teaching designs, not adopted onConsensus policies.

| Question | Read |
| --- | --- |
| Who may decide, and how does a proposal become an accountable decision? | [Governance models and constitutions](https://github.com/onConsensus/website/wiki/Governance-Models-and-Constitutions) · [Proposal lifecycles and decision records](https://github.com/onConsensus/website/wiki/Proposal-Lifecycles-and-Decision-Records) |
| How do delegation, abstentions, quorum, and approval interact? | [Token voting and delegation](https://github.com/onConsensus/website/wiki/Token-Voting-and-Delegation) · [Quorum rules and voting power](https://github.com/onConsensus/website/wiki/Quorum-Rules-and-Voting-Power) |
| How can a community allocate shared funds and verify grant delivery? | [Quadratic voting and public-goods funding](https://github.com/onConsensus/website/wiki/Quadratic-Voting-and-Public-Goods-Funding) · [Treasury governance and grant accountability](https://github.com/onConsensus/website/wiki/Treasury-Governance-and-Grant-Accountability) |
| Which powers delay, execute, or suspend a change? | [Timelocks and governance execution](https://github.com/onConsensus/website/wiki/Timelocks-and-Governance-Execution) · [Emergency powers and recovery](https://github.com/onConsensus/website/wiki/Emergency-Powers-and-Recovery) |
| How can authority be captured, and what options exist when participants disagree? | [Governance attacks and capture resistance](https://github.com/onConsensus/website/wiki/Governance-Attacks-and-Capture-Resistance) · [Forks, exit, and dispute resolution](https://github.com/onConsensus/website/wiki/Forks-Exit-and-Dispute-Resolution) |
| Who approves an AI service, and how should governance outcomes be evaluated? | [AI governance and model approval](https://github.com/onConsensus/website/wiki/AI-Governance-and-Model-Approval) · [Measuring governance health](https://github.com/onConsensus/website/wiki/Measuring-Governance-Health) |

### Voting methods, representation, and audits

Explore eight additional guides through their worked questions. The Python lab includes the full program and results for seven voters choosing among three proposals.

| Question | Worked guide |
| --- | --- |
| How do rankings, cycles, and tie decisions change a single winner? | [Ranked ballots and Condorcet cycles](https://github.com/onConsensus/website/wiki/Ranked-Ballots-and-Condorcet-Cycles) · [Voting rule experiment lab](https://github.com/onConsensus/website/wiki/Voting-Rule-Experiment-Lab) |
| How can a group elect a committee or draw a representative panel? | [Approval voting and proportional committees](https://github.com/onConsensus/website/wiki/Approval-Voting-and-Proportional-Committees) · [Sortition and citizens’ assemblies](https://github.com/onConsensus/website/wiki/Sortition-and-Citizens-Assemblies) |
| Which group of projects can voters fund from a common budget? | [Participatory budgeting and Equal Shares](https://github.com/onConsensus/website/wiki/Participatory-Budgeting-and-Equal-Shares) |
| How can members prove eligibility and check a secret ballot? | [Anonymous membership and scoped nullifiers](https://github.com/onConsensus/website/wiki/Anonymous-Membership-and-Scoped-Nullifiers) · [End-to-end verifiable voting](https://github.com/onConsensus/website/wiki/End-to-End-Verifiable-Voting) |
| When can a random sample of paper ballots confirm a reported winner? | [Risk-limiting audits](https://github.com/onConsensus/website/wiki/Risk-Limiting-Audits) |

## Secure protocols and research methods

Twelve new guides connect cryptographic interfaces, distributed coordination, and evidence for AI systems. Each contains a worked example and a solved exercise.

| Question | Read |
| --- | --- |
| How should a service encrypt stored objects and establish password-authenticated sessions? | [Authenticated encryption and nonce management](https://github.com/onConsensus/website/wiki/Authenticated-Encryption-and-Nonce-Management) · [Password-authenticated key exchange and OPAQUE](https://github.com/onConsensus/website/wiki/Password-Authenticated-Key-Exchange-and-OPAQUE) |
| What can a service learn when issuing or redeeming a private authorization token? | [Blind signatures and Privacy Pass](https://github.com/onConsensus/website/wiki/Blind-Signatures-and-Privacy-Pass) |
| How can participants agree on one sender's payload, detect blocked work, or preserve numeric limits during a partition? | [Reliable broadcast and Byzantine dissemination](https://github.com/onConsensus/website/wiki/Reliable-Broadcast-and-Byzantine-Dissemination) · [Distributed deadlocks and wait-for graphs](https://github.com/onConsensus/website/wiki/Distributed-Deadlocks-and-Wait-For-Graphs) · [Escrow transactions and bounded counters](https://github.com/onConsensus/website/wiki/Escrow-Transactions-and-Bounded-Counters) |
| How can graphs, unlabeled examples, and teacher models support a security detector? | [Graph neural networks for security analysis](https://github.com/onConsensus/website/wiki/Graph-Neural-Networks-for-Security-Analysis) · [Contrastive learning for security telemetry](https://github.com/onConsensus/website/wiki/Contrastive-Learning-for-Security-Telemetry) · [Knowledge distillation and private teacher ensembles](https://github.com/onConsensus/website/wiki/Knowledge-Distillation-and-Private-Teacher-Ensembles) |
| Which labels should people review, did an intervention help, and when may an experiment stop? | [Active learning and human review](https://github.com/onConsensus/website/wiki/Active-Learning-and-Human-Review) · [Causal inference for security experiments](https://github.com/onConsensus/website/wiki/Causal-Inference-for-Security-Experiments) · [Sequential testing and alert evaluation](https://github.com/onConsensus/website/wiki/Sequential-Testing-and-Alert-Evaluation) |

## Privacy, model confidence, and distributed decisions

These twelve guides extend the research material with worked calculations and solved exercises.

| Question | Read |
| --- | --- |
| When does a score support a probability claim, and when should a service ask for review? | [Calibration of security models](https://github.com/onConsensus/website/wiki/Calibration-of-Security-Models) · [Conformal prediction and abstention](https://github.com/onConsensus/website/wiki/Conformal-Prediction-and-Abstention) |
| How do transformers use log sequences, and where do trustworthy labels come from? | [Attention and transformers for log analysis](https://github.com/onConsensus/website/wiki/Attention-and-Transformers-for-Log-Analysis) · [Data curation and label quality](https://github.com/onConsensus/website/wiki/Data-Curation-and-Label-Quality-for-Security-Research) |
| What evidence supports a claim that training information was removed? | [Machine unlearning and deletion evidence](https://github.com/onConsensus/website/wiki/Machine-Unlearning-and-Deletion-Evidence) |
| How can parties compute on private choices or hide which database record they retrieve? | [Oblivious transfer and garbled circuits](https://github.com/onConsensus/website/wiki/Oblivious-Transfer-and-Garbled-Circuits) · [Private information retrieval](https://github.com/onConsensus/website/wiki/Private-Information-Retrieval) |
| How do key establishment, aggregate signatures, and verifiable delay serve different protocol needs? | [Key establishment and ML-KEM](https://github.com/onConsensus/website/wiki/Key-Establishment-and-ML-KEM) · [BLS aggregate signatures](https://github.com/onConsensus/website/wiki/BLS-Aggregate-Signatures) · [Verifiable delay functions](https://github.com/onConsensus/website/wiki/Verifiable-Delay-Functions) |
| How do several shards settle a transaction, and how can a service recover its recorded decisions? | [Atomic cross-shard transactions](https://github.com/onConsensus/website/wiki/Atomic-Cross-Shard-Transactions) · [Deterministic replay and event sourcing](https://github.com/onConsensus/website/wiki/Deterministic-Replay-and-Event-Sourcing) |

## AI research and cybersecurity

The wiki contains **130 learning and project pages**. Start with the [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab) to make a model-release decision from a signed evaluation, a registry record, and a fixed analyst budget. The lab includes a runnable Python comparison with expected results.

| Question | Read |
| --- | --- |
| How does a neural network learn, and how can I design a comparison that another researcher can repeat? | [Neural networks and gradient descent](https://github.com/onConsensus/website/wiki/Neural-Networks-and-Gradient-Descent) · [Reproducible experiments for secure machine learning](https://github.com/onConsensus/website/wiki/Reproducible-Experiments-for-Secure-Machine-Learning) |
| Can several organisations train together while controlling what individual updates or the published model reveal? | [Federated learning and secure aggregation](https://github.com/onConsensus/website/wiki/Federated-Learning-and-Secure-Aggregation) · [Differentially private deep learning](https://github.com/onConsensus/website/wiki/Differentially-Private-Deep-Learning) |
| What can a client verify or keep private when another party runs its model? | [Neural network inference on encrypted data](https://github.com/onConsensus/website/wiki/Neural-Network-Inference-on-Encrypted-Data) · [Zero-knowledge proofs for machine learning](https://github.com/onConsensus/website/wiki/Zero-Knowledge-Proofs-for-Machine-Learning) · [Confidential computing and attested inference](https://github.com/onConsensus/website/wiki/Confidential-Computing-and-Attested-Inference) |
| How do workers exchange gradients, handle disagreement, and approve one model version for deployment? | [Distributed training and AllReduce](https://github.com/onConsensus/website/wiki/Distributed-Training-and-AllReduce) · [Decentralized learning and gossip SGD](https://github.com/onConsensus/website/wiki/Decentralized-Learning-and-Gossip-SGD) · [Byzantine-robust learning](https://github.com/onConsensus/website/wiki/Byzantine-Robust-Learning) · [Consensus for model registries](https://github.com/onConsensus/website/wiki/Consensus-for-Model-Registries) |
| Which model bundle was tested, and which actions or retrieved documents may the service authorise? | [Threat modeling an AI service](https://github.com/onConsensus/website/wiki/Threat-Modeling-an-AI-Service) · [Model provenance and supply-chain integrity](https://github.com/onConsensus/website/wiki/Model-Provenance-and-Supply-Chain-Integrity) · [Retrieval-augmented generation and access control](https://github.com/onConsensus/website/wiki/Retrieval-Augmented-Generation-and-Access-Control) |
| Will the detector fit the analyst queue, and what would explain a change in its alert rate? | [Evaluating machine learning for intrusion detection](https://github.com/onConsensus/website/wiki/Evaluating-Machine-Learning-for-Intrusion-Detection) · [Security monitoring for model drift](https://github.com/onConsensus/website/wiki/Security-Monitoring-for-Model-Drift) |

## Private computation, agreement, and storage

These ten guides trace the information that a participant, coordinator, or storage client can observe.

| Start with a question | Guides |
| --- | --- |
| Can three cooperatives total their backlogs without sharing individual counts? Can a contractor calculate a score on encrypted inputs? | [Secure multiparty computation](https://github.com/onConsensus/website/wiki/Secure-Multiparty-Computation) · [Homomorphic encryption](https://github.com/onConsensus/website/wiki/Homomorphic-Encryption) |
| How can two libraries find the editions they share, or reveal just the number of matches? | [Private set intersection](https://github.com/onConsensus/website/wiki/Private-Set-Intersection) |
| When do participants need their own coin tosses, a common coin, or a publicly verifiable draw? | [Ben-Or’s randomized consensus](https://github.com/onConsensus/website/wiki/Randomized-Consensus-with-Private-Coins) · [Common coins and randomness beacons](https://github.com/onConsensus/website/wiki/Common-Coins-and-Randomness-Beacons) |
| What can a new coordinator infer from missing votes? Which replies let a client accept a reservation? | [Fast Paxos](https://github.com/onConsensus/website/wiki/Fast-Paxos) · [Practical Byzantine Fault Tolerance (PBFT)](https://github.com/onConsensus/website/wiki/Practical-Byzantine-Fault-Tolerance) |
| Why would a read write data back? What should a reader see after switching replicas? | [Atomic registers and ABD](https://github.com/onConsensus/website/wiki/Atomic-Registers-and-ABD) · [Causal consistency and session guarantees](https://github.com/onConsensus/website/wiki/Causal-Consistency-and-Session-Guarantees) |
| How can two database partitions agree which customer gets the last seat? | [Deterministic transaction ordering](https://github.com/onConsensus/website/wiki/Deterministic-Transaction-Ordering) |

## Cryptography, consensus, and verification

| Question | Guides |
| --- | --- |
| How do five maintainers create a shared key and authorize a release when only three are available? | [Distributed key generation](https://github.com/onConsensus/website/wiki/Distributed-Key-Generation) · [Threshold signatures and FROST](https://github.com/onConsensus/website/wiki/Threshold-Signatures-and-FROST) |
| What can a reader verify about a release log, a single value, or a computation whose inputs are private? | [Merkle trees and transparency logs](https://github.com/onConsensus/website/wiki/Merkle-Trees-and-Transparency-Logs) · [Polynomial commitments and KZG](https://github.com/onConsensus/website/wiki/Polynomial-Commitments-and-KZG) · [SNARKs and STARKs](https://github.com/onConsensus/website/wiki/SNARKs-and-STARKs) |
| How much space would three individual post-quantum signatures add to a checkpoint? | [Post-quantum digital signatures](https://github.com/onConsensus/website/wiki/Digital-Signatures-for-Quantum-Resistance) |
| What do different quorums establish when a leader changes or a block receives votes? | [Flexible Paxos](https://github.com/onConsensus/website/wiki/Flexible-Paxos) · [HotStuff and quorum certificates](https://github.com/onConsensus/website/wiki/HotStuff-and-Quorum-Certificates) |
| How can random peer samples or a shared random coin help replicas reach a decision? | [Avalanche and repeated sampling](https://github.com/onConsensus/website/wiki/Avalanche-and-Repeated-Sampling) · [Asynchronous consensus and HoneyBadgerBFT](https://github.com/onConsensus/website/wiki/Asynchronous-Consensus-and-HoneyBadgerBFT) |
| What does a node learn when it hears an update, receives a few pieces of a block, or verifies a header? | [Gossip and epidemic dissemination](https://github.com/onConsensus/website/wiki/Gossip-and-Epidemic-Dissemination) · [Erasure coding and data availability sampling](https://github.com/onConsensus/website/wiki/Erasure-Coding-and-Data-Availability-Sampling) · [Light clients and verification](https://github.com/onConsensus/website/wiki/Light-Clients-and-Verification) |
| How can a service replace two of its three voters and preserve an earlier reservation? | [Reconfiguration and joint consensus](https://github.com/onConsensus/website/wiki/Reconfiguration-and-Joint-Consensus) |

## Coordination and replication

These guides trace what happens when replicas work independently, hand off authority, or observe different orders of events.

| If you want to understand… | Start with |
| --- | --- |
| Which operations disconnected replicas can safely accept, and where their data should live | [CRDTs and coordination avoidance](https://github.com/onConsensus/website/wiki/CRDTs-and-Coordination-Avoidance) · [Consistent hashing and replication](https://github.com/onConsensus/website/wiki/Consistent-Hashing-and-Replication) |
| How to account for a message in transit or a write from a former owner | [Distributed snapshots and consistent cuts](https://github.com/onConsensus/website/wiki/Distributed-Snapshots-and-Consistent-Cuts) · [Leases and fencing tokens](https://github.com/onConsensus/website/wiki/Leases-and-Fencing-Tokens) |
| When replicas need one delivery order and when only conflicting commands need ordering | [Atomic broadcast and group communication](https://github.com/onConsensus/website/wiki/Atomic-Broadcast-and-Group-Communication) · [Leaderless consensus and EPaxos](https://github.com/onConsensus/website/wiki/Leaderless-Consensus-and-EPaxos) |
| How a validator chooses whom to trust or proves it was selected to vote | [Federated Byzantine agreement](https://github.com/onConsensus/website/wiki/Federated-Byzantine-Agreement) · [Verifiable randomness and leader selection](https://github.com/onConsensus/website/wiki/Verifiable-Randomness-and-Leader-Selection) |

For applied study, start with the four [system case studies](https://github.com/onConsensus/website/wiki/Consensus-Case-Studies), work through the nine [exercises and solutions](https://github.com/onConsensus/website/wiki/Exercises-and-Solutions), or complete the [protocol design worksheet](https://github.com/onConsensus/website/wiki/Protocol-Design-Worksheet).

## Choose your route

| Your goal | Start with | What you should be able to explain afterward |
| --- | --- | --- |
| Understand the basic problem | [Consensus fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals) | Why copying messages is insufficient when machines fail or disagree |
| Build reliable services | [Raft](https://github.com/onConsensus/website/wiki/Raft), then [Paxos](https://github.com/onConsensus/website/wiki/Paxos) | How an ordered log survives leader changes |
| Understand blockchains | [Proof of work](https://github.com/onConsensus/website/wiki/Proof-of-Work), then [Proof of stake and finality](https://github.com/onConsensus/website/wiki/Proof-of-Stake-and-Finality) | How participation, fork choice, and settlement fit together |
| Compare technical claims | [Fault models and quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums), then [Protocol comparison](https://github.com/onConsensus/website/wiki/Protocol-Comparison) | Which assumptions make a claimed guarantee possible |
| Read and evaluate research | [Research library](https://github.com/onConsensus/website/wiki/Research-Library) and [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) | How to connect a theorem or benchmark to the evidence it requires |
| Review a production design | [State-machine replication in practice](https://github.com/onConsensus/website/wiki/State-Machine-Replication-in-Practice) and [Protocol design worksheet](https://github.com/onConsensus/website/wiki/Protocol-Design-Worksheet) | Which guarantees the API, durable state, and external receivers must establish |
| Analyze security and correctness | [Consensus security and threat models](https://github.com/onConsensus/website/wiki/Consensus-Security-and-Threat-Models) and [Formal verification and model checking](https://github.com/onConsensus/website/wiki/Formal-Verification-and-Model-Checking) | What an adversary or counterexample can invalidate, and what evidence supports the remaining claim |
| Write or improve onConsensus | [Contributing](https://github.com/onConsensus/website/wiki/Contributing) and [Website development](https://github.com/onConsensus/website/wiki/Website-Development) | Where content belongs and how changes are reviewed and built |

## Explore the knowledge base

### Foundations

- [Consensus fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals): agreement, validity, safety, liveness, and replicated state machines.
- [Fault models and quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums): crashes, Byzantine behavior, timing assumptions, and quorum intersection.
- [Consistency and CAP](https://github.com/onConsensus/website/wiki/Consistency-and-CAP): operation histories, transaction isolation, and partition tradeoffs.
- [Transaction commit and consensus](https://github.com/onConsensus/website/wiki/Transaction-Commit-and-Consensus): atomic commit, prepared participants, and replicated decision records.
- [Time, clocks, and failure detectors](https://github.com/onConsensus/website/wiki/Time-Clocks-and-Failure-Detectors): causality, clock uncertainty, and suspicion versus proof.
- [Glossary](https://github.com/onConsensus/website/wiki/Glossary): concise definitions with links to deeper explanations.

### Algorithms and protocol families

- [Paxos](https://github.com/onConsensus/website/wiki/Paxos)
- [Raft](https://github.com/onConsensus/website/wiki/Raft)
- [Viewstamped Replication and Zab](https://github.com/onConsensus/website/wiki/Viewstamped-Replication-and-Zab)
- [Byzantine consensus](https://github.com/onConsensus/website/wiki/Byzantine-Consensus): PBFT, Tendermint, and HotStuff.
- [Tendermint and CometBFT](https://github.com/onConsensus/website/wiki/Tendermint-and-CometBFT): weighted voting, locks, rounds, and application boundaries.
- [DAG-based consensus](https://github.com/onConsensus/website/wiki/DAG-Based-Consensus): dissemination, availability certificates, and ordering rules.
- [Proof of work](https://github.com/onConsensus/website/wiki/Proof-of-Work)
- [Proof of stake and finality](https://github.com/onConsensus/website/wiki/Proof-of-Stake-and-Finality)
- [Protocol comparison](https://github.com/onConsensus/website/wiki/Protocol-Comparison)

### The surrounding system

- [State-machine replication in practice](https://github.com/onConsensus/website/wiki/State-Machine-Replication-in-Practice): persistence, read paths, retries, snapshots, and recovery.
- [Consensus security and threat models](https://github.com/onConsensus/website/wiki/Consensus-Security-and-Threat-Models): adversary powers, keys, networking, and operational assumptions.
- [Formal verification and model checking](https://github.com/onConsensus/website/wiki/Formal-Verification-and-Model-Checking): specifications, invariants, counterexamples, and proof scope.
- [Cryptography and zero knowledge](https://github.com/onConsensus/website/wiki/Cryptography-and-Zero-Knowledge): what hashes, signatures, commitments, and proofs establish.
- [Data availability and rollups](https://github.com/onConsensus/website/wiki/Data-Availability-and-Rollups): obtaining data, verifying execution, and understanding settlement dependencies.
- [Governance and upgrades](https://github.com/onConsensus/website/wiki/Governance-and-Upgrades): changing rules and membership without confusing social decisions with protocol guarantees.

### Study, research, and contribution

- [Learning paths](https://github.com/onConsensus/website/wiki/Learning-Paths)
- [Research library](https://github.com/onConsensus/website/wiki/Research-Library)
- [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation)
- [Consensus case studies](https://github.com/onConsensus/website/wiki/Consensus-Case-Studies): etcd, ZooKeeper, Spanner, and FoundationDB.
- [Exercises and solutions](https://github.com/onConsensus/website/wiki/Exercises-and-Solutions)
- [Protocol design worksheet](https://github.com/onConsensus/website/wiki/Protocol-Design-Worksheet)
- [Contributing](https://github.com/onConsensus/website/wiki/Contributing)
- [Website development](https://github.com/onConsensus/website/wiki/Website-Development)

## Read the publication

The wiki complements [onconsensus.com](https://onconsensus.com/), an editorial publication covering distributed technologies, governance, research, development, cryptography, and culture. Visit its [articles](https://onconsensus.com/feed/), [annotated papers](https://onconsensus.com/papers/), and [editorial standards](https://onconsensus.com/standards/). The publication's scope and workflows are described in the [repository README](https://github.com/onConsensus/website/blob/118a7d00fbfd9378490b2712b922735c64b1c712/README.md).

## How to use these pages

Read the assumptions before comparing protocols. Follow citations when a guarantee matters. Treat worked examples as teaching examples and proposed experiments as plans, unless a page supplies an actual result and its reproducible artifacts.

This wiki was created with AI assistance at the project owner's request on **3 December 2026** and expanded on **4–7 December 2026**. It is educational documentation without a named human article byline; human editorial sign-off is not asserted. Corrections and improvements are welcome through [repository issues](https://github.com/onConsensus/website/issues). See [Contributing](https://github.com/onConsensus/website/wiki/Contributing) for the distinction between wiki updates and publication articles.

