**A reference for the terms used throughout this wiki.**

Definitions here are deliberately short. The linked guides and primary sources specify the assumptions and edge cases. A familiar word such as “valid” or “final” can have a narrower meaning in a particular protocol.

## Agreement and service behavior

| Term | Meaning |
| --- | --- |
| Consensus | Agreement on a value or decision under a specified model of participants, faults, communication, and progress |
| Agreement | The requirement that the relevant correct participants do not decide conflicting values for the same instance |
| Validity | A rule restricting eligible decisions; its exact meaning varies between consensus specifications |
| External validity | A requirement that a decided value satisfy an application-defined predicate, such as a valid transaction format |
| Safety | A forbidden outcome never occurs, such as two conflicting committed decisions |
| Liveness | Required progress eventually occurs under the stated assumptions |
| Replicated state machine | Replicas apply an agreed sequence of commands deterministically to maintain a common logical service |
| Determinism | Given the same state and input, execution produces the same next state and output |

Read [Consensus fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals). Primary foundations: [Schneider's state-machine replication tutorial](https://www.cs.cornell.edu/fbs/publications/SMSurvey.pdf) and [Dwork, Lynch, and Stockmeyer](https://courses.csail.mit.edu/6.897/fall04/papers/Dwork/consensus-in-ps.pdf).

## Faults and timing

| Term | Meaning |
| --- | --- |
| Crash-stop | A process halts and does not return within the model |
| Crash-recovery | A halted process can restart; the protocol must define which state survives |
| Byzantine fault | Arbitrary deviation from protocol, including contradictory messages and collusion |
| Equivocation | Issuing incompatible claims for the same protocol context; signatures can make the behavior attributable |
| Network partition | Some groups of nodes cannot exchange the messages needed to coordinate |
| Asynchrony | No upper bound is assumed on message delay or relative process speed |
| Partial synchrony | A model in which timing bounds are unknown, or become dependable after an unknown stabilization time |
| Failure detector | A mechanism providing suspicions about failures; its accuracy and eventual behavior are part of the model |

Read [Fault models and quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums). Sources: [The Byzantine Generals Problem](https://lamport.azurewebsites.net/pubs/byz.pdf), [partial synchrony](https://courses.csail.mit.edu/6.897/fall04/papers/Dwork/consensus-in-ps.pdf), and [Chandra and Toueg's failure-detector research](https://ecommons.cornell.edu/entities/publication/7948ff49-7263-49f8-a29b-d062e7cbb240).

## Voting and protocol state

| Term | Meaning |
| --- | --- |
| Quorum | A set or weighted collection sufficient for a particular protocol action |
| Quorum intersection | Required overlap between quorum sets; the relevant intersection can be between different phases or configurations |
| Ballot | In Paxos, an ordered proposal identifier used to distinguish and constrain competing attempts |
| Term | In Raft, a logical election era that distinguishes older from newer leadership information |
| View or round | A protocol-specific attempt or leadership context; its transition rules must be defined |
| Accepted | In Paxos, an acceptor has recorded a proposal; a single acceptance need not mean the value is chosen |
| Chosen | In classic Paxos, a decision quorum has accepted the same proposal |
| Commit | A protocol-specific decision boundary after which correct operation must preserve the decision under its assumptions |
| Applied | The state machine has executed a committed command; commitment and execution can occur at different times |
| Quorum certificate | Verifiable evidence that the required participants or voting weight supported a protocol statement |
| Reconfiguration | A controlled change to the set or weight of participants permitted to form quorums |

Read [Paxos](https://github.com/onConsensus/website/wiki/Paxos), [Raft](https://github.com/onConsensus/website/wiki/Raft), and [Byzantine consensus](https://github.com/onConsensus/website/wiki/Byzantine-Consensus). Primary references: [Paxos Made Moderately Complex, authors' explanation](https://paxos.systems/how/), [Ongaro's dissertation](https://web.stanford.edu/~ouster/cgi-bin/papers/OngaroPhD.pdf), and [HotStuff](https://arxiv.org/abs/1803.05069).

## Consistency and client observations

| Term | Meaning |
| --- | --- |
| Linearizability | Operations behave as if each took effect at one instant between invocation and response, respecting real-time order |
| Serializability | Committed transactions behave equivalently to some serial execution; real-time order is a separate requirement |
| Strict serializability | Serializability together with the real-time ordering constraint for transactions |
| Stale read | A read that returns an older state; whether it is legal depends on the API contract and concurrent operations |
| Idempotency | Repeating an operation has the same effect as performing it once; it is not automatic for operations such as increment |
| Deduplication | Identifying repeated requests so the application can avoid repeating their logical effects |
| Ambiguous outcome | The client cannot determine whether a request took effect, for example after losing a reply |

Sources: [Herlihy and Wing on linearizability](https://www.cs.columbia.edu/~wing/publications/HerlihyWing90.pdf), [Jepsen's consistency-model guide](https://jepsen.io/consistency/models), [etcd's API guarantees and ambiguous outcomes](https://etcd.io/docs/v3.6/learning/api_guarantees/), and [Paxos Made Moderately Complex on duplicate requests](https://paxos.systems/how/). Try the histories in [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation).

## Public-chain agreement and settlement

| Term | Meaning |
| --- | --- |
| Sybil resistance | Limiting an adversary's influence despite its ability to create many identities |
| Proof of work | Demonstrating computation satisfying a difficulty condition; a blockchain protocol combines it with additional validation and chain-selection rules |
| Proof of stake | A family of mechanisms using stake to determine protocol participation or voting weight |
| Fork choice | Rules for selecting a preferred chain head when several candidate histories are visible |
| Confirmation depth | How far a transaction's block is below the selected head; state the counting convention and security model |
| Finality | A protocol-specific guarantee about preservation of a decision; specify its assumptions and failure consequences |
| Reorganization | Replacing a previously preferred chain suffix with another suffix |
| Slashing | A protocol penalty for specified, provable validator behavior; it does not prevent every attack or automatically compensate users |
| Weak subjectivity | A requirement in some PoS systems for sufficiently recent trusted checkpoint information when joining or rejoining |

Read [Proof of work](https://github.com/onConsensus/website/wiki/Proof-of-Work) and [Proof of stake and finality](https://github.com/onConsensus/website/wiki/Proof-of-Stake-and-Finality). Sources: [Bitcoin](https://bitcoin.org/bitcoin.pdf), [Casper FFG](https://arxiv.org/abs/1710.09437), [Gasper](https://arxiv.org/abs/2003.03052), and [Ethereum's weak-subjectivity documentation](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/weak-subjectivity/).

## Cryptography and scaling

| Term | Meaning |
| --- | --- |
| Cryptographic hash | A function mapping data to fixed-size digests with specified security properties; hashing is not encryption |
| Digital signature | Evidence that a message was signed using a corresponding private key; it does not make the message's claims true |
| Commitment | A construction that binds a sender to a value and may hide it until opening, under specified assumptions |
| Merkle inclusion proof | A compact path authenticating an item relative to a tree root; the root itself still needs a trustworthy context |
| Zero knowledge | A proof-system property limiting what a verifier learns beyond the statement being established |
| Data availability | The ability to obtain the data needed to check or reconstruct the relevant state, under a stated model and time horizon |
| Sequencer | A component that orders transactions for a system such as a rollup; its acknowledgment may precede settlement |
| Optimistic rollup | An execution system whose posted state claims can be disputed during a challenge process, with required reconstruction data published to its base chain |
| Validity rollup | An execution system whose state transitions are verified with validity proofs and whose required reconstruction data is published to its base chain |
| Validium | A system using validity proofs while placing data availability outside the settlement chain, adding an availability assumption |

Read [Cryptography and zero knowledge](https://github.com/onConsensus/website/wiki/Cryptography-and-Zero-Knowledge) and [Data availability and rollups](https://github.com/onConsensus/website/wiki/Data-Availability-and-Rollups). Sources: [NIST hash standard](https://doi.org/10.6028/NIST.FIPS.180-4), [NIST signature standard](https://csrc.nist.gov/pubs/fips/186-5/final), [Ethereum's Merkle-trie documentation](https://ethereum.org/developers/docs/data-structures-and-encoding/patricia-merkle-trie/), [zero-knowledge documentation](https://ethereum.org/zero-knowledge-proofs/), and the [original data-availability paper](https://arxiv.org/abs/1809.09044). The rollup entries follow the Ethereum-style terminology explained and sourced in the rollup guide.

## Machine learning and AI security

| Term | Meaning in this wiki | Worked example |
| --- | --- | --- |
| **Gradient** | A vector of partial derivatives of a loss with respect to model parameters. Its value depends on the parameters and examples used. | [Neural networks and gradient descent](https://github.com/onConsensus/website/wiki/Neural-Networks-and-Gradient-Descent) |
| **Secure aggregation** | A protocol allowing a coordinator to recover an aggregate under stated participant, dropout, and collusion assumptions. The aggregate itself still reveals information. | [Federated learning and secure aggregation](https://github.com/onConsensus/website/wiki/Federated-Learning-and-Secure-Aggregation) |
| **Privacy unit** | The contribution whose addition or removal defines neighboring datasets for a privacy claim. One trip and one rider can represent different units. | [Differentially private deep learning](https://github.com/onConsensus/website/wiki/Differentially-Private-Deep-Learning) |
| **Quantization** | Encoding model values at a chosen finite precision. Verify the encoded network against an appropriate reference when using encrypted inference or a proof circuit. | [Neural network inference on encrypted data](https://github.com/onConsensus/website/wiki/Neural-Network-Inference-on-Encrypted-Data) |
| **All-reduce** | A collective that reduces arrays across a participant group and returns the result to each participant. A sum of worker means and a sum of per-example gradients can represent different objectives. | [Distributed training and AllReduce](https://github.com/onConsensus/website/wiki/Distributed-Training-and-AllReduce) |
| **Robust aggregation** | An update rule designed to preserve a statistical property of a training step under a specified fault model. It requires assumptions about the gradients produced by honest workers. | [Byzantine-robust learning](https://github.com/onConsensus/website/wiki/Byzantine-Robust-Learning) |
| **Model provenance** | Evidence connecting identified model artifacts to inputs, transformations, evaluations, and authorised releases. | [Model provenance and supply-chain integrity](https://github.com/onConsensus/website/wiki/Model-Provenance-and-Supply-Chain-Integrity) |
| **Remote attestation** | A procedure in which a verifier appraises evidence about an environment and a relying party decides what to permit based on the resulting claims. | [Confidential computing and attested inference](https://github.com/onConsensus/website/wiki/Confidential-Computing-and-Attested-Inference) |
| **Precision and recall** | Precision is the fraction of positive predictions that are truly positive. Recall is the fraction of all actual positives that were detected. Both require a stated unit of analysis. | [Evaluating machine learning for intrusion detection](https://github.com/onConsensus/website/wiki/Evaluating-Machine-Learning-for-Intrusion-Detection) |
| **Dataset shift** | A change between the observed or underlying distributions of two populations. Establishing an effect on prediction quality requires additional evidence. | [Security monitoring for model drift](https://github.com/onConsensus/website/wiki/Security-Monitoring-for-Model-Drift) |
| **Retrieval-augmented generation** | Generation conditioned on retrieved passages. In a service handling protected documents, the system must authorise the source material used for the current request. | [Retrieval-augmented generation and access control](https://github.com/onConsensus/website/wiki/Retrieval-Augmented-Generation-and-Access-Control) |

## Private computation, prediction evidence, and recovery

| Term | Meaning in this wiki | Worked example and sources |
| --- | --- | --- |
| **Oblivious transfer** | A selection protocol protecting the receiver's choice and the sender's unselected messages under a specified security definition. | [Guide](https://github.com/onConsensus/website/wiki/Oblivious-Transfer-and-Garbled-Circuits) |
| **Private information retrieval** | Retrieval that hides the requested database index under stated computational or noncollusion assumptions. | [Guide](https://github.com/onConsensus/website/wiki/Private-Information-Retrieval) |
| **Verifiable delay function** | A function with an intended sequential evaluation cost, a unique output, and efficient verification under specified assumptions. | [Guide](https://github.com/onConsensus/website/wiki/Verifiable-Delay-Functions) |
| **Key encapsulation** | Establishment of a shared secret through an encapsulation key, a transmitted ciphertext, and private decapsulation. | [Guide](https://github.com/onConsensus/website/wiki/Key-Establishment-and-ML-KEM) |
| **Aggregate signature** | A combined signature from independent signing keys, verified using the corresponding keys and messages. | [Guide](https://github.com/onConsensus/website/wiki/BLS-Aggregate-Signatures) |
| **Calibration** | Agreement between predicted probabilities and outcome frequencies for a defined population and event. | [Guide](https://github.com/onConsensus/website/wiki/Calibration-of-Security-Models) |
| **Marginal conformal coverage** | A prediction-set coverage probability averaged over calibration data and the next example under the required exchangeability assumptions. | [Guide](https://github.com/onConsensus/website/wiki/Conformal-Prediction-and-Abstention) |
| **Attention** | A learned weighting of value representations based on query–key compatibility; the weights are internal model quantities. | [Guide](https://github.com/onConsensus/website/wiki/Attention-and-Transformers-for-Log-Analysis) |
| **Label provenance** | A record of how an outcome label was assigned, using which evidence, version, and observation cutoff. | [Guide](https://github.com/onConsensus/website/wiki/Data-Curation-and-Label-Quality-for-Security-Research) |
| **Machine unlearning** | Changing a trained model after removing specified training information, evaluated against an explicit retraining reference or removal guarantee. | [Guide](https://github.com/onConsensus/website/wiki/Machine-Unlearning-and-Deletion-Evidence) |
| **Cross-shard atomic commitment** | A protocol establishing one commit-or-abort outcome across all required transaction participants under its failure assumptions. | [Guide](https://github.com/onConsensus/website/wiki/Atomic-Cross-Shard-Transactions) |
| **Deterministic replay** | Rebuilding state from a defined initial state, ordered events, and fixed interpretation without silently substituting new external inputs. | [Guide](https://github.com/onConsensus/website/wiki/Deterministic-Replay-and-Event-Sourcing) |

## Secure interfaces, coordination, and learning methods

| Term | Meaning in this wiki | Worked example and sources |
| --- | --- | --- |
| **Authenticated encryption with associated data** | Encryption that protects message confidentiality and detects changes to the message and explicitly supplied context under a shared key. | [Guide](https://github.com/onConsensus/website/wiki/Authenticated-Encryption-and-Nonce-Management) |
| **Augmented PAKE** | A password-authenticated key-exchange design in which a service stores a password-derived record and the security model addresses compromise of that record. | [Guide](https://github.com/onConsensus/website/wiki/Password-Authenticated-Key-Exchange-and-OPAQUE) |
| **Blind signature** | A signature obtained through an issuance protocol that hides the client's final message from the signer under its blindness definition. | [Guide](https://github.com/onConsensus/website/wiki/Blind-Signatures-and-Privacy-Pass) |
| **Reliable broadcast** | Delivery of one sender's contribution with validity, agreement, and conditional totality under a stated fault model; separate instances need not share an order. | [Guide](https://github.com/onConsensus/website/wiki/Reliable-Broadcast-and-Byzantine-Dissemination) |
| **Wait-for graph** | A representation of blocked processes and their dependencies, interpreted with the actual AND, OR, or mixed waiting conditions. | [Guide](https://github.com/onConsensus/website/wiki/Distributed-Deadlocks-and-Wait-For-Graphs) |
| **Escrow rights** | Allocated authority to perform bounded numeric updates locally while preserving the global constraint under the allocation and ownership rules. | [Guide](https://github.com/onConsensus/website/wiki/Escrow-Transactions-and-Bounded-Counters) |
| **Neighborhood aggregation** | Combining representations from a graph node's selected neighbors to form information used in its next representation update. | [Guide](https://github.com/onConsensus/website/wiki/Graph-Neural-Networks-for-Security-Analysis) |
| **Contrastive objective** | A learning objective that distinguishes declared positive relationships from sampled alternatives; its labels describe that training task. | [Guide](https://github.com/onConsensus/website/wiki/Contrastive-Learning-for-Security-Telemetry) |
| **Private teacher ensemble** | Teachers whose private-data influence reaches a student through a specified, accounted release mechanism rather than unrestricted access to their records. | [Guide](https://github.com/onConsensus/website/wiki/Knowledge-Distillation-and-Private-Teacher-Ensembles) |
| **Causal estimand** | The precise intervention comparison and population quantity that a causal study aims to estimate. | [Guide](https://github.com/onConsensus/website/wiki/Causal-Inference-for-Security-Experiments) |
| **Sequential error control** | An error guarantee that covers the analysis times and stopping behavior permitted by a specified statistical procedure. | [Guide](https://github.com/onConsensus/website/wiki/Sequential-Testing-and-Alert-Evaluation) |
| **Acquisition policy** | The rule selecting which eligible examples receive labels for learning, distinct from the sampling policy used to audit performance. | [Guide](https://github.com/onConsensus/website/wiki/Active-Learning-and-Human-Review) |

## Governance, authority, and accountability

| Term | Meaning in this wiki | Worked example and sources |
| --- | --- | --- |
| **Governance constitution** | A documented allocation of decision rights, review powers, and rules for changing those rights. | [Guide](https://github.com/onConsensus/website/wiki/Governance-Models-and-Constitutions) |
| **Decision record** | A versioned account of what was authorized, by whom, under which rule, using which evidence, and with which conditions. | [Guide](https://github.com/onConsensus/website/wiki/Proposal-Lifecycles-and-Decision-Records) |
| **Voting delegation** | Assignment of voting authority under explicit scope, timing, and forwarding rules; it need not transfer asset ownership. | [Guide](https://github.com/onConsensus/website/wiki/Token-Voting-and-Delegation) |
| **Governance quorum** | A required amount of qualifying participation, distinct from the rule deciding whether support is sufficient. | [Guide](https://github.com/onConsensus/website/wiki/Quorum-Rules-and-Voting-Power) |
| **Quadratic funding match** | A subsidy calculated from contributions using a specified square-root aggregation rule, subject to stated identity and budget assumptions. | [Guide](https://github.com/onConsensus/website/wiki/Quadratic-Voting-and-Public-Goods-Funding) |
| **Unpaid commitment** | An approved resource obligation that remains reserved but has not yet been paid or validly released. | [Guide](https://github.com/onConsensus/website/wiki/Treasury-Governance-and-Grant-Accountability) |
| **Governance timelock** | An enforced waiting period on a particular execution path, whose protection depends on permissions, observation, and usable response options. | [Guide](https://github.com/onConsensus/website/wiki/Timelocks-and-Governance-Execution) |
| **Emergency authorization sunset** | The expiry of exceptional authority, which must be distinguished from evidence that normal operation can safely resume. | [Guide](https://github.com/onConsensus/website/wiki/Emergency-Powers-and-Recovery) |
| **Governance capture** | Effective control that redirects a system against its intended process or stakeholders through voting or another source of authority. | [Guide](https://github.com/onConsensus/website/wiki/Governance-Attacks-and-Capture-Resistance) |
| **Fork and exit constraints** | The operational and institutional dependencies that limit what participants can migrate when software or ledger rules diverge. | [Guide](https://github.com/onConsensus/website/wiki/Forks-Exit-and-Dispute-Resolution) |
| **Model approval scope** | The specific artifact bundle, application behavior, population, and conditions covered by a deployment decision. | [Guide](https://github.com/onConsensus/website/wiki/AI-Governance-and-Model-Approval) |
| **Effective number of voting shares** | The reciprocal of a squared-share concentration sum for a declared distribution; it is not a count of independent people or a safety threshold. | [Guide](https://github.com/onConsensus/website/wiki/Measuring-Governance-Health) |

## Voting methods and election evidence

| Term | Meaning in this wiki | Guide |
| --- | --- | --- |
| **Condorcet winner** | An option that defeats every other option in a direct pairwise vote. | [Ranked ballots and Condorcet cycles](https://github.com/onConsensus/website/wiki/Ranked-Ballots-and-Condorcet-Cycles) |
| **Proportional approval voting** | A rule selecting the fixed-size committee with the largest total harmonic score across approval ballots. | [Approval voting and proportional committees](https://github.com/onConsensus/website/wiki/Approval-Voting-and-Proportional-Committees) |
| **Sortition** | Selection by lot from a defined pool, sometimes subject to composition requirements. | [Sortition and citizens’ assemblies](https://github.com/onConsensus/website/wiki/Sortition-and-Citizens-Assemblies) |
| **Method of Equal Shares** | A budgeting rule that assigns voters equal initial balances and charges supporters of each selected project according to its cost, their balances, and the declared utility model. | [Participatory budgeting and Equal Shares](https://github.com/onConsensus/website/wiki/Participatory-Budgeting-and-Equal-Shares) |
| **Recorded as cast** | A voter can check that the published election record includes their cast ballot in the proper state. | [End-to-end verifiable voting](https://github.com/onConsensus/website/wiki/End-to-End-Verifiable-Voting) |
| **Risk limit** | An upper bound on the probability that the audit leaves a wrong reported outcome standing, given a trustworthy ballot record and the specified audit procedure. | [Risk-limiting audits](https://github.com/onConsensus/website/wiki/Risk-Limiting-Audits) |
| **Scoped nullifier** | A public value derived from a credential secret and a scope that lets a verifier recognize repeated use within that scope. | [Anonymous membership and scoped nullifiers](https://github.com/onConsensus/website/wiki/Anonymous-Membership-and-Scoped-Nullifiers) |
| **Possible winner under tiebreaking** | A candidate who can win under at least one sequence of tie resolutions permitted by the counting rule. | [Voting rule experiment lab](https://github.com/onConsensus/website/wiki/Voting-Rule-Experiment-Lab) |

## Release verification and witness policies

| Term | Meaning | Guide |
| --- | --- | --- |
| Trusted root metadata | The updater's starting record of accepted public keys, roles, and signature thresholds. | [Secure software updates with TUF](https://github.com/onConsensus/website/wiki/Secure-Software-Updates-with-TUF) |
| in-toto layout | A project owner's signed description of the authorized steps, participants, and rules for how artifacts pass between steps. | [Build authorization with in-toto](https://github.com/onConsensus/website/wiki/Build-Authorization-with-in-toto) |
| Independent rebuilder | A separately administered party that builds from specified inputs and compares the result with the distributed artifact. | [Reproducible builds and independent rebuilders](https://github.com/onConsensus/website/wiki/Reproducible-Builds-and-Independent-Rebuilders) |
| Content descriptor | A reference that identifies the bytes of a component using a digest, size, and media type. | [Content-addressed model bundles](https://github.com/onConsensus/website/wiki/Content-Addressed-Model-Bundles) |
| Key transparency | A way to check a provider’s published account-to-key bindings and scrutinize their changes over time. | [Key transparency and CONIKS](https://github.com/onConsensus/website/wiki/Key-Transparency-and-CONIKS) |
| Witness checkpoint | A checkpoint a witness has authenticated and retained so it can check whether a later checkpoint extends that history. | [Witness cosigning and collective authority](https://github.com/onConsensus/website/wiki/Witness-Cosigning-and-Collective-Authority) |
| Failure domain | A set of keys or services that can fail together, for example because one organization controls their recovery. | [Release witness quorum experiment](https://github.com/onConsensus/website/wiki/Release-Witness-Quorum-Experiment) |

## Terms that should trigger a follow-up question

When someone says **“secure,”** ask against which adversary. For **“decentralized,”** ask about voting power, operators, clients, infrastructure, and upgrade control separately. For **“fast,”** ask what workload and which completion boundary were measured. For **“trustless,”** ask what assumptions remain. These questions turn broad labels into claims that can be evaluated.

[Learning paths](https://github.com/onConsensus/website/wiki/Learning-Paths) · [Research library](https://github.com/onConsensus/website/wiki/Research-Library) · [Home](https://github.com/onConsensus/website/wiki/Home)

