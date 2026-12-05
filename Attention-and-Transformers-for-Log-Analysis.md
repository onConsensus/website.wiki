**Question. What does a transformer learn from a sequence of system events, and what would make its security evaluation credible?**

A log sequence records events in a context: a session, process, host, or request. A transformer can build representations that depend on relationships between events. Start with [Neural networks and gradient descent](https://github.com/onConsensus/website/wiki/Neural-Networks-and-Gradient-Descent), then keep three objects separate: the event representation, the training objective, and the operational decision made from the model's output.

## Understand one attention step

In scaled dot-product attention, learned query and key vectors determine weights, and those weights combine value vectors. For one query, `weights = softmax(scores)`, where `scores = qKᵀ / √d_k`. Multiple heads use different learned projections. Positional information supplies order information that a plain set of pairwise attention scores lacks. These are mechanisms introduced in the original transformer architecture. [Vaswani et al., 2017](https://arxiv.org/abs/1706.03762)

Consider an invented three-event window: `session_open`, `permission_check`, `file_read`. Suppose one query has **already scaled** scores `[0, ln(2), 0]`, and the corresponding scalar values are `[1, 4, 2]`. Exponentiation gives `[1, 2, 1]`, so the normalized weights are `[0.25, 0.50, 0.25]`. The output is `0.25×1 + 0.50×4 + 0.25×2 = 2.75`.

This example computes one internal feature. The weight 0.50 is neither an incident probability nor evidence that the permission check caused an incident. A downstream model and an evaluation dataset are still needed. Keep feature interpretation separate from [probability calibration](https://github.com/onConsensus/website/wiki/Calibration-of-Security-Models).

## Choose a learning task

LogBERT adapts BERT to log anomaly detection with two self-supervised objectives: predicting masked log keys and encouraging compact representations of normal sequences. A log parser first maps messages to event templates. The research trains on normal sequences and evaluates whether unusual sequences can be detected. Its results concern the studied datasets and experimental procedure. [Guo, Yuan, and Wu, 2021](https://arxiv.org/abs/2103.04475)

For a proposed extension, document the information available at decision time. A completed-session detector may inspect the full session. An immediate alert at event 5 cannot use event 9; a bidirectional model fed the completed session would measure a different task. Declare the window, event ordering, missing-event handling, parser version, and when labels become available.

## Design a useful comparison

Use an authorized, sanitized corpus and establish a simple baseline, such as event-count features with logistic regression. Compare both approaches under the same session and temporal split, tuning budget, and analyst workload. Report inference latency and memory alongside incident recall, precision, and alerts per day. These are proposed study controls; they are not results claimed by LogBERT.

Inspect failures by software version and event-template frequency. A new benign application release may produce unfamiliar templates. Test that case explicitly before interpreting an anomaly score as an incident finding. See [Data curation and label quality](https://github.com/onConsensus/website/wiki/Data-Curation-and-Label-Quality-for-Security-Research), [Intrusion-detection evaluation](https://github.com/onConsensus/website/wiki/Evaluating-Machine-Learning-for-Intrusion-Detection), and [Model drift](https://github.com/onConsensus/website/wiki/Security-Monitoring-for-Model-Drift).

## Exercise

An experiment randomly splits overlapping windows from the same session between training and testing. A second experiment keeps every session together and tests on a later week. The first scores better. What conclusion is justified?

**Answer.** The first split permits shared events and context across the boundary, so its score does not establish generalization to new sessions. The second addresses a more demanding temporal task, although repeated entities, preprocessing, and label quality still need inspection. Report both split definitions and investigate the difference; the score gap alone does not identify its cause.
