Authenticated encryption with associated data (AEAD) protects a message's confidentiality and detects unauthorized changes to both the message and additional context. Its interface takes a key, nonce, plaintext, and associated data; authenticated decryption returns plaintext or failure. The surrounding system must supply valid inputs and enforce the algorithm's usage limits [1].

## Separate the inputs

The nonce distinguishes encryption operations under a key. It usually needs uniqueness rather than secrecy. Associated data is authenticated but remains visible. An application might authenticate an object identifier, tenant identifier, format version, and intended purpose while encrypting the object's contents. Both parties must agree on an unambiguous encoding [1].

A successful authentication check supports the integrity of that particular combination of ciphertext and context under the key. It does not prove when the message was created or whether it has already been accepted. Shared-key authentication also does not identify which of several key holders created a message. These distinctions matter when turning a cryptographic result into an application decision.

## Worked example

Consider an encrypted research archive using AES-GCM with 96-bit nonces. For this design exercise, the archive assigns each writer a distinct 32-bit identifier for the lifetime of a shared key. Each writer appends its own 64-bit counter. These are centrally assigned identifiers, not randomly chosen process numbers.

| Encryption | Writer identifier | Counter | Unique under this key? |
|---|---:|---:|---|
| First upload | 17 | 42 | Yes |
| Parallel upload | 23 | 42 | Yes |
| Next upload | 17 | 43 | Yes |
| Restored snapshot | 17 | 42 | No |

The parallel uploads are distinct because their prefixes differ. Restoring the first writer from an old snapshot repeats an earlier nonce. Changing the filename or associated data does not repair that reuse. For GCM, repeated nonces with the same key can compromise confidentiality and authenticity [1].

A concrete recovery design could reserve counter ranges in durable storage before using them. After a crash, the writer skips the entire previously reserved range, including unused values. Restoring a backup must also preserve this allocation rule or establish a fresh cryptographic key. Changing only a key's database label leaves the underlying risk unchanged.

This example identifies invariants to review. Its counter capacity does not establish an acceptable per-key message budget; algorithm limits and message lengths still constrain use.

## Misuse resistance and its limits

AES-GCM-SIV is a separate AEAD construction designed to withstand accidental nonce repetition more gracefully. Repeated inputs under the same key can still reveal equality, and its security bounds depend on message volume and nonce repetition. RFC 8452 explicitly discourages intentional nonce reuse and recommends randomly generated nonces for this construction [2].

The choice of construction therefore changes the failure model and nonce-generation guidance. It does not eliminate the need to track keys, account for usage, and review failure recovery.

## Research and cybersecurity checks

For an archive or ML checkpoint service, test concurrent writers, retries, restored snapshots, and partial storage failures. Verify that invalid authentication tags never expose plaintext to application processing. Include a separate freshness rule, such as a checked object version, if replaying an older valid ciphertext would be harmful.

Record the exact algorithm, library version, key scope, nonce-allocation rule, and authenticated fields in the experiment. A successful round trip demonstrates interoperability for the tested inputs. It supplies little evidence about whether nonce allocation remains correct across the service's lifetime.

## Exercise

An operator changes key identifier `archive-7` to `archive-8`, retains the same key bytes, and resets every writer's counter. Has the nonce space safely restarted?

**Answer.** No. Nonce uniqueness is scoped to the actual cryptographic key. A renamed key can repeat earlier key-and-nonce pairs. Restarting requires a design that establishes a fresh key or preserves uniqueness under the existing key.

## Primary sources

1. McGrew. [RFC 5116 — An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116.html). January 2008.
2. Gueron, Langley, and Lindell. [RFC 8452 — AES-GCM-SIV: Nonce Misuse-Resistant Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc8452.html). April 2019.

## Related guides

[Key Establishment and ML-KEM](https://github.com/onConsensus/website/wiki/Key-Establishment-and-ML-KEM) · [Threat Modeling an AI Service](https://github.com/onConsensus/website/wiki/Threat-Modeling-an-AI-Service) · [Cryptography and Zero Knowledge](https://github.com/onConsensus/website/wiki/Cryptography-and-Zero-Knowledge)
