Governance capture occurs when an actor or coordinated group gains enough effective authority to redirect a system against its intended decision process or stakeholders. The relevant authority may come from voting power, agenda control, custody, execution permissions, or emergency exceptions. Counting token holders alone cannot reveal all of these paths.

The authority review below is fictional. Its thresholds are teaching examples, not onConsensus policy or universal safety recommendations.

## What the evidence establishes

Beanstalk Farms' April 2022 incident report describes a flash-loan-assisted governance compromise and the subsequent suspension of governance and protocol activity [1]. It illustrates that governance mechanisms can be part of a security failure. It does not establish that every token vote or borrowing mechanism has the same vulnerability.

Fritsch, Müller, and Wattenhofer study governance-token holders, delegates, proposals, and voting in Compound, Uniswap, and ENS [2]. That combination motivates examining both available voting authority and its actual exercise. Address-level concentration is evidence about the observed system, not proof that particular people colluded or that the same pattern holds in every DAO.

## Map several kinds of control

The following worksheet asks where a harmful decision could enter, become legitimate-looking, or take effect. It is an original review framework, not a finding about a named deployment.

| Surface | Defensive question | Possible control to evaluate |
|---|---|---|
| Voting weight | Can temporary or borrowed control count at the relevant snapshot? | Explicit eligibility and snapshot rules |
| Participation | Can a small active coalition satisfy the actual rule? | Denominator analysis and timely voter notifications |
| Agenda | Who can submit, classify, or suppress proposals? | Published intake rules and an appeal route |
| Delegation | Do delegators understand representatives' incentives? | Conflict disclosures and clear revocation behavior |
| Custody | Do several voting addresses share one custodian? | Disclosed control relationships where verifiable |
| Execution | Can an administrator act outside the vote? | Permission inventory and constrained execution |
| Emergency action | Can a narrow exception become general authority? | Defined scope, duration, review, and recovery criteria |

Controls have tradeoffs: eligibility restrictions may exclude newcomers, additional approvals can delay repairs, and cancellation can enable censorship. Evaluate each against an explicit threat model.

## Worked example: three different coalitions

A fictional registry has 1,000 eligible voting units. Its ordinary rule requires at least 100 participating units and strictly more For than Against votes; abstentions count toward participation but not the approval comparison.

One coalition controls 70 units. If it votes For and another 40 units vote Against, participation is 110 and the proposal passes 70 to 40. The coalition used only 7% of eligible weight, yet held a majority of the 110 units that participated. This is a consequence of the stipulated rule, not evidence that 7% is a general capture threshold.

Now change the example: 70 For, 20 Against, and 20 Abstain. Participation is still 110, while approval compares 70 with 20. Describing the outcome merely as “a majority vote” loses information about both the quorum denominator and abstention treatment.

Separately, the registry has a five-member emergency committee requiring three signatures. Three members share an employer and one signing-service provider. That warrants analysis of shared failures and organizational control, without assuming malicious coordination. Their emergency authority also cannot be inferred from their token holdings.

Finally, one administrator can replace the registry's implementation without either process. Under this fictional configuration, that administrator provides a third, independent authority path. Improving voter turnout would not constrain it. The review must connect social decision rules to the permissions that actually change the system.

## Research and monitoring

Record the proposal snapshot, eligible supply, delegated weight, turnout, abstentions, and tally rule. Keep potential voting power separate from votes actually cast. If addresses are grouped into organizations, disclose the evidence and uncertainty; common funding or similar behavior alone may be insufficient to establish common control.

Monitor changes in roles and governance parameters alongside proposals. Include the integrity of proposal descriptions, voting interfaces, and signing workflows in the review: participants need to understand what they authorize. An alert should identify a reason for human investigation, not automatically declare an unpopular or concentrated vote malicious.

Use tabletop exercises to test whether observers can recognize a permission expansion, obtain independent review, and invoke an authorized response before execution. Retain disagreements and rejected alternatives in the decision record.

## Exercise

The registry reduces concentration among voting delegates, but its immediate implementation administrator remains unchanged. Has it removed every route to unilateral control?

**Answer.** No. Delegation affects one source of authority. The administrator still provides a separate route. A complete assessment must examine voting, operational custody, execution permissions, and emergency powers together.

## Primary sources

1. Beanstalk Farms. [Beanstalk Governance Exploit](https://bean.money/blog/beanstalk-governance-exploit). 19 April 2022; the project's incident statement.
2. Fritsch, Müller, and Wattenhofer. [Analyzing Voting Power in Decentralized Governance: Who controls DAOs?](https://arxiv.org/abs/2204.01176). Author preprint, 2022; related published article in *Blockchain: Research and Applications* 5(3), 100208, 2024, [DOI](https://doi.org/10.1016/j.bcra.2024.100208).

## Related guides

[Quorum Rules and Voting Power](https://github.com/onConsensus/website/wiki/Quorum-Rules-and-Voting-Power) · [Token Voting and Delegation](https://github.com/onConsensus/website/wiki/Token-Voting-and-Delegation) · [Emergency Powers and Recovery](https://github.com/onConsensus/website/wiki/Emergency-Powers-and-Recovery) · [Measuring Governance Health](https://github.com/onConsensus/website/wiki/Measuring-Governance-Health)
