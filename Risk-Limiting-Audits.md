How much hand counting does a community need before it accepts the reported winner? A risk-limiting audit uses a random sample of a trustworthy ballot record and can escalate to a full hand tally. A 5% risk limit means that, for any fixed set of ballots on which the reported outcome is wrong, the audit procedure has at most a 5% chance of letting that outcome stand. The probability comes from the audit's random choices. Estimating the probability that this particular reported winner is wrong would require additional assumptions. [1]

## Establish what a full count could settle

For a paper-based audit, voters need the opportunity to verify the human-readable selections on their ballots. Officials need evidence that the paper records remained complete and intact. A ballot manifest lists where to retrieve the records drawn in the random sample. The community must define how auditors interpret marks, handle missing records, and apply the full hand result if it differs from the announced outcome. [1, 2]

| Design | What auditors inspect |
| --- | --- |
| Ballot polling | Interpret randomly selected paper ballots and accumulate evidence about the asserted outcome. |
| Ballot-level comparison | Match sampled paper ballots with their previously recorded electronic interpretations and measure discrepancies relevant to the outcome. |

These methods answer a tabulation question about the recoverable records. Eligibility disputes and the authenticity of the electorate have their own evidence and review procedures. In a purely electronic vote, printing a copy of the database after counting supplies another rendering of the same digital record. A community seeking independent voter-verifiable paper evidence must design for it when people cast their ballots. [1]

## Worked example with a single scheduled check

In a fictional club, 100 members cast one clearly marked paper ballot each. Every ballot has exactly one choice, A or B. A needs a strict majority. A tie defeats the assertion that A won outright. The electronic count reports A winning 60 to 40. For this exercise, assume all 100 ballots are available and an accurate full hand count governs the result.

Before drawing any ballots, the club specifies a simple teaching rule. Draw five uniformly at random without replacement. If all five show A, the audit may stop. Every other sample sends the contest to a full hand count. There is a single opportunity for early acceptance.

If the reported win is wrong, at most 50 ballots show A. The largest possible chance of seeing five A ballots occurs when exactly 50 do. Under that worst case, the probability is

`(50/100) × (49/99) × (48/98) × (47/97) × (46/96) ≈ 0.02814`.

The early-acceptance probability is therefore at most 2.82% whenever the reported win is wrong. This original demonstration meets a 5% bound under its explicit assumptions. It illustrates the mathematics of a stopping rule. Operational audit procedures require validated methods for the actual contest, ballot types, sampling process, and exceptions. [2]

The teaching rule is expensive. With an actual 60–40 paper result, the chance that all five draws show A is only about 7.25%. Most such audits therefore require a full count. More efficient methods accumulate evidence over multiple draws using a statistical rule designed for those opportunities to stop. Repeating the five-draw test until a favorable sample appears changes its probability guarantee. [1]

## Exercise

The club instead proposes stopping after the first four ballots if all four show A. Does this preserve its 5% limit?

**Answer.** No. At a 50–50 tie, the chance of the first four all showing A is `(50/100) × (49/99) × (48/98) × (47/97) ≈ 5.87%`. That tie is a case where reporting a strict A victory would be wrong. It suffices to disprove the proposed bound.

## Primary sources

1. Mark Lindeman and Philip B. Stark, IEEE Security & Privacy, 2012. The authors explain risk limits, trustworthy records, ballot polling, comparison audits, and escalation. [A Gentle Introduction to Risk-limiting Audits](https://www.stat.berkeley.edu/~stark/Preprints/gentle12.pdf)
2. U.S. Election Assistance Commission, version 1.0, October 2024. The guide describes ballot organization, audit types, and reporting. [Post-Election Tabulation Audits: A Practical Guide for Beginners and Beyond](https://www.eac.gov/sites/default/files/2024-11/Post_Election_Tabulation_Audit_Guide_508.pdf)

**Related guides.** [End-to-end verifiable voting](https://github.com/onConsensus/website/wiki/End-to-End-Verifiable-Voting) · [Sequential testing and alert evaluation](https://github.com/onConsensus/website/wiki/Sequential-Testing-and-Alert-Evaluation)
