A treasury needs rules for allocating resources, accepting work, authorizing payment, and explaining outcomes. An approved grant can remain unpaid, a payment can precede completion, and a completed output can fail to produce the hoped-for benefit.

This guide develops an original educational template for research and infrastructure grants. It is not an adopted onConsensus spending policy.

## Identify the decision being made

Polkadot's treasury documentation illustrates the distinction between an approved spend and its payout. It also describes bounties in which curators oversee work funded from an allocated budget. Exact origins, timing, and runtime parameters belong to that system and should be checked against the deployed version. [1]

The historical Web3 Foundation Grants Program documents milestone delivery and requires reevaluation of substantive changes to an accepted application. Its repository now states that the general program is discontinued and is archived; it is used here as a process example, not as an available funding opportunity. [2]

The template separates resource allocation, milestone acceptance, payment authorization, and outcome evaluation. Combining these decisions in one unchecked role can make errors or conflicts difficult to detect.

## Write the grant so it can be evaluated

| Record | What to specify before approval | Evidence at review |
|---|---|---|
| Scope | Beneficiary, intended users, exclusions | Comparison with the accepted scope |
| Milestones | Observable outputs and acceptance criteria | Versioned artifacts and reproducible demonstrations |
| Budget | Unit, maximum amount, fees, contingencies | Commitment and payment reconciliation |
| Authority | Approver, evaluator, payment executor | Decision and execution identifiers |
| Conflicts | Relevant affiliations and recusal rule | Disclosures and substitute reviewers |
| Changes | Conditions requiring renewed approval | Amended scope, budget, and rationale |
| Closure | Maintenance owner and outcome-review date | Final report and unresolved obligations |

For a cryptographic library, “improve security” is too broad an acceptance criterion. A milestone could instead require a specified interface, documented assumptions, reproducible test vectors, and an independent review report addressing the agreed scope. Passing that milestone does not prove the library secure against every adversary. Keep acceptance criteria narrow enough to verify and outcome claims proportionate to the evidence.

## Worked example: commitments are not cash movements

Consider a fictional treasury holding 200 resource credits, with no fees, inflows, or valuation changes during the example. It approves grants A, B, and C for maximum amounts of 80, 50, and 40 credits. All approved amounts are reserved as unpaid commitments.

Initially, the balance is 200, unpaid commitments total 170, and the uncommitted amount is `200 − 170 = 30`.

Grant A then completes an accepted milestone and receives 30 credits. The balance falls to 170, and A's unpaid commitment falls from 80 to 50. Total unpaid commitments are now `50 + 50 + 40 = 140`. Uncommitted capacity remains `170 − 140 = 30`: paying an already reserved amount does not create new spending capacity.

Next, grant B is cancelled under the consortium's agreed cancellation rule before any payment. Releasing its 50-credit reservation reduces unpaid commitments to 90. The balance remains 170, so uncommitted capacity rises to 80. This arithmetic assumes the cancellation actually removes the obligation; merely marking a dashboard row “cancelled” is insufficient if another valid authorization remains.

This ledger tracks commitments in one common unit. A real multi-asset treasury also needs to identify which asset can settle each obligation and how conversion assumptions are recorded. A large aggregate balance can conceal a shortage of the required payment asset.

## Design accountability without rewarding paperwork alone

Use independent reviewers where material conflicts exist, but define their scope and replacement process. Requiring several signatures provides little independence if every signer relies on the same unverified claim. Preserve the accepted artifact revision, evaluator reasoning, payment amount, recipient, and transaction reference so another person can reconcile the records.

Review outputs and outcomes separately. A dataset can meet its publication requirements while later adoption remains low; an unsuccessful experiment can still produce valuable negative evidence. Avoid making every payment depend on an outcome the grantee cannot control. Conversely, a convincing report is not proof that promised software runs.

Record delayed, rejected, and cancelled work as well as successful grants. Define how disputes are reviewed and when unused authorizations expire. Stopping future payments does not automatically retrieve resources already transferred. Any recovery mechanism needs to exist in the actual arrangement and execution system.

## Exercise

Starting from the example's final state, a new 60-credit grant is approved and reserved. It receives a 20-credit milestone payment. What are the balance, unpaid commitments, and uncommitted capacity?

**Answer.** After approval, commitments rise from 90 to 150. After payment, the balance is 150 and commitments are 130. Uncommitted capacity is `150 − 130 = 20`, unchanged by paying the reserved milestone. Counting only the balance would overstate available resources.

## Primary sources

1. Polkadot documentation. [Treasury](https://developers.polkadot.com/wiki/learn/learn-polkadot-opengov-treasury/). Official documentation, consulted 6 December 2026; runtime-dependent mechanisms.
2. Web3 Foundation. [Grants Program: process and changes after approval](https://github.com/w3f/Grants-Program). Archived program documentation, consulted 6 December 2026.

Related: [proposal records](https://github.com/onConsensus/website/wiki/Proposal-Lifecycles-and-Decision-Records), [public-goods funding](https://github.com/onConsensus/website/wiki/Quadratic-Voting-and-Public-Goods-Funding), and [governance health](https://github.com/onConsensus/website/wiki/Measuring-Governance-Health).
