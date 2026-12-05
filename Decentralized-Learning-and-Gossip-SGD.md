Four weather stations train a forecasting model. Each station sees different observations and can communicate directly with only two neighbors. Instead of sending every gradient to a central server, each keeps a local model estimate, exchanges information with neighbors, and takes steps using its own data. Two quantities are worth measuring separately. How far apart are the stations’ parameters, and how well do their forecasts predict the weather?

## Worked example — follow one parameter around a ring

Put the stations in the order A, B, C, D around a ring, with D also connected to A. Set every gradient to zero to isolate communication. In each synchronous round, a station keeps half its current value and takes one quarter of each neighbor’s value. It uses all three values from the start of the round.

| Round | A | B | C | D | Network mean | Largest gap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 0 | 4 | 4 | 2 | 4 |
| 1 | 1 | 1 | 3 | 3 | 2 | 2 |
| 2 | 1.5 | 1.5 | 2.5 | 2.5 | 2 | 1 |

For example, A’s first result is half of 0, plus one quarter of 4 from D and one quarter of 0 from B. Every input value contributes total weight one across all recipients. That preserves the network sum and hence the mean. The shrinking gap shows how repeated exchange spreads information. Pairwise randomized gossip is another scheduling choice. Boyd and colleagues analyze how the graph and the exchange probabilities affect averaging time. [Boyd and colleagues, *Randomized Gossip Algorithms*](https://stanford.edu/~boyd/papers/gossip.html)

## Add the learning step

In the decentralized parallel SGD algorithm studied by Lian and colleagues, each station averages model parameters using specified weights and subtracts a local stochastic gradient step computed at its own starting parameters. With the same weights, let C have gradient 1 at round 2 and the other stations have gradient 0. With learning rate 0.5, the update at C lowers the network sum by 0.5. After this step the network mean is $2-0.5/4=1.875$. [Lian and colleagues, Algorithm 1](https://papers.nips.cc/paper/2017/hash/f75526659f31040afeb61cb7133e4e6d-Abstract.html)

The mean gradient in this step combines gradients evaluated at potentially different parameter values. To evaluate a real training run, track parameter disagreement over time along with a held-out forecasting metric for each station. Outcomes depend on the data, learning rate and connectivity. A service that needs every station to deploy one exact checkpoint can give that artifact a version and use a separate release decision.

## Exercise

The ring divides into two disconnected pairs before round 0. A and B can only average with each other, and C and D can only average with each other. With zero gradients, will more rounds bring every station to 2?

**Answer.** A and B both start at 0 and remain there. C and D both start at 4 and remain there. The overall arithmetic mean is still 2, even though no station reaches it. A network-wide mean measured by an observer can therefore hide persistent disagreement between disconnected groups.

Related reading · [Gossip and epidemic dissemination](https://github.com/onConsensus/website/wiki/Gossip-and-Epidemic-Dissemination) · [Consensus fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals) · [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab)