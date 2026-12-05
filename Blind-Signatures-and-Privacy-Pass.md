A blind signature lets a client obtain a signature on a message while hiding that message from the signer during issuance. The client transforms the message, receives a signature on the transformed input, and removes the transformation. A verifier can then check the resulting signature. This separates authorization to issue a credential from knowledge of its final contents [1].

## Two security questions

Blindness asks whether issuance reveals which final message and signature belong to a particular interaction. Unforgeability asks whether a client can manufacture signatures beyond those legitimately obtained. These are separate goals, and a usable scheme needs both. RFC 9474 specifies RSA blind signatures with defined message preparation, encoding, and verification procedures [1].

Privacy Pass applies privacy-preserving issuance to authorization tokens. RFC 9578 defines a privately verifiable variant using an oblivious pseudorandom function and a publicly verifiable variant using blind RSA signatures. Public verification uses the issuer's public key; private verification requires the corresponding issuer secret [2].

## Worked example

The following tiny RSA arithmetic illustrates cancellation of a blinding factor. It omits the encoding and security parameters required by RFC 9474 and is unsuitable for deployment.

Choose modulus `n = 55`, public exponent `e = 3`, and private exponent `d = 27`. Let the message representative be `m = 12` and blinding factor `r = 2`. Because `2 * 28 = 1 mod 55`, the inverse of the blinding factor is 28.

| Step | Calculation | Result |
|---|---|---:|
| Blind | `12 * 2^3 mod 55` | 41 |
| Sign blinded value | `41^27 mod 55` | 46 |
| Unblind | `46 * 28 mod 55` | 23 |
| Verify | `23^3 mod 55` | 12 |

The client obtains a signature that verifies for 12, although the signer processed 41. Algebraically, RSA exponentiation preserves the multiplicative blinding factor, allowing the client to remove it afterward. These numbers demonstrate correctness of that arithmetic; they establish no practical anonymity or unforgeability guarantee. Real protocol variants add requirements that this classroom example deliberately leaves out.

## What a Privacy Pass token establishes

A valid token supplies evidence of issuance under a recognized issuer key. It does not independently establish the holder's legal identity, unique personhood, or permission for every resource. Those meanings depend on the issuer's eligibility policy and the origin's acceptance policy. RFC 9578 specifies issuance, while broader deployment privacy depends on additional architectural choices [2].

For example, a research service might issue a token after checking that a client belongs to an eligible access class. A model repository could later accept a compatible token without receiving that membership record. The design still needs a defined issuer set, accepted token context, key lifecycle, and policy for repeated redemption. Signature verification alone does not record whether a token was spent previously.

## Research and cybersecurity checks

Measure issuance and redemption separately. In a privacy experiment, record which identifiers, cookies, network addresses, timestamps, and token categories each participant observes. Cryptographic blinding does not remove information independently exposed by the surrounding application.

Evaluate the size of the anonymity set as an application property. If exactly one person receives a distinctive token class and immediately redeems it, timing and classification may identify that person without breaking the signature scheme. Likewise, test issuer-key distribution and token validation rather than assuming that a mathematically valid signature makes an arbitrary issuer trustworthy.

## Exercise

A repository verifies the same valid token twice and grants two downloads. Has the blind-signature scheme necessarily failed?

**Answer.** No. Both signatures may verify correctly. If the application intends one redemption, it needs an explicit mechanism and consistent state for detecting repeated use. Unforgeability does not itself enforce a spending policy.

## Primary sources

1. Denis, Jacobs, and Wood. [RFC 9474 — RSA Blind Signatures](https://datatracker.ietf.org/doc/rfc9474/). October 2023.
2. Celi, Davidson, Valdez, and Wood. [RFC 9578 — Privacy Pass Issuance Protocols](https://www.rfc-editor.org/rfc/rfc9578.html). June 2024.

## Related guides

[Oblivious Transfer and Garbled Circuits](https://github.com/onConsensus/website/wiki/Oblivious-Transfer-and-Garbled-Circuits) · [Private Information Retrieval](https://github.com/onConsensus/website/wiki/Private-Information-Retrieval) · [Threat Modeling an AI Service](https://github.com/onConsensus/website/wiki/Threat-Modeling-an-AI-Service)
