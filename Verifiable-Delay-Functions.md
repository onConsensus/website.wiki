A verifiable delay function (VDF) combines an intended sequential evaluation cost with a unique output that others can verify efficiently. The delay claim depends on computational assumptions and the adversary's resources. A valid proof establishes a mathematical relation; interpreting that relation as elapsed time requires additional assumptions about when evaluation could begin and how fast it could run [1].

## Sequential work and verification

One family of constructions evaluates repeated squaring in a group whose order is unknown. The application input is hashed into the group to obtain a base `x`. Using modular arithmetic notation, the target is `y = x^(2^T) mod N`. Straightforward evaluation performs `T` dependent squarings. Appropriate parameter generation, input selection, and hardness assumptions are essential. Knowing a suitable trapdoor can defeat the intended delay [2].

Wesolowski's construction supplies a compact proof of the resulting exponentiation. Its algebra can be understood by dividing `2^T` by a prime challenge `ell`, obtaining quotient `q` and remainder `r`. With proof `pi = x^q`, the verification equation is `pi^ell * x^r = y` in the group. The full protocol specifies how the challenge is derived and validates the relevant group elements [2].

## Worked example

Use deliberately insecure classroom parameters `N = 391`, `x = 3`, and `T = 5`. The modulus is small and factors as `17 * 23`; these parameters offer no cryptographic delay guarantee.

| Squarings completed | Value modulo 391 |
|---|---|
| 0 | 3 |
| 1 | 9 |
| 2 | 81 |
| 3 | 305 |
| 4 | 358 |
| 5 | 307 |

Thus `y = 3^32 mod 391 = 307`. For arithmetic illustration, choose `ell = 7`. Since `32 = 7 * 4 + 4`, both `q` and `r` equal four, and `pi = 3^4 mod 391 = 81`.

Verification gives `81^7 * 3^4 mod 391 = 307`, matching the output. The equality follows because the total exponent is `7 * 4 + 4 = 32`. A fixed tiny challenge is unsuitable for the real protocol; this example demonstrates only the equation and its arithmetic.

## What a proof establishes

Soundness makes it computationally infeasible to obtain acceptance for an incorrect output under the construction's assumptions. Sequentiality is a separate claim about finding the correct output faster than the allowed computational model permits [1, 2].

An application must also bind the instance to a purpose. For example, a randomness service could identify an epoch and a finalized seed before accepting the corresponding VDF result. Its design must explain seed selection, when that seed became available, and what happens when evaluators withhold results. A deterministic evaluation cannot create entropy from a completely predictable input.

## Consensus and research practice

For a consensus experiment, define the fastest plausible evaluator and calibrate the delay against that machine. Record proof-generation overhead, verification cost, hardware variation, and network delivery separately. Specify recovery behavior when results arrive late. These measurements support an engineering time budget; they do not replace the underlying hardness assumptions.

In research reports, distinguish experiments showing performance from arguments establishing soundness or sequentiality. Publish the exact parameter-generation procedure and input-binding rule so reviewers can identify where trust enters the system.

## Exercise

Two machines evaluate the same instance and produce valid proofs. One finishes in 30 seconds and the other in 50 seconds. Does the slower result imply the faster proof is invalid?

**Answer.** No. Both can establish the same output relation. Hardware speed and implementation affect elapsed time. A proof alone does not certify a universal wall-clock duration or the evaluator's actual start time.

## Primary sources

1. Boneh, Bonneau, Bünz, and Fisch. [Verifiable Delay Functions](https://eprint.iacr.org/2018/601). CRYPTO, 2018.
2. Wesolowski. [Efficient Verifiable Delay Functions](https://eprint.iacr.org/2018/623). EUROCRYPT, 2019.

## Related guides

[Common Coins and Randomness Beacons](https://github.com/onConsensus/website/wiki/Common-Coins-and-Randomness-Beacons) · [Verifiable Randomness and Leader Selection](https://github.com/onConsensus/website/wiki/Verifiable-Randomness-and-Leader-Selection) · [Consensus Fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals)
