Three print shops want to train a shared model that estimates how long a job will take. Their records contain customer names and quantities. In federated learning, the coordinator sends the current model to participating shops. Each shop trains locally and returns an update. The coordinator combines updates and distributes the next model. A round can keep customer records at each shop while still exposing information through the updates or the model it releases. [McMahan et al., AISTATS 2017](https://proceedings.mlr.press/v54/mcmahan17a.html)

## Worked example — one model coordinate

All three shops start with the same version and a parameter of 10. After local training, each computes the change from 10. In this round the participants agree to weight each shop by its number of training examples. The table shows one coordinate of a vector that might contain millions.

| Shop | Training examples | Local parameter | Change | Weighted change |
| --- | ---: | ---: | ---: | ---: |
| East | 20 | 11 | +1 | +20 |
| North | 10 | 8 | −2 | −20 |
| West | 30 | 13 | +3 | +90 |

The coordinator needs the sum of weighted changes, 90, and the example count, 60. Dividing gives a mean update of 1.5 and a new parameter of **11.5**. A plain mean of the three local parameters would give about 10.67. The two calculations give different influence to a shop with many examples. This round uses reported counts and assumes the shops implemented the same training and weighting rules.

## What secure aggregation contributes

A secure aggregation protocol can sum the weighted vectors and counts while concealing a participating shop’s individual contribution from the coordinator under the protocol’s stated collusion and dropout assumptions. In the protocol of Bonawitz and colleagues, clients mask their contributions. Pairwise masks cancel in the sum, and a recovery procedure deals with clients that drop out. The protocol specifies which surviving clients must participate for a round to finish. Practical implementations also need an integer encoding and a range large enough to recover the intended sum. [Bonawitz et al., CCS 2017](https://research.google/pubs/practical-secure-aggregation-for-privacy-preserving-machine-learning/)

A completed sum tells the coordinator what the participating shops submitted. It still needs a basis for trusting the reported counts and evaluating whether the resulting model works at smaller shops. For example, two shops that know their own contributions and the released sum can derive the remaining contribution in this three-shop illustration. The intended audience and the size of the participating group matter even if every message is processed correctly.

## Exercise

West drops out before contributing. Suppose the aggregation protocol permits a round with only East and North. What parameter should that round publish?

**Answer.** Their weighted changes sum to zero and their counts sum to 30, so the parameter stays at 10. If the protocol requires more survivors, the round must wait or abort according to its rules. Participation changes both the eligible denominator and whether an aggregate can be produced.

Related reading · [Secure multiparty computation](https://github.com/onConsensus/website/wiki/Secure-Multiparty-Computation) · [Homomorphic encryption](https://github.com/onConsensus/website/wiki/Homomorphic-Encryption) · [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab)