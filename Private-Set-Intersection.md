Two lending libraries are planning a joint preservation project. They want to learn which editions appear in both catalogs while keeping the rest of each collection private. Private set intersection (PSI) computes the shared elements of two sets. The libraries must first decide what counts as the same edition, who receives an answer, and whether the answer contains identifiers, a count, or an aggregate associated with the matches.

## Worked example — editions and copies

Both libraries adopt a common edition identifier. Two copies of the same edition occupy one position in a PSI input. An inventory quantity, when needed, is attached to that edition separately. Here the identifiers are fictional and the holdings are shown so the reader can verify the outputs.

| Edition | North holds the edition | South’s copies |
| --- | --- | ---: |
| A12 | Yes | 0 |
| B04 | Yes | 3 |
| C08 | No | 4 |
| D19 | Yes | 0 |
| E07 | No | 6 |
| F11 | Yes | 2 |

North’s input is {A12, B04, D19, F11}. South’s is {B04, C08, E07, F11}. If North requests the **matching editions**, its authorized output is {B04, F11}. It now knows that South holds those editions and that the other two in North’s catalog have no match in South’s submitted set. South’s own output can be empty in a one-sided protocol. Input sizes can still be observable under the chosen protocol.

If the project requests **intersection cardinality**, the result is 2. A third design could release the pair **(2 matching editions, 5 South copies)**. That is a private intersection-sum with cardinality. Adding South’s quantities makes the answer useful for budgeting shipping crates while leaving the matched identifiers out of the output. Ion and colleagues describe how to compute this kind of aggregate when one party has a value associated with each identifier. [Ion and colleagues, EuroS&P 2020](https://research.google/pubs/private-intersection-sum-protocols-with-applications-to-attributing-aggregate-ad-conversions/)

## How a match can be recognized privately

In a construction by Freedman, Nissim, and Pinkas, the client represents its encoded identifiers as roots of a polynomial. The server receives encrypted coefficients. It can homomorphically evaluate the polynomial on each of its own identifiers. A matching identifier gives zero before masking. The protocol uses that property to make matches recognizable by the client and obscure nonmatching values, under the construction’s encoding and security assumptions. The paper distinguishes parties that follow the prescribed computation from parties that may deviate. The extra checks for the latter case matter when choosing which result to rely on. [Freedman, Nissim, and Pinkas, EUROCRYPT 2004](https://www.pinkas.net/PAPERS/FNP04.pdf)

## Exercise

South uses a local accession number for its copy of F11. It submits that local number in place of the shared edition identifier. The count comes back as 1. Has the cryptographic computation failed?

**Answer.** A count of 1 is correct for the submitted sets if B04 is their only equal identifier. The two libraries intended to compare editions, and one input instead named a particular physical copy. They need an agreed edition mapping before computing the intersection. An authenticated output can faithfully report a result for the wrong comparison.

Related reading · [Cryptography and zero knowledge](https://github.com/onConsensus/website/wiki/Cryptography-and-Zero-Knowledge) · [SNARKs and STARKs](https://github.com/onConsensus/website/wiki/SNARKs-and-STARKs)