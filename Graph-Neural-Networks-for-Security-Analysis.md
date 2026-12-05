**Question. What does a graph model learn from relationships between system events, and what must an evaluation preserve?**

Security telemetry contains relationships: a process reads a file, starts another process, or communicates through a socket. A graph represents entities as nodes and interactions as edges. Its definition matters as much as the model: record node identity, edge direction and type, timestamps, and which observations are available when a prediction is made.

## Learn an aggregation rule

GraphSAGE learns functions that aggregate a node's neighborhood features, allowing embeddings to be generated for previously unseen nodes with suitable features and neighborhoods. Its forward pass combines a node's representation with an aggregate of its neighbors, applies learned weights and a nonlinearity, and normalizes the result. Multiple layers incorporate information from progressively farther neighborhoods. The original experiments concern citation, social, and protein-interaction graphs. [Hamilton, Ying, and Leskovec, 2017](https://arxiv.org/abs/1706.02216)

This mechanism supplies a representation. Whether that representation helps detect a security incident remains an empirical question for the chosen data and task.

## Work one neighborhood update

Consider an invented process node with feature vector `h = [1, 0]`. Its two observed neighbors have vectors `[0, 2]` and `[2, 0]`. Use a mean aggregator, concatenate the process and neighbor vectors, apply the matrix below, use ReLU, and normalize to unit length.

| Step | Calculation | Result |
| --- | --- | --- |
| Neighbor mean | `([0, 2] + [2, 0]) / 2` | `[1, 1]` |
| Concatenation | `[h, mean]` | `[1, 0, 1, 1]` |
| Linear transformation | Matrix rows `[1, 0, 1, 0]` and `[0, 1, 0, 1]` | `[2, 1]` |
| ReLU | Keep positive coordinates | `[2, 1]` |
| Normalization | Divide by `sqrt(2² + 1²)` | Approximately `[0.894, 0.447]` |

These chosen weights illustrate a GraphSAGE-style update; they are not a trained detector. A classifier would still need to map the resulting representation to a defined target and be evaluated independently.

## Read a security application

Kairos studies intrusion detection and investigation using whole-system provenance. Its temporal graph architecture predicts event types from prior graph context, uses reconstruction errors to identify anomalous activity, and constructs smaller investigation graphs. It uses a temporal graph network with a UniMP encoder; the simple GraphSAGE calculation above is a separate teaching example. Its threat model trusts the operating system, audit framework, analysis code, and integrity of the recorded provenance. Preserve those assumptions when interpreting its experimental results. [Cheng and colleagues, IEEE S&P 2024](https://arxiv.org/abs/2308.05034)

## Design a reproducible study

For a proposed detector comparison, freeze the graph-construction version before testing. Compare the graph model with an event-feature baseline under the same temporal holdout, incident labels, and review capacity. Report graph-build cost, memory, prediction latency, and investigation effort alongside detection metrics.

Check whether training and test partitions share hosts, sessions, or incident descendants. Explain whether the goal is transfer to new nodes in a known environment or to a new organization. A new identifier does not necessarily imply an independent case. Include authorized tests of missing and delayed audit events, then describe how those changes affect the available evidence.

## Exercise

The second neighbor, `[2, 0]`, became observable only after the alert deadline. Recompute the embedding using the one available neighbor. What is wrong with using the original value during evaluation?

**Answer.** The mean becomes `[0, 2]`, concatenation becomes `[1, 0, 0, 2]`, and the transformed vector is `[1, 2]`. Normalization gives approximately `[0.447, 0.894]`. The original embedding used future information and therefore evaluated a different prediction task.

Related guides · [Attention and Transformers for Log Analysis](https://github.com/onConsensus/website/wiki/Attention-and-Transformers-for-Log-Analysis) · [Data Curation and Label Quality](https://github.com/onConsensus/website/wiki/Data-Curation-and-Label-Quality-for-Security-Research) · [Evaluating Machine Learning for Intrusion Detection](https://github.com/onConsensus/website/wiki/Evaluating-Machine-Learning-for-Intrusion-Detection)
