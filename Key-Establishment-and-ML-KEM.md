**Question. How can two services establish encryption keys that are designed to resist quantum attacks?**

A key-encapsulation mechanism, or KEM, establishes a shared secret. The recipient generates an encapsulation key and a private decapsulation key; the sender uses the encapsulation key to produce a ciphertext and a shared secret; the recipient decapsulates that ciphertext to obtain the same secret. ML-KEM is the module-lattice construction standardized in **FIPS 203**. Its security rests on computational assumptions, including the hardness of Module Learning with Errors. [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)

Read [Digital signatures for quantum resistance](https://github.com/onConsensus/website/wiki/Digital-Signatures-for-Quantum-Resistance) alongside this page. Signing an artifact and establishing a confidential channel solve different parts of a deployment.

## Put the primitive inside a protocol

An application still needs to establish whose public key it received, derive keys for its purpose, encrypt messages, and handle replay and key rotation. RFC 9180's HPKE framework illustrates composition of a KEM, a key derivation function, and authenticated encryption. Its base mode does not authenticate the sender. Its original algorithm suites do not specify ML-KEM; using ML-KEM requires an applicable, reviewed protocol profile. Here, “hybrid public key encryption” describes asymmetric and symmetric composition, which alone says nothing about combining classical and post-quantum algorithms. [RFC 9180](https://www.rfc-editor.org/rfc/rfc9180.html)

For a model registry, write down a concrete message context: service identities, deployment environment, model digest, request identifier, and protocol version. Then identify how the selected protocol binds that context and how receivers reject obsolete requests. A secure key exchange cannot decide whether a model was approved; that policy belongs in the [registry state machine](https://github.com/onConsensus/website/wiki/Consensus-for-Model-Registries).

## Work a byte budget

The following serialized lengths come from FIPS 203, Table 3. They exclude transport framing, certificates, and application encryption.

| Parameter set | Encapsulation key | KEM ciphertext | Shared secret |
|---|---:|---:|---:|
| ML-KEM-512 | 800 bytes | 768 bytes | 32 bytes |
| ML-KEM-768 | 1,184 bytes | 1,088 bytes | 32 bytes |
| ML-KEM-1024 | 1,568 bytes | 1,568 bytes | 32 bytes |

In an invented bandwidth exercise, 100 workers each fetch an ML-KEM-768 key once and perform one encapsulation. Count only those two objects: `100 × (1,184 + 1,088) = 227,200 bytes`. The 32-byte secret is derived locally at both ends; it is not an additional transmitted field. A cached key changes this accounting, while certificates and encrypted payloads increase actual traffic. This arithmetic is not a protocol recommendation or a measured performance result. [FIPS 203, Table 3](https://nvlpubs.nist.gov/nistpubs/fips/NIST.FIPS.203.pdf)

## Research and implementation questions

Compare full handshake latency, memory, ciphertext validation, and lifecycle behavior under the same environment. Record the exact library and protocol profile, parameter set, randomness source, and key-retention policy. Consult the standard's linked errata before implementation. Avoid inferring deployment safety from a small encapsulation benchmark.

Long-term key compromise also deserves an explicit analysis. For example, RFC 9180's base mode does not provide forward secrecy against later compromise of the recipient's private key. A claim about quantum resistance does not establish a claim about exposure of previously recorded traffic after a private key is stolen. [RFC 9180, section 9.7.4](https://www.rfc-editor.org/rfc/rfc9180.html#section-9.7.4)

## Exercise

The 100 workers already cache the authenticated ML-KEM-768 encapsulation key. Each sends three fresh KEM ciphertexts during the measurement interval. How many bytes does this exercise count, and what security claim remains untested?

**Answer.** `100 × 3 × 1,088 = 326,400 bytes`. The count excludes key distribution and all other traffic. It does not test authentication, resistance to replay, library correctness, or the security of the encompassing protocol. Write those as separate claims in the [Protocol design worksheet](https://github.com/onConsensus/website/wiki/Protocol-Design-Worksheet).
