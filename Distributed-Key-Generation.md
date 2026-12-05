Three independent archives want a public key for jointly authorizing catalog updates. They could ask a dealer to generate the private key and distribute shares. If the dealer retained a copy, it could sign by itself. With distributed key generation (DKG), the archives generate the key and their shares jointly. A successful run produces one agreed public key and a private share for each qualified participant. Normal signing can then proceed without assembling the private key at any archive. [Gennaro, Jarecki, Krawczyk and Rabin, *Secure Distributed Key Generation for Discrete-Log Based Cryptosystems*](https://research.ibm.com/publications/secure-distributed-key-generation-for-discrete-log-based-cryptosystems)

## How private contributions fit together

To see the arithmetic behind a two-of-three threshold, give the archives distinct identifiers 1, 2 and 3. Each privately chooses a random line over a finite field. Its constant term contributes to the shared secret. It evaluates its line at each recipient's identifier and sends that value privately to the recipient. A recipient adds its incoming values, including its own contribution. Because addition works point by point, each result lies on the same sum of the three lines.

Here is a completed, all-honest example using arithmetic modulo 17. The table reveals every contribution for teaching. In a real ceremony, a recipient sees its own column of private evaluations.

| Contributor's line | Archive 1 | Archive 2 | Archive 3 |
| --- | ---: | ---: | ---: |
| $2+4x$ | 6 | 10 | 14 |
| $6+3x$ | 9 | 12 | 15 |
| $5+2x$ | 7 | 9 | 11 |
| Recipient's sum modulo 17 | 5 | 14 | 6 |

The sum is $13+9x$ modulo 17. The first two recipients can check the threshold arithmetic on paper. Their points $(1,5)$ and $(2,14)$ give a slope of nine and a constant of $5-9=13$ modulo 17. For a discrete-log key with generator $g$, the corresponding public key is $g^{13}$. In a real group, the participants can derive that public key from public group elements encoding the contributions. They keep the scalar constant distributed.

## Why checking a share is only one step

Verifiable secret sharing lets a recipient check that the private value it received matches a dealer's public commitments to polynomial coefficients. For a line with commitments $g^a$ and $g^b$, recipient $i$ checks whether its value $s_i$ satisfies $g^{s_i}=g^a(g^b)^i$. This links each private evaluation to a common public polynomial commitment, provided the recipients saw the same commitments. [Feldman, *A Practical Scheme for Non-interactive Verifiable Secret Sharing*](https://www.cs.umd.edu/users/gasarch/TOPICS/secretsharing/feldmanVSS.pdf)

An actual DKG protocol must also handle missing or inconsistent contributions, establish which contributors qualify, and give honest participants consistent public information. The required distribution of the resulting key matters as well. Gennaro and colleagues distinguish protocols that guarantee uniform key generation under their fault model from constructions that suffice for particular downstream applications under weaker conditions. When evaluating a ceremony, identify the promised distribution, corruption bound, communication model and completion conditions. [Gennaro and colleagues](https://research.ibm.com/publications/secure-distributed-key-generation-for-discrete-log-based-cryptosystems)

## Exercise

Archive 1 omits the last contributor and records $6+9=15$. Archive 2 includes all three and records 14. Each validates every contribution it actually received. Can they publish the full ceremony's public key and proceed as though the run succeeded?

**Solution.** The constant of the line through $(1,15)$ and $(2,14)$ is 16 modulo 17. The full ceremony's constant is 13. Local verification of individual contributions left the archives using different contributor sets. They must follow the protocol's qualification and completion rules before relying on a group key and compatible shares.

Related reading · [Threshold signatures and FROST](https://github.com/onConsensus/website/wiki/Threshold-Signatures-and-FROST) · [Consensus fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals)