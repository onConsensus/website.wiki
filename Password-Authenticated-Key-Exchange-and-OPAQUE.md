A password-authenticated key exchange (PAKE) lets parties establish a cryptographic session key using a password as authentication material. An augmented PAKE adapts this goal to services that store a password-derived record. OPAQUE combines this approach with protection against password precomputation and hides the password from the protocol's server, including during registration [1, 2].

## The main components

OPAQUE uses an oblivious pseudorandom function (OPRF). The client obtains a server-keyed transformation of its password while hiding that password from the server. This enables recovery of credentials used in an authenticated key exchange. The original research separates these components and analyzes security after different compromises [2].

RFC 9807 specifies the protocol and an OPAQUE-3DH instantiation. Registration establishes the account's credential record; later authentication exchanges three messages, conventionally named `KE1`, `KE2`, and `KE3`. The specification includes application context and party identities in the authentication transcript [1]. The 2018 paper explains the research construction; the RFC provides the published protocol details needed for interoperability.

## Worked example

Suppose a model registry enrolls the account `mira` through an authenticated, confidential registration channel. Its deployment explicitly configures server identity `registry.example` and application context `model-registry-v1`. These strings are configuration choices for this example, not built-in OPAQUE identifiers.

| Step | Event | Application decision |
|---|---|---|
| `KE1` | Mira's client starts a fresh exchange | Keep the login pending |
| `KE2` | The server returns its credential and authentication response | Client validates the response before proceeding |
| `KE3` | The client supplies its authentication confirmation | Server accepts only after validation |

Now suppose an internal routing mistake sends this exchange to a deployment using context `billing-v1`, while all other necessary account material is identical. The transcript inputs differ. With correct implementations and ordinary cryptographic assumptions, authentication fails because the confirmation values no longer match. Shared context must be configured consistently; it is not automatically negotiated inside the OPAQUE key-exchange messages [1].

The registry should report this as a failed login, retain no authenticated session, and diagnose configuration separately from user credentials. This exercise also exposes a useful integration test: a working password must not silently cross an intended application boundary.

## What compromise still permits

OPAQUE does not make a weak password high entropy. A full server compromise can enable offline guessing against individual accounts. Its precomputation resistance addresses work performed before the relevant server secrets are compromised; it does not eliminate guessing afterward. The original security goal explicitly allows that unavoidable attack in the single-server setting [2].

Client-side key stretching raises the cost of guesses but also consumes client resources. RFC 9807 discusses this tradeoff and requires careful registration-channel handling [1]. A deployment should measure its chosen parameters on the slowest supported client rather than assuming a server benchmark represents user experience.

## Authentication is one boundary

A successful exchange establishes authenticated session material under the protocol's assumptions. The application still decides which models Mira can read, how sessions expire, and how account recovery works. A malicious login page can capture a password before any cryptographic protocol runs, so trusted client delivery remains part of the system's threat model.

For a research comparison, separately document registration, normal login, failed login, account recovery, and stolen-record scenarios. Report client work, server work, message sizes, and the exact protocol version. These choices make experiments comparable without claiming that one successful login validates the entire identity system.

## Exercise

An administrator says that deploying OPAQUE removes the need for strong passwords because the server never receives them. Is that conclusion justified?

**Answer.** No. Password hiding and resistance to offline guessing are distinct properties. Weak passwords remain vulnerable to online guessing and, following sufficiently extensive server compromise, offline guessing. Password quality, access controls, and recovery design still affect account security.

## Primary sources

1. Bourdrez, Krawczyk, Lewi, and Wood. [RFC 9807 — The OPAQUE Augmented Password-Authenticated Key Exchange (aPAKE) Protocol](https://www.rfc-editor.org/rfc/rfc9807.html). July 2025.
2. Jarecki, Krawczyk, and Xu. [OPAQUE: An Asymmetric PAKE Protocol Secure Against Pre-Computation Attacks](https://eprint.iacr.org/2018/163). EUROCRYPT 2018.

## Related guides

[Key Establishment and ML-KEM](https://github.com/onConsensus/website/wiki/Key-Establishment-and-ML-KEM) · [Threat Modeling an AI Service](https://github.com/onConsensus/website/wiki/Threat-Modeling-an-AI-Service) · [Secure Multiparty Computation](https://github.com/onConsensus/website/wiki/Secure-Multiparty-Computation)
