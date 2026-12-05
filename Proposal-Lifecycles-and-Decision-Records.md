Governance needs a traceable path from an idea to its consequences. A discussion thread records arguments; a decision record identifies what an authorized group accepted; an execution record shows what changed. Connecting these artifacts enables review without treating popularity or a successful transaction as sufficient evidence of authorization.

This page offers an educational process template. It does not establish an adopted onConsensus policy.

## Separate deliberation, authorization, and execution

EIP-1 provides an example of a versioned proposal process with draft, review, last-call, and final statuses, as well as withdrawal and stagnation. Its rationale includes preserving design decisions and dissent. A proposal's document status must be interpreted within the relevant implementation and adoption process; it is not a universal execution permission. [1]

RFC 7282 describes the IETF's rough-consensus approach: substantive objections require consideration, and counting supporters alone does not establish that concerns have been addressed. It is an informational explanation of principles, rather than a new mandatory process. [2]

These examples support two distinct design choices: preserve revisions, and record the reasoning behind a decision. A community can use a vote, a technical council, or rough consensus while still requiring both. The authority model should be specified separately in its [governance constitution](https://github.com/onConsensus/website/wiki/Governance-Models-and-Constitutions).

## A reviewable lifecycle

These states and gates are an original teaching template, to adapt to a project's documented authority and constraints.

| State | Evidence to preserve | Gate for moving forward |
|---|---|---|
| Draft | Problem, alternatives, affected parties, proposer | Scope and ownership are clear |
| Review | Revision history, tests, questions, conflicts | Material objections have recorded dispositions |
| Frozen | Exact document revision and executable artifact | Participants can inspect the same proposal |
| Decided | Decision rule, eligible electorate, result, rationale | Required authority accepts the frozen version |
| Queued | Payload identity, earliest execution, cancellation route | Execution matches the authorized scope |
| Executed | Transaction or deployment evidence and observed state | Independent check confirms the intended effect |
| Reviewed | Outcomes, incidents, unresolved work | Follow-up owner and next review are recorded |

Record rejection, withdrawal, expiry, and cancellation explicitly. A superseding proposal should link to the earlier decision and explain what changed.

## Worked example: a changing proposal

In a fictional research consortium, proposal G-24 requests 12 compute units for an evaluation study. Revision R3 specifies the recipient, workload, maximum allocation, and expiry. The voting notice identifies R3 and the hash of its execution payload. The community approves R3 under its existing rule.

Before execution, the proposer uploads R4, increasing the allocation to 16 units and changing the recipient. The title remains the same. The executor compares R4 with the authorized artifact and declines to execute it: matching titles do not establish matching decisions. G-24 remains an approval of R3. R4 must follow the applicable amendment process, which this fictional consortium defines as renewed review and approval for a changed recipient or increased allocation.

If R3's payload remains executable, the record must also say whether it was cancelled or remains valid. Approving R4 without resolving R3 could authorize both allocations. This is why a decision record needs identifiers for superseded authorizations, not merely a link to the newest discussion.

## Make the record useful to someone absent

A compact record should answer: what was decided, by whom, under which rule, using which evidence, and within what limits? Include the electorate snapshot or membership list version where relevant, conflicts and recusals, the treatment of abstentions, material objections, and the explanation for accepting residual uncertainty. Link sensitive evidence through an appropriate access process while publishing enough non-sensitive reasoning to make the decision understandable.

Assign a person or group to verify the resulting state. For a model release, compare the deployed artifact with the approved model identifier. For a grant, distinguish approval from payment and from acceptance of delivered work. For a protocol change, record activation conditions and client readiness. These are different checks even when one proposal contains all three.

Set an amendment rule before a close result creates an incentive to reinterpret it. Editorial corrections can preserve meaning; changed permissions, recipients, amounts, or activation conditions deserve a fresh determination under that rule. An append-only revision history aids accountability but cannot make a dishonest rationale accurate.

## Exercise

A proposal approved payload P1. Its author later publishes P2 with a corrected spelling in the explanation and a different administrator address in the payload. Can the executor treat P2 as an editorial correction under the teaching template?

**Answer.** No. The administrator address changes authority and is a substantive payload change. Preserve P1's approval, document the difference, and apply the amendment or cancellation process before P2 can be authorized. The harmless spelling correction does not neutralize the permission change.

## Primary sources

1. Becze, Martin, Hudson Jameson, et al. [EIP-1: EIP Purpose and Guidelines](https://eips.ethereum.org/EIPS/eip-1). Created 2015; living process document, consulted 6 December 2026.
2. Resnick, Pete. [RFC 7282: On Consensus and Humming in the IETF](https://www.rfc-editor.org/rfc/rfc7282.html). Informational RFC, June 2014.

Related: [governance and upgrades](https://github.com/onConsensus/website/wiki/Governance-and-Upgrades), [timelocks and execution](https://github.com/onConsensus/website/wiki/Timelocks-and-Governance-Execution), and [treasury accountability](https://github.com/onConsensus/website/wiki/Treasury-Governance-and-Grant-Accountability).
