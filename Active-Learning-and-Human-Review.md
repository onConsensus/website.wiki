**Question. Which security examples should people label next, and how should the resulting model be evaluated?**

Active learning lets a model influence which unlabeled examples receive human review. The objective is to improve learning per unit of labeling effort. That objective differs from maximizing the number of incidents found today or estimating the incident rate in incoming traffic. Specify which objective the review queue serves.

## Make the learning loop explicit

Start with a labeled seed set, fit a model, select examples from an eligible pool, obtain labels, and update the model. Lewis and Gale studied uncertainty sampling for text classification: the learner requests labels for examples about which it is uncertain. Their results motivate a strategy, rather than guaranteeing label savings for every security dataset. [1]

For a binary model, scores near its decision boundary can identify useful queries. However, confidence can be misleading, and a model may confidently misclassify an unfamiliar population. A proposed study can mix uncertainty-driven selection with random exploration and diversity constraints. Record the selector, model version, eligible pool, query probability where applicable, and human effort per example.

## Worked example: selective review changes the denominator

Consider a frozen model evaluated on a pool of 1,000 sessions. Before obtaining labels, its scores divide the pool into 200 uncertain and 800 confident sessions. For this illustrative audit, randomly sample 40 sessions without replacement from each group. Keep these audit labels outside model fitting.

| Score group | Pool size | Reviewed | Model errors found | Sampling fraction |
|---|---:|---:|---:|---:|
| Uncertain | 200 | 40 | 12 | 0.20 |
| Confident | 800 | 40 | 4 | 0.05 |

The raw reviewed error rate is `16/80 = 20%`. It gives equal weight to the two groups, even though one group contains four times as many sessions.

Using the known population proportions, the estimated pool error rate is `0.20 × (12/40) + 0.80 × (4/40) = 14%`. Equivalently, inverse sampling weights estimate `12/0.20 + 4/0.05 = 140` errors among 1,000 sessions.

This calculation requires random sampling within each declared group and reliable labels. It estimates the error of the frozen model on this pool, with sampling uncertainty; it does not identify every erroneous session or evaluate a model subsequently trained on these labels. The example illustrates an auditable sampling design, not a universal correction for any review queue.

## Use weighting with its actual assumptions

Importance Weighted Active Learning chooses whether to request a label using a recorded probability and weights queried examples by its reciprocal. Beygelzimer and colleagues analyze statistical consistency and label complexity under their specified learning assumptions. Their framework addresses selection bias; its guarantees do not automatically transfer to an arbitrary heuristic selector. [2]

For a general population estimate, relevant examples need nonzero inclusion probabilities. A queue that deterministically excludes a whole region cannot reveal that region's error without additional information or assumptions. Very small probabilities produce large weights and potentially unstable estimates. Weighting also does not correct inaccurate labels or evaluation on a model fitted to the same answers.

Maintain a separate audit stream sampled independently of the acquisition policy. Compare active selection with random selection under the same labeling budget, initial data, and evaluation population. Count review time as well as labels: difficult queries may take longer. Use an explicit abstention and adjudication process when reviewers cannot determine an outcome.

Document repeated evaluation decisions through [sequential testing](https://github.com/onConsensus/website/wiki/Sequential-Testing-and-Alert-Evaluation), and keep [calibration](https://github.com/onConsensus/website/wiki/Calibration-of-Security-Models), [label quality](https://github.com/onConsensus/website/wiki/Data-Curation-and-Label-Quality-for-Security-Research), and [reproducibility](https://github.com/onConsensus/website/wiki/Reproducible-Experiments-for-Secure-Machine-Learning) as separate checks.

## Exercise

The next acquisition round labels only uncertain sessions. Forty labels reveal 12 errors. Can 30% be reported as the model's error rate over all 1,000 sessions?

**Answer.** No. `12/40 = 30%` describes the reviewed sample. Under random selection within the uncertain group, it estimates that group's error, but there is no new information about the 800 confident sessions. Retain an independent audit or a sampling design that also covers those sessions; labeling more uncertain examples cannot fill that missing denominator.

## Primary sources

1. Lewis and Gale. [A Sequential Algorithm for Training Text Classifiers](https://arxiv.org/abs/cmp-lg/9407020). SIGIR, 1994.
2. Beygelzimer, Dasgupta, and Langford. [Importance Weighted Active Learning](https://cseweb.ucsd.edu/~dasgupta/papers/iwal-icml.pdf). ICML, 2009.
