A document archive approved a model for classifying incoming scans. A month later, the release name still reads “catalog-v3,” but the serving bundle contains a different tokenizer. Which model did the archive test? Provenance connects an artifact to the materials and steps that produced it. For a deployed model, the relevant artifacts can include the weights, preprocessing code, tokenizer, runtime configuration, and the evaluation report used to authorize release.

## Connect artifacts to signed records

The in-toto framework lets a project owner define a supply-chain layout with authorized participants and rules for the artifacts passed between steps. A step records its input materials and output products. A verifier checks the authenticated records against the layout, including the relationships the owner required. A hash identifies bytes. A signature associates a statement with a signing key. A verifier also needs a trusted policy that says which keys may make which statements and which artifacts the policy covers. [Torres-Arias and colleagues, USENIX Security 2019](https://www.usenix.org/conference/usenixsecurity19/presentation/torres-arias)

## Worked example — which bundle was evaluated?

The archive records each artifact by its full digest. The short names below stand for distinct digests in the example. Its release policy requires a test of the exact serving bundle, using a named evaluation set and an authorized evaluation job.

| Record | What the authenticated record says |
| --- | --- |
| Package step | Weights W8 and tokenizer K2 produced bundle B6. |
| Evaluation step | Bundle B6 and test set E4 produced report R9. |
| Release approval | The reviewer accepted report R9 to authorize B6. |
| Serving observation | The candidate for deployment has digest B7. It contains W8 and tokenizer K3. |

A verifier can trace B6 from packaging to approval. B7 shares weights with B6, but the changed tokenizer can give the model different inputs for the same document. The existing records leave B7 without the evaluation required by the archive’s policy. The release team can evaluate B7 and obtain an approval that names it, or serve the approved B6 after verifying its digest.

The chain also leaves a scientific question. Was E4 representative of the archive's handwriting, languages, and scan quality? A model card can document intended uses, evaluation conditions and performance across relevant groups. The evaluation record gives the card’s claims an identifiable model and test artifact. Assessing whether those claims support the proposed use requires inspecting the methods and results. [Mitchell and colleagues, *Model Cards for Model Reporting*](https://research.google/pubs/model-cards-for-model-reporting/)

## Exercise

A signed report says “catalog-v3 scored 94%.” The project has reused that name for B6 and B7, and the report gives no bundle digest. Can the archive attach the score to B7?

**Answer.** The signature can authenticate the report’s text while leaving the tested artifact ambiguous. A signed evaluation record that identifies the actual bundle and links it to the report would resolve the ambiguity. If the project cannot recover that evidence, an evaluation of the identified candidate can establish a new result.

## Verify the release a node receives

A release reviewer can trace three distinct records. Use [Build authorization with in-toto](https://github.com/onConsensus/website/wiki/Build-Authorization-with-in-toto) to follow a signed handoff from source to archive. Use [Reproducible builds and independent rebuilders](https://github.com/onConsensus/website/wiki/Reproducible-Builds-and-Independent-Rebuilders) to decide whether another organization actually rebuilt that archive. For a model with external weights, a tokenizer, and a label map, use [Content-addressed model bundles](https://github.com/onConsensus/website/wiki/Content-Addressed-Model-Bundles) to check that every file the node will load belongs to the approved manifest.

Related reading · [Merkle trees and transparency logs](https://github.com/onConsensus/website/wiki/Merkle-Trees-and-Transparency-Logs) · [Threshold signatures and FROST](https://github.com/onConsensus/website/wiki/Threshold-Signatures-and-FROST) · [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab)