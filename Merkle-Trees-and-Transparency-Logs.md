A software archive gives every release manifest a permanent position in a public log. A reader wants evidence that release C appears in the archive. A returning reader also wants evidence that the archive preserved everything it listed yesterday. These questions require different proofs, even when both start with the same signed tree head.

## Reading an inclusion proof

A Merkle tree hashes each entry into a leaf and hashes pairs of children into parent nodes. The root commits to the entries and their order under the chosen tree construction. Certificate Transparency version 2 prefixes leaf and internal-node inputs with different bytes so that the two kinds of input are distinguishable. A client needs the log's public key and the rules for encoding entries and building the tree. Authenticating a signed tree head gives it a specific tree size and root against which to check a proof. [RFC 9162, §§2.1 and 4.9–4.12](https://www.rfc-editor.org/rfc/rfc9162.html#section-2.1)

## Worked example — a four-release archive

The archive lists A, B, C and D in that order. Let $a,b,c,d$ be the hashes of their encoded leaves and let $N(l,r)$ be the internal-node hash of an ordered pair. The signed root for four entries is $R_4=N(N(a,b),N(c,d))$. Someone holding the bytes for C requests an inclusion proof for index 2, counting from zero.

| Reader's step | Evidence consumed | Result |
| --- | --- | --- |
| Hash the encoded release C | The exact entry bytes and leaf-prefix rule | Leaf hash $c$ |
| Combine C with its right sibling | The proof supplies $d$ | Subtree $N(c,d)$ |
| Combine with the left subtree | The proof supplies $N(a,b)$ | Candidate root $N(N(a,b),N(c,d))$ |

The reader checks that the candidate matches the authenticated root for size four. The proof supplies two hashes. The reader needs neither the bytes of A, B and D nor an assertion by the archive about their contents. It has established where the encoded C occurs. A separate release signature or approval record would establish who authorized C.

## Checking that the archive grew by appending

Suppose the archive next adds E and F. With the tree shape specified by Certificate Transparency, the root for six entries is $N(R_4,N(e,f))$. In this particular four-to-six extension, the single subtree hash $N(e,f)$ lets a returning reader calculate the new root from the old one. Matching both signed heads proves that the first four entries were retained as a prefix. Other pairs of sizes need different consistency paths. [RFC 9162, §2.1.4](https://www.rfc-editor.org/rfc/rfc9162.html#section-2.1.4)

A log can present internally consistent evidence to one reader while another sees a different history. Auditors who exchange authenticated heads can compare their observations. Two different roots signed by the same log for the same size constitute evidence of incompatible histories, assuming the signatures and encodings are valid. A certificate log's signed promise to include an entry also has its own meaning. To establish inclusion, a monitor can look for the entry and verify its proof against a subsequent head. [Crosby and Wallach, §2](https://static.usenix.org/events/sec09/tech/full_papers/crosby.pdf) · [RFC 9162, §§4.8 and 11.3](https://www.rfc-editor.org/rfc/rfc9162.html#section-11.3)

## Exercise

Two archivists exchange signed heads. One has 40 entries and the other has 44, with different roots. Has someone rewritten the first 40 entries?

**Solution.** Different sizes normally produce different roots as entries are added. Request and verify a consistency proof from 40 to 44 using both authenticated heads. A valid proof establishes prefix preservation. A missing proof leaves the question unresolved. The two different root values alone tell the archivists nothing about whether a particular old entry changed.

Related reading · [Cryptography and zero knowledge](https://github.com/onConsensus/website/wiki/Cryptography-and-Zero-Knowledge) · [Data availability and rollups](https://github.com/onConsensus/website/wiki/Data-Availability-and-Rollups)