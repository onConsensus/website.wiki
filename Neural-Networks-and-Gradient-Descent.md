A sorting machine assigns a score to each parcel from a measurement such as its width. Training adjusts the rule that produces the score. Inference applies the resulting rule to another measurement. A party that can verify one inference has answered a different question from a researcher asking how well the rule works on future parcels.

## A network small enough to check by hand

Let the input be a normalized measurement $x$. One hidden unit computes $h=\max(0,wx)$, a rectified linear unit, or ReLU. The output is $s=vh$. Here $w$ and $v$ are learned weights. A deep network composes many such transformations. This example keeps one hidden unit so every calculation is visible. The measured training target $y$ supplies a loss $L=(s-y)^2/2$. A smaller loss means a closer prediction on this example. [Goodfellow, Bengio and Courville, *Deep Learning*, chapter 6](https://www.deeplearningbook.org/contents/mlp.html)

## Worked example — one training step

Use $x=2$, $y=1$, $w=1$, and $v=1$. The forward pass yields $h=2$, $s=2$, and $L=0.5$. The network predicts too large a score. Backpropagation applies the chain rule to compute how a small change in each weight affects the loss. Because $wx$ is positive here, the derivative of the ReLU at that point is one. [Rumelhart, Hinton and Williams, 1986](https://doi.org/10.1038/323533a0)

| Quantity | Value at the original weights |
| --- | ---: |
| Derivative of the loss with respect to the score, $s-y$ | 1 |
| Derivative with respect to $v$, $(s-y)h$ | 2 |
| Derivative with respect to $w$, $(s-y)vx$ | 2 |

With a learning rate of 0.1, update both weights from the same original state. Each becomes $1-0.1\times2=0.8$. The next forward pass gives $h=1.6$, $s=1.28$, and $L=0.0392$. This one example improved. Accuracy on new parcels still needs a separate evaluation with data that reflects the intended use.

## What changes when parties share the work?

Suppose one organisation supplies the parcel measurement and another owns the weights. The model owner can disclose the weights, evaluate a protected representation of the input, or use a service whose execution environment the parties trust. Each choice exposes different information. If an evaluator rounds the weights to integers or replaces the activation with a polynomial, the encoded network has changed. Its predictions must be compared with the network the researcher actually evaluated.

A replicated registry can record which model digest a service approved. A proof system can attest that a score follows from a specified arithmetic circuit. A held-out experiment can estimate how often the score is useful. An evaluation report should identify which of these claims it tested.

## Exercise

An auditor receives a valid proof that this network returned 1.28 for the example after training. Does this establish that the training procedure used a learning rate of 0.1 or that the next parcel will receive a good score?

**Answer.** Those conclusions require more evidence. A proof about the forward pass fixes an input, weights, and computation. Several training histories could lead to the same weights. Predictive performance also depends on the data the model will encounter. The auditor needs training evidence for the first question and independent evaluation for the second.

Related reading · [SNARKs and STARKs](https://github.com/onConsensus/website/wiki/SNARKs-and-STARKs) · [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) · [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab)