Two teams can deploy identical neural network weights and still give the same sentence different classifications. Their tokenizers may assign different numbers to the same words, or their label files may interpret the output numbers differently. A content-addressed model bundle gives reviewers one identifier for the exact collection of files they approved. It also gives an operator a way to check each file after downloading it from a mirror.

## What belongs in the manifest?

A manifest describes the files and their roles. The Open Container Initiative's content descriptor supplies a useful pattern. It identifies an object by its media type, byte length and cryptographic digest. A model registry can use such descriptors inside its own manifest and define how each role maps to a file. Hash the exact serialized manifest bytes to obtain the bundle identifier. Reformatting an otherwise equivalent JSON document can change that identifier. [OCI Content Descriptors](https://github.com/opencontainers/image-spec/blob/main/descriptor.md)

| Bundle component | What to record |
| --- | --- |
| Graph and weights | Exact graph file, required external tensor files and their expected paths |
| Input processing | Tokenizer vocabulary and rules, normalization settings and maximum input length |
| Output interpretation | Label order, score thresholds and any postprocessing configuration |
| Execution dependencies | An immutable runtime image reference for the intended platform, plus any required operator libraries outside that image |

Follow references inside the components. ONNX can store tensor values outside the main graph file. Its external data record identifies a relative file location and can select a byte range with an offset and length. A bundle can cover that file with its own descriptor, preserve the expected relative path and check that the range fits. If the file is missing, report the affected graph as incomplete. [ONNX External Data](https://onnx.ai/onnx/repo-docs/ExternalData.html)

## Worked example

A hypothetical registry publishes a classifier that routes governance proposals to volunteer reviewers. On Monday the council approves the bundle currently labeled `reviewer-3`. Its manifest lists the graph, an external weights file, a tokenizer, a label map and a platform-specific runtime image. The council records the full manifest digest in its approval. On Thursday the publisher changes the tokenizer's handling of hyphens and moves the label to a new manifest. The graph and weights still match Monday's files.

A node joining on Friday reads the digest from the approved registry decision, retrieves the corresponding manifest and checks its digest before using it. For each component, it checks the declared byte length and recomputes the digest over the received bytes. It resolves the runtime by digest as well. The Thursday tokenizer fails Monday's component check even if a mirror gives the replacement the original filename. The node can fetch the approved object elsewhere and retry. A digest identifies missing data, but recovering it requires a retained copy.

The council's signature and voting rules establish who approved Monday's digest. Training provenance explains how its weights were produced. Evaluation records can show whether the bundle performed acceptably on a stated dataset and hardware. Each claim needs its own evidence. In particular, a change in hardware or execution settings can affect numerical results even when every published file matches.

## Exercise

A team swaps the two labels in the output map. The weights and runtime still match, and the model returns exactly the same two scores for a fixture. What should the registry record before reviewers use the revised output?

**Answer.** The new label-map bytes require a new descriptor digest and a new manifest digest. Record approval against that revision according to the registry's rules. Repeat the fixture check through the label lookup and compare the final category with the expected one. Comparing only the raw scores would miss the change that proposal reviewers actually see.

## Related pages

- [Consensus for Model Registries](https://github.com/onConsensus/website/wiki/Consensus-for-Model-Registries)
- [Model Provenance and Supply Chain Integrity](https://github.com/onConsensus/website/wiki/Model-Provenance-and-Supply-Chain-Integrity)