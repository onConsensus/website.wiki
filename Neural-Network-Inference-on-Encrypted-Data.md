An archive uses a hosted neural network to score scans for a second quality check. It wants to keep the scan features and resulting scores private from the hosting service. Homomorphic encryption lets the service evaluate supported arithmetic on encrypted features and return an encrypted score. Here the archive holds the secret key, and the service has the model weights and the evaluation material it needs. The archive can decrypt the returned score and decide whether to send the scan for review. [Gilad-Bachrach et al., *CryptoNets*](https://proceedings.mlr.press/v48/gilad-bachrach16.html)

## Worked example — follow one hidden activation

Suppose a small model takes two integer features, $x$ and $y$. Its hidden unit computes $z=2x-y+1$, then applies the square activation $h=z^2$. The output layer calculates $s=3h-1$. For a scan with $x=3$ and $y=5$, the archive can work through a reference calculation before trying encrypted inference.

| Stage | Plaintext reference | Operation on the hosted service |
| --- | --- | --- |
| Weighted input and bias | $2(3)-5+1=2$ | Scale and combine encrypted features with public constants. |
| Hidden activation | $2^2=4$ | Multiply the encrypted intermediate by itself. |
| Score | $3(4)-1=11$ | Apply a public weight and bias to the encrypted activation. |

Given an appropriate encryption scheme, parameters and encoding, the archive decrypts **11**. The service can evaluate this particular circuit without inspecting the sign of the hidden activation. A common neural-network activation, ReLU, computes the greater of zero and its input. Substituting a square changes the function and can change which scans enter review. The model designer should evaluate the deployed activation and encoding on representative examples.

## Measuring the cost of the deployed circuit

The square is the only ciphertext-by-ciphertext multiplication along this path. A second consecutive square would deepen that path and change the score. In a larger model, the placement of such operations and the layout of features in ciphertexts influence cost. Packing multiple inputs into one evaluation can improve throughput while one scan still waits for a batch to form. CHET studies compiler choices including tensor layout, cryptographic parameters and scaling for encrypted neural networks. [Dathathri et al., *CHET*](https://roshandathathri.github.io/publication/2019-pldi)

An evaluation should report agreement with a plaintext implementation of the deployed circuit, accuracy against the intended task, individual request latency, batch size and throughput. The archive also needs a separate basis for trusting a result if the service might return an arbitrary ciphertext. Confidential evaluation alone gives the service no receipt proving which model it ran.

## Exercise

Another scan has $x=1$ and $y=5$. What does the square model return? What would the same weights yield with ReLU?

**Answer.** The hidden input is −2. Squaring yields 4 and a score of 11. ReLU yields 0 and a score of −1. A service can compute the encrypted square model exactly and still disagree with the ReLU model on the review decision.

Related reading · [Homomorphic encryption](https://github.com/onConsensus/website/wiki/Homomorphic-Encryption) · [SNARKs and STARKs](https://github.com/onConsensus/website/wiki/SNARKs-and-STARKs) · [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab)