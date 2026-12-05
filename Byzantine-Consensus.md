Byzantine consensus lets a group agree even when some participants send contradictory messages, forge their own histories, or refuse to cooperate. The challenge is to make the honest participants' decisions compatible despite those actions.

**Learn:** why ordinary majority voting is insufficient, how commitment survives a leader change, and how PBFT, Tendermint, and HotStuff differ. **Prerequisite:** [Fault models and quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums).

## 1. State the model before quoting a threshold

A Byzantine participant can behave arbitrarily within the assumed cryptographic limits. Authentication identifies the sender; it does not force the sender to tell the truth. The original Byzantine Generals paper distinguishes unauthenticated and signed-message models, with different solvability results. Therefore, “all Byzantine consensus requires three times as many nodes as faults” is too broad. [Lamport, Shostak, and Pease, 1982](https://lamport.azurewebsites.net/pubs/byz.pdf)

For the classical replicated-service protocols discussed here, the usual setting has a known participant set, authenticated messages, deterministic execution, and at most `f` Byzantine replicas among `n = 3f + 1`. Safety must survive message delays. Progress additionally needs communication to become sufficiently timely. PBFT's paper states its timing condition separately from its safety condition. A permanent partition need not allow every component to keep committing. [PBFT, service properties](https://static.usenix.org/publications/library/proceedings/osdi99/full_papers/castro/castro_html/node3.html)

## 2. Worked example: seven validators

Assume seven equally weighted validators, at most two Byzantine, and certificates requiring five votes. Any two five-member subsets intersect in at least:

$$
5 + 5 - 7 = 3
$$

At least one of those three is honest. This arithmetic explains why conflicting certificates can be prevented **if the protocol's honest-voting and locking rules prohibit the relevant conflicting votes**. Intersection alone is not a complete protocol.

Suppose `{A,B,C,D,E}` certifies block X. A competing five-vote set must share at least three members with it. Even if two shared members lie, the remaining honest overlap cannot legitimately endorse the incompatible decision. Across later rounds, the protocol must preserve that constraint through its lock or view-change rules.

Now disconnect three validators. Four reachable votes cannot form the certificate. Stopping preserves the decision rule; silently lowering the threshold changes the safety argument. This is an illustrative calculation, not a claim that every BFT protocol uses five-vote certificates.

## 3. PBFT: agreement that survives a new primary

PBFT assigns requests sequence numbers in a **view** led by a primary. Its normal path has pre-prepare, prepare, and commit phases. Preparing establishes agreement within a view; commitment and view-change evidence preserve ordering across views. In the paper's `3f + 1` configuration, a replica is prepared when it has the request, a matching pre-prepare, and `2f` matching prepares from distinct backups. It becomes locally committed only when it is prepared and has `2f + 1` matching commits from distinct replicas, possibly including itself. A client accepts `f + 1` consistent replies; this client rule is distinct from the replica commit rule. [PBFT, algorithm](https://static.usenix.org/publications/library/proceedings/osdi99/full_papers/castro/castro_html/node4.html)

Read the view-change section with one question in mind: **what prevents a new primary from discarding a request that may already have committed?** This is more revealing than memorizing the normal-case arrows.

## 4. Tendermint and CometBFT: rounds and locks

CometBFT's documented consensus progresses through proposal, prevote, and precommit steps at each block height. More than two-thirds of voting power precommitting a block in one round permits commitment. Timeouts and new proposers support retries; locking and justified lock changes connect those rounds safely. These are voting-power thresholds, not necessarily counts of machines. [CometBFT consensus specification](https://github.com/cometbft/cometbft/blob/main/spec/consensus/consensus.md)

A validator that has seen a proposal, a validator that has prevoted, and a validator that has committed know different things. In a trace, label those states explicitly. “Everyone voted” conceals which step, round, block, and weight were involved.

## 5. HotStuff: certificates and leader replacement

HotStuff uses quorum certificates and a three-phase core to simplify safe leader replacement. Its partially synchronous design provides optimistic responsiveness: after the network stabilizes, a correct leader can progress according to actual communication delay. With the paper's cryptographic aggregation assumptions, its consensus communication is linear in replica count. Chained HotStuff pipelines phases; a lone certificate should not be mistaken for the complete chained commit condition. [Yin et al., 2019](https://arxiv.org/abs/1803.05069)

This complexity result does not imply that arbitrary transaction payloads, gossip, storage, or execution become free. Compare the defined communication unit and the complete implementation before translating an asymptotic result into a performance promise.

## 6. What a BFT guarantee does not establish

For any deployment, ask how validators join, which operator controls each key, how membership changes, and which application rules a valid block must satisfy. Seven keys controlled by one organization are not seven independent failure domains. This is an operational inference from the fault model, not a decentralization score.

Use [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) to test equivocation, leader replacement, delayed messages, and recovery. A successful ordinary run exercises only a small part of the protocol.

## Trace the evidence at one participant

Follow a loading-bay reservation through four authenticated replicas in [Practical Byzantine Fault Tolerance (PBFT)](https://github.com/onConsensus/website/wiki/Practical-Byzantine-Fault-Tolerance). Mark the step at which a backup may execute and the step at which the client may accept its reply. A prepare and an execution reply contain different information even when they came from the same replica.

For protocols that use randomness, start with [Ben-Or’s randomized consensus](https://github.com/onConsensus/website/wiki/Randomized-Consensus-with-Private-Coins). The worked trace uses the original crash-fault model, and the guide identifies the separate bound for Ben-Or’s Byzantine construction. Then read [Common coins and randomness beacons](https://github.com/onConsensus/website/wiki/Common-Coins-and-Randomness-Beacons) alongside [HoneyBadgerBFT](https://github.com/onConsensus/website/wiki/Asynchronous-Consensus-and-HoneyBadgerBFT). Ask exactly when the random value must become available relative to the protocol’s messages.

## Check your understanding

1. **Does a valid signature prove a message is true?** No. It authenticates a signer under the signature scheme's assumptions.
2. **Why can seven validators with a five-vote threshold tolerate two withheld votes but not three?** Five can still respond in the first case; only four remain in the second.
3. **Can quorum overlap replace locking rules?** No. Rules must preserve compatible decisions across rounds and leader changes.

## Primary sources

- Lamport, Shostak, and Pease, [The Byzantine Generals Problem](https://lamport.azurewebsites.net/pubs/byz.pdf), 1982.
- Castro and Liskov, [Practical Byzantine Fault Tolerance](https://www.usenix.org/conference/osdi-99/presentation/practical-byzantine-fault-tolerance), 1999.
- CometBFT, [Byzantine Consensus Algorithm](https://github.com/cometbft/cometbft/blob/main/spec/consensus/consensus.md), living specification; checked 3 December 2026.
- Yin et al., [HotStuff](https://arxiv.org/abs/1803.05069), 2019.

**Continue:** [Proof of work](https://github.com/onConsensus/website/wiki/Proof-of-Work) · [Protocol comparison](https://github.com/onConsensus/website/wiki/Protocol-Comparison)
