A team has two inference services for the same classifier. One uses the original floating-point network. The other uses a fixed-point network that can run with encrypted inputs. A single comparison could mix up three changes: the arithmetic representation, the protected execution, and variation in model training. A research result is easier to interpret when the experiment measures each one separately.

## Define the comparison before collecting results

Use three conditions. **A** runs the original model in plaintext. **B** runs the fixed-point model in plaintext. **C** runs the same fixed-point model under the selected encryption protocol. Freeze the test examples, preprocessing, output decoding, and decision threshold. Identify the code and weights for each variant. Evaluate all three on the same held-out cases, keeping related examples such as events from one incident together when splitting the data. Document who may decrypt predictions and the adversary assumptions underlying the privacy claim. [Pineau and colleagues, *Improving Reproducibility in Machine Learning Research*](https://www.jmlr.org/papers/v22/20-303.html)

## Worked example — follow the disagreements

The following observations are invented for the exercise. A team evaluates 1,000 labeled cases using a binary classifier and an exact fixed-point encrypted circuit. It compares each prediction with its paired counterpart on the same case.

| Observation | Count |
| --- | ---: |
| Cases where A and B both classify correctly | 902 |
| Cases where only A is correct | 18 |
| Cases where only B is correct | 8 |
| Cases where neither is correct | 72 |

A gets 920 cases right and B gets 910. The score falls by one percentage point, but **26 individual decisions change**. Inspecting these cases by class can reveal whether the lost detections would carry a disproportionate cost. Now suppose every decoded output of C exactly matches B at the agreed numerical precision on all 1,000 cases. That provides empirical evidence that this protected implementation preserved B’s outputs on this test. The measured accuracy difference between A and C already appeared in the representation change.

## Measure the cost that the user experiences

Time key generation separately from steady-state inference. Specify whether the latency includes request encoding, encryption, transfer, evaluation, and decryption. Record hardware, batch size, warm-up, and the number of observations behind a percentile. A batch that finishes more cases per second may still make the first caller wait longer. If retraining is part of the claim, pair training conditions where feasible and report variability across independent runs. Repeated queries on one trained model answer a different question. [Bouthillier and colleagues, *Accounting for Variance in Machine Learning Benchmarks*](https://proceedings.mlsys.org/paper/2021/hash/0184b0cd3cfb185989f858a1d9f5c1eb-Abstract.html)

For the research record, preserve split rules, the model and circuit identifiers, parameter versions, raw paired measurements where release is permitted, and the script that builds the table. Mark simulated observations explicitly. A cryptography claim also needs the protocol’s security argument and assumptions. Accuracy and timing measurements address other parts of the system.

## Exercise

C is slower than A and matches B on every tested case. Can the team attribute the entire latency increase between A and C to encryption?

**Answer.** It should measure B’s latency too. Comparing B with C under matched conditions isolates the added cost of the protected execution path for this workload. Comparing A with B captures the cost of changing representation and runtime. Record which stages each timer includes so both comparisons have a clear interpretation.

Related reading · [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) · [Homomorphic encryption](https://github.com/onConsensus/website/wiki/Homomorphic-Encryption) · [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab)