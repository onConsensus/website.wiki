A validator committee can attach one BLS aggregate signature to a checkpoint while retaining a record of which validators signed it. Aggregation combines signatures made with independently held keys into one group element. Verification still needs the relevant public keys and messages. The original aggregate-signature construction therefore reduces signature material without making the signer list or signed statements disappear. See [Boneh, Gentry, Lynn, and Shacham, EUROCRYPT 2003](https://crypto.stanford.edu/~dabo/pubs/papers/aggreg.pdf).

## Choose the signature scheme first

This guide assumes a fixed, authenticated membership list, secure key generation, validated curve points, and one explicitly selected BLS ciphersuite. The [BLS Signatures Internet-Draft, revision 07](https://datatracker.ietf.org/doc/html/draft-irtf-cfrg-bls-signature-07#section-3) distinguishes three schemes:

| Scheme | Required treatment of messages and keys |
|---|---|
| Basic | Aggregate verification requires every message to be distinct. |
| Message augmentation | Each signer signs its public key concatenated with the application message. |
| Proof of possession | Each public key must have a successfully verified proof of possession; this enables optimized verification when everyone signs the same message. |

These choices address the risk of accepting maliciously related public keys. Checking that a key is a valid curve point does not establish possession of its secret key. Use the selected scheme's verification rules consistently. Revision 07 is an Internet-Draft, so implementations should identify the exact revision and ciphersuite they follow.

## Aggregation and threshold signing

Independent validators each own a complete signing key. Their aggregate is checked against their public keys. In a threshold deployment, participants instead hold shares associated with one group signing key. A qualifying subset produces a signature verifiable under the group public key. Share generation, participant identification, and share combination belong to that threshold protocol.

Consequently, counting independent aggregate signers and collecting threshold shares are different operations. A system should state which authorization structure it uses. [Threshold Signatures and FROST](https://github.com/onConsensus/website/wiki/Threshold-Signatures-and-FROST) explains the latter structure using a different signature family.

## Worked example: a weighted checkpoint

Consider an illustrative registry with four validators and a rule requiring strictly more than two thirds of its total voting weight. Assume its consensus protocol permits these validators to vote for the proposed checkpoint and uses the proof-of-possession BLS scheme.

| Validator | Registered weight |
|---|---:|
| A | 4 |
| B | 3 |
| C | 2 |
| D | 1 |

The total is 10, so a certificate needs at least 7 weight. An aggregate from A and B reaches 7; one from A and C reaches only 6. Both aggregates can be cryptographically valid. Only the first meets this example's authorization rule.

Define the signed application record to include the network identifier, membership epoch, vote phase, height, round, and checkpoint digest. Encode it unambiguously. The verifier resolves the signer identifiers against that epoch's membership, rejects duplicate identifiers, verifies the signature, and counts each eligible validator's weight once. A signer bitmap must be bound to the aggregate through verification against exactly the selected keys.

Fault tolerance additionally requires the protocol's bound on Byzantine voting weight. This example also needs its rules about conflicting votes, locks, and finality. The weight calculation alone does not prove those rules were followed. Preserve enough evidence to explain which checkpoint and membership a certificate authorizes.

## Exercise

A certificate lists A, C, and C again. Its sender claims weight 8. Another certificate lists B, C, and D. Which meets the example's threshold?

**Answer.** Neither. The first has a duplicate signer identifier and must be rejected as malformed; A and C have only 6 distinct weight. The second also has weight 6. Repeating a signature or identifier creates no additional voting authority.

Related reading · [HotStuff and Quorum Certificates](https://github.com/onConsensus/website/wiki/HotStuff-and-Quorum-Certificates) · [Distributed Key Generation](https://github.com/onConsensus/website/wiki/Distributed-Key-Generation) · [Fault Models and Quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums)
