This is an annotated library of **110 primary sources** including original papers, protocol specifications, standards, and first-party engineering accounts. Read it alongside the wiki explanations, then return to the original model before making a technical claim. Entries 27–58 accompany the guides, case studies, and exercises. Entries 59–76 cover coordination, recovery, message ordering, and validator participation. Entries 77–95 accompany the guides to cryptographic proofs, additional consensus algorithms, data availability, and changing membership. Entries 96–110 cover private computation, randomized agreement, registers, sessions, and transaction ordering. The original PBFT paper is entry 10.

**Suggested order:** [Learning paths](https://github.com/onConsensus/website/wiki/Learning-Paths). A paper's publication year, an implementation's version, and a living document's retrieval date answer different questions. The original living documents were checked on **3 December 2026**. Later entries give their own review dates where applicable.

## How to read a research result

For each source, write down its participants, failure model, timing assumptions, definition of safety, progress conditions, and evaluation method. Mark the difference between a theorem, a simulation, a prototype measurement, and a deployed property. A result proved for one model does not automatically apply to a system with different membership, networking, storage, or cryptographic assumptions.

Use the “caution” column as a prompt for your own questions, not a dismissal of the source. Formal papers deliberately restrict their models so that conclusions can be checked.

## Foundations and replicated services

| Source | What to read it for | Prerequisite and caution |
| --- | --- | --- |
| **1. [Implementing Fault-Tolerant Services Using the State Machine Approach: A Tutorial](https://www.cs.cornell.edu/fbs/publications/SMSurvey.pdf)** — Fred B. Schneider, 1990. | The connection between ordered requests and replicated service behavior. | Start with deterministic programs. Replication alone does not resolve nondeterministic application effects. |
| **2. [Impossibility of Distributed Consensus with One Faulty Process](https://groups.csail.mit.edu/tds/papers/Lynch/MIT-LCS-TR-282.pdf)** — Michael J. Fischer, Nancy A. Lynch, Michael S. Paterson; linked technical report 1982, journal result 1985. | Why deterministic termination cannot be guaranteed in the stated asynchronous crash model. | Know safety versus liveness. Do not read the result as “practical consensus is impossible.” |
| **3. [Consensus in the Presence of Partial Synchrony](https://courses.csail.mit.edu/6.897/fall04/papers/Dwork/consensus-in-ps.pdf)** — Cynthia Dwork, Nancy Lynch, Larry Stockmeyer, 1988. | Timing models between strict synchrony and full asynchrony. | Read after FLP. Eventual timing assumptions are proof conditions, not promises about every network. |
| **4. [The Byzantine Generals Problem](https://lamport.azurewebsites.net/pubs/byz.pdf)** — Leslie Lamport, Robert Shostak, Marshall Pease, 1982. | Agreement with arbitrary faults and the importance of authentication assumptions. | Know quorums. Distinguish the paper's oral-message and signed-message settings before repeating fault thresholds. |
| **5. [The Part-Time Parliament](https://lamport.azurewebsites.net/pubs/lamport-paxos.pdf)** — Leslie Lamport, 1998. | The original Paxos presentation and the reasoning behind preserving decisions. | Read the simpler presentation first if needed. Historical terminology requires careful mapping to implementation roles. |
| **6. [Paxos Made Simple](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf)** — Leslie Lamport, 2001. | The concise safety argument for choosing a single value. | Understand majority intersection. A production replicated log needs more machinery than one consensus instance. |
| **7. [In Search of an Understandable Consensus Algorithm](https://raft.github.io/raft.pdf)** — Diego Ongaro and John Ousterhout, 2014, extended version. | Leader election, log replication, and Raft's safety constraints. | Start with [Raft](https://github.com/onConsensus/website/wiki/Raft). The paper is not a complete deployment manual. |
| **8. [Paxos Made Live: An Engineering Perspective](https://research.google.com/archive/paxos_made_live.pdf)** — Tushar D. Chandra, Robert Griesemer, Joshua Redstone, 2007. | The gap between an algorithm and a reliable service. | Read after Paxos. This is a particular engineering account, not universal performance evidence. |
| **9. [Flexible Paxos: Quorum Intersection Revisited](https://arxiv.org/abs/1608.06696)** — Heidi Howard, Dahlia Malkhi, Alexander Spiegelman, 2016. | How phase-specific quorum intersection changes the design space. | Understand both Paxos phases. Smaller quorums shift availability tradeoffs; they do not remove intersection requirements. |

## Byzantine consensus and public blockchains

| Source | What to read it for | Prerequisite and caution |
| --- | --- | --- |
| **10. [Practical Byzantine Fault Tolerance](https://www.usenix.org/conference/osdi-99/presentation/practical-byzantine-fault-tolerance)** — Miguel Castro and Barbara Liskov, 1999. | A practical replicated-service protocol tolerating Byzantine behavior. | Know authenticated messages and fault thresholds. Separate the protocol's model from its historical benchmark environment. |
| **11. [HotStuff: BFT Consensus in the Lens of Blockchain](https://arxiv.org/abs/1803.05069)** — Maofan Yin, Dahlia Malkhi, Michael K. Reiter, Guy Golan Gueta, Ittai Abraham; 2018 preprint, PODC 2019. | Leader-based BFT, responsiveness, and communication structure. | Read after PBFT. Basic and chained variants require precise commit-rule distinctions. |
| **12. [CometBFT consensus specification](https://github.com/cometbft/cometbft/blob/main/spec/consensus/consensus.md)** — CometBFT contributors; living specification. | A concrete proposer/prevote/precommit protocol and locking rules. | Know weighted voting. Pin a release or commit before making an implementation claim. |
| **13. [Bitcoin: A Peer-to-Peer Electronic Cash System](https://bitcoin.org/bitcoin.pdf)** — Satoshi Nakamoto, 2008. | The original combination of transactions, proof of work, and chain selection. | Start with hashes and signatures. Historical design exposition is not a complete current Bitcoin specification. |
| **14. [The Bitcoin Backbone Protocol: Analysis and Applications](https://eprint.iacr.org/2014/765)** — Juan Garay, Aggelos Kiayias, Nikos Leonardos; EUROCRYPT 2015, revised ePrint. | Common prefix, chain growth, and chain quality in a formal model. | Know probability. Carry network and adversary assumptions into every claim derived from the theorem. |
| **15. [Casper the Friendly Finality Gadget](https://arxiv.org/abs/1710.09437)** — Vitalik Buterin and Virgil Griffith, 2017. | Stake-weighted checkpoint finality and accountable safety. | Understand quorum intersection. This paper does not describe all proof-of-stake protocols or all deployed Ethereum rules. |
| **16. [Combining GHOST and Casper](https://arxiv.org/abs/2003.03052)** — Vitalik Buterin, Diego Hernandez, Thor Kamphefner, Khiem Pham, Zhi Qiao, Danny Ryan, Juhyeok Sin, Ying Wang, Yan X. Zhang, 2020. | How fork choice and finality combine in Gasper's model. | Read after Casper. An idealized analysis and an evolving production specification are distinct artifacts. |

## Cryptographic evidence

| Source | What to read it for | Prerequisite and caution |
| --- | --- | --- |
| **17. [Secure Hash Standard, FIPS 180-4](https://doi.org/10.6028/NIST.FIPS.180-4)** — NIST, 2015 edition. | Precise definitions of standardized hash algorithms. | Know bytes and bit operations. A hash establishes neither message authorship nor semantic truth. |
| **18. [Digital Signature Standard, FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final)** — NIST, 2023. | Standardized signature generation and verification. | Know public/private keys. Consult errata and algorithm-specific assumptions; key custody remains separate. |
| **19. [Certificate Transparency Version 2.0, RFC 9162](https://www.rfc-editor.org/rfc/rfc9162.html)** — Ben Laurie, Eran Messeri, Rob Stradling, 2021. | A concrete Merkle-tree construction and inclusion/consistency proofs. | Know hashing. This experimental protocol concerns certificate logs; it is not a blockchain consensus algorithm. |
| **20. [The Knowledge Complexity of Interactive Proof Systems](https://doi.org/10.1137/0218012)** — Shafi Goldwasser, Silvio Micali, Charles Rackoff, 1989. | The formal foundations of zero knowledge. | Some complexity theory helps. Simulation-based privacy definitions need careful reading, not an informal “reveals nothing” slogan. |
| **21. [On the Size of Pairing-based Non-interactive Arguments](https://eprint.iacr.org/2016/260)** — Jens Groth, 2016. | The construction commonly called Groth16. | Know arithmetic circuits and pairings. Preprocessing and setup assumptions are part of the security claim. |
| **22. [PLONK: Permutations over Lagrange-bases for Oecumenical Noninteractive arguments of Knowledge](https://eprint.iacr.org/2019/953)** — Ariel Gabizon, Zachary J. Williamson, Oana Ciobotaru, 2019. | Universal, updatable setup and permutation-based circuit checks. | Polynomial arithmetic helps. Record the revision; PLONK variants need their own assumptions and measurements. |

## Availability, scaling, and governance

| Source | What to read it for | Prerequisite and caution |
| --- | --- | --- |
| **23. [Fraud and Data Availability Proofs: Maximising Light Client Security and Scaling Blockchains with Dishonest Majorities](https://arxiv.org/abs/1809.09044)** — Mustafa Al-Bassam, Alberto Sonnino, Vitalik Buterin; 2018, revised 2019. | Fraud proofs and probabilistic data-availability checking for light clients. | Know Merkle proofs and probability. Sampling guarantees depend on the paper's networking and data-dissemination assumptions. |
| **24. [EIP-4844: Shard Blob Transactions](https://eips.ethereum.org/EIPS/eip-4844)** — Vitalik Buterin and coauthors, created 2022. | Ethereum's original blob-transaction design and separation of commitments from execution-accessible data. | Know rollups. Original capacity constants are not a promise about later upgrades; availability is not permanent archival storage. |
| **25. [EIP-1: EIP Purpose and Guidelines](https://eips.ethereum.org/EIPS/eip-1)** — Martin Becze, Hudson Jameson, and contributors; created 2015, living document. | How Ethereum proposals are specified, reviewed, and documented. | No protocol mathematics required. Proposal status does not by itself establish deployment on a particular network. |
| **26. [BIP-3: Updated BIP Process](https://github.com/bitcoin/bips/blob/master/bip-0003.md)** — Murch; assigned 2025, living process. | Bitcoin's updated proposal-publication process and status meanings. | Read the status definitions. Publication is not automatic adoption; this process replaced BIP-2. |

## Consistency, transactions, and time

Start with [Consistency and CAP](https://github.com/onConsensus/website/wiki/Consistency-and-CAP), [Transaction commit and consensus](https://github.com/onConsensus/website/wiki/Transaction-Commit-and-Consensus), and [Time, clocks, and failure detectors](https://github.com/onConsensus/website/wiki/Time-Clocks-and-Failure-Detectors).

| Source | What to read it for | Prerequisite and caution |
| --- | --- | --- |
| **27. [Linearizability: A Correctness Condition for Concurrent Objects](https://www.cs.columbia.edu/~wing/publications/HerlihyWing90.pdf)** — Maurice Herlihy and Jeannette Wing, 1990. | Operation histories and real-time precedence. | Know sequential specifications. Separate object operations from multi-operation transactions. |
| **28. [Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services](https://cs.nyu.edu/~apanda/classes/sp25/papers/gilbert02brewers.pdf)** — Seth Gilbert and Nancy Lynch, 2002. | The formal CAP impossibility. | Know linearizability. Formal availability is not an uptime percentage. |
| **29. [Perspectives on the CAP Theorem](https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer2.pdf)** — Seth Gilbert and Nancy Lynch, 2012. | CAP's scope and service assumptions. | Read the original proof first; this is a later perspective. |
| **30. [Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html)** — PostgreSQL Global Development Group; version 18 documentation. | Isolation levels and serialization anomalies. | Know transactions. Semantics and retry requirements are implementation-specific. |
| **31. [Consensus on Transaction Commit](https://arxiv.org/pdf/cs/0408036)** — Jim Gray and Leslie Lamport; 2004 manuscript, journal 2006. | Paxos Commit and participant outcomes. | Know Paxos and two-phase commit. Preserve the progress assumptions. |
| **32. [Nonblocking Commit Protocols](https://www.cs.purdue.edu/homes/bb/cs542-23Fall/readings/reliability/Nonblock-Skeen-81.pdf)** — Dale Skeen, 1981. | Commit blocking and recovery. | Know atomic commit. Reliable communication and failure detection are explicit assumptions. |
| **33. [Spanner: Google's Globally-Distributed Database](https://www.usenix.org/system/files/conference/osdi12/osdi12-final-16.pdf)** — James Corbett and coauthors, OSDI 2012. | Replication, transactions, and clock uncertainty. | Know Paxos and two-phase commit. This describes the 2012 architecture. |
| **34. [Time, Clocks, and the Ordering of Events in a Distributed System](https://lamport.azurewebsites.net/pubs/time-clocks.pdf)** — Leslie Lamport, 1978. | Causality and logical clocks. | Know message events. Timestamp order does not imply causal dependence. |
| **35. [Virtual Time and Global States of Distributed Systems](https://vs.inf.ethz.ch/publ/papers/VirtTimeGlobStates.pdf)** — Friedemann Mattern, 1989 proceedings. | Vector clocks and causal partial orders. | Know Lamport clocks. State the participants and clock convention. |
| **36. [Timestamps in Message-Passing Systems That Preserve the Partial Ordering](https://www.cs.uky.edu/~manivann/cs570/Fidge.pdf)** — Colin Fidge, 1988. | Timestamp arrays preserving causal information. | Know message causality. Compare algorithm conventions before combining examples. |
| **37. [Unreliable Failure Detectors for Reliable Distributed Systems](https://www.dsc.ufcg.edu.br/~fubica/papers/FD/CT1996.pdf)** — Tushar Chandra and Sam Toueg, 1996. | Completeness, accuracy, and consensus. | Know asynchronous crash models. Eventual weak accuracy protects at least one correct process. |

## Additional replication and DAG protocols

Read with [Viewstamped Replication and Zab](https://github.com/onConsensus/website/wiki/Viewstamped-Replication-and-Zab), [Tendermint and CometBFT](https://github.com/onConsensus/website/wiki/Tendermint-and-CometBFT), and [DAG-based consensus](https://github.com/onConsensus/website/wiki/DAG-Based-Consensus).

| Source | What to read it for | Prerequisite and caution |
| --- | --- | --- |
| **38. [Viewstamped Replication Revisited](https://dspace.mit.edu/entities/publication/80846d94-fcd3-40e6-87fb-8d91fe99a5d1)** — Barbara Liskov and James Cowling, 2012. | Primary changes and preserved histories. | Know crash quorums. Read the diskless-recovery correction in entry 40. |
| **39. [Zab: High-performance broadcast for primary-backup systems](https://www.cs.cornell.edu/courses/cs6452/2012sp/papers/zab-ieee.pdf)** — Flavio Junqueira, Benjamin Reed, Marco Serafini, 2011. | Primary-order broadcast and dependent updates. | Know crash recovery. Distinguish Zab from ZooKeeper's complete API. |
| **40. [Recovering Shared Objects Without Stable Storage](https://doi.org/10.4230/LIPIcs.DISC.2017.36)** — Ellis Michael, Dan Ports, Naveen Sharma, Adriana Szekeres, 2017. | Recovery flaws caused by overlapping failures. | Know quorum promises. Findings concern specific published recovery mechanisms. |
| **41. [The latest gossip on BFT consensus](https://arxiv.org/abs/1807.04938)** — Ethan Buchman, Jae Kwon, Zarko Milosevic; 2018, revised 2019. | Tendermint votes, locks, and termination. | Know weighted BFT. Preserve its gossip and timing assumptions. |
| **42. [CometBFT ABCI basic concepts](https://github.com/cometbft/cometbft/blob/main/spec/abci/abci%2B%2B_basic_concepts.md)** — CometBFT contributors; living specification. | Proposal processing, execution, and persistence. | Know replicated applications. Match the interface to the deployed release. |
| **43. [Narwhal and Tusk: A DAG-based Mempool and Efficient BFT Consensus](https://arxiv.org/abs/2105.11827)** — George Danezis and coauthors; 2021 preprint, EuroSys 2022. | Separating dissemination from ordering. | Know certificates. Narwhal alone does not establish total order. |
| **44. [All You Need is DAG](https://arxiv.org/abs/2102.08325)** — Idit Keidar and coauthors, PODC 2021. | DAG-Rider and asynchronous atomic broadcast. | Know reliable broadcast. Include shared-randomness requirements. |
| **45. [Bullshark: DAG BFT Protocols Made Practical](https://arxiv.org/abs/2201.05677)** — Alexander Spiegelman and coauthors, CCS 2022. | Asynchronous ordering and a timely-network fast path. | Know DAG histories. Separate its variants and fairness qualifications. |
| **46. [Bullshark: The Partially Synchronous Version](https://arxiv.org/abs/2209.05633)** — Alexander Spiegelman and coauthors, 2022. | Anchors, support, and deterministic ordering. | Know quorum intersection. Its liveness requires eventual synchrony. |

## Implementation, security, and verification

Use [State-machine replication in practice](https://github.com/onConsensus/website/wiki/State-Machine-Replication-in-Practice), [Consensus security and threat models](https://github.com/onConsensus/website/wiki/Consensus-Security-and-Threat-Models), and [Formal verification and model checking](https://github.com/onConsensus/website/wiki/Formal-Verification-and-Model-Checking) as companion guides.

| Source | What to read it for | Prerequisite and caution |
| --- | --- | --- |
| **47. [Consensus: Bridging Theory and Practice](https://ongardie.net/var/blurbs/pubs/dissertation.pdf)** — Diego Ongaro, 2014. | Raft integration, client sessions, and snapshots. | Know Raft. Chapters 2, 5, and 6 connect the mechanism to service behavior. |
| **48. [etcd-io/raft integration documentation](https://github.com/etcd-io/raft)** — etcd-io/raft maintainers; living documentation. | Storage, messages, and the `Ready` contract. | Know Raft. Pin a version before implementing the integration. |
| **49. [Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)** — Malcolm Featonby, Amazon Builders' Library. | Request identities and ambiguous outcomes. | Know retries. Retention and changed parameters belong in the contract. |
| **50. [The Sybil Attack](https://www.microsoft.com/en-us/research/wp-content/uploads/2002/01/IPTPS2002.pdf)** — John Douceur, 2002. | Identities versus independent participants. | Know public keys. Carry the formal model into its conclusions. |
| **51. [Eclipse Attacks on Bitcoin's Peer-to-Peer Network](https://www.usenix.org/conference/usenixsecurity15/technical-sessions/presentation/heilman)** — Ethan Heilman and coauthors, 2015. | Adversarial control of a node's network view. | Know Bitcoin networking. Historical results are not current-release vulnerability claims. |
| **52. [Majority Is Not Enough: Bitcoin Mining Is Vulnerable](https://www.cs.cornell.edu/~ie53/publications/btcProcFC.pdf)** — Ittay Eyal and Emin Gün Sirer, 2014. | Strategic mining and incentive assumptions. | Know probability. Profitability thresholds depend on the model. |
| **53. [Specifying Systems](https://lamport.azurewebsites.net/tla/book.html)** — Leslie Lamport, 2002. | TLA+ specifications, fairness, and model checking. | Know logic. Distinguish a model from its implementation. |
| **54. [Verdi: A Framework for Implementing and Formally Verifying Distributed Systems](https://homes.cs.washington.edu/~mernst/pubs/verify-distsystem-pldi2015.pdf)** — James Wilcox and coauthors, PLDI 2015. | Verified implementations and explicit network semantics. | Know proof assistants. The 2015 framework supports safety, not liveness. |
| **55. [IronFleet: Proving Practical Distributed Systems Correct](https://www.microsoft.com/en-us/research/wp-content/uploads/2015/10/ironfleet.pdf)** — Chris Hawblitzel and coauthors, SOSP 2015. | Refinement and implementation proofs. | Know invariants. Safety and liveness retain explicit trusted-platform and progress assumptions. |

## System case studies

Read these alongside [Consensus case studies](https://github.com/onConsensus/website/wiki/Consensus-Case-Studies); Spanner is listed in entry 33.

| Source | What to read it for | Prerequisite and caution |
| --- | --- | --- |
| **56. [etcd API guarantees](https://etcd.io/docs/v3.6/learning/api_guarantees/)** — etcd project; version 3.6. | KV, read, and watch contracts. | Know linearizability. Check the selected operation and mode. |
| **57. [ZooKeeper: Wait-free coordination for Internet-scale systems](https://www.usenix.org/legacy/event/atc10/tech/full_papers/Hunt.pdf)** — Patrick Hunt, Mahadev Konar, Flavio Junqueira, Benjamin Reed, 2010. | A coordination API built over ordered updates. | Know Zab. Local reads and client ordering need separate attention. |
| **58. [FoundationDB: A Distributed Unbundled Transactional Key Value Store](https://www.foundationdb.org/files/fdb-paper.pdf)** — Jingyu Zhou and coauthors, SIGMOD 2021. | Transaction roles, recovery, and deterministic simulation. | Know transactions. Follow each subsystem's replication contract separately. |

## Coordination, placement, and recovery

| Source | What to read it for | Prerequisite and caution |
| --- | --- | --- |
| **59. [Conflict-free Replicated Data Types](https://perso.lip6.fr/Marc.Shapiro/papers/2011/CRDTs_SSS-2011.pdf)** — Marc Shapiro and coauthors, SSS 2011. | Conditions that make independently updated replicas converge. | Trace the grow-only counter. Give each component a single writer. |
| **60. [Coordination Avoidance in Database Systems](https://www.vldb.org/pvldb/vol8/p185-bailis.pdf)** — Peter Bailis and coauthors, PVLDB, 2014. | Invariant confluence for transactions and a merge operator. | Try two locally valid reservations for one seat. Check whether their merge preserves the promise. |
| **61. [Consistent Hashing and Random Trees](https://people.csail.mit.edu/karger/Papers/web.pdf)** — David Karger and coauthors, STOC 1997. | How cache assignments change as the set of caches changes. | Trace a new token on a ring before adding replication or handoff rules. |
| **62. [Dynamo: Amazon’s Highly Available Key-value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)** — Giuseppe DeCandia and coauthors, SOSP 2007. | Preference lists, object versioning, and hinted handoff. | Distinguish the paper’s Dynamo system from later services with similar names. |
| **63. [Distributed Snapshots: Determining Global States of Distributed Systems](https://lamport.azurewebsites.net/pubs/chandy.pdf)** — K. Mani Chandy and Leslie Lamport, ACM TOCS, 1985. | Recording process and channel states during a computation. | A send may fall inside a consistent cut while the matching receive falls outside it. Account for the message. |
| **64. [Lightweight Asynchronous Snapshots for Distributed Dataflows](https://arxiv.org/abs/1506.08603)** — Paris Carbone and coauthors, 2015. | How stream-processing barriers align local checkpoints. | First trace an acyclic dataflow. Feedback edges require additional handling. |
| **65. [Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency](https://web.stanford.edu/class/cs240/readings/leases.pdf)** — Cary G. Gray and David R. Cheriton, SOSP 1989. | Time-limited rights and their effect on cache consistency. | Write down the clock-drift assumption and what the server must remember or wait for after recovery. |
| **66. [The Chubby lock service for loosely-coupled distributed systems](https://research.google/pubs/the-chubby-lock-service-for-loosely-coupled-distributed-systems/)** — Mike Burrows, OSDI 2006. | Sequencers and lock generations at an external resource. | Follow a delayed request all the way to the recipient that validates it. |

## Message ordering, validator trust, and selection

| Source | What to read it for | Prerequisite and caution |
| --- | --- | --- |
| **67. [Lightweight Causal and Atomic Group Multicast](https://ntrs.nasa.gov/citations/19910009352)** — Kenneth Birman, André Schiper, and Pat Stephenson, 1991. | Group multicast in ISIS and the ordering guarantees of CBCAST and ABCAST. | Draw two concurrent sends and specify the destination group. Read alongside Chandra and Toueg in entry 37. |
| **68. [There Is More Consensus in Egalitarian Parliaments](https://www.cs.cmu.edu/~dga/papers/epaxos-sosp2013.pdf)** — Iulian Moraru, David G. Andersen, and Michael Kaminsky, SOSP 2013. | Command dependencies and the fast path in the original EPaxos design. | A committed command may still have dependencies to execute. Read the later recovery analysis alongside the original. |
| **69. [On the correctness of Egalitarian Paxos](https://arxiv.org/abs/1906.10917)** — Pierre Sutra, 2019. | A disagreement over dependencies in an earlier EPaxos specification and implementation. | Identify the version examined before carrying the finding over to another design. |
| **70. [EPaxos Revisited](https://www.usenix.org/conference/nsdi21/presentation/tollman)** — Sarah Tollman, Seo Jin Park, and John Ousterhout, NSDI 2021. | Measurements of commit and execution latency under different workloads. | Check the workload’s contention and the latency endpoint before comparing numbers. |
| **71. [Making Democracy Work: Fixing and Simplifying Egalitarian Paxos](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.OPODIS.2025.22)** — Fedor Ryabinin, Alexey Gotsman, and Pierre Sutra, OPODIS 2025. | Revised recovery and the proof for EPaxos*. | Keep the corrected variant and its assumptions attached to the proof. |
| **72. [The Stellar Consensus Protocol](https://stellar.org/papers/stellar-consensus-protocol.pdf)** — David Mazières, 2015. | Quorum slices, federated voting, nomination, and ballots. | Construct all quorums from each validator’s slices before making an availability claim. |
| **73. [Federated Byzantine Quorum Systems](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.OPODIS.2018.17)** — Álvaro García-Pérez and Alexey Gotsman, OPODIS 2018. | Formal analysis of quorum intersection and intact validators. | Track which participants still have the requisite intersection after failures. |
| **74. [Deconstructing Stellar Consensus](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.OPODIS.2019.5)** — Álvaro García-Pérez and Maria A. Schett, OPODIS 2019. | How federated voting supports the consensus argument. | Check which participants receive each guarantee and which timing conditions the proof needs. |
| **75. [Verifiable Random Functions (VRFs)](https://www.rfc-editor.org/rfc/rfc9381.html)** — Sharon Goldberg and coauthors, RFC 9381, 2023. | What verification establishes for a public key, an input, and a proof. | The protocol using the VRF must define the round, role, and eligible weight. |
| **76. [Algorand: Scaling Byzantine Agreements for Cryptocurrencies](https://people.csail.mit.edu/nickolai/papers/gilad-algorand.pdf)** — Yossi Gilad and coauthors, SOSP 2017. | Private stake-weighted selection and how agreement uses the selected committees. | Recompute the binomial example before interpreting committee size. Use this paper for the 2017 design. |

## Cryptographic protocols and post-quantum signatures

| Source | What to read it for | Prerequisite and caution |
| --- | --- | --- |
| **77. [The Flexible Round-Optimized Schnorr Threshold (FROST) Protocol for Two-Round Schnorr Signatures](https://www.rfc-editor.org/rfc/rfc9591.html)** — Deirdre Connolly, Chelsea Komlo, Ian Goldberg, and Christopher Wood, RFC 9591, 2024. | The two signing rounds and the message and commitments each participant checks. | Compare the information in a signing package with the information disclosed by the completed group signature. |
| **78. [FROST: Flexible Round-Optimized Schnorr Threshold Signatures](https://eprint.iacr.org/2020/852)** — Chelsea Komlo and Ian Goldberg, 2020 preprint. | The design of signing with shares of a common Schnorr key. | Use RFC 9591 for the specified protocol details and ciphersuites. |
| **79. [A Practical Scheme for Non-interactive Verifiable Secret Sharing](https://www.cs.umd.edu/users/gasarch/TOPICS/secretsharing/feldmanVSS.pdf)** — Paul Feldman, FOCS 1987. | Verifying a private share against public coefficient commitments. | Identify the dealer and the common public information required for the check. |
| **80. [Secure Distributed Key Generation for Discrete-Log Based Cryptosystems](https://research.ibm.com/publications/secure-distributed-key-generation-for-discrete-log-based-cryptosystems)** — Rosario Gennaro, Stanisław Jarecki, Hugo Krawczyk, and Tal Rabin, Journal of Cryptology, 2007. | How participants generate a key jointly under an explicit corruption model. | Check the distribution of the output key and the conditions under which honest participants finish. |
| **81. [Efficient Data Structures for Tamper-Evident Logging](https://static.usenix.org/events/sec09/tech/full_papers/crosby.pdf)** — Scott Crosby and Dan Wallach, USENIX Security 2009. | Audit evidence and how observers can compare log histories. | Identify what each reader signed, stored, or obtained from another observer. See RFC 9162 in entry 19. |
| **82. [Constant-Size Commitments to Polynomials and Their Applications](https://iacr.org/archive/asiacrypt2010/6477178/6477178.pdf)** — Aniket Kate, Gregory Zaverucha, and Ian Goldberg, ASIACRYPT 2010. | Committing to a polynomial and opening one evaluation with a constant-size witness. | Trace the quotient polynomial and state the supported degree and setup assumptions. |
| **83. [Scalable, transparent, and post-quantum secure computational integrity](https://eprint.iacr.org/2018/046)** — Eli Ben-Sasson, Iddo Bentov, Yinon Horesh, and Michael Riabzev, 2018 preprint. | Transparent zero-knowledge proofs of computation using execution constraints. | Write down the public inputs and boundary conditions. Compare the setup with Groth16 in entry 21. |
| **84. [Module-Lattice-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/204/final)** — NIST, FIPS 204, 2024. | ML-DSA key generation, signing, verification, and serialized sizes. | Use Table 2 for byte counts and specify the parameter set. The standard page also links errata. |
| **85. [Stateless Hash-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/205/final)** — NIST, FIPS 205, 2024. | SLH-DSA and the size tradeoffs among its named hash-based parameter sets. | Stateless key use still permits a consensus protocol to require durable records of previous votes. |

## Consensus variants and randomized agreement

| Source | What to read it for | Prerequisite and caution |
| --- | --- | --- |
| **86. [Jolteon and Ditto: Network-Adaptive Efficient Consensus with Asynchronous Fallback](https://arxiv.org/abs/2106.10362)** — Rati Gelashvili and coauthors, 2021 preprint. | Two-chain consensus and the view-change design that makes it possible. | Compare the commit rule with the original HotStuff in entry 11. |
| **87. [Scalable and Probabilistic Leaderless BFT Consensus through Metastability](https://arxiv.org/abs/1906.08936)** — Team Rocket and coauthors, 2019 preprint, revised 2020. | Snowflake polling, Snowball preferences, and the original Avalanche transaction graph. | Use Figure 5 when tracing the streak counter. Record which event resets it in your chosen version. |
| **88. [Frosty: Bringing strong liveness guarantees to the Snow family of consensus protocols](https://arxiv.org/abs/2404.14250)** — Aaron Buchwald and coauthors, 2024 preprint. | An additional mechanism for progress in a member of the Snow family. | State which variant and timing conditions accompany its progress claim. |
| **89. [The Honey Badger of BFT Protocols](https://eprint.iacr.org/2016/199)** — Andrew Miller and coauthors, ACM CCS 2016. | Asynchronous common subset, encrypted batches, and the release of decryption shares. | Different arrival orders are allowed. Trace when correct participants know which ciphertexts belong in an epoch. |
| **90. [Revisiting Signature-Free Asynchronous Byzantine Consensus](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2021.51)** — Christian Cachin and Luca Zanolini, DISC 2021 brief announcement. | A liveness correction for the particular randomized agreement component studied. | Keep the subprotocol version and assumptions attached to any termination claim. |

## Data propagation, light verification, and membership

| Source | What to read it for | Prerequisite and caution |
| --- | --- | --- |
| **91. [Polynomial Codes Over Certain Finite Fields](https://doi.org/10.1137/0108018)** — Irving Reed and Gustave Solomon, 1960. | Reconstructing a polynomial from sufficiently many distinct evaluations. | Track which positions are known to be correct before applying the reconstruction threshold. |
| **92. [Epidemic Algorithms for Replicated Database Maintenance](https://www.cs.cornell.edu/courses/cs6464/2009sp/papers/demers87.pdf)** — Alan Demers and coauthors, PODC 1987. | Anti-entropy and rumor spreading in replicated databases. | Count distinct informed replicas in a sample run. A transmission can repeat information already held by its recipient. |
| **93. [SWIM: Scalable Weakly-consistent Infection-style Process Group Membership Protocol](https://research.google/pubs/swim-scalable-weakly-consistent-infection-style-process-group-membership-protocol/)** — Abhinandan Das, Indranil Gupta, and Ashish Motivala, DSN 2002. | Randomized probing, suspicion, and dissemination of membership changes. | A suspicion can travel farther than the original observation. Identify the authority that can change a consensus voter set. |
| **94. [A Tendermint Light Client](https://arxiv.org/abs/2010.07031v2)** — Sean Braithwaite and coauthors, version 2, 2020. | Verification from a recent trusted header across changes in validator weights. | Use the target set for the target commit and the trusted set for the overlap test. |
| **95. [Reconfiguring a State Machine](https://lamport.org/pubs/reconfiguration-tutorial.pdf)** — Leslie Lamport, Dahlia Malkhi, and Lidong Zhou, SIGACT News 2010. | Ways to transfer authority and history between configurations. | Define when the old and new configurations become effective. For the specific Raft joint rule, see entry 7. |

## Privacy-preserving computation

| Source | What to read it for | Prerequisite and caution |
| --- | --- | --- |
| **96. [How to Share a Secret](https://dspace.mit.edu/entities/publication/91c51bfc-5678-409c-80c5-44ce8fcdbadf)** — Adi Shamir, 1979. | Polynomial shares, reconstruction, and what fewer than the threshold can learn. | In the backlog example, distinguish each server’s individual input shares from its column sum. |
| **97. [Completeness Theorems for Non-Cryptographic Fault-Tolerant Distributed Computation](https://doi.org/10.1145/62212.62213)** — Michael Ben-Or, Shafi Goldwasser, and Avi Wigderson, STOC 1988. | General secure computation from distributed inputs under explicit fault assumptions. | Keep passive observation and active deviation separate when quoting resilience bounds. |
| **98. [Public-Key Cryptosystems Based on Composite Degree Residuosity Classes](https://www.cs.tau.ac.il/~fiat/crypt07/papers/Pai99pai.pdf)** — Pascal Paillier, EUROCRYPT 1999. | Additive homomorphism and its use with public scalar weights. | Compute the maximum intended plaintext score before interpreting modular arithmetic as an ordinary integer. |
| **99. [Fully Homomorphic Encryption Using Ideal Lattices](https://research.ibm.com/publications/fully-homomorphic-encryption-using-ideal-lattices)** — Craig Gentry, STOC 2009. | Bootstrapping and evaluation of general circuits over encrypted data. | Identify the circuit and its depth before drawing conclusions about a particular workload. |
| **100. [Efficient Private Matching and Set Intersection](https://www.pinkas.net/PAPERS/FNP04.pdf)** — Michael Freedman, Kobbi Nissim, and Benny Pinkas, EUROCRYPT 2004. | Private matching using a polynomial with roots at encoded identifiers. | Specify the receiver, representation of identifiers, and security model. |
| **101. [Private Intersection-Sum Protocols with Applications to Attributing Aggregate Ad Conversions](https://research.google/pubs/private-intersection-sum-protocols-with-applications-to-attributing-aggregate-ad-conversions/)** — Mihaela Ion and coauthors, IEEE EuroS&P 2020. | Computing an aggregate over matching identifiers held by two parties. | Work out what the recipient learns from the count and sum together. |

## Fast rounds, private coins, and public randomness

| Source | What to read it for | Prerequisite and caution |
| --- | --- | --- |
| **102. [Fast Paxos](https://www.microsoft.com/en-us/research/publication/fast-paxos/)** — Leslie Lamport, Distributed Computing, 2006. | Direct proposals and the recovery evidence needed after conflicting fast-round votes. | Enumerate the unreported votes before accepting a candidate in a later round. |
| **103. [Another Advantage of Free Choice: Completely Asynchronous Agreement Protocols](https://doi.org/10.1145/800221.806707)** — Michael Ben-Or, PODC 1983. | Binary agreement using private random choices. | Track the crash and Byzantine variants separately. They have different replica and message thresholds. |
| **104. [The correctness proof of Ben-Or’s randomized consensus algorithm](https://cs.nyu.edu/~apanda/classes/sp26/papers/aguilera-toueg10.pdf)** — Marcos K. Aguilera and Sam Toueg, Distributed Computing, 2012. | A proof of the crash-tolerant algorithm with a strong adversary. | Check when a process flips a coin relative to the messages other processes have observed. |
| **105. [Random Oracles in Constantinople: Practical Asynchronous Byzantine Agreement Using Cryptography](https://research.ibm.com/publications/random-oracles-in-constantinople-practical-asynchronous-byzantine-agreement-using-cryptography)** — Christian Cachin, Klaus Kursawe, and Victor Shoup, Journal of Cryptology, 2005. | Threshold coins inside asynchronous Byzantine agreement. | Identify when unpredictability is required and which setup the construction assumes. |
| **106. [drand Protocol Specification](https://docs.drand.love/docs/specification/)** — drand project, living specification checked 5 December 2026. | Round verification, threshold signatures, and chained and unchained beacons. | Pin the beacon, round, and interpretation rule before using a value for a public selection. |

## Registers, sessions, and transaction ordering

| Source | What to read it for | Prerequisite and caution |
| --- | --- | --- |
| **107. [Sharing Memory Robustly in Message-Passing Systems](https://groups.csail.mit.edu/tds/papers/Attiya/JACM95.pdf)** — Hagit Attiya, Amotz Bar-Noy, and Danny Dolev, Journal of the ACM, 1995. | Emulating shared memory in an asynchronous message-passing system. | In the single-writer example, follow both rounds of a read and identify where quorum overlap is used. |
| **108. [Session Guarantees for Weakly Consistent Replicated Data](https://www.cs.utexas.edu/~dahlin/Classes/GradOS/papers/SessionGuaranteesPDIS.pdf)** — Douglas Terry and coauthors, PDIS 1994. | Four independent promises for a client’s sequence of operations. | For each promise, write down which previous reads or writes constrain its next site. |
| **109. [Don’t Settle for Eventual: Scalable Causal Consistency for Wide-Area Storage with COPS](https://doi.org/10.1145/2043556.2043593)** — Wyatt Lloyd, Michael J. Freedman, Michael Kaminsky, and David G. Andersen, SOSP 2011. | Checking cross-key dependencies before making a version visible at another site. | Keep the visibility of an individual version separate from a consistent multi-key read. |
| **110. [Calvin: Fast Distributed Transactions for Partitioned Database Systems](https://dsf.berkeley.edu/cs286/papers/calvin-sigmod2012.pdf)** — Alexander Thomson and coauthors, SIGMOD 2012. | Deterministic scheduling of ordered transaction inputs across partitions. | Trace the read/write set and remote data dependencies for a transaction that touches two partitions. |

## Turn reading into a useful contribution

Choose one claim and reconstruct the smallest example that illustrates it. Then change one assumption: remove an acknowledgment, delay a message, alter membership, withhold data, or compromise a key. Describe which guarantee survives and which does not. Keep your constructed example separate from reported experimental results.

For paper annotations on the website, preserve the original title, authors, venue, and version, and identify editorial notes separately. See [Contributing](https://github.com/onConsensus/website/wiki/Contributing) for the project's content workflow and [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) for a reproducibility template.
