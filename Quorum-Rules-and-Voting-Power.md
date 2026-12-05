**Question. How can a proposal have more votes in favor than against and still fail?**

A voting rule usually has several independent conditions: eligibility to propose, enough qualifying participation, sufficient support, and permission to execute. Calling all of these a “majority” hides material differences. Define each condition as an equation over a named electorate and timepoint.

## Separate participation from approval

Let `E` be eligible voting weight at the snapshot, and let `F`, `A`, and `Z` denote weight cast for, against, and abstaining. A quorum might count `F + A + Z`, `F + Z`, or only `F`. Approval might require `F > A`, a fraction of non-abstaining votes, or a fraction of all eligible weight.

For example, OpenZeppelin's `GovernorCountingSimple` counts For and Abstain toward quorum, while its success condition requires For to exceed Against. These are module-specific rules; a customized Governor can behave differently. Inspect the actual counting module and configuration rather than inferring behavior from a familiar interface. [1]

## Worked example: three different quorum rules

In a fictional vote, eligible weight is 100,000. There are 26,000 For, 18,000 Against, and 4,000 Abstain. The required quorum is 30,000, and approval requires `F > A`.

| Quorum definition | Qualifying weight | Quorum met? | Overall result |
|---|---:|---|---|
| All ballots: `F + A + Z` | 48,000 | Yes | Pass |
| For and Abstain: `F + Z` | 30,000 | Yes | Pass |
| For only: `F` | 26,000 | No | Fail |

Support is `26,000/44,000 ≈ 59.09%` among non-abstaining ballots, but `26,000/100,000 = 26%` of the eligible electorate. A report saying “59% support” should specify its denominator. Neither calculation proves support among people who did not participate.

Changing approval to at least two-thirds of non-abstaining weight requires 29,334 For votes when that denominator is 44,000. The current proposal would then fail approval even if it met quorum. This calculation assumes integer voting units and rounds the minimum required count upward.

Keep the eligible denominator stable for the stated decision. Supply-based, delegated-weight-based, and membership-based denominators are different policies. Document treatment of locked assets, inactive accounts, new issuance, and eligibility exclusions. If quorum is a fraction `q` of integer eligible weight, write whether the requirement is `ceil(q × E)` and how exact ties are resolved.

## Weight is not the same as pivotal influence

Consider a separate fictional council with weights A=4, B=3, and C=2, and an approval quota of 6. Its winning coalitions are AB, AC, and ABC. Count a member as critical when removing that member turns a winning coalition into a losing one:

| Member | Critical in | Critical count | Normalized share |
|---|---|---:|---:|
| A | AB, AC, ABC | 3 | 60% |
| B | AB | 1 | 20% |
| C | AC | 1 | 20% |

These normalized swing counts are a Banzhaf-style measure. B and C have different nominal weights but equal influence under this calculation. The calculation treats coalitions symmetrically; it does not predict real alliances, turnout, bargaining, or control over the agenda.

Gelman, Katz, and Bafumi empirically challenge random-voting assumptions behind standard power indexes using election data. Their study is a useful warning about interpreting an abstract index as observed political power, not evidence about the behavior of a particular token community. [2]

## Review the rule before reviewing the result

Use this proposed review record whenever voting parameters change:

| Field | Question to settle |
|---|---|
| Electorate | Which units or members count, at which snapshot? |
| Participation | Which ballot categories contribute to quorum? |
| Approval | What denominator, inequality, rounding, and tie rule apply? |
| Timing | What happens near the deadline or after quorum is first reached? |
| Exceptional cases | How are missing ballots, cancellations, or unavailable voters handled? |
| Accountability | Can another reviewer reproduce the tally from the published record? |

A larger quorum can require broader participation while also making decisions harder to complete. A supermajority can protect a minority from change while enabling that minority to block a proposal. Evaluate those consequences against the decision's purpose. A governance quorum is not automatically a consensus quorum: importing a Byzantine `2f + 1` threshold requires its own participant and fault assumptions.

Continue with [token delegation](https://github.com/onConsensus/website/wiki/Token-Voting-and-Delegation), [fault models and quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums), and [governance execution](https://github.com/onConsensus/website/wiki/Timelocks-and-Governance-Execution).

## Exercise

In the first example, use the For-and-Abstain quorum rule. Move 2,000 units from Abstain to Against. Does the proposal pass?

**Answer.** No. For remains 26,000 and Against becomes 20,000, so the support condition still holds. However, For plus Abstain becomes 28,000, below the required 30,000. The example shows why participation and approval must be checked separately.

## Primary sources

1. OpenZeppelin. [Governance API: GovernorCountingSimple](https://docs.openzeppelin.com/contracts/5.x/api/governance#GovernorCountingSimple). Contracts 5.x documentation; mutable, consulted 6 December 2026.
2. Gelman, Katz, and Bafumi. [Standard Voting Power Indexes Don't Work: An Empirical Analysis](https://authors.library.caltech.edu/records/dqxjq-s7h98). British Journal of Political Science, 2004.
