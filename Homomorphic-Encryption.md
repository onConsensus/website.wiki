An archive pays a contractor to total its scanning workload. The archive wants the contractor to process encrypted counts, and it wants to decrypt only the finished report. Homomorphic encryption lets an evaluator apply supported operations to ciphertexts so that decrypting the result yields the corresponding computation on the underlying values. The useful first question is which operations the report actually needs.

## Worked example — a weighted workload

The archive counts one point for a standard scan, two for an oversized scan, and three for a fragile scan. Separate desks report the numbers of items in these three categories under the same archive public key. The weights and categories are public. Only the archive holds the decryption key.

| Category | Count hidden from the contractor | Public weight | Contribution |
| --- | ---: | ---: | ---: |
| Standard | 12 | 1 | 12 |
| Oversized | 7 | 2 | 14 |
| Fragile | 4 | 3 | 12 |

With Paillier encryption, multiplying ciphertexts represents addition of their plaintexts modulo the public modulus. Raising a ciphertext to a public integer power represents multiplication of its plaintext by that integer. Write $C_s$, $C_o$, and $C_f$ for the three ciphertexts in the table. The contractor computes $C_s C_o^2 C_f^3$ in the ciphertext group. The archive decrypts **38**. Fresh encryption randomness means an independent encryption of 38 can have different ciphertext bytes and still decrypt to the same value. [Paillier, *Public-Key Cryptosystems Based on Composite Degree Residuosity Classes*](https://www.cs.tau.ac.il/~fiat/crypt07/papers/Pai99pai.pdf)

Each desk is allowed to submit at most 100 items. That makes the largest intended score $100+200+300=600$. The encoding must represent the full interval without modular wraparound. This bound comes from the report definition. The encryption operation alone cannot establish that a desk entered a genuine count in that range or that the contractor used all three reports. Evidence of the submitted inputs and the work performed would be separate parts of the service design.

## When a public weight becomes a secret

Suppose the archive encrypts the number of minutes per fragile scan as well. Multiplying an encrypted count by an encrypted duration now calls for a product of two hidden values. Paillier's public-scalar operation cannot perform that calculation by itself. A fully homomorphic scheme permits evaluation of general circuits on ciphertexts. In Gentry's construction, bootstrapping uses homomorphic evaluation of decryption to refresh a ciphertext so computation can continue. For a concrete report it matters which circuit is being evaluated, its depth, the parameter choices, and the cost on the intended machines. [Gentry, *Fully Homomorphic Encryption Using Ideal Lattices*](https://research.ibm.com/publications/fully-homomorphic-encryption-using-ideal-lattices)

## Exercise

The archive publishes both the total score of 38 and the subtotal of 26 for standard and oversized scans together. A reader knows the three public weights. What can the reader infer?

**Answer.** Fragile scans contributed $38-26=12$ points. At three points per item, that desk reported four items. Every ciphertext could have been processed correctly while the chosen pair of public outputs reveals the count. Deciding whom to give a decryption key and deciding which decrypted reports to publish are separate choices.

Related reading · [Cryptography and zero knowledge](https://github.com/onConsensus/website/wiki/Cryptography-and-Zero-Knowledge) · [SNARKs and STARKs](https://github.com/onConsensus/website/wiki/SNARKs-and-STARKs)