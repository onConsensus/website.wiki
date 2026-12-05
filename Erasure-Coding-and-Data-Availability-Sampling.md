A block header fits on a phone. The data behind it might take much longer to download. A phone can ask for a few randomly chosen pieces and check each against the header. How much should three successful replies change its confidence that someone can recover the whole block?

## How redundant shares change the question

A Reed–Solomon code can encode eight data symbols as twelve shares at distinct positions. Think of the eight symbols as the coefficients of a polynomial of degree at most seven over a suitably large finite field. Each share gives the polynomial’s value at one position. Any eight distinct, correct position-value pairs determine that polynomial and recover the eight original symbols. Seven pairs leave multiple possibilities. This is a teaching configuration. The reconstruction threshold follows from the code’s parameters. [Reed and Solomon, *Polynomial Codes Over Certain Finite Fields*](https://doi.org/10.1137/0108018)

Suppose the header commits to the twelve encoded shares. A proof for position 6 lets the phone check that the reply matches that position under the commitment. There is a further question about how the producer encoded the data. A Merkle tree can commit to twelve arbitrary values. A design relying on the eight-share recovery threshold must also establish that the values form a valid codeword. Al-Bassam, Sonnino and Buterin address incorrect encoding in their two-dimensional scheme using fraud proofs. [*Fraud and Data Availability Proofs*, §§5.3–5.6](https://arxiv.org/abs/1809.09044v5)

## Worked example — three draws from twelve

Assume a valid encoding. Exactly five of the twelve positions are inaccessible to everyone for the duration of the experiment. The other seven always answer in time. The phone draws three distinct positions uniformly at random, independently of which positions are inaccessible.

| Event | Conditional chance |
| --- | --- |
| The first position answers | 7/12 |
| The second answers, given that the first answered | 6/11 |
| The third answers, given that the first two answered | 5/10 |

Multiplying gives **7/44**, about 15.9%, for three successful replies even though there are too few accessible shares to reconstruct. The chance of encountering at least one missing share is **37/44**, about 84.1%. These are probabilities of observations *given this particular unavailable block*. To infer the probability that a block is unavailable after seeing three replies, the phone would also need assumptions about how frequently unavailable blocks occur and how other cases behave.

A network timeout can also mean that a reachable share was slow. Conversely, selectively answering particular clients breaks the fixed-set assumption in the calculation. The research protocol therefore considers what many clients sample, how verified shares are rebroadcast, and whether an honest full node can collect enough of them. Reconstruction during that sampling window and archival access a year later are separate service promises. [Al-Bassam, Sonnino and Buterin, §§5.6–6](https://arxiv.org/abs/1809.09044v5)

## Exercise

An auditor receives valid responses for positions 2, 2 and 9. A second auditor reports that exactly four of the twelve positions are unavailable. What does each observation tell you?

**Answer.** The first auditor has evidence about two distinct positions. Requesting 2 again adds no position toward the eight needed for decoding. In the second auditor’s scenario, eight positions remain available. A node that can identify and collect all eight correct shares can reconstruct the data even though a random request may time out.

Related reading · [Data availability and rollups](https://github.com/onConsensus/website/wiki/Data-Availability-and-Rollups) · [Cryptography and zero knowledge](https://github.com/onConsensus/website/wiki/Cryptography-and-Zero-Knowledge)