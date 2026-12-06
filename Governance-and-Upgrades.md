A consensus protocol can make machines agree under existing rules. It does not determine which rules a community ought to adopt. Governance addresses proposals, authority, disagreement, and adoption; implementation work must then preserve safety while the change takes effect.

**Prerequisites:** [Fault models and quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums). **Learning goals:** distinguish social agreement from protocol agreement, reason about changing membership, and evaluate upgrade authority.

## Governance study guide

Use this page as an introduction to twenty governance guides. They examine the institutions that authorize a change, the rules used to decide it, and the evidence needed to review its consequences. A correct tally, a valid signature, and a successful execution each answer a different question.

| Question | Read |
| --- | --- |
| Who may decide, and how does a proposal become an accountable decision? | [Governance models and constitutions](https://github.com/onConsensus/website/wiki/Governance-Models-and-Constitutions) · [Proposal lifecycles and decision records](https://github.com/onConsensus/website/wiki/Proposal-Lifecycles-and-Decision-Records) |
| How do delegation, abstentions, quorum, and approval interact? | [Token voting and delegation](https://github.com/onConsensus/website/wiki/Token-Voting-and-Delegation) · [Quorum rules and voting power](https://github.com/onConsensus/website/wiki/Quorum-Rules-and-Voting-Power) |
| How can a community allocate shared funds and verify grant delivery? | [Quadratic voting and public-goods funding](https://github.com/onConsensus/website/wiki/Quadratic-Voting-and-Public-Goods-Funding) · [Treasury governance and grant accountability](https://github.com/onConsensus/website/wiki/Treasury-Governance-and-Grant-Accountability) |
| Which powers delay, execute, or suspend a change? | [Timelocks and governance execution](https://github.com/onConsensus/website/wiki/Timelocks-and-Governance-Execution) · [Emergency powers and recovery](https://github.com/onConsensus/website/wiki/Emergency-Powers-and-Recovery) |
| How can authority be captured, and what options exist when participants disagree? | [Governance attacks and capture resistance](https://github.com/onConsensus/website/wiki/Governance-Attacks-and-Capture-Resistance) · [Forks, exit, and dispute resolution](https://github.com/onConsensus/website/wiki/Forks-Exit-and-Dispute-Resolution) |
| Who approves an AI service, and how should governance outcomes be evaluated? | [AI governance and model approval](https://github.com/onConsensus/website/wiki/AI-Governance-and-Model-Approval) · [Measuring governance health](https://github.com/onConsensus/website/wiki/Measuring-Governance-Health) |

### Choosing representatives and checking votes

Choose the guide that matches the decision a community faces. For a reproducible comparison, run the Python experiment on the same ranked ballots under every permitted elimination tie decision.

| Question | Worked guide |
| --- | --- |
| How do rankings, cycles, and tie decisions change a single winner? | [Ranked ballots and Condorcet cycles](https://github.com/onConsensus/website/wiki/Ranked-Ballots-and-Condorcet-Cycles) · [Voting rule experiment lab](https://github.com/onConsensus/website/wiki/Voting-Rule-Experiment-Lab) |
| How can a group elect a committee or draw a representative panel? | [Approval voting and proportional committees](https://github.com/onConsensus/website/wiki/Approval-Voting-and-Proportional-Committees) · [Sortition and citizens’ assemblies](https://github.com/onConsensus/website/wiki/Sortition-and-Citizens-Assemblies) |
| Which group of projects can voters fund from a common budget? | [Participatory budgeting and Equal Shares](https://github.com/onConsensus/website/wiki/Participatory-Budgeting-and-Equal-Shares) |
| How can members prove eligibility and check a secret ballot? | [Anonymous membership and scoped nullifiers](https://github.com/onConsensus/website/wiki/Anonymous-Membership-and-Scoped-Nullifiers) · [End-to-end verifiable voting](https://github.com/onConsensus/website/wiki/End-to-End-Verifiable-Voting) |
| When can a random sample of paper ballots confirm a reported winner? | [Risk-limiting audits](https://github.com/onConsensus/website/wiki/Risk-Limiting-Audits) |

For an extended study sequence, follow routes 26–30 in [Learning paths](https://github.com/onConsensus/website/wiki/Learning-Paths). All proposed charters, thresholds, budgets, and model-release gates in these guides are educational examples; they do not establish onConsensus operating policy.

## Three kinds of change

| Change | Main question | Evidence to inspect |
| --- | --- | --- |
| Protocol-rule change | Which behavior should nodes accept? | Specification, compatibility analysis, activation rules, and implementation tests. |
| Membership change | Which participants count toward a decision? | Configuration-transition rules, quorum intersection, and state transfer. |
| Application-contract upgrade | Who may replace the logic controlling application state? | Upgrade roles, contract code, timelocks, and emergency powers. |

This classification is a reading tool. A single upgrade can involve all three. A vote approving a change does not itself demonstrate that its implementation preserves the original invariants.

## Proposals are records, not automatic network commands

Ethereum's EIP process asks authors to document a proposal's specification and rationale and to build support while recording dissent. Ethereum's protocol governance is described as an offchain process involving multiple stakeholder groups; a token vote in an application should not be mistaken for that process. [EIP-1](https://eips.ethereum.org/EIPS/eip-1); [Ethereum governance](https://ethereum.org/governance/).

Bitcoin's BIP process similarly structures proposals and their progression. BIP-3, assigned in 2025, replaced BIP-2 and distinguishes publication status from evidence of adoption. A proposal appearing in a repository does not make every node execute it. When citing a governance process, record the document version or retrieval date because the process itself can change. [BIP-3: Updated BIP Process](https://github.com/bitcoin/bips/blob/master/bip-0003.md).

For any proposal, ask who can propose, review, implement, activate, veto, and opt out. These may be different groups. Then distinguish objections about technical safety from objections about policy or distribution of power; the evidence needed to resolve them differs.

## Worked example: membership changes can destroy intersection

Suppose a crash-fault-tolerant service changes from voters `{A, B, C}` to `{C, D, E}`. Each configuration independently uses a majority of two. The old majority `{A, B}` and new majority `{D, E}` are disjoint, even though the full configurations share C. Simply telling some nodes to use the new list could allow incompatible decisions.

Raft's joint-consensus approach uses a transition requiring separate majorities of the old and new configurations. The transition is recorded through the protocol; it is not merely a configuration-file edit. [Ongaro's dissertation, §4.3](https://web.stanford.edu/~ouster/cgi-bin/papers/OngaroPhD.pdf).

In the example, `{B, C, D}` satisfies both majorities: B and C belong to the old set; C and D belong to the new. `{A, B, C}` is a majority of the five-node union but does **not** satisfy the new-set majority. This demonstrates why “a majority somewhere” is an insufficient specification.

Production implementations may use different, constrained reconfiguration procedures. For example, etcd documents sequential membership changes and learners that catch up before promotion. Follow the documented procedure for the implementation and version being operated; a textbook mechanism is not a substitute for its API rules. [etcd v3.5 runtime reconfiguration](https://etcd.io/docs/v3.5/op-guide/runtime-configuration/).

## Contract upgrades create a separate authority boundary

An upgradeable proxy can preserve its public address while delegating to a new implementation. The unchanged address therefore does not imply unchanged behavior. Storage compatibility, initialization, and access control remain part of correctness. [OpenZeppelin's upgrade guide](https://docs.openzeppelin.com/contracts/5.x/learn/upgrading-smart-contracts).

A timelock delays execution of authorized changes. It can give participants time to examine a proposal, but it cannot make a harmful proposal safe, and it only provides an effective exit opportunity if exits actually work during the delay. Proposer, executor, canceller, and administrator permissions need separate inspection. [OpenZeppelin governance documentation](https://docs.openzeppelin.com/contracts/5.x/governance).

For a hypothetical two-day delay, ask whether withdrawals take longer than two days, whether an emergency role can bypass the delay, and whether a second administrator can replace the timelock. Those answers determine what protection the delay supplies; its headline duration alone is inadequate.

## An upgrade review worksheet

For an onConsensus case study, record:

- **Invariants:** what must remain true before, during, and after activation?
- **Mixed versions:** which old/new combinations can communicate safely?
- **State migration:** how are logs, balances, identifiers, and snapshots transformed?
- **Authority:** which exact roles and thresholds approve and execute the change?
- **Failure plan:** what happens if activation stalls or incompatible state is already committed?
- **Evidence:** specification revision, implementation commit, tests, simulation traces, and unresolved objections.

Treat this as a proposed editorial worksheet, not a claim that onConsensus operates a blockchain or has adopted a particular governance constitution. “Rollback” also needs definition: reverting software and reversing finalized application effects are different operations.

## Connect the decision to its consequences

For a governance case study, preserve a linked record of the authority rule, proposal revision, evidence reviewed, decision, executable action, and observed outcome. Record which actor can intervene at each stage and whether that power is enforced technically or depends on an institutional commitment.

A decision about an AI model should identify the application behavior it authorizes, including data access and tool permissions. A treasury decision should identify unpaid commitments as well as payments. An emergency decision should state both when exceptional authority expires and what evidence permits normal operation to resume. These distinctions make the decision reviewable after the immediate discussion has ended.

The [governance measurement guide](https://github.com/onConsensus/website/wiki/Measuring-Governance-Health) supplies a worksheet for participation, concentration, deliberation, execution, and exceptions. Its metrics are descriptive evidence, not a single score proving fairness or security.

## Check your understanding

- **Does sharing one member make old and new quorums intersect?** No; the example supplies disjoint majorities.
- **Does consensus prove a governance decision was fair?** No. Agreement and fairness require different definitions and evidence.
- **Does a timelock eliminate upgrade trust?** No. Its value depends on permissions, bypasses, and usable exit paths.

## Primary sources

- [EIP-1](https://eips.ethereum.org/EIPS/eip-1) and [BIP-3](https://github.com/bitcoin/bips/blob/master/bip-0003.md): living proposal processes; checked 3 December 2026.
- Ongaro: [Consensus: Bridging Theory and Practice](https://web.stanford.edu/~ouster/cgi-bin/papers/OngaroPhD.pdf), 2014, §4.3.
- etcd: [runtime reconfiguration](https://etcd.io/docs/v3.5/op-guide/runtime-configuration/), v3.5 documentation.
- OpenZeppelin: [governance](https://docs.openzeppelin.com/contracts/5.x/governance) and [upgrades](https://docs.openzeppelin.com/contracts/5.x/learn/upgrading-smart-contracts), Contracts 5.x documentation.

**Continue:** [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) · [Contributing](https://github.com/onConsensus/website/wiki/Contributing) · [Research library](https://github.com/onConsensus/website/wiki/Research-Library).

