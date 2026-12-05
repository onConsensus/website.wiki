Emergency governance delegates authority to contain an urgent problem before the ordinary decision process can finish. The central design question is how much power responders need, who can exercise it, and how the system returns to ordinary control. A rapid pause and an unrestricted upgrade key create very different trust assumptions.

The charter below is a fictional teaching example, not onConsensus policy.

## Separate the charter from enforcement

Arbitrum's published constitution distinguishes emergency actions from delayed non-emergency actions. It restricts emergency use to genuine security emergencies, calls for a later transparency report, and provides a governance route for changing or removing council powers [1]. These institutional rules show what a charter can specify; they do not mean that every constraint is automatically enforced by code.

NIST SP 800-61 Revision 3 treats incident response as part of ongoing cybersecurity risk management. It emphasizes defined responsibilities, authority, preparation, recovery verification, and learning from incidents [2].

For each emergency permission, record two boundaries: what its holder is technically able to do and what the charter permits. If a council promises to use an unrestricted upgrade key only for emergencies, users still depend on that council's judgment and key security. A promise is useful for accountability, but it does not narrow the key's technical capability.

## A bounded charter worksheet

Consider a fictional shared model registry. Its emergency committee may suspend new model promotions when credible evidence suggests a compromised release. Existing retrieval remains available. The proposed charter contains the following clauses:

| Clause | Example design choice | Remaining question |
|---|---|---|
| Trigger | Evidence of an unauthorized or unsafe release | Who evaluates conflicting evidence? |
| Scope | Stop promotions for affected model families | Could a shared dependency require broader containment? |
| Authority | Four of seven independent committee members | Are keys, employers, and access channels actually independent? |
| Duration | Each authorization expires after 24 hours | What happens if recovery is incomplete? |
| Renewal | Separate review required for another interval | Could renewals become a permanent bypass? |
| Exclusions | No treasury transfer or membership change | Can another available permission achieve the same effect? |
| Reporting | Decision log, later public explanation, named reviewer | What details must remain restricted during containment? |

These choices expose tradeoffs. Narrow permissions may fail to contain an unfamiliar incident; broad powers create a larger opportunity for mistakes or capture. Seven keys controlled by one organization do not supply seven independent judgments.

## Worked example: sunset is not recovery

At 09:00 Monday, the registry's committee pauses promotions under a 24-hour authorization. At 17:00, investigators identify a compromised signing service. At 22:00, they replace affected credentials and prepare a clean release. Reviewers still need eight hours to check provenance, access controls, and the release's behavior, finishing at 06:00 Tuesday.

That schedule leaves three hours before the authorization expires. Suppose instead that review takes 14 hours and finishes at 12:00. The pause's authorization would end three hours earlier, at 09:00. An automatic return to ordinary operation at expiry could therefore expose an unresolved problem.

The design must specify this boundary in advance. One option is a narrowly defined restricted mode that persists until a distinct recovery decision, while the committee's ability to issue further exceptional commands expires. Another is a separately authorized extension with an explicit maximum duration. Each option has availability and trust costs; expiry alone does not choose a safe outcome.

The example also separates key replacement from recovery. Reviewers need evidence that affected releases and permissions are understood, that the root cause is addressed, and that the restored service behaves as intended. NIST's recovery guidance similarly calls for checking restored assets and confirming restoration before returning systems to production [2].

## Accountability after containment

Retain the evidence available when the decision was made, the selected scope, approvals, exact actions, rejected alternatives, and recovery criteria. Separate contemporaneous evidence from later findings.

A review should also record service disruption caused by containment, failed notifications, conflicts of interest, and permissions that proved unnecessary. Publish an explanation after sensitive incident details can be handled appropriately. Assign an owner and deadline to each corrective change; “lessons learned” without follow-through does not alter the next response.

## Exercise

The committee's 24-hour authority expires while a dangerous model remains eligible for promotion. Should expiry automatically authorize that promotion?

**Answer.** No. The charter must separately define the service state at expiry and the evidence needed for recovery. A time limit constrains emergency authority; it does not demonstrate that the incident is resolved or that resuming the affected function is safe.

## Primary sources

1. Arbitrum Foundation. [The Amended Constitution of the ArbitrumDAO, Section 3: The Security Council](https://docs.arbitrum.foundation/dao-constitution). Living governance document, consulted 6 December 2026.
2. Nelson, Rekhi, Souppaya, and Scarfone. [NIST SP 800-61 Revision 3: Incident Response Recommendations and Considerations for Cybersecurity Risk Management](https://csrc.nist.gov/pubs/sp/800/61/r3/final). April 2025; especially Sections 2.2–2.3 and the recovery profile.

## Related guides

[Timelocks and Governance Execution](https://github.com/onConsensus/website/wiki/Timelocks-and-Governance-Execution) · [Governance Attacks and Capture Resistance](https://github.com/onConsensus/website/wiki/Governance-Attacks-and-Capture-Resistance) · [AI Governance and Model Approval](https://github.com/onConsensus/website/wiki/AI-Governance-and-Model-Approval)
