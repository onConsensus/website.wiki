Three organisations train a classifier to prioritise suspicious service sessions. A review committee must decide whether to run a candidate in shadow mode, send its alerts to analysts, or keep the current model. This lab asks you to make one defensible decision from a small evidence packet. All model names, measurements, and policies below are fictional.

## Research question and release rule

Can candidate B find more incident-related sessions while keeping the daily queue within 20 reviews? For this exercise, the team requires an evaluation of the exact serving bundle on a later held-out day and a queue of at most 20 alerts on that day. Both models score the same 200 sessions. Investigators independently label 20 incident-related and 180 benign. Each flagged session consumes one review slot. Freeze the unit of analysis, decision thresholds, label window, and review capacity before looking at the results. [Pineau and colleagues, JMLR 2021](https://www.jmlr.org/papers/v22/20-303.html)

| Held-out observation | Current model A | Candidate B |
| --- | ---: | ---: |
| Incident-related sessions flagged | 15 | 16 |
| Benign sessions flagged | 3 | 9 |
| Incident-related sessions missed | 5 | 4 |
| Benign sessions left unflagged | 177 | 171 |

A generates 18 alerts and B generates 25. Recall rises from 75% to 80%, while precision falls from 15/18 (83.3%) to 16/25 (64%). Across the full day, B gains one detection on net and adds seven reviews. The table leaves open whether the two models caught the same individual sessions. Neither aggregate tells us how many incidents the first 20 alerts cover. To compare at a fixed budget, preserve the ranking or collect the labels of the cases that fall within each model’s top 20. [Axelsson, *The Base-Rate Fallacy and the Difficulty of Intrusion Detection*](https://people.scs.carleton.ca/~soma/id-2007w/readings/axelsson-base-rate.pdf)

## Inspect the accompanying evidence

| Record in the packet | What the committee can establish | What still needs checking |
| --- | --- | --- |
| The registry committed an approval for bundle B17. | Replicas agree on the approved identifier under the registry’s rules. | The runtime reports the digest it actually loaded. A committed release can precede deployment. |
| The signed evaluation names B16. B17 uses a new tokenizer. | The team can attribute the table to B16. | B17 needs a matched evaluation under the stated rule. The weights alone cannot establish equivalent inputs. |
| The training log records a completed secure aggregation round. | The specified participants produced an aggregate under the protocol’s assumptions. | A privacy claim about a released model needs a defined protected unit, mechanism, and accounting. |
| A verifier accepted an inference proof for one test case. | The output satisfies the checked computation for the public statement and bound model. | One verified prediction cannot estimate recall, precision, or analyst demand on later traffic. |

**Decision.** Keep A on the analyst queue under the stated rule. B16 exceeds the workload limit, and the packet supplies no matching evaluation for B17. A separately authorised shadow evaluation of B17 can collect prospective scores, label arrivals, reviewer workload, and performance by site. Document the procedure before selecting a replacement threshold, then test the chosen threshold on fresh data.

## Run a fixed-budget comparison

This separate six-session example includes the rankings missing from the larger table. Both models get the same three review slots. Larger scores receive priority, with session ID breaking ties. The program uses only Python’s standard language features.

```python
# Session ID, confirmed incident label, score from A, score from B
sessions = [
    ("s1", 1, 0.90, 0.90), ("s2", 0, 0.80, 0.40),
    ("s3", 1, 0.30, 0.80), ("s4", 0, 0.70, 0.70),
    ("s5", 1, 0.40, 0.30), ("s6", 0, 0.10, 0.20),
]
budget = 3
for model, column in [("A", 2), ("B", 3)]:
    ranked = sorted(sessions, key=lambda row: (-row[column], row[0]))
    reviewed = ranked[:budget]
    detections = sum(row[1] for row in reviewed)
    print(model, [row[0] for row in reviewed], detections)
```

A selects s1, s2, and s4, finding one incident-related session. B selects s1, s3, and s4, finding two. Change the budget to one and both select s1. A comparison at one review budget can therefore give a different conclusion at another. These invented scores illustrate a test a team can rerun on a separately labeled, held-out dataset.

## Choose a part of the investigation

- **Learn the calculation.** Trace [Neural networks and gradient descent](https://github.com/onConsensus/website/wiki/Neural-Networks-and-Gradient-Descent) and rerun the paired comparison in [Reproducible experiments for secure machine learning](https://github.com/onConsensus/website/wiki/Reproducible-Experiments-for-Secure-Machine-Learning).
- **Protect training and inference.** Compare [Federated learning and secure aggregation](https://github.com/onConsensus/website/wiki/Federated-Learning-and-Secure-Aggregation), [Differentially private deep learning](https://github.com/onConsensus/website/wiki/Differentially-Private-Deep-Learning), [Neural network inference on encrypted data](https://github.com/onConsensus/website/wiki/Neural-Network-Inference-on-Encrypted-Data), and [Zero-knowledge proofs for machine learning](https://github.com/onConsensus/website/wiki/Zero-Knowledge-Proofs-for-Machine-Learning). Identify which party sees raw records, individual updates, weights, and outputs in each design.
- **Coordinate participants.** Work through [Distributed training and AllReduce](https://github.com/onConsensus/website/wiki/Distributed-Training-and-AllReduce), [Decentralized learning and gossip SGD](https://github.com/onConsensus/website/wiki/Decentralized-Learning-and-Gossip-SGD), [Byzantine-robust learning](https://github.com/onConsensus/website/wiki/Byzantine-Robust-Learning), and [Consensus for model registries](https://github.com/onConsensus/website/wiki/Consensus-for-Model-Registries). Decide when workers need a numerical aggregate and when operators need a durable release decision.
- **Review a running service.** Use [Threat modeling an AI service](https://github.com/onConsensus/website/wiki/Threat-Modeling-an-AI-Service), [Evaluating machine learning for intrusion detection](https://github.com/onConsensus/website/wiki/Evaluating-Machine-Learning-for-Intrusion-Detection), [Model provenance and supply-chain integrity](https://github.com/onConsensus/website/wiki/Model-Provenance-and-Supply-Chain-Integrity), [Confidential computing and attested inference](https://github.com/onConsensus/website/wiki/Confidential-Computing-and-Attested-Inference), [Security monitoring for model drift](https://github.com/onConsensus/website/wiki/Security-Monitoring-for-Model-Drift), and [Retrieval-augmented generation and access control](https://github.com/onConsensus/website/wiki/Retrieval-Augmented-Generation-and-Access-Control) to build an evidence request for a model that handles protected data.

## Extend the evidence packet

Use these proposed follow-up investigations to connect the lab to the newer guides. Keep all additional measurements separate from the fictional results above.

| Follow-up question | Investigation and expected output |
| --- | --- |
| Does B17's score of 0.9 mean a 90% incident probability? | Use [Calibration of security models](https://github.com/onConsensus/website/wiki/Calibration-of-Security-Models) to specify a new labeled assessment. Then use [Conformal prediction and abstention](https://github.com/onConsensus/website/wiki/Conformal-Prediction-and-Abstention) to define and evaluate a referral policy. Report set coverage and accepted-prediction error separately. |
| Would a transformer improve the detector? | Follow [Attention and transformers for log analysis](https://github.com/onConsensus/website/wiki/Attention-and-Transformers-for-Log-Analysis) and [Data curation and label quality](https://github.com/onConsensus/website/wiki/Data-Curation-and-Label-Quality-for-Security-Research). Produce a comparison against a simple baseline with session boundaries, prediction timing, and unresolved labels documented. |
| A training record must be removed; which artifacts change? | Apply [Machine unlearning and deletion evidence](https://github.com/onConsensus/website/wiki/Machine-Unlearning-and-Deletion-Evidence). Produce a manifest linking source records, derived data, training checkpoints, replacement models, and serving versions. |
| Two shards supply the permissions for the training job; one reply is delayed. | Use [Atomic cross-shard transactions](https://github.com/onConsensus/website/wiki/Atomic-Cross-Shard-Transactions) to identify the evidence still needed before releasing a prepared permit or issuing a replacement. |
| The registry is rebuilt after a failure; should it rerun the current classifier? | Follow [Deterministic replay and event sourcing](https://github.com/onConsensus/website/wiki/Deterministic-Replay-and-Event-Sourcing). Recover the recorded decision, identify the snapshot boundary, and keep a new inference experiment separate from historical reconstruction. |

## Plan a follow-up model study

Suppose a proposed candidate B18 changes its event representation, uses unlabeled pretraining, and selects additional cases for analyst labeling. This is a new fictional research proposal; the existing B16 and B17 measurements above do not evaluate it.

| Research task | Evidence to prepare |
| --- | --- |
| Determine what the representation uses | Follow [Graph neural networks](https://github.com/onConsensus/website/wiki/Graph-Neural-Networks-for-Security-Analysis) and [Contrastive learning](https://github.com/onConsensus/website/wiki/Contrastive-Learning-for-Security-Telemetry). Record a prediction deadline, graph-construction version, and justified transformations. Compare an event-feature baseline, a model trained from scratch, and a pretrained model on the same cases. |
| Investigate a private teacher alternative | Use [Knowledge distillation and private teacher ensembles](https://github.com/onConsensus/website/wiki/Knowledge-Distillation-and-Private-Teacher-Ensembles). Identify teacher partitions, the privacy unit, permitted student inputs, noisy-label releases, and query accounting before making a privacy claim. |
| Allocate human review without losing evaluation coverage | Use [Active learning and human review](https://github.com/onConsensus/website/wiki/Active-Learning-and-Human-Review). Keep acquisition labels distinct from an audit of the frozen candidate, and record the sampling design and adjudication policy. |
| Evaluate the deployment's effect | Use [Causal inference](https://github.com/onConsensus/website/wiki/Causal-Inference-for-Security-Experiments) to specify the intervention and assignment unit. Use [Sequential testing](https://github.com/onConsensus/website/wiki/Sequential-Testing-and-Alert-Evaluation) to define when evidence may be inspected and which stopping rule applies. |

**Study deliverable.** Produce a versioned proposal naming each comparison, its data, its denominator, and the decision it supports. If several components change together, add comparisons that can assess their individual contributions. Filling in this proposal supplies a plan; new observations are still required to evaluate B18.

## Exercise

Tomorrow B17 passes its bundle checks and generates exactly 20 alerts from 200 sessions. The investigation team has labeled only those 20. Can the committee report recall for the day?

**Answer.** It can count reviewed alerts and calculate their precision once all 20 labels are known. Recall also needs the number of incident-related sessions among the 180 unflagged sessions. Record that missing denominator. A suitable independent adjudication process, or a sampling design with reported uncertainty, can support a later recall estimate.