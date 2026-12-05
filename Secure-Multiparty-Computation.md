Three repair cooperatives want to publish how many jobs remain open across the region. Each knows its own backlog and would like to keep that number private. Secure multiparty computation (MPC) lets participants evaluate a specified function while protecting their inputs under a stated fault model. Before choosing a protocol, the cooperatives must agree on the function, who learns its output, and which participants might pool their information.

## Worked example — add three backlogs

The cooperatives agree to publish one total for a fixed reporting date. Each count is between 0 and 30, so the total is at most 90. Arithmetic modulo 101 will preserve the ordinary total. Three independent computation servers have public identifiers 1, 2, and 3. Assume private authenticated channels, fresh independent randomness, and servers that follow the protocol. At most one server may inspect its view to learn additional information.

Each cooperative with count $s$ chooses a uniformly random slope $r$ modulo 101 and privately sends server $i$ the value $s+ri$ modulo 101. A single point fits a line with every possible constant term. Any two points with distinct identifiers determine the line. This is the two-share reconstruction case of Shamir's secret sharing. [Shamir, *How to Share a Secret*](https://dspace.mit.edu/entities/publication/91c51bfc-5678-409c-80c5-44ce8fcdbadf)

The table reveals all three inputs and slopes so a reader can check the example. Each server sees only its own column.

| Input and example slope | Server 1 | Server 2 | Server 3 |
| --- | ---: | ---: | ---: |
| East has 18 jobs and chooses slope 9 | 27 | 36 | 45 |
| West has 24 jobs and chooses slope 31 | 55 | 86 | 16 |
| South has 11 jobs and chooses slope 17 | 28 | 45 | 62 |
| Sum held by the server, modulo 101 | 9 | 66 | 22 |

The coordinator asks two servers for their column **sums**. At identifiers 1 and 2 the totals are 9 and 66. Their difference gives slope 57, so the combined line has constant $9-57=-48$, equivalent to **53** modulo 101. Publishing 53 completes the agreed calculation. Two servers sharing their individual rows could instead reconstruct every cooperative’s backlog. Their separation is part of the privacy assumption.

## What changes with the function or fault model?

Addition worked locally because adding lines gives another line. Multiplying two lines generally produces a quadratic, so a protocol for longer computations needs additional steps to maintain its sharing threshold. Ben-Or, Goldwasser, and Wigderson give general secure computation protocols with explicit bounds for passive and actively faulty participants. A malicious server reporting an invented total falls outside the assumptions of this simple example. [Ben-Or, Goldwasser, and Wigderson, STOC 1988](https://doi.org/10.1145/62212.62213)

## Exercise

All three cooperatives receive the correct total of 53. East and West subsequently share their own counts. What can they learn about South? Would a different secret-sharing scheme change the inference?

**Answer.** They can compute $53-18-24=11$. Their inputs and the authorized output already determine South’s number. Choosing a different sharing scheme would leave the same calculation available to them. A publication intended to conceal that number even from those two recipients needs a different output or a different recipient policy.

Related reading · [Distributed key generation](https://github.com/onConsensus/website/wiki/Distributed-Key-Generation) · [Fault models and quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums)