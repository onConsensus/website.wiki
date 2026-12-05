Five workshops train a model to predict how long a repair will take. Each worker computes a gradient, a vector estimating how the training loss changes as the model parameters move. Gradients can disagree even when every worker follows the instructions. One workshop sees mainly routine jobs, another handles rare repairs, and each draws a different minibatch. The training team wants an aggregation rule that can still produce a useful direction if a bounded number of workers report arbitrary values.

## Worked example — scoring five reports

Krum assigns each reported vector a score. Given a total of $n$ workers and an assumed upper bound of $f$ Byzantine workers, it sums the squared distances to the nearest $n-f-2$ other reports. It selects an entire vector with the smallest score. Take a single parameter, five reports, and a budget of one faulty worker. Each score uses two neighbors. The example uses no labels for which workers are honest. [Blanchard and colleagues, §4](https://proceedings.neurips.cc/paper/2017/hash/f4b9ec30ad9f68f89b29639786cb62ef-Abstract.html)

| Report | Two closest reports | Score |
| ---: | --- | ---: |
| 2 | 3 and 4 | 5 |
| 3 | 2 and 4 | 2 |
| 4 | 3 and 2 | 5 |
| 8 | 11 and 4 | 25 |
| 11 | 8 and 4 | 58 |

The selected gradient is 3. With a current parameter of 10 and a learning rate of 0.1, a plain gradient descent step gives $10-0.1\times3=9.7$. Each score describes distances within this particular batch. A high score alone cannot tell the operator whether a worker has failed or whether its minibatch contains a genuinely unusual example.

## What must be checked before relying on the result?

The original analysis requires $n>2f+2$ and assumptions about the honest gradient estimates, including their dispersion relative to the underlying gradient. A team can count workers from a roster. Establishing that their reports are estimates of a common objective requires examining the data and training setup. A change in which workshops participate can change the distribution being optimized. The parameter server in this design also sees individual updates. A claim that those updates are confidential needs a separate protocol and trust model. [Blanchard and colleagues, §§2–5](https://proceedings.neurips.cc/paper/2017/hash/f4b9ec30ad9f68f89b29639786cb62ef-Abstract.html)

Another family of rules takes a median or trimmed mean separately for each coordinate. The resulting vector can combine coordinates from different workers. In a comparison, record which rule ran, measure performance on a held-out set, and report errors separately for routine and rare repairs. A model that predicts routine jobs well can still systematically underestimate rare jobs. [Yin and colleagues, ICML 2018](https://proceedings.mlr.press/v80/yin18a)

## Exercise

One workshop becomes unavailable. Four reports arrive, and the team wants to keep the fault budget at one. Can it cite the original Krum worker-count condition for this round?

**Answer.** Four equals $2f+2$ when $f=1$. The condition requires strictly more than four. The earlier five-worker calculation cannot justify the same claim for this round. Even if five workers return tomorrow, their number alone will establish only the counting condition.

Related reading · [Fault models and quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums) · [Byzantine consensus](https://github.com/onConsensus/website/wiki/Byzantine-Consensus) · [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab)