**Question. How can a smaller model learn from larger models, and when does that transfer protect the teachers' training data?**

Knowledge distillation trains a student using outputs supplied by a teacher or ensemble. Hinton, Vinyals, and Dean describe matching softened teacher probabilities, optionally combined with ordinary labeled training. The student can have a different deployment footprint. Model compression and training-data privacy are separate claims requiring separate evidence. [Distilling the Knowledge in a Neural Network, 2015 preprint](https://arxiv.org/abs/1503.02531)

## Understand a softened target

Temperature changes the softmax distribution: `q_i(T) = exp(z_i/T) / sum_j exp(z_j/T)`. The original distillation method uses the same temperature for teacher and student in the soft-target loss. If combining that loss with a hard-label loss, the paper discusses scaling the soft-target contribution by `T²` to account for its gradient scale. [Hinton, Vinyals, and Dean](https://arxiv.org/abs/1503.02531)

In an invented two-class example, take teacher logits `[ln(4), 0]`. At temperature 1 the target is `[4/5, 1/5] = [0.8, 0.2]`. At temperature 2 the exponentiated logits become `[2, 1]`, producing `[2/3, 1/3]`. The second distribution communicates more weight on the alternative class. This calculation establishes how a target changes; it does not establish that either target improves the student's security decisions.

## Add a defined privacy mechanism

Private Aggregation of Teacher Ensembles, or PATE, trains teachers on disjoint partitions of sensitive data. The student receives labels chosen through a noisy aggregation mechanism applied to teacher votes. Individual teachers and their raw votes remain private. The original paper analyzes differential privacy for this release process, allowing the trained student to be shared under the resulting guarantee. [Papernot and colleagues, ICLR 2017](https://arxiv.org/abs/1610.05755)

For a second teaching example, ten teachers cast seven votes for benign and three for incident. Suppose additive perturbations are `−1` and `+2`. The noisy counts become six and five, so the released label is benign. The same original counts with perturbations `−3` and `+2` would release incident instead. These chosen numbers illustrate noisy selection; they do not define a secure noise scale or establish a privacy budget.

The privacy claim requires a neighboring-dataset definition, a calibrated mechanism, and accounting for queries to the teachers. The partitioning must ensure that a protected unit influences only the permitted number of teachers. A record-level analysis does not automatically protect a person whose records occur throughout the partitions. [Papernot and colleagues](https://arxiv.org/abs/1610.05755)

## Plan a security application

A proposed study could train an inexpensive student to prioritize events using an ensemble of internal detectors. Specify the student's authorized transfer inputs and private release interface. The original student procedure uses public or nonsensitive transfer inputs, with access to protected teacher records limited to the accounted noisy-label interface. Sensitive transfer examples need their own privacy analysis. Count teacher queries and preserve the accounting configuration with the model version. [Papernot and colleagues](https://arxiv.org/abs/1610.05755)

Compare the student with an independently trained model of the same size under the same test population and analyst budget. Report inference cost, incident detection, calibration, and uncertainty. Avoid treating agreement with the teacher as a substitute for correctness: a student can inherit a teacher's systematic errors.

Keep raw vote logs, teacher checkpoints, and nonprivate diagnostic outputs inside the stated confidentiality boundary. Publishing them would create additional disclosures outside the analyzed label interface. Record what is actually released alongside the model's provenance.

## Exercise

A person's telemetry appears in three teacher partitions, but the proposed privacy argument assumes each protected person influences only one teacher. Does using ten teachers fix the mismatch?

**Answer.** No. Changing the teacher count does not restore the assumed contribution bound. Partition by the intended privacy unit or use an analysis that accounts for its actual influence, then reassess the mechanism and query budget before making the person-level claim.

Related guides · [Differentially Private Deep Learning](https://github.com/onConsensus/website/wiki/Differentially-Private-Deep-Learning) · [Federated Learning and Secure Aggregation](https://github.com/onConsensus/website/wiki/Federated-Learning-and-Secure-Aggregation) · [Model Provenance](https://github.com/onConsensus/website/wiki/Model-Provenance-and-Supply-Chain-Integrity)
