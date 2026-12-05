**Question. How can a governance process express preference intensity or reward broad support without treating every additional unit of spending identically?**

Quadratic voting and quadratic funding are related mechanisms with different outputs. Voting aggregates preferences over decisions. Funding allocates resources to projects. Neither formula independently defines membership, establishes that a project is useful, or prevents people from coordinating.

## Quadratic voting: a convex cost for influence

In a basic quadratic voting design, obtaining `v` votes costs `v²` voice credits. Lalley and Weyl analyze the connection between this pricing rule, preference intensity, and welfare under their modeling assumptions. Those assumptions matter: a mathematical efficiency result is not a guarantee for every credit distribution, electorate, or strategic environment. [1]

For an original teaching example, give each eligible participant 100 nontransferable credits for a round with two independent binary proposals. A participant can spend 36 credits on six votes for X and 64 on eight votes for Y. Alternatively, nine votes for X cost 81 credits, leaving 19. The ninth vote raises the total cost from 64 to 81: its marginal cost is 17, not one.

The round must specify whether negative votes are allowed, whether unused credits expire, and whether the same budget covers every proposal. Equal credit grants and purchasable credits encode different distributive choices. A convenient square-cost interface does not choose between them on the community's behalf.

## Quadratic funding: calculate a requested subsidy

For nonnegative contributions `c_i` to one project, a basic unconstrained quadratic funding target is `(sum sqrt(c_i))²`. The requested matching subsidy is that target minus the contributions themselves. Buterin, Hitzig, and Weyl develop the mechanism, its public-goods model, and modifications addressing budget and collusion concerns. [2]

Consider this fictional funding round, using abstract budget units:

| Project | Contributions from distinct participants | Direct total | Unconstrained target | Requested match |
|---|---|---:|---:|---:|
| Alpha | 9, 9 | 18 | `(3 + 3)² = 36` | 18 |
| Beta | 16 | 16 | `4² = 16` | 0 |
| Gamma | 1, 1, 1, 1 | 4 | `(1 + 1 + 1 + 1)² = 16` | 12 |

The requested subsidy is 30, but suppose the available matching pool is only 15. An explicitly chosen budget rule scales every requested match by `15/30 = 0.5`. Alpha receives nine matching units and Gamma six; Beta receives zero. Their final funding totals are 27, 16, and 10. Direct contributions total 38, matching uses 15, and total disbursement is 53.

This scaling rule is an illustrative allocation policy, not a claim that a constrained round retains every property of the unconstrained model. Rules for caps, minimum grants, rounding, and leftover funds can change the outcome and should be declared before contributions arrive.

## Identity and collusion are governance assumptions

The formula rewards distinct support only if “distinct” has a defensible meaning. In the same arithmetic, one contribution of 16 requests no subsidy. If one person is incorrectly accepted as four participants contributing four each, the target becomes `(2 + 2 + 2 + 2)² = 64`, requesting 48 matching units on the same direct total of 16. This is a mathematical counterexample to treating wallet count as independent support.

An enrollment process therefore needs both an exclusion review and a privacy policy. Requiring identity evidence can deter some duplicate accounts while excluding legitimate participants or concentrating power in the verifier. Publish what evidence is retained, who can challenge a decision, and how corrections affect an already computed allocation.

Distinct participants can also coordinate contributions or be reimbursed. Identity checks alone do not establish independent preferences. Treat suspicious patterns as review signals with documented uncertainty, rather than automatically equating shared timing or community membership with misconduct.

## A proposed round design record

| Decision | Record before opening the round |
|---|---|
| Eligibility | Participant and project admission rules, conflicts, and appeals |
| Budget | Matching pool, credit allocation, caps, and rounding |
| Integrity | Duplicate-account review, prohibited reimbursements, and evidence standards |
| Transparency | Reproducible allocation data with appropriate privacy protection |
| Delivery | Milestones, reporting, and handling of undelivered work |

Keep selection and delivery accountable after the formula runs. Read [treasury and grant accountability](https://github.com/onConsensus/website/wiki/Treasury-Governance-and-Grant-Accountability) alongside [token delegation](https://github.com/onConsensus/website/wiki/Token-Voting-and-Delegation); each addresses a different part of collective resource decisions.

## Exercise

Two distinct participants each contribute four units to Delta. What are its unconstrained target and requested match? If it is the only eligible project and the matching pool is six, apply the stated proportional scaling policy.

**Answer.** The target is `(2 + 2)² = 16`, direct funding is eight, and the requested match is eight. Scale by `6/8 = 0.75`, yielding six matching units and final funding of 14. This answers an allocation calculation; it does not establish that Delta satisfied the round's eligibility or delivery requirements.

## Primary sources

1. Lalley and Weyl. [Quadratic Voting: How Mechanism Design Can Radicalize Democracy](https://www.aeaweb.org/articles?id=10.1257/pandp.20181002). AEA Papers and Proceedings, 2018.
2. Buterin, Hitzig, and Weyl. [A Flexible Design for Funding Public Goods](https://arxiv.org/abs/1809.06421). Management Science, 2019; linked author preprint first posted in 2018, revised in 2020.
