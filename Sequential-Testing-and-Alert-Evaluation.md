**Question. Can a security evaluation stop when the evidence looks convincing without overstating its reliability?**

An evaluation dashboard invites repeated decisions: continue collecting labels, stop for success, or abandon the candidate. A conventional p-value valid at one fixed sample size need not retain its error guarantee when investigators repeatedly inspect it and stop at the first favorable result. Johari and colleagues develop inference designed for such monitoring. [1]

## Separate the null hypothesis from the stopping rule

Specify the claim and sampling model first. In an illustrative evaluation, a frozen detector processes independently sampled, correctly adjudicated benign sessions from one stable population. Let q be its probability of emitting a false alert. Test `H0: q ≥ 0.10` against `q < 0.10`.

For this example, each session contributes one binary outcome. Repeated windows from one incident, changing case selection, delayed labels, or changing the detector can invalidate that binomial model. These issues need resolution before choosing a stopping rule; see [data curation](https://github.com/onConsensus/website/wiki/Data-Curation-and-Label-Quality-for-Security-Research).

## Worked example: allocate the error budget across looks

Predeclare five possible looks after 100, 200, 300, 400, and 500 sessions. Allocate significance level 0.01 to each look. At a look with n sessions and k false alerts, use the one-sided exact p-value `P(Binomial(n, 0.10) ≤ k)`. The boundary q = 0.10 gives the largest rejection probability within this null.

Suppose the cumulative observations are:

| Sessions | False alerts | Exact p-value, rounded | Threshold | Decision |
|---:|---:|---:|---:|---|
| 100 | 4 | 0.02371 | 0.01 | Continue |
| 200 | 11 | 0.01679 | 0.01 | Continue |
| 300 | 18 | 0.00971 | 0.01 | Reject H0 and stop |

At the first look, comparing 0.02371 with an unadjusted 0.05 would produce a different decision. The predeclared rule crosses its threshold at the third look. The remaining looks are unused.

Here is the entire error argument. For a true null, each fixed-look p-value satisfies `P(p_i ≤ 0.01) ≤ 0.01`. The probability of any rejection is at most the sum of those five probabilities, hence at most `5 × 0.01 = 0.05`. This union-bound construction does not require independence between looks; they can reuse cumulative observations. It does require valid p-values at the specified looks. The guarantee concerns repeated execution under the null, not the probability that this particular conclusion is wrong.

## Understand alternatives and limits

The example is a conservative finite-look allocation, not an implementation of the methods in the cited papers. An always-valid p-value supports valid stopping over the times permitted by its construction. A confidence sequence instead aims to contain its target at every time simultaneously with a specified probability. Howard and colleagues derive such sequences under explicit probabilistic conditions; “time-uniform” does not mean assumption-free. [1, 2]

For a study that needs continuous monitoring, select an appropriate established method before inspecting outcomes. Document its target, dependence assumptions, and stopping policy. Sequential validity does not automatically correct for trying many detectors, outcomes, or subgroups.

Rejection here supports a false-alert probability below 10% under the example's assumptions. It says nothing about missed incidents, practical deployment benefit, or a different traffic population. Report effect estimates and appropriately valid uncertainty alongside the decision. Keep this distinct from [probability calibration](https://github.com/onConsensus/website/wiki/Calibration-of-Security-Models) and [conformal coverage](https://github.com/onConsensus/website/wiki/Conformal-Prediction-and-Abstention).

## Exercise

After five unsuccessful looks, an investigator adds a sixth fixed-sample look with threshold 0.01. Does the original argument still establish a 5% error bound?

**Answer.** No. Even if the sixth p-value is valid, the simple bound becomes `6 × 0.01 = 0.06`, not 0.05. That is an upper bound, not an assertion of exactly 6% error. Six equal allocations totaling 0.05 would be approximately 0.00833 each, specified before seeing results; they cannot be retroactively substituted for earlier decisions.

## Primary sources

1. Johari, Koomen, Pekelis, and Walsh. [Always Valid Inference: Continuous Monitoring of A/B Tests](https://doi.org/10.1287/opre.2021.2135). Operations Research 70(3):1806–1821, 2022; published online 2021.
2. Howard, Ramdas, McAuliffe, and Sekhon. [Time-uniform, nonparametric, nonasymptotic confidence sequences](https://arxiv.org/abs/1810.08240). Annals of Statistics 49(2):1055–1080, 2021.
