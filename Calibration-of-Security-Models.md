Calibration asks whether a security model's probabilities agree with observed event frequencies. If a model assigns an incident probability of 0.8 to many comparable sessions, approximately 80% should be incidents in the population being evaluated. A useful ranking can still produce misleading probabilities, which affects decisions about review effort and expected loss.

## Specify what the probability means

Define the event, observation unit, prediction horizon, and population first: for example, “this session will be confirmed as an account compromise within seven days.” Pending investigations need a consistent labeling policy. A score for the most likely class and a probability for a particular incident class are different evaluation targets. Multiclass calibration requires care beyond inspecting only the winning score. [2]

The population property for binary outcomes is `P(Y = 1 | p(X) = s) = s`. Finite datasets provide estimates, with sampling uncertainty; agreement in a few bins does not establish that equality everywhere. [2]

## Worked example: an accurate average hides two errors

Consider this synthetic, fully labeled evaluation set:

| Incident probability | Sessions | Confirmed incidents | Observed incident frequency |
|---|---:|---:|---:|
| 0.8 | 50 | 30 | 0.6 |
| 0.2 | 50 | 20 | 0.4 |

The average prediction is 0.5 and the overall incident frequency is also 0.5. Nevertheless, each group differs from its predicted probability by 0.2. The weighted absolute calibration gap using these two bins is `0.5 × 0.2 + 0.5 × 0.2 = 0.20`.

Merging both groups into one bin would report zero gap. This arithmetic illustrates why an evaluation must disclose its binning scheme and show the underlying counts.

The binary Brier score, the average of `(p − y)²`, is:

`[30(0.2²) + 20(0.8²) + 20(0.8²) + 30(0.2²)] / 100 = 0.28`.

A constant prediction of 0.5 obtains 0.25 on this same dataset while discarding the ranking. Report probability quality alongside discrimination and operational decision quality; one number cannot express every objective.

## Fit a calibrator and evaluate it separately

Temperature scaling divides a neural network's logits by a learned positive scalar before applying softmax. Guo and colleagues fit that scalar on validation data. The transformation preserves the highest-scoring class, so it can change confidence without changing the usual argmax classification accuracy. Its empirical success on studied datasets is not a guarantee for every security deployment. [1]

A practical study should reserve separate data for model fitting, calibrator fitting, and final assessment. Keep related sessions from leaking across those roles. Report sample counts, reliability plots, and uncertainty alongside scalar metrics. Select the calibration method before examining the final test results; repeated choices against that test set turn it into development data.

Inspect relevant sites, device classes, and incident categories when enough labeled examples exist. A pooled result can conceal subgroup errors, and sparse subgroups require wider uncertainty. Record the model, calibrator, event definition, and evaluation population together so another researcher can reproduce the claim.

## Exercise

The 50 sessions scored at 0.8 come from two sites with 25 sessions each. Site A has 20 incidents; site B has 10. What does the pooled frequency hide?

**Answer.** Site A's observed frequency is `20/25 = 0.8`; site B's is `10/25 = 0.4`. Pooling gives 0.6 and hides the different errors. These small samples support further investigation, not a guarantee about future probabilities at either site.

## Primary sources

1. Guo, Pleiss, Sun, and Weinberger. [On Calibration of Modern Neural Networks](https://proceedings.mlr.press/v70/guo17a.html). ICML, 2017.
2. Vaicenavicius and colleagues. [Evaluating model calibration in classification](https://proceedings.mlr.press/v89/vaicenavicius19a.html). AISTATS, 2019.

## Related guides

[Evaluating Machine Learning for Intrusion Detection](https://github.com/onConsensus/website/wiki/Evaluating-Machine-Learning-for-Intrusion-Detection) · [Conformal Prediction and Abstention](https://github.com/onConsensus/website/wiki/Conformal-Prediction-and-Abstention) · [Reproducible Experiments for Secure Machine Learning](https://github.com/onConsensus/website/wiki/Reproducible-Experiments-for-Secure-Machine-Learning)
