Two survey crews ask a registry to reserve the same map tile. Sending both requests through one leader adds a network hop even when, most days, only one crew asks. Fast Paxos lets a proposer contact acceptors directly in a fast round that a coordinator has already opened. The interesting case comes when acceptors hear different crews first. What evidence lets a later coordinator recover a choice that a client may already have observed?

## Where the fast path saves a delay

Consider one log position. In an ordinary round, the coordinator selects the value that acceptors can vote for. In an open fast round, it can authorize them to accept any proposed value when the earlier-round evidence allows this. Each acceptor votes for at most one value in that round. If enough vote alike, a learner can observe the choice after two one-way message delays. The proposal travels to the acceptors, and their votes travel to the learner. This count assumes that the round is ready and the needed votes agree. Storage, network latency, and returning a result to a separate client still affect the elapsed time. [Lamport, *Fast Paxos*, §§3.2–3.4](https://www.microsoft.com/en-us/research/publication/fast-paxos/)

## Worked example — a missing pair of votes

Use five crash-fault acceptors, A through E. Any four form a fast quorum and any three form a classic quorum. Suppose the first round was fast. At the start of a higher classic round, its coordinator receives promises from A, B, and C, along with their votes for the first round. D and E have yet to answer.

| Report from A | Report from B | Report from C | What could the two missing reports establish? |
| --- | --- | --- | --- |
| North | North | South | North might already have four votes. South can have at most three. |
| North | South | East | Even if both missing votes match, each reported value can have at most three. |

In the first row, the coordinator must carry North into the next round. It can do this without learning whether both missing acceptors actually voted North. Three classic-round accepts for North can then choose it. In the second row, a four-vote choice in the first round is impossible. The coordinator may select one of the reported proposals and seek acceptance for it in the new round. The promises from A, B, and C prevent them from casting further votes in the old round. [Lamport, §3.2, Figure 2](https://web.eecs.umich.edu/~manosk/assets/papers/fast_paxos.pdf)

## Exercise

A colleague proposes reducing the fast quorum to three while keeping the classic quorum at three. After receiving the first row of reports, could the coordinator still rule out South?

**Answer.** No. D and E might both have voted South, producing a three-vote choice for South. They might instead both have voted North, producing a choice for North. A, B, and C would give the coordinator the same reports in either case. In the five-acceptor design, requiring four fast votes ensures a three-member recovery quorum contains at least two votes for any possible fast choice. There can be only one such candidate among three reports.

Related reading · [Paxos](https://github.com/onConsensus/website/wiki/Paxos) · [Flexible Paxos](https://github.com/onConsensus/website/wiki/Flexible-Paxos)