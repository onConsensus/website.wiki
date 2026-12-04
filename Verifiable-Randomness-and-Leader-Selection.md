How can a network check someone’s claim that they were chosen to propose a block when there was no public drawing? In the 2017 Algorand research protocol, each participant checks their own selection privately. A participant who speaks can supply a proof that lets others reproduce the result. The choice of *who may propose* and the later decision about *which block to accept* have different evidence. [Gilad and colleagues, *Algorand: Scaling Byzantine Agreements for Cryptocurrencies*, §§4–7](https://people.csail.mit.edu/nickolai/papers/gilad-algorand.pdf)

## What a verifier learns

A verifiable random function (VRF) takes a secret key and an input. Its holder can compute a pseudorandom output and produce a proof. Given the corresponding public key, the exact input and the proof, anyone can verify the output. For a fixed key and input, repeating the evaluation produces the same output. Someone with only the public key can know the odds of selection while still being unable to predict a particular participant’s draw better than those odds allow. [Goldberg and colleagues, RFC 9381, §§2–3](https://www.rfc-editor.org/rfc/rfc9381.html)

The protocol supplies the meaning of the input and output. In the paper, a draw is tied to a seed and a role. Proposing a block and voting in a particular agreement step are different roles. Verifiers also obtain the participant’s weight from the ledger state specified for that round. That choice matters when balances change. Two verifiers using different balance snapshots could accept the very same VRF output and calculate different voting weights. The paper also derives the seed through the protocol and looks back to an earlier ledger state for eligibility. Those choices limit a participant’s ability to pick a favorable seed or enter a key after learning the draw. [*Algorand*, §5](https://people.csail.mit.edu/nickolai/papers/gilad-algorand.pdf)

## Worked example — two units of stake

Consider a teaching network with 20 eligible units of stake and an expected committee weight of five. Each unit has a selection probability of 5/20, or one quarter. An account holding two units may receive zero, one or two selections. A single VRF output determines which result it gets. Interpret the output as a fraction from zero up to, but excluding, one.

| Number of selections | Probability | Range for the output fraction |
| --- | --- | --- |
| 0 | 9/16 | 0 up to 0.5625 |
| 1 | 6/16 | 0.5625 up to 0.9375 |
| 2 | 1/16 | 0.9375 up to 1 |

Each interval includes its lower endpoint. The middle row covers both ways exactly one of the two units could be chosen. If the account’s output fraction is 0.96, it is eligible for this committee step and its message carries a weight of two. A verifier can recover the output from the proof and calculate that weight independently. Five is an expectation across all 20 units. The realized committee can be larger or smaller, and one participating account can represent several selected units. The numbers here illustrate the paper’s binomial selection rule. [*Algorand*, §5.1](https://people.csail.mit.edu/nickolai/papers/gilad-algorand.pdf)

## From a proposal to a decision

In the 2017 design, multiple eligible proposers can send blocks in the same round. Their priorities help participants choose a candidate, and different participants may receive different proposals before their local timeouts. The agreement protocol then uses separately selected committees and voting thresholds to reach a decision. A proposal proof can establish the sender’s eligibility even if its block has invalid transactions or another block is ultimately chosen. A verifier still checks block validity and the evidence required for agreement. The example describes the protocol in the original paper. Production parameters and implementation details are version specific. [*Algorand*, §§6–7](https://people.csail.mit.edu/nickolai/papers/gilad-algorand.pdf)

## Exercise — interpreting silence

For the two-unit account above, a verified output fraction of 0.60 is disclosed for one committee step. How much weight can a recipient count if the accompanying vote is valid? If another account sends nothing, can the recipient conclude it drew zero?

**Answer.** The valid vote has weight one. Receiving it twice still represents the same account’s one selection for that step. Silence is compatible with a zero draw, an offline participant, a delayed message or a selected participant who chose to stay silent. Only a disclosed, verified proof establishes the outcome of that account’s draw for the recipient.

Related reading · [Cryptography and Zero Knowledge](https://github.com/onConsensus/website/wiki/Cryptography-and-Zero-Knowledge) · [Proof of Stake and Finality](https://github.com/onConsensus/website/wiki/Proof-of-Stake-and-Finality)