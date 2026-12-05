A transit agency wants to release a model trained on riders’ trip records. Its privacy statement needs to say what counts as one contribution. Removing one trip and removing every trip taken by a rider are different changes to the training set. A claim about trip-level privacy can cover the former even when a frequent rider contributes hundreds of trips.

## What the guarantee measures

For add-or-remove adjacency, two datasets are neighbors when one contains a single extra protected unit. A randomized training procedure $M$ has an $(\varepsilon,\delta)$ differential privacy guarantee if, for every neighboring pair $D,D'$ and every event $S$ in its possible outputs,

$$
\Pr[M(D)\in S]\le e^{\varepsilon}\Pr[M(D')\in S]+\delta.
$$

The probability is over the procedure’s randomness. The bound compares what observers could learn from the released output across neighboring inputs. The operator must identify the released artifacts as well as the protected unit. A central trainer can see the underlying records before computing the private update. [Abadi et al., *Deep Learning with Differential Privacy*](https://arxiv.org/abs/1607.00133)

## Worked example — clipping one gradient

A gradient gives the direction and magnitude of change in the loss for a parameter adjustment. Consider three example gradients for two parameters and a clipping norm of 2. If a gradient is longer than 2, shorten it to length 2 along the same direction.

| Gradient | Original length | Contribution after clipping |
| --- | ---: | --- |
| (3, 4) | 5 | (1.2, 1.6) |
| (0, 1) | 1 | (0, 1) |
| (−1, 0) | 1 | (−1, 0) |

The clipped sum is (0.2, 2.6). Add independent Gaussian noise to its coordinates. For illustration, suppose the noise, rounded for display, is (0.4, −0.2). Dividing the resulting sum by a fixed normalizer of three gives approximately **(0.2, 0.8)**. The optimizer can now use that vector. Clipping limits each example’s influence on the sum. The noise distribution, sampling rule and number of training steps enter the privacy accounting. This single draw cannot determine a privacy budget.

## What a reviewer should be able to reproduce

Record the neighboring-dataset definition, sampling procedure, clipping bound, noise multiplier, steps, accountant and chosen $\delta$. Check whether private information also enters published training metrics or the choice of checkpoint. A metric calculated directly on private examples can add a release to the privacy analysis. Calculations made only from an already private output use post-processing. [McMahan et al., *A General Approach to Adding Differential Privacy to Iterative Training Procedures*](https://arxiv.org/abs/1812.06210)

## Exercise

A rider contributes 20 trips, each clipped as a separate example. Can the agency describe its reported trip-level privacy budget as the budget for removing that rider?

**Answer.** Removing the rider can change 20 records. The reported single-trip bound addresses one such change. A rider-level claim needs an analysis covering the whole contribution, such as a design that samples riders and clips each rider’s combined update, with accounting for that procedure.

Related reading · [Secure multiparty computation](https://github.com/onConsensus/website/wiki/Secure-Multiparty-Computation) · [Private set intersection](https://github.com/onConsensus/website/wiki/Private-Set-Intersection) · [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab)