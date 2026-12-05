Three stations must select one of two channels for their next broadcast. Messages between working stations eventually arrive, but have no known delay bound. One station may stop. How can the others avoid waiting forever when their early observations disagree? In Michael Ben-Or’s binary consensus protocol, a station sometimes draws a fresh random bit for its next estimate. Deciding still requires messages from peers. A lucky draw by itself settles nothing. [Ben-Or, *Another Advantage of Free Choice*, PODC 1983](https://doi.org/10.1145/800221.806707)

## One round with crash failures

Let $n$ be the number of stations and $f$ the maximum that may crash, with $n>2f$. Stations attach a round number to every message. First each sends its estimated bit and waits for reports from $n-f$ distinct senders, counting itself. If more than half of *all* stations reported the same bit, it proposes that bit in the second phase. Otherwise it sends an undecided marker. Two different bits cannot both obtain such a majority in one round because a correct or crash-only station reports one estimate for that round.

A station then waits for $n-f$ second-phase messages. A single concrete proposal makes it adopt that bit as its next estimate. At least $f+1$ matching concrete proposals let it decide. If every message it collected is an undecided marker, it selects its next estimate by an independent fair coin toss. Each station can finish a round at a different real time. [Aguilera and Toueg, Figure 1](https://doi.org/10.1007/s00446-012-0162-z)

## Worked example — a round where nobody can decide

Let A and B start at 0 and C start at 1. No one has crashed, but the protocol allows one crash and therefore waits for only two reports. Consider this delivery order.

| Station | First two reports it sees | Second-phase proposal |
| --- | --- | --- |
| A | A reports 0, C reports 1 | Undecided |
| B | B reports 0, C reports 1 | Undecided |
| C | C reports 1, A reports 0 | Undecided |

All second-phase proposals are markers. Suppose all three coins yield 1. In the next round any two reports agree on 1, so each station proposes 1. Any two second-phase proposals for 1 then suffice to decide it. Given the illustrated first round and three independent fair tosses, the chance of **all ones** is one eighth. All zeros would align the estimates as well. The calculation describes this particular step and gives no deadline for a run with different message deliveries.

Ben-Or’s termination guarantee is probabilistic under the model’s scheduling and delivery assumptions. Agreement holds for every sequence of coin outcomes. The paper also gives a separate Byzantine protocol requiring $n>5f$, with different message thresholds. A system with four stations can tolerate one crash in the first construction. The Byzantine construction’s bound requires at least six for one arbitrary fault. [Ben-Or, §§3–4](https://www.cs.utexas.edu/~lorenzo/corsi/cs380d/papers/p27-ben-or.pdf)

## Exercise

In the three-station crash model, B receives one proposal for 0 and one undecided marker. May it decide 0? Should it toss a coin?

**Answer.** B adopts 0 without deciding or tossing a coin. The concrete proposal constrains its next estimate. A decision requires two concrete proposals for 0, and a coin is used only when every collected proposal is undecided.

Related reading · [Time, clocks, and failure detectors](https://github.com/onConsensus/website/wiki/Time-Clocks-and-Failure-Detectors) · [Asynchronous consensus and HoneyBadgerBFT](https://github.com/onConsensus/website/wiki/Asynchronous-Consensus-and-HoneyBadgerBFT)