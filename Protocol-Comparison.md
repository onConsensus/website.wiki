Compare consensus protocols by the failure they are designed to survive and the evidence required to accept a result. A transaction-per-second figure cannot establish that two systems provide the same guarantee.

**Learn:** how to build a fair comparison, distinguish protocol families from implementations, and identify missing assumptions in a performance claim.

## 1. An assumption-first comparison

The table describes standard or explicitly named designs. It is a reading map, not a benchmark or a universal deployment recommendation. Follow each protocol page for mechanisms and caveats.

| Protocol or example | Participation and failure model | Evidence of a decision | Main question for the reader |
|---|---|---|---|
| [Paxos](https://github.com/onConsensus/website/wiki/Paxos) / Multi-Paxos | Known acceptors; crash/recovery rather than arbitrary malicious behavior | Required acceptor quorum accepts a proposal while ballot rules preserve earlier choices | Which durable state and recovery rules preserve decisions? |
| [Raft](https://github.com/onConsensus/website/wiki/Raft) | Known replicas; crash faults and persistent state | Leader commitment rules plus majority replication and election restrictions | What prevents a new leader from losing committed entries? |
| [PBFT](https://github.com/onConsensus/website/wiki/Byzantine-Consensus) | Known replicas; bounded Byzantine faults; timely communication for progress | Prepare/commit evidence with safe view changes | How does the next primary preserve possibly committed requests? |
| [CometBFT](https://github.com/onConsensus/website/wiki/Tendermint-and-CometBFT) | Known validator set at a height; weighted Byzantine assumptions | More than two-thirds voting power precommits the same block in a round | How do locks and membership changes preserve safety? |
| [HotStuff](https://github.com/onConsensus/website/wiki/HotStuff-and-Quorum-Certificates) | Byzantine replicas under partial synchrony | Protocol-specific sequence of quorum certificates and commit rules | Which variant and certificate chain does the implementation require? |
| [Flexible Paxos](https://github.com/onConsensus/website/wiki/Flexible-Paxos) | Known acceptors with durable state and crash faults | A phase-two quorum accepts one ballot’s value after the required phase-one promises | Which pairs of quorums must intersect across ballots? |
| [Avalanche and the Snow family](https://github.com/onConsensus/website/wiki/Avalanche-and-Repeated-Sampling) | Randomly sampled participants under the selected variant’s fault and network assumptions | The local protocol’s acceptance condition, with model-dependent probability bounds | Which variant, sample threshold, and stopping rule justify the claim? |
| [HoneyBadgerBFT](https://github.com/onConsensus/website/wiki/Asynchronous-Consensus-and-HoneyBadgerBFT) | Known participants, fewer than one third Byzantine, asynchronous eventual delivery | A common subset fixes the encrypted contributions and threshold shares open them | Can participants learn the same batch at different times? |
| [Bitcoin-style proof of work](https://github.com/onConsensus/website/wiki/Proof-of-Work) | Open participation; assumptions about adversarial hash power and network delivery | Accumulated work and confirmation depth; probabilistic settlement | What attacker and network model justify the chosen depth? |
| [Ethereum Gasper](https://github.com/onConsensus/website/wiki/Proof-of-Stake-and-Finality) | Stake-weighted validators, timing and cryptographic assumptions | Fork choice for the head; FFG rules for checkpoint finality | Is the application relying on inclusion, the head, or finality? |

Primary bases: [Paxos](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf), [Raft](https://raft.github.io/raft.pdf), [PBFT](https://www.usenix.org/conference/osdi-99/presentation/practical-byzantine-fault-tolerance), [CometBFT specification](https://github.com/cometbft/cometbft/blob/main/spec/consensus/consensus.md), [HotStuff](https://arxiv.org/abs/1803.05069), [Bitcoin Backbone](https://eprint.iacr.org/2014/765), and [Gasper](https://arxiv.org/abs/2003.03052).

## 2. Compare guarantees before speed

Start with four sentences that complete this template:

1. **Participants:** membership is established by ___, and changes through ___.
2. **Adversary:** the system assumes at most ___ faulty participants or ___ faulty voting/resource weight, with powers including ___.
3. **Safety:** two honest observers must never disagree about ___ under ___.
4. **Progress:** the system eventually completes ___ when communication and participation satisfy ___.

Report differences in those assumptions before comparing numbers. This template is the wiki's proposed evaluation method.

An internal configuration service concerned with process crashes can study Raft or Multi-Paxos. A consortium treating some operators as malicious needs a Byzantine model. An open network also needs to resist cheap identity multiplication. These are design inferences from requirements, not substitutes for a security review.

## 3. Worked comparison: two misleading latency numbers

Imagine A reports 20 ms to a leader acknowledgment, while B reports 200 ms to a durably recorded quorum-backed decision. These are invented teaching figures.

The numerical difference does not establish equivalent service. Ask:

- Does the acknowledgment survive a leader crash?
- Does the timer include network transit, durable writes, and application execution?
- Is the response speculative or committed?
- For a blockchain, is the observation inclusion, settlement depth, or checkpoint finality?
- What happens if the request times out but later takes effect?

Repeat with the same completion criterion, still reporting fault-model differences.

## 4. A reproducible measurement sheet

| Report | Why it changes the interpretation |
|---|---|
| Software release and configuration | Protocol names hide implementation differences |
| Participant count, weight distribution, operators | Keys, machines, and failure domains are different units |
| Hardware, topology, bandwidth, delay, loss | Communication and execution bottlenecks depend on the environment |
| Request size, execution cost, batching, offered load | “Transactions” can represent very different work |
| Completion criterion and persistence policy | Acknowledgment and durable commitment differ |
| Throughput plus median and tail latency | Averages can hide slow or timed-out requests |
| Fault schedule and recovery time | Stable-leader performance does not measure failover |
| Repetitions, random seeds, raw histories | Readers need evidence that can be inspected and reproduced |

An experiment's throughput describes its implementation, workload, hardware, and configuration; do not assign it to an entire protocol family. For asymptotic communication, specify whether a claim counts messages, bytes, signatures, or payload dissemination.

## 5. Common comparison errors

**“More nodes means more decentralization.”** Ask who controls them and which failures are correlated.

**“Two-thirds beats one-half.”** These fractions refer to different models and units. A crash quorum, Byzantine voting threshold, and hash-power security assumption are not interchangeable grades.

**“Proof of stake always has immediate finality.”** It is a family. For a counterexample to treating it as one design, read [Ouroboros Praos](https://eprint.iacr.org/2017/573) alongside Gasper.

**“No forks appeared, so the protocol is safe.”** A finite experiment can reveal a counterexample; passing it does not establish the universal safety theorem.

## Check your understanding

1. **What should be equal before comparing latency?** The completion criterion and measurement boundaries; workload and environment should also be controlled or disclosed.
2. **Is a timeout proof that an operation failed?** No. Its result may be unknown to the caller.
3. **Which protocol is best?** The question needs requirements, fault assumptions, operational constraints, and comparable evidence first.

**Continue:** [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) · [Research library](https://github.com/onConsensus/website/wiki/Research-Library)
