Cryptography lets participants check evidence without trusting the person who supplied it. Consensus determines which valid history the system accepts. Understanding this boundary prevents many misleading claims about blockchains and zero-knowledge proofs.

**Prerequisites:** [Consensus fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals). **Learning goals:** distinguish integrity, authentication, commitments, proof validity, privacy, and agreement.

## What each primitive contributes

| Primitive | Question it helps answer | What it does not establish by itself |
| --- | --- | --- |
| Cryptographic hash | Do these bytes match the committed digest? | Who produced them, or whether their contents are true. |
| Digital signature | Was this message authorized by the holder of this signing key? | Whether the key holder is honest or the transaction is valid. |
| Merkle inclusion proof | Is this item included in the tree represented by this root? | Whether this is the canonical root or all other data is available. |
| Commitment | Was a value fixed before it was opened? | Whether the committed value is correct. Hiding depends on the construction. |
| Zero-knowledge proof | Does a specified relation hold without revealing the private witness beyond the statement? | Whether the relation captures the intended real-world claim. |

Hashes map messages to fixed-size digests. Collision resistance makes it computationally difficult to find different inputs with the same digest; it does not mean collisions are mathematically impossible. Digital signatures authenticate signed messages under a public key and protect their integrity. A compromised key can still produce valid signatures. See [NIST's Secure Hash Standard](https://doi.org/10.6028/NIST.FIPS.180-4) and [Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final).

## Merkle proofs: checking one item efficiently

A Merkle tree hashes data into leaves and repeatedly hashes pairs of children. To prove inclusion, supply the leaf, its position, and the sibling hashes on the path to the root. The verifier recomputes that path. For a balanced tree with eight leaves, the path uses three sibling hashes; this is an illustrative count, not a benchmark.

The root must come from a trusted reference, such as a finalized block the verifier has authenticated. A malicious party can build a perfectly consistent tree of false claims. Implementations also need unambiguous encoding and domain separation between leaf and internal-node hashing. [RFC 9162, §2.1](https://www.rfc-editor.org/rfc/rfc9162.html#section-2.1) gives a concrete specification.

## Commitments: fixing a value while hiding it

A commitment has two different goals: **binding** prevents a committer from opening the same commitment to a different value; **hiding** prevents the recipient from learning the value before opening. A bare hash of a small secret may reveal it through guessing.

For example, a Pedersen commitment has the form

$$C = g^m h^r,$$

where the message and randomness are scalars in the appropriate group. Its guarantees depend on group assumptions, uniformly chosen randomness, and nobody knowing the discrete-logarithm relation between the generators. This is a mathematical illustration, not implementation guidance. [Pedersen, CRYPTO '91, §3](https://cgi.di.uoa.gr/~aggelos/crypto/page8/assets/Pedersen-VSS.PDF).

## What “zero knowledge” means

Write the relation as $R(x,w)=1$: $x$ is the public statement and $w$ the private witness. **Completeness** concerns accepting honest proofs of true statements. **Soundness** limits accepting false statements; computationally sound systems are commonly called arguments. **Zero knowledge** formalizes what the verifier can learn beyond the statement, using a simulation definition. These are distinct properties. [Goldwasser, Micali, and Rackoff, 1989](https://doi.org/10.1137/0218012).

Succinctness and privacy are also separate. Groth16 supplies a compact pairing-based zero-knowledge argument with preprocessing; PLONK explores a universal, updatable structured reference string. Neither name describes every proof system. When comparing systems, record setup assumptions, the exact circuit, proving time, verifier work, proof size, and security parameters. [Groth, 2016](https://eprint.iacr.org/2016/260); [Gabizon, Williamson, and Ciobotaru, 2019](https://eprint.iacr.org/2019/953).

## Worked example: a private transfer

Suppose a toy ledger commits to Alice's balance. She wants to transfer 20 units while keeping her remaining balance private. A proof relation might check ownership, a balance range, sufficient funds, conservation of value, and a transition from a public old state root to a public new root.

Now inspect three possible mistakes:

1. **Missing ownership check:** proving sufficient funds would not prove Alice may spend them.
2. **Missing range constraint:** arithmetic in a finite field could behave differently from ordinary nonnegative balances.
3. **Missing transaction identity:** a valid proof could be replayed if the application does not bind it to the correct nonce, chain, and intended action.

These are consequences of the example's specification: a proof establishes the encoded relation, including its omissions. Even a correct proof cannot select between two conflicting spends. Consensus must order them, and state-transition rules must reject the second. Public inputs, timing, and network metadata may still reveal information.

## Match a proof to a question

- **Who approved these bytes?** Trace the creation of a group key in [Distributed key generation](https://github.com/onConsensus/website/wiki/Distributed-Key-Generation) and the actual two-round signing session in [Threshold signatures and FROST](https://github.com/onConsensus/website/wiki/Threshold-Signatures-and-FROST). For individual signatures designed for quantum resistance, compare public-key and certificate sizes in [Post-quantum digital signatures](https://github.com/onConsensus/website/wiki/Digital-Signatures-for-Quantum-Resistance).
- **What does this opening reveal?** Use [Merkle trees and transparency logs](https://github.com/onConsensus/website/wiki/Merkle-Trees-and-Transparency-Logs) to check the position of a manifest in an archive. Then follow [Polynomial commitments and KZG](https://github.com/onConsensus/website/wiki/Polynomial-Commitments-and-KZG) to see how a verifier checks the value of a polynomial at one point.
- **Which business rule was proved?** In [SNARKs and STARKs](https://github.com/onConsensus/website/wiki/SNARKs-and-STARKs), two batches end with the same stock balance. Only one has enough inventory for every intermediate shipment. Write the missing constraint before checking the solution.

## When the inputs belong to different people

A proof can convince a verifier that a private witness satisfies a relation. A collaboration also requires the parties to decide who can perform the computation when they hold different inputs. Work through three examples according to the output the participants need.

| Desired output | Worked guide |
| --- | --- |
| One regional backlog total calculated from private counts held by three cooperatives | [Secure multiparty computation](https://github.com/onConsensus/website/wiki/Secure-Multiparty-Computation) |
| A weighted score computed by a contractor who can operate on encrypted counts | [Homomorphic encryption](https://github.com/onConsensus/website/wiki/Homomorphic-Encryption) |
| Shared editions, their count, or a sum over matching catalog records | [Private set intersection](https://github.com/onConsensus/website/wiki/Private-Set-Intersection) |

For each example, list everything a recipient already knows. Combine that information with the authorized output to determine what else the recipient can infer.

## Check your understanding

- **Does a Merkle proof show that a block is final?** No. It proves inclusion relative to a root; finality requires separate consensus evidence.
- **Does “ZK” guarantee a private application?** No. Public inputs and surrounding application behavior still matter.
- **Can a correct proof certify incorrect software requirements?** It can certify a relation that faithfully implements those incorrect requirements.

## Primary sources

- NIST: [FIPS 180-4](https://doi.org/10.6028/NIST.FIPS.180-4) and [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final).
- Laurie, Messeri, and Stradling: [RFC 9162](https://www.rfc-editor.org/rfc/rfc9162.html), 2021.
- Pedersen: [commitment construction, §3](https://cgi.di.uoa.gr/~aggelos/crypto/page8/assets/Pedersen-VSS.PDF), CRYPTO '91.
- Goldwasser, Micali, and Rackoff: [zero-knowledge foundations](https://doi.org/10.1137/0218012), 1989.
- [Groth16](https://eprint.iacr.org/2016/260), 2016; [PLONK](https://eprint.iacr.org/2019/953), 2019.

**Continue:** [Data availability and rollups](https://github.com/onConsensus/website/wiki/Data-Availability-and-Rollups) · [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) · [Research library](https://github.com/onConsensus/website/wiki/Research-Library).
