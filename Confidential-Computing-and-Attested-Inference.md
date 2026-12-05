A transcription team wants a remote service to classify a private audio clip. Before sending the clip, the team wants evidence about which software will receive it. A trusted execution environment (TEE) provides hardware-backed isolation under a particular platform’s assumptions. Remote attestation lets another party appraise claims about that environment. For inference, the team also cares about the model loaded into the environment and where the application will send its output.

## Who makes each decision?

RFC 9334 defines three roles. An **Attester** produces Evidence about its environment. A **Verifier** appraises that Evidence under a policy, using relevant endorsements and reference values, and issues Attestation Results. A **Relying Party** uses those results and its own policy to decide whether to proceed. An endorsement might describe a platform’s capabilities. A reference value might name an approved workload measurement. A recording owner must decide which claims and authorities it accepts. [RFC 9334, §§4 and 8](https://www.rfc-editor.org/rfc/rfc9334.html)

## Worked example — release one recording

Suppose the recording owner trusts a particular verifier. Its policy requires fresh evidence for the request, an approved runtime R4, model M7, and an encryption key bound to the appraised workload. The runtime measures loaded weights and enforces that they stay fixed during this session. The owner compares three candidate results. The labels stand for full measurements.

| Candidate | Evidence appraised by the verifier | Owner’s decision |
| --- | --- | --- |
| A | Current challenge, R4, M7, and the session public key all match. | Release the clip encrypted to that key. |
| B | Current challenge and R4 match. The result contains no measurement or enforced binding for the model. | Keep the clip local until M7 is established. |
| C | R4, M7, and the key match. The verifier appraised evidence for yesterday’s challenge. | Request evidence satisfying today’s freshness policy. |

After A returns a transcript, the owner still has to assess whether it is accurate. The attestation established the facts its policy asked about. The runtime review must also establish which information the measured software can send to later processing stages.

Neural networks can span several devices. In Slalom, Tramèr and Boneh study inference that delegates linear layers to an untrusted accelerator while a TEE performs other work and checks delegated results. Their design makes input privacy and computation integrity explicit at the accelerator boundary. For a proposed service, map every stage that holds plaintext and identify the mechanism protecting each transfer. [Tramèr and Boneh, ICLR 2019](https://arxiv.org/abs/1806.03287)

## Exercise

A valid result names R4 and M7 and binds public key K1. The upload page supplies a different key K2 for sending the clip. Can the owner use the existing result to establish the receiver for this upload?

**Answer.** The available result connects K1 to the appraised workload. The owner needs an authenticated binding connecting the actual upload key to that workload, or a session using K1 as specified. The accuracy of the model’s fingerprint leaves the recipient of a message encrypted to K2 unresolved.

Related reading · [Cryptography and zero knowledge](https://github.com/onConsensus/website/wiki/Cryptography-and-Zero-Knowledge) · [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab)