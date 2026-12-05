**Question. Who is entitled to decide, what may they decide, and how can their authority be challenged or changed?**

A governance constitution describes decision rights and the process for changing those rights. It can govern a software community, a protocol, a treasury, or an AI service without making all four institutions identical. Start by naming the community and the resources under its authority. The designs below are educational examples, not an adopted onConsensus constitution.

## Separate the institution from the voting mechanism

A ballot needs an electorate, an agenda, and an interpretation of its result. Choosing token weights or a majority threshold does not determine who belongs, which interests deserve representation, or who controls implementation. Record formal authority alongside practical control over releases, infrastructure, credentials, and funds.

Debian's constitution provides one concrete example of distinct roles: developers, a project leader, a technical committee, delegates, and a secretary have specified responsibilities and review relationships. It describes formal decision-making rather than prescribing every project goal. Its institutional arrangement belongs to that project; copying a role name does not reproduce its accountability. [1]

Ostrom's work on polycentric governance studies interacting centers of decision-making and the importance of institutional context. It motivates examining how different bodies coordinate, monitor, and resolve conflicts; it does not establish that any particular token scheme is legitimate or effective. [2]

## Compare the authority being assigned

This comparison is a design aid rather than a ranking:

| Arrangement | Decision right being assigned | Question the constitution must answer |
|---|---|---|
| Maintainer-led review | Recognized contributors accept changes within a technical scope | How are maintainers appointed, reviewed, and replaced? |
| Member voting | An admitted membership decides specified motions | Who may join, appeal exclusion, and remain eligible? |
| Token-weighted voting | Holders or delegates exercise a measured voting balance | How do affected nonholders participate or challenge a decision? |
| Multiple bodies | Different groups approve different dimensions of one change | What happens when their mandates overlap or they disagree? |

Separate subject-matter expertise from permission to decide distributional questions. A reviewer can establish that code implements a fee increase while still disputing whether increasing the fee is desirable. Similarly, a popular allocation does not establish that its execution is technically sound.

## Worked example: two approvals with different scopes

Consider a fictional project with seven technical maintainers and a twenty-member funding council. Its charter assigns routine releases to at least four maintainers. A new spending commitment requires at least twelve council approvals. A proposal that changes software and spends funds must satisfy both rules, with each group approving the same versioned proposal bundle.

Proposal P requests a new feature and a grant. Five maintainers approve its implementation, but only eleven council members approve the grant. The technical condition passes; the spending condition fails. Counting sixteen total approvals across both groups is invalid because the charter never defined a combined electorate.

The maintainers may publish a separately scoped release only if it fits their existing mandate and makes no new spending commitment. They cannot reinterpret their technical approval as authority to transfer funds. Splitting a motion must also preserve dependencies: if the feature requires a funded service to operate safely, removing its budget changes the proposal and calls for a new review.

Suppose a treasury administrator can nevertheless transfer funds with a single credential. The charter and actual control now disagree. A meaningful review identifies that gap, assigns responsibility for addressing it, and states what protection exists in the meantime. A document alone cannot constrain an unrestricted administrator.

## Write an amendment and dispute process

A proposed constitution should identify the following:

- **Membership:** admission, removal, representation, and a route to challenge mistakes.
- **Mandates:** decisions each role may make, their limits, and prohibited self-dealing.
- **Evidence:** proposal versions, conflicts, reasons, objections, and reproducible tallies.
- **Review:** who can suspend, appeal, or overturn a decision, with deadlines and remedies.
- **Continuity:** vacancy handling, credential succession, and narrowly defined emergencies.
- **Amendment:** how the constitution itself changes, when a change takes effect, and which version governs a pending proposal.

State how recusals affect eligibility and thresholds before a conflict arises. An appeal should identify a reviewable issue and an authorized remedy; an indefinitely renewable objection can otherwise become an undocumented veto. Publish amendment history so participants can distinguish the rules in force from a draft revision.

## Exercise

P later receives twelve council approvals, but those approvals refer to a revised grant recipient while the maintainers approved the original bundle. Have both bodies approved the same decision?

**Answer.** No. Each threshold may be met for a different object. Reconcile the proposal versions and obtain the approvals required for the final bundle. Whether a narrowly scoped correction can reuse earlier evidence depends on a previously defined amendment rule; it should not be invented after counting votes.

## Primary sources

1. Debian Project. [Constitution for the Debian Project](https://www.debian.org/devel/constitution), version 1.9, ratified 26 March 2022; consulted 6 December 2026.
2. Elinor Ostrom. [Beyond Markets and States: Polycentric Governance of Complex Economic Systems](https://www.aeaweb.org/articles?id=10.1257/aer.100.3.641), American Economic Review 100(3), 2010, pp. 641–672, developed from the 2009 Nobel lecture.

**Continue:** [Proposal lifecycles](https://github.com/onConsensus/website/wiki/Proposal-Lifecycles-and-Decision-Records) · [Quorum rules](https://github.com/onConsensus/website/wiki/Quorum-Rules-and-Voting-Power) · [Governance and upgrades](https://github.com/onConsensus/website/wiki/Governance-and-Upgrades).
