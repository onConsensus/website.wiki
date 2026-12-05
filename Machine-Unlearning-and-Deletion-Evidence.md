Machine unlearning addresses how a model should change when specified training information is removed. Cybersecurity applications include removing telemetry, incorrectly labeled incidents, or records outside the agreed training scope. A useful claim identifies the intended model behavior and covered artifacts.

## Define the retraining reference

The natural reference is training the specified procedure again on the retained dataset. Specify preprocessing, feature selection, initialization, hyperparameters, and ensemble structure. With randomized training, equivalence concerns output distributions rather than necessarily identical parameter files. Retained correlated data may still support similar predictions.

An approximate unlearning method needs an explicit distance or indistinguishability definition and assumptions. Guo and colleagues formalize certified removal and develop a mechanism for regularized linear classifiers with suitable convex losses. Their result does not certify arbitrary neural-network edits. Matching accuracy on a benchmark is useful evidence about utility, but does not establish the formal removal guarantee. [2]

## Retraining can be localized by design

SISA training partitions data into shards, trains isolated models, processes each shard in slices, and aggregates their predictions. Checkpoints allow retraining to restart before an affected slice. The relevant reference retains that training architecture; comparison with a newly trained monolithic model asks a different question. Partitioning trades training and storage choices against predictive quality and deletion cost. [1]

## Worked example: count the recomputed work

Consider a synthetic schedule with three fixed shards. Each has four slices of 1,000 records. At stage j, train for one epoch over all records in slices 1 through j, then checkpoint. One complete shard therefore requires `1,000 + 2,000 + 3,000 + 4,000 = 10,000` record presentations.

A deletion concerns one record in shard B, slice 3. Assuming earlier state and shared preprocessing were independent of it, restore B's checkpoint after stage 2. Recompute:

| Stage | Retained records presented |
|---|---:|
| 3 | 2,999 |
| 4 | 3,999 |
| Total | 6,998 |

Rebuilding all shards with the same fixed assignments and schedule requires `10,000 + 9,998 + 10,000 = 29,998` presentations. Localized replay uses approximately 23.3% of that count. Actual time savings depend on hardware, checkpoint loading, aggregation, and validation. Each stage revisits earlier slices; counting only newly introduced records would understate the work.

## Assemble evidence for the complete scope

For an engineering review, maintain a deletion manifest that maps the request to source records, duplicates, derived features, affected training runs, and deployed model versions. Record the selected method, its assumptions, replay inputs, replacement artifact hashes, and validation results.

Review checkpoints, optimizer state, cached features, training snapshots, downstream models, exported models, and backup copies as separate artifacts. Shared preprocessing fitted on the removed information can require additional recomputation. Retire superseded serving versions and record how retained backups are restricted and eventually removed under the applicable retention policy.

A signed manifest supports accountability for recorded actions. Its signature does not demonstrate that every copy disappeared or that an approximate method meets a mathematical guarantee. Separate verified actions, empirical measurements, theoretical claims, and remaining scope limitations in the report.

## Exercise

The same record also appears in shard C, slice 2. Under the example's schedule, how much replay is needed in total?

**Answer.** C must restart after stage 1 and present `1,999 + 2,999 + 3,999 = 8,997` retained records. Together with B, that is `8,997 + 6,998 = 15,995` presentations. Updating B alone would leave the second training contribution unaddressed; the manifest must track both copies and their descendants.

## Primary sources

1. Bourtoule and colleagues. [Machine Unlearning](https://arxiv.org/abs/1912.03817). IEEE Symposium on Security and Privacy, 2021.
2. Guo, Goldstein, Hannun, and van der Maaten. [Certified Data Removal from Machine Learning Models](https://proceedings.mlr.press/v119/guo20c.html). ICML, 2020.

## Related guides

[Model Provenance and Supply Chain Integrity](https://github.com/onConsensus/website/wiki/Model-Provenance-and-Supply-Chain-Integrity) · [Consensus for Model Registries](https://github.com/onConsensus/website/wiki/Consensus-for-Model-Registries) · [Differentially Private Deep Learning](https://github.com/onConsensus/website/wiki/Differentially-Private-Deep-Learning)
