A booking service wants to replace two of its three voting replicas without losing confirmed reservations. The old group is A, B and C. The new group will be C, D and E. Both contain C, yet A and B form an old majority while D and E form a new majority. If machines switch independently as soon as they hear the plan, those two disjoint pairs could each believe they have authority. The overlap of the member lists alone does little for the customer who already holds a confirmation.

## Make membership part of the replicated history

A configuration names the replicas that may vote and determines which combinations can authorize a decision. A failure detector or an operator may suggest a change. The service must specify when that change takes effect and how the succeeding group inherits decisions clients have already observed. Lamport, Malkhi and Zhou describe several ways to make changes of configuration part of a state machine’s history. This distinction matters whenever the old and new machines learn about a proposed change at different times. [Lamport, Malkhi and Zhou, *Reconfiguring a State Machine*](https://lamport.org/pubs/reconfiguration-tutorial.pdf)

The joint-consensus algorithm in the extended Raft paper records an intermediate configuration in the log. While using that rule, an election or a quorum for committing an entry requires a majority of the old configuration **and** a majority of the new one. A member on both lists can count toward both. The usual Raft requirements on terms, up-to-date logs and committing entries still apply. [Ongaro and Ousterhout, §6](https://raft.github.io/raft.pdf)

## Worked example — count A, B and C separately from C, D and E

Assume the replicas listed in each row have acknowledged the same current-term entry through its leader. In the joint configuration the majority threshold is two in each set.

| Responding replicas | Old votes | New votes | Satisfies the joint rule? |
| --- | --- | --- | --- |
| A, B, C | 3 | 1 | No |
| A, C, D | 2 | 2 | Yes |
| B, D, E | 1 | 2 | No |
| A, B, D, E | 2 | 2 | Yes |

The first row is a majority of the five distinct machines, yet the new group has contributed only C. The last row works even while C is offline. A joint quorum intersects every majority of the old group through its old voters and every majority of the new group through its new voters. This gives the protocol a bridge from either side of the transition.

In the paper’s algorithm, a server uses the latest configuration stored in its log, even while that entry is awaiting commitment. The leader first commits the joint entry under the joint rule. Only then can it append the final new-only configuration and commit that entry with a majority of the new set. Replicating the log to incoming servers as nonvoting members before the transition lets them catch up without raising the voting threshold prematurely. Other implementations may prescribe different membership procedures. [Ongaro and Ousterhout, §6 and Figure 11](https://raft.github.io/raft.pdf)

## Exercise

The joint configuration is in effect. Only A, B and D can exchange messages. Can they commit a new reservation? E now returns with an up-to-date log, while C remains unavailable. What changes?

**Answer.** Initially only D counts toward the new majority, so the three cannot commit. After E returns, A and B supply the old majority while D and E supply the new majority. If the four participate under the required leader and log rules, they can commit the reservation. Restoring connectivity changed which quorums were reachable without changing the membership rule.

Related reading · [Raft](https://github.com/onConsensus/website/wiki/Raft) · [Governance and upgrades](https://github.com/onConsensus/website/wiki/Governance-and-Upgrades)