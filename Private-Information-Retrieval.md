Private information retrieval (PIR) lets a client retrieve a database item while hiding the requested index from the server under a stated threat model. The database may be public while the query remains sensitive. Examples include consulting a threat-intelligence record or fetching a model component without disclosing which record interested the client.

## Two families of assumptions

Information-theoretic PIR can use replicated databases and servers that do not collude. Each server's view reveals nothing about the chosen index, even with unlimited computation. Chor, Goldreich, Kushilevitz, and Sudan established this model and constructions with sublinear communication [1].

Computational PIR can use one server, relying on cryptographic hardness to hide the request. Angel and colleagues study query compression and amortized processing for this setting [2]. A deployment should state its particular construction, security parameters, database size, and preprocessing costs. A result measured for one request pattern cannot automatically predict a different workload.

## Worked example

Consider two honest, noncolluding servers holding the same four-bit database `d = [1, 0, 1, 1]`. Positions are numbered one through four. A client wants the third bit.

The client samples a uniformly random four-bit vector. Suppose it obtains `r = [1, 1, 0, 1]`. It sends `r` to server A and `r XOR e3 = [1, 1, 1, 1]` to server B, where `e3 = [0, 0, 1, 0]`. Each server returns the XOR of the database bits selected by its query.

| Server | Selected positions | Response |
|---|---|---|
| A | 1, 2, 4 | `1 XOR 0 XOR 1 = 0` |
| B | 1, 2, 3, 4 | `1 XOR 0 XOR 1 XOR 1 = 1` |

The client combines `0 XOR 1 = 1`, recovering the third bit. Every other selected contribution appears twice and cancels. Each individual query is uniformly distributed, independent of the target index. Together, however, the queries reveal `e3`.

This teaching construction uploads two vectors whose lengths grow with the database. It illustrates the privacy argument; it is not the communication-efficient construction established in [1]. Fresh independent randomness is required for each request.

## What the evidence establishes

The calculation establishes correctness when both servers use identical data and follow the response rule. The privacy argument assumes they cannot combine their query views. Different machines controlled by one operator do not establish that independence.

Correct retrieval also needs a defined database version. If server B has changed the fourth bit to zero while A retains the old database, B returns zero. The client incorrectly recovers zero for the unchanged third bit. This failure occurs even if both servers calculate honestly.

For an operational design, specify how clients authenticate a database version and detect invalid answers without revealing their query. PIR's query-privacy guarantee alone does not supply these checks. Nor does it necessarily hide the client's identity, request timing, response length, or application behavior after retrieval.

## Research and cybersecurity practice

Evaluate total upload, download, server computation, client work, and storage. Record update frequency and concurrency because a static benchmark can miss costly refreshes. For threat-intelligence lookups, test whether subsequent network actions expose the record indirectly. These are application-level experiments alongside the cryptographic proof.

## Exercise

The two servers exchange their query vectors from the example. What can they learn?

**Answer.** Their XOR is `[0, 0, 1, 0]`, identifying position three. The noncollusion assumption has failed. Encrypting transport to each server would not prevent the servers from sharing queries after receipt.

## Primary sources

1. Chor, Goldreich, Kushilevitz, and Sudan. [Private Information Retrieval](https://doi.org/10.1145/293347.293350). Journal of the ACM, 1998; preliminary version at FOCS 1995.
2. Angel, Chen, Laine, and Setty. [PIR with Compressed Queries and Amortized Query Processing](https://eprint.iacr.org/2017/1142). IEEE Symposium on Security and Privacy, 2018.

## Related guides

[Homomorphic Encryption](https://github.com/onConsensus/website/wiki/Homomorphic-Encryption) · [Private Set Intersection](https://github.com/onConsensus/website/wiki/Private-Set-Intersection) · [Merkle Trees and Transparency Logs](https://github.com/onConsensus/website/wiki/Merkle-Trees-and-Transparency-Logs)
