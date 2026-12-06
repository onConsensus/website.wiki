In a secret vote, a member may want to check two things at once. Did my vote count, and can anyone learn my choice? End-to-end verifiable voting gives voters and independent observers evidence about the path from ballot preparation to the final tally. The election rules still determine who may vote, how many ballots each member may cast, and what happens when a check fails. [1, 2]

## Three questions a verifier can ask

| Claim | Who can check it? | Evidence in a design with ballot challenges |
| --- | --- | --- |
| Cast as intended | A voter can test how the device encodes selections | After the device commits to an encrypted ballot, the voter can challenge it and check the revealed choices. A challenged ballot is excluded from the tally. |
| Recorded as cast | A voter who kept a confirmation code | The election record contains the matching encrypted ballot under the correct election and marks it as cast. |
| Tallied as recorded | Any observer with the complete record and a verifier | Public verification checks that the eligible set of cast records under the counting rules yields the announced totals. Checking voter admission requires the election's separate eligibility evidence. |

The timing of the challenge matters. If the voter can choose to cast or challenge after the device commits, the device must fix its encrypted record before learning which check the voter will perform. Opening a challenged ballot supplies evidence about that particular encryption. The voter then prepares a fresh ballot to vote. ElectionGuard describes this sequence, a voter confirmation code, and an election record available for independent verification. [1]

## Follow one voter through a fictional election

A cooperative votes Yes or No on a proposal. Its teaching rules allow one counted ballot per admitted member and require exactly one choice on each counted ballot. Mina prepares a Yes ballot. She receives a code, chooses to challenge, and sees that the opened ballot matches Yes. She prepares a second ballot, casts it, and keeps its new code.

The final record lists 55 encrypted ballots. Four carry the challenged status, including Mina's first ballot. Her second code appears among the 51 cast ballots. An observer verifies the ballot validity proofs, recomputes the encrypted tally over those 51 records, and checks the proof for the decrypted result of 29 Yes and 22 No. The equality `29 + 22 = 51` checks arithmetic consistency. The proof checks connect the reported numbers to the selected encrypted records.

Mina's checks are complementary. She personally inspected the opening of her first ballot. She can confirm inclusion of her second without opening it. Other voters can check their own records, and independent verifiers can examine the tally without access to their secret choices. If her second code appears only among the challenges, the election needs a documented review of the discrepancy even if the aggregate proofs verify.

## Protect the secret ballot

The original Helios research system explicitly targeted elections with low coercion risk. A person observing a member's screen during remote voting can learn their choice despite encrypted storage and correct public proofs. A community choosing a voting system should document the setting in which a member can vote privately and how members can ask for help. [2]

In the cooperative, a dispute reviewer can request the election identifier, confirmation code, and observed status. Requiring a screenshot of Mina's selection would expose information unnecessary to resolve that status question. Communicate how objections are reviewed before the outcome authorizes an action.

## Exercise

An observer checks the arithmetic and all available proofs. One member finds that their cast confirmation code is absent. Which claim needs investigation?

**Answer.** The member's recorded-as-cast check failed. Verify the election identifier, the published record version, and the code through the dispute process. A correct computation over the published set can coexist with an omitted ballot.

## Primary sources

1. ElectionGuard project. The official guide describes confirmation codes, ballot challenges, and publishing a verification record. [Creating a Verifiable Election](https://electionguard.vote/concepts/Verifiability/)
2. Ben Adida, USENIX Security 2008. The original Helios paper describes open auditing and its low-coercion setting. [Helios: Web-based Open-Audit Voting](https://www.usenix.org/conference/17th-usenix-security-symposium/helios-web-based-open-audit-voting)

**Related guides.** [Risk-limiting audits](https://github.com/onConsensus/website/wiki/Risk-Limiting-Audits) · [Proposal lifecycles and decision records](https://github.com/onConsensus/website/wiki/Proposal-Lifecycles-and-Decision-Records)
