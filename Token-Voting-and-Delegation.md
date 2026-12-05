**Question. When a holder delegates voting power, who can use it, for which decisions, and for how long?**

Token voting assigns influence according to a specified asset or voting-unit balance. Delegation lets another account exercise that influence. An effective specification must distinguish ownership, voting authority, the proposal's snapshot, and the authority to execute an approved action. None of these automatically implies the others.

## Define the delegation model

Compound's `Comp.sol` provides a concrete implementation: delegation moves voting weight associated with the delegator's token balance, and checkpoints support historical vote queries. Its delegation is not recursively forwarded through every subsequent delegate: the `_delegate` function moves the delegating account's own balance. This is an implementation example, not a universal rule for governance tokens. [1]

In a **single-hop** design, each holder selects one recipient. In **transitive** liquid democracy, a recipient may forward entrusted votes along a delegation graph. A system that permits transitivity must define cycles, terminal delegates, and how a participant overrides a delegation. A user interface should not call both designs “delegation” without explaining the difference.

Kahng, Mackenzie, and Procaccia study transitive delegation in a model with a correct binary alternative and voters of different competence. Even delegation toward better-informed neighbors does not give every local mechanism a universal improvement over direct voting. Their result concerns that formal model; it does not establish which delegate should decide a contested treasury allocation. [2]

## Worked example: conserved voting weight

Consider a fictional system with 1,000 voting units and single-hop delegation. An undelegated balance has no active voting weight until its owner selects a delegate, including itself. Freeze the following state for proposal P:

| Holder | Owned units | Selected delegate | Weight assigned |
|---|---:|---|---:|
| A | 400 | R | 400 |
| B | 250 | R | 250 |
| C | 150 | S | 150 |
| D | 100 | D | 100 |
| E | 100 | None | 0 |

R can cast 650 units, S can cast 150, and D can cast 100. Active delegated weight is 900; the other 100 units are not duplicated or silently assigned to R. R represents 65% of all units and approximately 72.2% of active delegated units. Both denominators are useful, and they answer different questions.

Assume R owns no tokens. If R selects T as its own delegate, that action forwards zero units under this single-hop rule. The 650 units entrusted by A and B remain assigned to R. A transitive design could produce a different result, which is why the rule belongs in the specification.

After P's snapshot, A redirects its 400 units to itself. P still uses its frozen state; a later proposal Q uses the updated allocation: R has 250 and A has 400. This example deliberately fixes the timing rule. Systems supporting per-proposal overrides need a different accounting procedure that removes superseded weight before counting the replacement.

## Make delegation accountable

The following is a proposed design worksheet, not a description of any particular deployment:

| Decision | Evidence to publish |
|---|---|
| Scope | Whether authority covers every proposal or named subject areas |
| Duration | Expiration, renewal, and the snapshot at which revocation takes effect |
| Representation | Delegate statements, affiliations, compensation, and conflicts |
| Availability | Missed votes, communication channels, and replacement procedure |
| Authorization | The exact action a holder signs and its replay restrictions |
| Audit | Historical allocations, ballot weights, and corrections without double counting |

A signed authorization deserves the same clear explanation as an on-chain transaction: show the network, delegate, scope, and expiration where applicable. A directory listing should not be mistaken for an independent endorsement. Compensated delegates should disclose who pays them and how that relationship affects participation.

Measure concentration at the decision-maker level where defensible, while publishing uncertainty about common control. Ten addresses do not establish ten independent participants. Conversely, delegation to one account need not mean a permanent transfer of ownership. Record both the ability to recall future authority and the actual distribution used for each decision.

Token holders also need a stated relationship with contributors, users, and other affected groups. A mathematically correct token tally cannot settle whether those groups had adequate representation. Keep this institutional question visible alongside [voting thresholds](https://github.com/onConsensus/website/wiki/Quorum-Rules-and-Voting-Power) and [governance models](https://github.com/onConsensus/website/wiki/Governance-Models-and-Constitutions).

## Exercise

Before Q's snapshot, E self-delegates its 100 units and B redirects 250 units from R to S. A has already self-delegated. What are the active weights?

**Answer.** A has 400, S has `150 + 250 = 400`, D has 100, and E has 100. R has zero. The total is 1,000. P remains governed by its earlier snapshot; these changes neither create additional units nor rewrite P's tally.

## Primary sources

1. Compound Finance. [Comp.sol](https://github.com/compound-finance/compound-governance/blob/main/contracts/Comp.sol). Official implementation; mutable main-branch source, consulted 6 December 2026.
2. Kahng, Mackenzie, and Procaccia. [Liquid Democracy: An Algorithmic Perspective](https://cdn.aaai.org/ojs/11468/11468-13-14996-1-2-20201228.pdf). AAAI, 2018.
