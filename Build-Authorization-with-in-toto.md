Two build services deliver a validator archive with the same filename. A release engineer wants to know whether the people who reviewed its source and the services that built it followed the project's release policy. The classic in-toto framework represents that policy in a signed **layout**. Participants return signed **link metadata** for their steps. A verifier can trace the archive it received through those records to the source the reviewers approved.

## What the verifier needs

The project owner names the steps, authorizes public keys for each step, sets signature thresholds and specifies how files should pass between steps. A person or service authorized to perform a step is called a **functionary**. The verifier starts with a project owner public key acquired through a trusted channel, verifies the layout signature and checks the layout's expiration. A key supplied by an unfamiliar archive cannot establish who owns the project.

A step's link records its **materials**, the files it took as inputs, and its **products**, the files it left as outputs, using paths and digests. A signature connects a report to an authorized key. Artifact rules determine whether one report describes the same bytes as another. A layout can also prescribe an **inspection** that the verifier performs locally, such as checking the downloaded archive against a recorded build product.

## Trace an archive to reviewed source

Imagine a small release with a source bundle and a reproducible archive. The layout requires two of three named reviewers to perform the review step and one named builder to build it. In this trace, S and P stand for full digests. The layout requires the named files to exist and checks the relationships shown below.

| Record | Materials | Products | Required relationship |
| --- | --- | --- | --- |
| Review, signed separately by Ada and Bo | `source.tar` at S | `source.tar` at S | Reviewers inspect the same bytes and leave them untouched. |
| Build, signed by the builder | `source.tar` at S | `validator.tar` at P | The build material matches the review product. |
| Local inspection | Downloaded `validator.tar` at P | None needed | The downloaded file matches the build product. |

Two copies of Ada's report count as one reviewer's evidence. Ada and Bo can satisfy the threshold when both are authorized and their reported materials and products agree. Suppose they do agree, but the builder records source digest T. The builder's genuine signature identifies who reported T. The layout rejects that handoff because it required the builder's source to match S.

Rule order matters here. A classic layout can first use `REQUIRE` to establish that the specific source file is present, then `MATCH` to associate it with the review product, and finally `DISALLOW *` to reject unaccounted-for materials. A mismatching file survives the match and reaches the rejection rule. If the required file were missing altogether, the presence rule would catch that case. These checks answer different questions.

Passing the trace establishes evidence about the declared build process. Reviewers could still approve a faulty consensus rule, and an authorized builder could report inaccurately. A release review can evaluate protocol behavior separately, for example by checking whether two validator implementations accept the same block at an upgrade boundary. Those test results only become part of this verification policy if the owner specifies the evidence the verifier must check.

## Exercise

Ada and Bo agree on S. The builder records S as input and P as output. The downloaded archive has digest Q. All signatures are valid. Which check fails, and would adding the third reviewer's signature change the result?

**Answer.** The local inspection cannot match Q to build product P. Another reviewer could strengthen the evidence about S. Their signature would leave the mismatch between the delivered archive and the recorded build output unresolved.

## Sources

- Sections 4 and 5 define the classic layout, step thresholds, artifact-rule processing and verification workflow. [in-toto specification](https://github.com/in-toto/specification/blob/master/in-toto-spec.md)
- The original paper develops the threat model and evaluates which supply-chain compromises a specified policy can detect. [Torres-Arias and colleagues, USENIX Security 2019](https://www.usenix.org/conference/usenixsecurity19/presentation/torres-arias)

## Related reading

[Secure Software Updates with TUF](https://github.com/onConsensus/website/wiki/Secure-Software-Updates-with-TUF) · [Model Provenance and Supply Chain Integrity](https://github.com/onConsensus/website/wiki/Model-Provenance-and-Supply-Chain-Integrity)