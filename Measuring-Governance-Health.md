**Question. Which observations help a community evaluate its decision process without mistaking activity for accountability?**

A governance dashboard should expose specific questions: who participates, how authority concentrates, whether reasons are recorded, and whether approved actions are carried out within their mandate. A single score cannot establish legitimacy. Publish definitions, time windows, and uncertainty so readers can reconstruct what each number means.

## Measure distinct layers of influence

Fritsch, Müller, and Wattenhofer study holders, delegates, proposals, and voting in Compound, Uniswap, and ENS. Their work illustrates why allocated voting rights and their exercise should be examined separately. Observations from those systems and study periods should not be treated as measurements of today's deployment or of every governance community. [1]

Track formal votes alongside proposal admission, review availability, release credentials, and execution powers. A community may distribute votes broadly while relying on one person to publish a release. Conversely, many active contributors need not hold authority over a treasury.

CHAOSS's Contributor Absence Factor counts the smallest number of contributors responsible for half of the selected contribution activity. It provides one lens on continuity risk. Its meaning depends on what activity is counted; commit volume is not a direct measurement of governance independence or decision quality. [2]

## Define a reproducible dashboard

The following is a proposed research worksheet, not a benchmark of existing onConsensus operations:

| Dimension | Example observation | Interpretation limit |
|---|---|---|
| Participation | Cast voting weight divided by eligible snapshot weight | Tokens, addresses, and people have different denominators |
| Concentration | Shares of eligible, delegated, and actually cast weight | Common control and coordination may be unobserved |
| Deliberation | Proposals with a recorded rationale, alternatives, and responses to material objections | Counting comments does not measure whether objections were answered |
| Timeliness | Time in each stage, including still-open proposals | Reporting only completed proposals hides unresolved work |
| Execution | Approved actions linked to execution evidence and observed outcomes | A successful transaction does not prove the desired benefit |
| Exceptions | Emergency actions, affected scope, duration, and follow-up review | Fewer reports can reflect poor reporting rather than fewer problems |

Version the measurement query and inclusion rules. Preserve canceled and rejected proposals with their outcomes. Separate proposal cohorts and decision types before comparing periods; a month of documentation fixes is not comparable to a month of contentious upgrades.

## Worked example: concentration changes with the denominator

In a fictional proposal, eligible snapshot weight is 1,000 units and 600 units are cast. Four delegates cast 300, 150, 90, and 60 units. Turnout is `600/1,000 = 60%`. The two largest delegates cast `450/600 = 75%` of participating weight. Their cast votes represent `450/1,000 = 45%` of all eligible snapshot weight.

For a descriptive concentration calculation, let `s_i` be each delegate's fraction of cast weight. The shares are 0.50, 0.25, 0.15, and 0.10. Their squared-share sum is:

`H = 0.50² + 0.25² + 0.15² + 0.10² = 0.345`.

Its reciprocal is `1/H ≈ 2.90`, the effective number of equally sized cast-weight shares under this index. This is an original teaching calculation. It is not a Banzhaf power index, a count of independent people, or a threshold proving resistance to capture.

If reliable evidence shows the first two delegates share control, aggregate them for a separate controller-level calculation: `H = 0.75² + 0.15² + 0.10² = 0.595`, giving `1/H ≈ 1.68`. Publish the evidence basis and unresolved identity uncertainty. Do not infer common ownership simply because two participants vote alike.

## Interpret outcomes before optimizing metrics

High turnout can reflect a contentious issue; rapid decisions can reflect either efficient preparation or weak scrutiny. Compare the underlying cases before declaring improvement. A dashboard that rewards proposal count can encourage splitting one decision into many records, while a pass-rate target can discourage submitting difficult alternatives.

Pair numbers with a small, consistently sampled review of decision records. Check whether stated conditions were enforced, objections received reasoned responses, and promised follow-up occurred. Separate measured facts from reviewer judgments and provide a route to correct data errors.

For a study of a process change, predeclare the proposed outcome and comparison. A turnout increase after introducing delegate compensation does not by itself establish that compensation caused the increase. Proposal importance, market conditions, and membership changes are possible alternative explanations.

## Exercise

The 600 units cast by four delegate addresses came from 120 token-holder addresses at the snapshot. Can the report describe 120 independent decision-makers?

**Answer.** No. Report the 120 holder or delegator addresses and the four casting delegates separately. Independence requires additional evidence about control and coordination. Neither address count nor the concentration index alone establishes it.

## Primary sources

1. Robin Fritsch, Marino Müller, and Roger Wattenhofer. [Analyzing Voting Power in Decentralized Governance: Who controls DAOs?](https://arxiv.org/abs/2204.01176), author preprint, 2022; journal publication in Blockchain: Research and Applications, 2024.
2. CHAOSS. [Contributor Absence Factor](https://www.chaoss.community/kb/metric-contributor-absence-factor/), official metric documentation; consulted 6 December 2026.

**Continue:** [Quorum rules and voting power](https://github.com/onConsensus/website/wiki/Quorum-Rules-and-Voting-Power) · [Governance attacks](https://github.com/onConsensus/website/wiki/Governance-Attacks-and-Capture-Resistance) · [Causal inference](https://github.com/onConsensus/website/wiki/Causal-Inference-for-Security-Experiments).
