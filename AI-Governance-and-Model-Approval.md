**Question. What evidence and authority should a community require before a model becomes part of a security service?**

AI governance connects a technical evaluation to an accountable decision about use. It identifies who may approve deployment, which conditions apply, who observes outcomes, and when approval expires or must be revisited. Agreement on a model hash can preserve a common record while leaving these questions unresolved.

The workflow below is a proposed teaching design. Its thresholds and fictional results are not onConsensus policy or measurements from a deployed service.

## Define the decision and its owner

NIST's AI Risk Management Framework 1.0 organizes risk work through Govern, Map, Measure, and Manage. Its governance material calls for documented responsibilities, risk ownership, and review throughout the system lifecycle. The framework is voluntary guidance; this page's example approval process is an editorial construction. [1]

Specify the intended task, affected users, deployment environment, data access, and permitted actions. A detector that ranks alerts for analysts has a different authority boundary from an agent that disables accounts. Approving the first use does not implicitly approve the second.

Assign a person or body that can accept the residual risk and require a separate record of unresolved objections. Giving a reviewer a dashboard without the ability, time, or authority to stop deployment does not create effective oversight.

## Bind approval to a complete release bundle

Model Cards propose documentation of intended uses, evaluation conditions, and performance across relevant groups. A card supplies context for review; it does not independently verify its claims or authorize deployment. [2]

For a proposed security service, bind the following evidence to versioned artifacts:

| Review object | Evidence in the decision record |
|---|---|
| Model and runtime | Weights, architecture, tokenizer, preprocessing, dependency versions, and build provenance |
| Data and evaluation | Dataset versions, sampling and labeling procedures, independent test population, uncertainty, and baseline |
| Application behavior | Prompt templates, retrieval configuration, action permissions, rate limits, and human-review boundaries |
| Operational readiness | Staffing capacity, monitoring owner, escalation procedure, and tested recovery path |
| Approval | Decision-maker, scope, conditions, expiration or review trigger, and dissent |

Avoid publishing sensitive examples merely to make a review transparent. Public documentation can describe evaluation methods and access procedures while restricted reviewers inspect protected records. Record the resulting evidence limitations rather than claiming every reader can reproduce a private evaluation unaided.

## Worked example: a better detector can still miss the release gate

A fictional team predeclares two numerical conditions: measured recall at least 0.85 on its independent test set, and the observed 95th percentile of daily alert volume no greater than 120 on its evaluation period. The latter reflects a stated analyst capacity. The team also requires the deployed bundle to match the reviewed bundle.

| Check | Candidate G2 evidence | Result under the declared rule |
|---|---|---|
| Recall | 0.88, with uncertainty and population described separately | Meets the point-estimate gate |
| Daily alert volume | Mean 105; observed 95th percentile 135 | Fails the tail-volume gate |
| Retrieval configuration | Evaluation used R8; requested deployment uses R9 | Does not match reviewed evidence |

A majority vote favoring G2 does not turn 135 into 120 or establish R9's behavior. The decision can request a new evaluation, restrict the deployment scope, or revise the operating plan through the authorized process. Raising the alert threshold might reduce volume but also changes recall, so both outcomes need reevaluation.

These numerical conditions are deliberately simple teaching gates. An operational study must predefine how uncertainty, temporal dependence, population changes, and limited sample sizes affect acceptance. Passing a point-estimate threshold alone does not prove future performance.

## Keep oversight effective after approval

Define changes that reopen review: a new model, a material prompt or retrieval change, broader tool access, a new population, or evidence that the service exceeds its approved operating limits. Smaller changes can follow an explicitly bounded procedure with recorded evidence.

An AI assistant may summarize submissions or highlight missing fields, but its output should retain source links and be open to correction. Do not give the same model unilateral authority to evaluate its own deployment, discard objections, and approve expanded privileges. Reviewers need access to the underlying evidence and a practical way to disagree.

Monitor the service against its approved purpose and assign an owner for suspension and restoration. Record what rollback actually restores: changing model binaries does not reverse messages already sent, permissions already changed, or data already disclosed.

## Exercise

G2 is approved only to rank alerts for human analysts. An operator proposes enabling automatic account suspension without changing the model weights. Is the existing approval sufficient?

**Answer.** No. The action authority and consequences have changed even though the weights have not. Review the new use, affected population, error costs, authorization controls, appeal or correction process, and operational evidence. Approval should name the service behavior it permits.

## Primary sources

1. NIST. [Artificial Intelligence Risk Management Framework (AI RMF 1.0)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf), NIST AI 100-1, January 2023, especially the GOVERN function.
2. Margaret Mitchell and coauthors. [Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993), FAT* 2019; author preprint first posted in 2018.

**Continue:** [Consensus for model registries](https://github.com/onConsensus/website/wiki/Consensus-for-Model-Registries) · [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab) · [Model provenance](https://github.com/onConsensus/website/wiki/Model-Provenance-and-Supply-Chain-Integrity) · [Emergency powers](https://github.com/onConsensus/website/wiki/Emergency-Powers-and-Recovery).
