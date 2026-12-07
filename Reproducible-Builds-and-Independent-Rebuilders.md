A validator operator downloads a new client before a protocol upgrade. The release committee approved a source revision, but the operator will run a binary. An independent rebuilder can connect those two facts by compiling the approved source and comparing its own output with the distributed file. The comparison answers a narrow question with practical consequences for the upgrade.

## Define what should match

Specify the source revision, build instructions, relevant environment and expected outputs. A release might promise that anyone following its recipe can recreate the Linux x86-64 archive byte for byte. That promise includes the archive headers as well as the executable inside. Build logs may vary if they fall outside the stated outputs. The Reproducible Builds project defines reproducibility in terms of the artifacts the distributor actually specifies. [Reproducible Builds definition](https://reproducible-builds.org/docs/definition/)

Pin the compiler, dependency versions and target. If locale, file order or build timestamps affect the artifact, make the recipe control them. Record the comparison stage. Bitcoin Core publishes signed checksum lists for a stage before platform code signing and a stage after builders attach the supplied signatures. Someone checking a public release download needs the checksum for its distribution stage. [Bitcoin Core release attestations](https://github.com/bitcoin-core/guix.sigs/blob/main/README.md)

## Choose evidence that adds independence

A mirror can confirm that it received the same binary as the project. A rebuilder makes a different observation by starting from source. If three organizations share a service that supplies the finished executable, collecting three signatures gives little information about compilation. More informative reports identify who controlled each build, which inputs they fetched, what they actually produced and which dependencies all builders trusted in common.

A release record can tie each signed report to the source revision, recipe, target, output filename and full digest. An operator verifies the signer's identity against the project's accepted rebuilder keys and compares the download with the reported digest. The community decides separately who can approve an upgrade and what to do when evidence is missing. Agreement among builders can coexist with a bug in the approved source or in a shared compiler.

## Worked example

A hypothetical validator project requires matching rebuild reports from two separately administered organizations before promoting its Linux archive. A university lab and a node operators' cooperative both compile the release candidate. Their unpacked executables match the publisher's executable. Only the lab reproduces the published archive.

The cooperative compares the archive members and finds that the package step wrote its local build time into a header. That explains how identical executable bytes could yield different downloads. The archive is the promised artifact, so the cooperative records the mismatch. The publisher fixes the recipe, issues a new candidate and retains the old record. Both rebuilders repeat the build against the new revision. Operators can now associate the matching reports with the exact candidate eligible for promotion.

## Exercise

A third organization downloads the university lab's archive, verifies its checksum and signs a report. The cooperative is offline. Under the example policy, may the project promote the candidate? What evidence would change the decision?

**Answer.** The project has one independently executed rebuild and one confirmation that the archive reached another organization intact. Promotion requires a second organization to run the recipe from the specified inputs, identify its target and produce a signed matching result. A third organization can supply that evidence itself if the policy accepts it as a rebuilder. Counting signatures alone would misclassify the work that each signer performed.

## Related pages

- [Model Provenance and Supply Chain Integrity](https://github.com/onConsensus/website/wiki/Model-Provenance-and-Supply-Chain-Integrity)
- [Content Addressed Model Bundles](https://github.com/onConsensus/website/wiki/Content-Addressed-Model-Bundles)