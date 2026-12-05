Conformal prediction turns model scores into sets of plausible labels or intervals for numerical outcomes. A security service can send ambiguous results for review instead of forcing every case into one label. The statistical coverage statement and the service's decision policy must be evaluated separately.

## Understand the coverage statement

Split conformal prediction fits a model on training data and calibrates its scores on separate examples. Under exchangeability of the calibration examples and the next example, suitable calibration yields a probability of at least `1 − α` that the next true outcome belongs to its prediction set. Exchangeability means that permuting these examples leaves their joint distribution unchanged. Independent sampling from one unchanged population is a sufficient condition. [1, 2]

This is marginal coverage: its probability averages over calibration data and the next example. It does not promise the target coverage for each organization, incident type, individual input, or realized calibration dataset. Adaptive classification methods aim to improve how coverage varies across inputs, but their distribution-free guarantee remains marginal. [2]

## Worked example: calibrating a label set

For illustration, freeze a binary classifier that outputs incident and benign probabilities. Use the nonconformity score `s(x, y) = 1 − p(y | x)`: a larger score means the observed label received less model support. This simple score illustrates the general conformal construction; it is not the adaptive score proposed in source 2.

Suppose nine held-out calibration scores, computed using their true labels, are:

`0.10, 0.20, 0.30, 0.40, 0.45, 0.50, 0.60, 0.70, 0.80`.

Choose `α = 0.20`. The corrected rank is `ceil((9 + 1) × 0.80) = 8`, so the threshold is the eighth score, `q = 0.70`. Include every candidate label whose score is at most q. If the required rank exceeds the number of calibration examples, the conservative threshold is infinity; do not silently substitute an ordinary empirical percentile. [1]

| Incident probability | Incident score | Benign score | Prediction set |
|---:|---:|---:|---|
| 0.85 | 0.15 | 0.85 | {incident} |
| 0.55 | 0.45 | 0.55 | {incident, benign} |
| 0.20 | 0.80 | 0.20 | {benign} |

An illustrative workflow accepts singleton sets and refers ambiguous or empty sets to an analyst. A singleton remains fallible. Nine calibration examples make the arithmetic transparent; they do not establish operational suitability.

## Evaluate the review policy

Measure set coverage, average set size, referral frequency, and error among accepted predictions. Evaluate review latency and the cost of incorrect automatic decisions. High coverage achieved by returning every label provides little automation value.

Group sessions by their real sampling unit before splitting data. Repeated observations from one incident and changing deployment conditions can undermine exchangeability. Treat coverage at a new organization or time period as an empirical question unless a justified extension supplies the needed guarantee. Version the model, calibration scores, label definitions, and referral policy together.

## Exercise

A binary evaluation contains 100 cases: 40 receive both labels and 60 receive singleton sets. Exactly 80 sets contain the true label. What is the observed error rate among singleton predictions?

**Answer.** All 40 two-label sets contain the truth, so only 40 of the 60 singleton sets are correct. Their error rate is `20/60 = 33.3%`, although overall miscoverage is 20%. Marginal coverage does not by itself bound error conditional on acceptance. These are observed counts, not a promise about the next batch.

## Primary sources

1. Lei, G'Sell, Rinaldo, Tibshirani, and Wasserman. [Distribution-Free Predictive Inference for Regression](https://arxiv.org/abs/1604.04173). JASA, 2018.
2. Romano, Sesia, and Candès. [Classification with Valid and Adaptive Coverage](https://arxiv.org/abs/2006.02544). NeurIPS, 2020.

## Related guides

[Calibration of Security Models](https://github.com/onConsensus/website/wiki/Calibration-of-Security-Models) · [Security Monitoring for Model Drift](https://github.com/onConsensus/website/wiki/Security-Monitoring-for-Model-Drift) · [Experiments and Evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation)
