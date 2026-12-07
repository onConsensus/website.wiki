A validator operator returns from a week offline. Two mirrors offer different packages, and both packages appeared in signed releases. Which one can the updater accept? The Update Framework (TUF) lets a client check who authorized a file, which repository state it belongs to, and how long the client may rely on that state. The decision starts with a copy of the project's root metadata obtained through a trusted channel, for example with the original installation.

## Who can say what

| Role | Question its signed metadata answers |
| --- | --- |
| Root | Which public keys may sign for each top-level role, and how many distinct keys must sign? |
| Targets | Which files may the client fetch? Targets metadata gives their lengths and hashes. It can also delegate authority over a set of target paths. |
| Snapshot | Which versions of the targets metadata, including delegated roles, belong together? |
| Timestamp | Which snapshot version should a client look for during this refresh, and when does this timestamp expire? |

Consider a project that delegates its documentation and its validator binaries to different teams. A documentation signer can authorize a changed manual within the delegated scope. The client traces authority for a validator download through the role responsible for the binary's path. The project can refresh timestamps frequently without giving the timestamp service permission to change the hash of a validator binary.

## A client follows one release

Suppose a client starts a refresh at noon UTC on 7 December. It loads trusted root version 8, checks for subsequent root versions, and finds none. Timestamp version 104, valid until 9 December, identifies snapshot version 51. Snapshot 51 identifies targets metadata version 16. The targets entry for the requested binary specifies a length of 40,960 bytes and a SHA-256 digest.

A mirror returns snapshot 50. Its signature is genuine, but its version fails the check against timestamp 104. The client stops this update. On a later attempt it obtains snapshot 51, verifies the metadata chain and receives 40,960 bytes. A matching byte count alone leaves open the possibility of receiving a different file of equal size. The digest must match as well. The updater can then hand those bytes to the application, whose activation policy decides when the validator runs them.

## Rotation, revocation and time

Suppose root 8 authorizes keys A, B and C with a threshold of two. Root 9 replaces C with D and retains the threshold. Signatures from A and B on root 9 satisfy both the old and new policies. A signature from C alone satisfies neither. The client advances through consecutive root versions. After adopting root 9, it no longer counts C toward the root threshold. A separate change to a delegated targets key belongs in the metadata of the role that granted that delegation. An offline client learns either change when it receives and verifies the relevant metadata.

Expiration bounds how long an updater can rely on a stale view, assuming a trustworthy clock. Before a deadline, a still-valid timestamp can keep a client unaware of a newer release. After the deadline, an expired timestamp cannot authorize a fresh update. A failed refresh provides no evidence by itself about whether the cause was withheld metadata, a service outage, or a publisher who missed a renewal.

## Exercise

A new client with a trusted, current root starts a refresh on 10 December. A mirror offers timestamp 104 and the exact binary described above. The timestamp expired on 9 December. Can the client accept the binary through this refresh? What would a matching digest establish?

**Answer.** The refresh fails the timestamp expiration check. Matching the digest would establish that the bytes correspond to the older targets entry. The client still needs fresh, consistent metadata to authorize the download in this update cycle.

## Sources

- Sections 2 and 5 define the roles and the order of client checks, including sequential root rotation. [The Update Framework Specification](https://theupdateframework.github.io/specification/latest/)
- The original design paper explains why a publisher might separate content authorization, timeliness and repository consistency across keys. [Samuel and colleagues, CCS 2010](https://theupdateframework.io/papers/survivable-key-compromise-ccs2010.pdf)

## Related reading

[Build Authorization with in-toto](https://github.com/onConsensus/website/wiki/Build-Authorization-with-in-toto) · [Model Provenance and Supply Chain Integrity](https://github.com/onConsensus/website/wiki/Model-Provenance-and-Supply-Chain-Integrity)