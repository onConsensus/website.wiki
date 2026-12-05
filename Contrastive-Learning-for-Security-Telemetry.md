**Question. Can unlabeled telemetry help a model learn useful representations before analysts supply incident labels?**

Contrastive learning trains a representation using relationships between examples. A positive pair is selected to express a relationship the model should preserve; other candidates act as negatives in the learning objective. These terms describe the training task. They do not automatically mean malicious and benign activity.

## Understand the objective

Contrastive Predictive Coding learns representations by predicting future observations in a latent space. Its InfoNCE objective distinguishes a positive continuation from sampled alternatives. The sampling assumptions matter to the paper's information-theoretic interpretation. [van den Oord, Li, and Vinyals, 2018](https://arxiv.org/abs/1807.03748)

SimCLR instead constructs two augmented views of an image, encodes them, and uses a projection head with a contrastive objective. Its experiments show that augmentation choices, projection, and training configuration matter for the evaluated visual tasks. A security-telemetry adaptation needs its own definition of valid views and its own evidence of usefulness. [Chen and colleagues, ICML 2020](https://proceedings.mlr.press/v119/chen20j.html)

## Work a contrastive calculation

For one anchor, suppose a simple InfoNCE-style objective has one positive candidate and two negatives. Let the already temperature-scaled similarity scores be:

| Candidate | Score | Exponentiated score |
| --- | ---: | ---: |
| Positive | `ln(4)` | 4 |
| Negative A | `ln(2)` | 2 |
| Negative B | 0 | 1 |

The normalized weight of the positive is `4 / (4 + 2 + 1) = 4/7`. Its loss contribution is `−ln(4/7) = ln(7/4)`, approximately **0.560**. This invented example illustrates one term, without claiming to reproduce every sampling and averaging choice in either paper.

That normalized weight is a probability within this candidate-selection objective. It is not a calibrated probability that the anchor represents an incident. A downstream detector needs a target definition, labels, and a separate assessment.

## Decide which transformations preserve meaning

For an authorized telemetry study, begin by writing the invariance you want. Perhaps a formatting change should preserve the representation while an authorization-result change should not. Demonstrate this with paired records before training. Dropping a permission event or reordering timestamps could erase the very behavior the detector must recognize.

Likewise, two different sessions may represent the same benign workflow. Treating them as negatives can push related behavior apart. Record how candidates are sampled, how duplicates are handled, and how hosts and sessions are separated across evaluation boundaries. These are proposed experimental controls, not findings about a deployed security model.

## Evaluate what transferred

Hold the downstream labels and evaluation period fixed. Compare a simple feature baseline, the same encoder trained from scratch, and the pretrained encoder. State whether the encoder is frozen or fine-tuned. Account for unlabeled pretraining data and compute so the comparison's resource budget is visible.

Evaluate performance at a fixed analyst budget, including software versions and rare incident types. Inspect whether representations preserve site or device identifiers that help on the test split but fail elsewhere. If the model handles protected telemetry, assess its privacy separately: an objective that does not require incident labels does not make the training records public or remove their influence.

## Exercise

Add a third negative with score `ln(4)` to the worked example while leaving all existing scores unchanged. What is the new loss, and does the increase prove the model became worse at detecting incidents?

**Answer.** The positive weight becomes `4/11`, so the loss is `ln(11/4)`, approximately **1.012**. The comparison set changed. This increase does not establish a change in incident-detection performance; evaluate that separate task on an unchanged held-out protocol.

Related guides · [Neural Networks and Gradient Descent](https://github.com/onConsensus/website/wiki/Neural-Networks-and-Gradient-Descent) · [Calibration of Security Models](https://github.com/onConsensus/website/wiki/Calibration-of-Security-Models) · [Reproducible Experiments](https://github.com/onConsensus/website/wiki/Reproducible-Experiments-for-Secure-Machine-Learning)
