This is an annotated starting library of **26 primary sources**: original papers, protocol specifications, standards, and first-party engineering accounts. Read it alongside the wiki explanations, then return to the original model before making a technical claim.

**Suggested order:** [Learning paths](https://github.com/onConsensus/website/wiki/Learning-Paths). A paper's publication year, an implementation's version, and a living document's retrieval date answer different questions. Living documents below were checked on **3 December 2026**.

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

## Turn reading into a useful contribution

Choose one claim and reconstruct the smallest example that illustrates it. Then change one assumption: remove an acknowledgment, delay a message, alter membership, withhold data, or compromise a key. Describe which guarantee survives and which does not. Keep your constructed example separate from reported experimental results.

For paper annotations on the website, preserve the original title, authors, venue, and version, and identify editorial notes separately. See [Contributing](https://github.com/onConsensus/website/wiki/Contributing) for the project's content workflow and [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) for a reproducibility template.
