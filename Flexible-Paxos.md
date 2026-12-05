A replicated service can keep recording new entries through an outage and then stall as soon as its leader restarts. Flexible Paxos explains how that can happen even when exactly the same servers remain reachable. Establishing a ballot and choosing a value can require different sets of replies.

## Two phases with different jobs

Consider one log position and a fixed set of acceptors. Each ballot has a unique number and a single proposer. During phase one, a proposer collects promises for its ballot and learns which previously accepted values the responders remember. During phase two, it asks acceptors to accept the value selected under Paxos’s rules. If a qualifying set accepts it, the value is *chosen*. The proposer might crash before telling anyone that this happened. Acceptors retain their promises and accepted records across recovery. [Lamport, *Paxos Made Simple*, §§2.2–2.3](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf)

Flexible Paxos requires every valid phase-one quorum in a later ballot to intersect every possible phase-two quorum in an earlier ballot. This ensures that a new proposer accounts for a value that could already have been chosen. Two phase-two quorums may be disjoint. A proposer still issues just one value for a given ballot and position. These are crash-fault assumptions. The reasoning relies on an acceptor reporting its stored state and honoring its promise. [Howard, Malkhi, and Spiegelman, *Flexible Paxos*, §§2–3](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.OPODIS.2016.25)

## Worked example — moving a print job

Five acceptors, A through E, decide which printer will receive job 42. Allow any four to form a phase-one quorum and any two to form a phase-two quorum. A four-member set can exclude only one acceptor, so it must meet every pair.

| Event | Evidence |
| --- | --- |
| The established leader of ballot 8 proposes printer North. | A and B accept North for job 42. North is now chosen. |
| The leader disappears before delivering its reply. | The user sees a timeout. A and B retain their accepted records. |
| A new proposer opens ballot 9 with B, C, D, and E. | B reports North at ballot 8. The others report no accepted value for this position. |
| The proposer sends North to D and E in ballot 9. | Their accepts choose North again. The later pair shares no acceptor with the first pair. |

B carried the old choice into the new ballot. Had several responders reported different accepted ballots, the proposer would use the value at the highest reported accepted ballot. An individual report is enough to constrain the proposal even if the reporter cannot establish that its earlier value was chosen.

## Exercise — availability after a restart

Suppose A and E are reachable and the other three acceptors are unavailable. The established Multi-Paxos leader can contact A and E, holds a ballot covering fresh log positions, and faces no higher ballot. Can it choose a value at a fresh position? What happens if it loses its leadership state and must establish a higher ballot?

**Answer.** A and E form an allowed phase-two pair, so both accepts can choose the value. Establishing a higher ballot needs four phase-one promises. The same two reachable acceptors cannot supply them. This distinction matters when scheduling maintenance. Testing ordinary writes with the leader intact exercises only one of the two availability conditions. [Howard and colleagues, §§3–4](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.OPODIS.2016.25)

Related reading · [Paxos](https://github.com/onConsensus/website/wiki/Paxos) · [Fault Models and Quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums)