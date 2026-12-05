**Question. Did a security intervention improve outcomes, or did the surrounding conditions change?**

A detector can predict incidents accurately without identifying which intervention would prevent them. Causal inference asks about a specified change: for example, assigning a hardening policy instead of the existing policy and measuring confirmed incidents over four weeks. The outcome definition, eligible population, assignment unit, and follow-up period belong in the question.

## Define the comparison before collecting outcomes

For a host, write `Y(1)` for its outcome under the new policy and `Y(0)` for its outcome under the existing policy. An average causal risk difference compares these potential outcomes across the target population: `E[Y(1) − Y(0)]`. Each host reveals only the outcome under its actual assignment. Comparing different hosts therefore requires a justified assignment mechanism or substantive assumptions. Rubin's foundational paper explains the roles of randomization and controlled observational comparisons. [1]

Random assignment makes treatment assignment independent of potential outcomes under the experiment's design. It does not guarantee perfect balance in a finite sample or make participating hosts representative of every deployment. If teams share infrastructure or analysts, interference between assigned groups may require randomizing whole clusters and analyzing that design. [1, 2]

## Worked example: a change in the population mix

Consider these invented observations before and after a policy rollout. Host risk categories were defined before the rollout, and each period covers equal follow-up.

| Period | Higher-risk hosts | Incidents | Lower-risk hosts | Incidents |
|---|---:|---:|---:|---:|
| Before | 400 | 80 | 600 | 30 |
| After | 100 | 20 | 900 | 45 |

The overall incident rate falls from `110/1,000 = 11%` to `65/1,000 = 6.5%`: a reduction of 4.5 percentage points, or approximately 40.9% relative to the earlier rate.

Within each category, however, the observed rate is unchanged: 20% among higher-risk hosts and 5% among lower-risk hosts. Standardizing the later rates to the earlier population mix gives `0.40 × 20% + 0.60 × 5% = 11%`.

The change in category proportions accounts arithmetically for the entire aggregate drop. This does not prove that the policy's causal effect is zero: unmeasured changes, selection, outcome measurement, and sampling variability remain possible. It shows why the raw before-and-after comparison cannot isolate that effect.

## State the assumptions that identify an effect

Observational adjustment needs a sufficiently specified intervention, comparable potential outcomes within the adjustment groups, and a positive probability of receiving each compared intervention in relevant groups. These are commonly called consistency, conditional exchangeability, and positivity. Measuring more features does not automatically establish them; adjusting for a consequence of treatment can change the causal question or introduce bias. [2]

For a proposed randomized study, predeclare the primary outcome and keep ascertainment comparable across groups. If the new policy also changes logging, distinguish a change in observed incidents from a change in underlying incidents. Record adherence; an analysis by original assignment estimates the effect of assignment, which can differ from the effect of actually following the policy.

Report the effect estimate with uncertainty appropriate to the assignment unit. A narrow interval cannot repair confounding, and a beneficial average does not imply that every host benefits. Relate the experiment to [data curation and label quality](https://github.com/onConsensus/website/wiki/Data-Curation-and-Label-Quality-for-Security-Research) and [reproducible experiments](https://github.com/onConsensus/website/wiki/Reproducible-Experiments-for-Secure-Machine-Learning).

## Exercise

In a separate randomized experiment with complete follow-up, 1,000 hosts assigned the new policy have 30 incidents; 1,000 assigned the existing policy have 50. What is the estimated risk difference, and is it the exact population effect?

**Answer.** The estimate is `30/1,000 − 50/1,000 = −0.02`, or two percentage points lower risk under assignment to the new policy. It remains an estimate with sampling uncertainty. Its causal interpretation also depends on the stated design, outcome ascertainment, and interference assumptions.

## Primary sources

1. Rubin, Donald B. [Estimating Causal Effects of Treatments in Randomized and Nonrandomized Studies](https://doi.org/10.1037/h0037350). Journal of Educational Psychology 66(5):688–701, 1974.
2. Hernán, Miguel A., and James M. Robins. [Causal Inference: What If](https://miguelhernan.org/whatifbook). Chapman & Hall/CRC, 2020; author-maintained online edition.
