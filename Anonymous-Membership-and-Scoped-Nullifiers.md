A member of a research cooperative wants to endorse a proposal without attaching their name. The cooperative wants to accept one endorsement from each enrolled member for each proposal. It needs evidence that the sender belongs to the eligible group, a way to recognize a repeated submission, and a clear account of what the public can learn.

## What a membership proof establishes

In Semaphore v4, a group contains identity commitments. Its Merkle root commits to a particular version of the group. A member can prove in zero knowledge that they possess the secret behind a commitment in that group while keeping the matching leaf private. The proof includes a public message and a scope. A public value called a **nullifier** is derived from the member’s secret and the scope. Using the same secret in the same scope gives the same nullifier. [Semaphore v4 circuit reference](https://docs.semaphore.pse.dev/technical-reference/circuits)

The cooperative must still decide what makes a person eligible, who maintains the roster, and which roster version governs the vote. A cryptographically valid proof about a roster supplied by a stranger would answer the wrong membership question. Likewise, a registrar that gives one person two independent credentials changes what the tally can establish about people.

## A two-proposal example

A fictional cooperative freezes a roster of 24 members at the start of a session. Each member has one active credential. The cooperative assigns different public scopes to proposals P and Q. Its rule accepts one endorsement per credential per proposal. In the trace below, the short labels stand for full cryptographic values.

| Incoming endorsement | Membership and scope checks | Previously accepted for this proposal? | Decision |
| --- | --- | --- | --- |
| P, nullifier N1 | Pass | No | Add one endorsement to P |
| P, nullifier N1 | Pass | Yes | Keep P’s count unchanged |
| P, nullifier N2 | Pass | No | Add one endorsement to P |
| Q, nullifier N3 | Pass | No | Add one endorsement to Q |

P ends with two endorsements and Q with one. Assume for illustration that the member behind the first submission also made the fourth. The different proposal scopes allow that member to participate in both. The trace identifies this relationship for the reader. The application should publish only the information needed to verify the records. Timing, network metadata, or a very small group can still narrow down who participated.

For this rule, accepting a new nullifier and appending the endorsement are one logical state change. If a service crashes after recording only half the change, it may lose a valid endorsement or count it twice on retry. Reconcile accepted records and totals by proposal. Semaphore's verification guide describes how a proof carries its scope and message. The recordkeeping rule here belongs to the fictional cooperative. [Semaphore proof guide](https://docs.semaphore.pse.dev/guides/proofs)

## Define what the observer learns

A public endorsement message reveals support for that proposal. If the same system publishes a Yes or No value, readers can see each value even when membership proofs hide which participant supplied it. A private ballot requires a ballot-secrecy and tally design of its own. Also define how a member can challenge an omission while protecting their identity. A system that insists on a public identity disclosure to resolve every dispute changes the privacy available in practice. [End-to-end verifiable voting](https://github.com/onConsensus/website/wiki/End-to-End-Verifiable-Voting)

## Exercise

The cooperative opens P and Q as distinct decisions but accidentally assigns them one scope and a shared set of spent nullifiers. An eligible member already endorsed P. What happens when that member endorses Q with the same credential?

**Answer.** Both submissions produce the same nullifier. The shared spent set causes the second endorsement to be rejected, even though the charter permits it. Specify stable identifiers for the community, decision, and voting round when deriving each scope. Review the contest configuration before opening submissions so the counted action matches the authority the community granted.

**Related reading.** [Merkle trees and transparency logs](https://github.com/onConsensus/website/wiki/Merkle-Trees-and-Transparency-Logs) · [Blind signatures and Privacy Pass](https://github.com/onConsensus/website/wiki/Blind-Signatures-and-Privacy-Pass)
