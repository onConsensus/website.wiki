A validator can keep the same voting weight and sign exactly the same block while changing the size of every message it sends. Two NIST post-quantum signature standards make this concrete. ML-DSA is based on module lattices. SLH-DSA builds signatures from hash-based components. Both let a verifier authenticate a message under a public key. A consensus protocol still has to decide who controls that key, when it is eligible, and how much its vote counts. [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) · [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)

## Two ways to authenticate the same vote

ML-DSA verification checks algebraic relations involving the public key, a challenge derived from the message, and a bounded response. Its security analysis relies on computational problems over module lattices. SLH-DSA uses a forest of small hash-based signatures and a hierarchy of authenticated trees. The verifier computes its way up to a root bound to the public key. “Stateless” means the signer does not have to persist a fresh leaf counter after each signature. A validator using it still needs durable consensus state to remember what it has already voted for. [FIPS 204, §§3–5](https://csrc.nist.gov/pubs/fips/204/final) · [FIPS 205, §§4–10](https://csrc.nist.gov/pubs/fips/205/final)

## Worked example — a three-vote certificate

Suppose four equally weighted validators certify a checkpoint with three individual signatures on the same message. Their public keys are already in an authenticated membership record. The following figures count the signature fields only. They use the fixed sizes specified in the two standards. These named parameter sets have different NIST security categories, so the example measures a wire format rather than comparing like-for-like security. [FIPS 204, Table 2](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf) · [FIPS 205, Table 2](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf)

| Parameter set | Public key | One signature | Three signatures |
| --- | ---: | ---: | ---: |
| ML-DSA-44 | 1,312 bytes | 2,420 bytes | 7,260 bytes |
| SLH-DSA-SHA2-128s | 32 bytes | 7,856 bytes | 23,568 bytes |

The second choice saves 1,280 bytes per public key in the membership record. For each checkpoint it adds 16,308 bytes across the three signatures. A client caching keys once and fetching many checkpoints pays those costs at different frequencies. Block identifiers, signer identifiers, framing, and any membership proof add bytes in either case. Signature length alone tells us nothing about verification time on the client’s hardware.

## Where an upgrade changes consensus

Imagine the validators register replacement keys at height 90 for activation at height 100. A client catching up at height 104 needs authenticated evidence that links the new keys and activation height to a membership record it already trusts. The protocol must specify which key and algorithm apply at each height. It must also define the signed message precisely enough to bind a vote to its chain, height, round, and block. A valid signature on yesterday’s checkpoint remains a statement about yesterday’s checkpoint.

## Exercise

One validator submits both an ML-DSA signature and an SLH-DSA signature on the same checkpoint during a transition. A second validator submits one valid signature. Does the three-vote certificate exist?

**Answer.** Only two distinct validators have voted. A transition policy might require both algorithms to authenticate a particular validator’s vote, or accept either one. In both cases the quorum calculation uses the eligible validator identities and their weights. With four equally weighted validators and a threshold of three, a third eligible identity must sign.

Related reading · [Threshold signatures and FROST](https://github.com/onConsensus/website/wiki/Threshold-Signatures-and-FROST) · [Reconfiguration and joint consensus](https://github.com/onConsensus/website/wiki/Reconfiguration-and-Joint-Consensus)