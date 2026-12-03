A fault model states what can go wrong. A quorum states which collection of participants is sufficient for a particular protocol action. **A quorum number is meaningful only together with the rules followed by its members.** Counting votes cannot replace a safety argument.

**Prerequisites:** [Consensus Fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals). **After reading:** derive basic intersection bounds and distinguish crash tolerance from Byzantine tolerance.

## Name the failures

| Model | Allowed behavior | Design question |
| --- | --- | --- |
| Crash-stop | A process stops taking steps | Can the remaining members continue? |
| Crash-recovery | A process stops and later restarts | Which promises and decisions survive restart? |
| Omission | Messages are not sent or delivered as expected | Which delivery assumptions are needed for progress? |
| Byzantine | A participant may behave arbitrarily, including sending conflicting claims | Can correct participants agree despite misleading evidence? |

These are analytical models, not guarantees about actual hardware. The Byzantine model explicitly includes inconsistent information sent to different peers. Authentication establishes who signed a message; it does not make that sender honest. The original Byzantine Generals paper distinguishes authenticated and unauthenticated models with different resilience results. [Lamport, Shostak, and Pease, 1982](https://lamport.azurewebsites.net/pubs/byz.pdf).

## Derive the intersection instead of memorizing it

Let `n` be the total number of members, and let each quorum contain `q` members. Two quorums together cannot contain more than `n` distinct members. Therefore:

$$
|Q_1 \cap Q_2| \geq 2q-n.
$$

This is an elementary set-counting argument. It says how much overlap is unavoidable; it says nothing yet about the behavior of that overlap.

### Crash-tolerant majority example

For `n = 5`, use `q = 3`. Two quorums overlap in at least one member. For example, `{A, B, C}` and `{C, D, E}` share C. A protocol can use that member's preserved state to carry information from an earlier decision into a later round, provided it enforces the necessary state and voting rules.

To both require a majority and tolerate `f` unavailable members, the remaining `n − f` members must still form that majority. The familiar configuration `n = 2f + 1`, `q = f + 1` satisfies these requirements. This is the usual majority configuration for crash-tolerant Paxos and Raft, not a universal law of all consensus. See the [Raft project introduction](https://raft.github.io/).

| Members | Majority | Unavailable members tolerated while a majority remains |
| --- | --- | --- |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

The four-member row explains why adding a member does not always increase failure tolerance.

### Byzantine intersection example

Suppose at most `f` members can lie. Overlap of just one member could consist entirely of a faulty member. To force at least one correct member into the intersection, require:

$$
2q-n>f.
$$

For the common configuration `n = 3f + 1` and `q = 2f + 1`, the intersection contains at least `f + 1` members. At least one must be correct. Availability additionally requires enough correct members to supply the quorum without faulty cooperation.

Take `n = 7`, `f = 2`, `q = 5`. Any two five-member quorums overlap in at least three members. Even if two lie, one overlapping member is correct. This is a useful counting foundation for many Byzantine protocols, but the protocol must still prevent that correct member from supporting incompatible decisions across rounds. See [Byzantine Consensus](https://github.com/onConsensus/website/wiki/Byzantine-Consensus).

## Why the model changes the answer

The `3f + 1` configuration is common in partially synchronous Byzantine state-machine replication; it is not a threshold for every problem called Byzantine agreement. Timing, authentication, the required validity condition, and the distinction between safety and progress all matter. Partial synchrony models describe timing bounds that are unknown or become reliable only after an unknown stabilization time. [Dwork, Lynch, and Stockmeyer, 1988](https://courses.csail.mit.edu/6.897/fall04/papers/Dwork/consensus-in-ps.pdf).

Similarly, not every Paxos phase needs an ordinary majority. Flexible Paxos studies intersecting quorum families across phases: a smaller steady-state quorum can be paired with a larger recovery quorum. That trades recovery requirements against normal operation; it does not abolish intersection. [Howard, Malkhi, and Spiegelman, 2016](https://arxiv.org/abs/1608.06696).

## Apply the arithmetic carefully

Imagine five replicas, three in one building and two elsewhere. Five process names do not provide five independent failure domains: loss of the first building removes a majority. If two replicas restore forgotten voting state from an old backup, the crash-recovery assumptions may also be broken. These are scenario analyses, not predictions about any particular deployment.

For weighted voting, repeat the argument over voting weight rather than machine count. For changing membership, specify which configuration defines the quorum. Counting every currently online machine is not a safe reconfiguration protocol.

## Check your understanding

**Can two quorums of four overlap safely in a seven-member system with two Byzantine members?** Their minimum overlap is one, which might be faulty; the count alone is insufficient.

**Does an unreachable majority imply conflicting decisions?** No. A correct protocol can preserve safety while stopping progress.

**Does a signature stop double voting?** No. It can make equivocation attributable; the protocol still needs rules for handling it.

## Continue

Study how intersection is used in [Paxos](https://github.com/onConsensus/website/wiki/Paxos), [Raft](https://github.com/onConsensus/website/wiki/Raft), and [Byzantine Consensus](https://github.com/onConsensus/website/wiki/Byzantine-Consensus). Source details are in the [Research Library](https://github.com/onConsensus/website/wiki/Research-Library).

## Primary sources

- [Lamport, Shostak, and Pease — Byzantine Generals (1982)](https://lamport.azurewebsites.net/pubs/byz.pdf)
- [Dwork, Lynch, and Stockmeyer — Partial synchrony (1988)](https://courses.csail.mit.edu/6.897/fall04/papers/Dwork/consensus-in-ps.pdf)
- [Howard, Malkhi, and Spiegelman — Flexible Paxos (2016)](https://arxiv.org/abs/1608.06696)
- [Raft project — Introduction and learning materials](https://raft.github.io/)
