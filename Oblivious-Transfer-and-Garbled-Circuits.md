Oblivious transfer (OT) lets a receiver select private data without revealing the selection to its sender. Garbled circuits use encoded wire values to evaluate an agreed function on private inputs. Together, they provide a foundation for two-party computation, including private comparisons, joint analytics, and parts of privacy-preserving machine learning.

## The security contract

In one-out-of-two OT, the sender holds messages `m0` and `m1`; the receiver holds a choice bit `b` and obtains `mb`. Sender privacy limits what the receiver learns about the unselected message, beyond information implied by its prior knowledge and selected message. Receiver privacy hides the choice. The protocol and adversary model determine the precise guarantees. Naor and Pinkas develop computational OT constructions and explain their relationship to secure function evaluation [1].

A garbler assigns random labels to the zero and one values of each circuit wire. The evaluator receives the labels for its own input through OT, receives the garbler's selected input labels, and evaluates encoded gate tables. Output decoding maps the final labels to the agreed answer. Bellare, Hoang, and Rogaway formalize separate garbling properties, including privacy and authenticity; these properties must match the enclosing protocol [2].

## Worked example

Two laboratories want to learn whether both can contribute a sample. Alice holds availability bit `a`; Bob holds availability bit `b`. They agree that only Bob receives `z = a AND b`.

| Alice's bit | Bob's bit | Bob's output |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

Alice garbles the AND gate. If `a = 0`, she sends its zero input label. Bob uses OT to obtain the label for `b = 1`, evaluates the gate, and decodes `z = 0`.

Bob can now infer `a = 0`. This follows from his input and the authorized output. A security definition that permits this output cannot also hide its logical implication. If Bob had supplied `b = 0`, the same output would leave both Alice inputs possible. The public truth table illustrates the function; the actual protocol exchanges cryptographic labels and encoded tables.

## Assumptions and evidence

A semi-honest adversary follows the protocol while examining everything it receives. Protection against malicious deviations requires a protocol with stronger guarantees, including appropriate checks on garbling and input consistency. A secure OT component alone does not make every circuit-evaluation protocol maliciously secure [1, 2].

Successful evaluation supports the agreed relation between submitted inputs and output, subject to the protocol's correctness assumptions. It does not establish that either laboratory truthfully reported its real availability. Applications need an explicit decision about who supplies inputs, who receives outputs, and what happens after an abort.

## Research and cybersecurity practice

When comparing implementations, report the adversary model, circuit size, input representation, network traffic, and preprocessing separately. For an ML comparison, document fixed-point precision and overflow behavior so the circuit actually implements the intended decision. Treat these as experiment requirements, rather than assuming a benchmark on a small Boolean circuit predicts a full model's cost.

Review repeated outputs as well. A sequence of permitted queries may reveal more than one evaluation. Access control, query budgets, and input provenance belong in the application design.

## Exercise

Bob supplies `b = 1` and receives `z = 1`. Has the protocol failed because he learns Alice's input?

**Answer.** No. The agreed AND function implies `a = 1`. The output policy permits this inference. Changing the privacy goal requires changing the functionality or limiting its release.

## Primary sources

1. Naor and Pinkas. [Computationally Secure Oblivious Transfer](https://doi.org/10.1007/s00145-004-0102-6). Journal of Cryptology, 2005.
2. Bellare, Hoang, and Rogaway. [Foundations of Garbled Circuits](https://eprint.iacr.org/2012/265). ACM CCS, 2012.

## Related guides

[Secure Multiparty Computation](https://github.com/onConsensus/website/wiki/Secure-Multiparty-Computation) · [Private Set Intersection](https://github.com/onConsensus/website/wiki/Private-Set-Intersection) · [Neural Network Inference on Encrypted Data](https://github.com/onConsensus/website/wiki/Neural-Network-Inference-on-Encrypted-Data)
