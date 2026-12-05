An image archive pays a vendor to flag scans that need manual inspection. The vendor wants to keep its model weights private. The archive wants evidence that the reported flag came from the model version it approved. A zero-knowledge proof can establish this computational claim while concealing the weights, provided the statement identifies the approved model and defines the calculation precisely. zkCNN studies such proofs for convolutional neural-network predictions and accuracy. [Liu, Xie and Zhang, *zkCNN*](https://eprint.iacr.org/2021/673)

## Define what the verifier accepts

The archive publishes an authenticated commitment to the approved encoded model. Its verifier knows the model architecture, how integer features are represented, the allowed ranges, and the rule for setting the flag. In this example, the features and final flag are public. The prover supplies the private weights and the opening of the commitment as part of its witness. The proof checks both the opening and the inference rules. If the feature extractor is outside the proven computation, the archive also needs a way to connect the public features to the actual scan.

## Worked example — prove a threshold decision

For a teaching model, the hidden weights are $w_1=2$, $w_2=-3$ and bias $b=1$. The input features are 5 and 2. The model computes $s=w_1x_1+w_2x_2+b$, then flags a scan when $s\ge4$. The weights below are shown so readers can check the calculation on paper. A deployed verifier could receive only the commitment, the features, the flag and the proof.

| Check inside the statement | Result for this example |
| --- | --- |
| The committed parameters open to the witness values. | The prover must use the approved weights and bias. |
| Evaluate the encoded model on the public features. | $2(5)-3(2)+1=5$. |
| Apply the signed-integer comparison against 4. | The public flag is 1. |

Many proof systems perform arithmetic in a finite field. Interpreting values as signed integers, checking their ranges, and defining the rounding of real-valued weights make the statement unambiguous. A model with a different quantization rule can return another flag near the threshold even when both implementations run correctly.

## From a prediction to an evaluation

To attest to accuracy, the statement must also identify the evaluation dataset, labels, metric and model. For 20 predefined labeled scans, 17 correct predictions give **85% accuracy on that set**. An approval process still needs evidence about the origin of the labels and whether those scans represent the archive’s future work. Research on verifiable evaluations shows how a prover can bind fixed private model weights to a metric on specified public inputs. [South et al., *Verifiable evaluations of machine learning models using zkSNARKs*](https://arxiv.org/abs/2402.02675)

## Exercise

A verifier checks the arithmetic and the flag but lets the prover choose new private weights on every request. Can it certify that the approved model produced the flag?

**Answer.** Any model satisfying the remaining constraints could serve as the witness. Even zero weights and a bias of 5 give a flag of 1 here. The verifier needs a checked link to the previously approved model commitment.

Related reading · [SNARKs and STARKs](https://github.com/onConsensus/website/wiki/SNARKs-and-STARKs) · [Polynomial commitments and KZG](https://github.com/onConsensus/website/wiki/Polynomial-Commitments-and-KZG) · [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab)