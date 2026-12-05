**A security claim is meaningful only when it names the property, the adversary's capabilities, and the assumptions that bound those capabilities.** “Uses consensus” leaves all three questions open.

**Prerequisites:** [Fault Models and Quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums), [Byzantine Consensus](https://github.com/onConsensus/website/wiki/Byzantine-Consensus), and [Cryptography and Zero Knowledge](https://github.com/onConsensus/website/wiki/Cryptography-and-Zero-Knowledge). This page develops a review method and illustrative scenarios, rather than asserting that any deployment is secure.

## Start with the asset and the guarantee

Write down what an attacker would have to make happen for the system to violate its contract. These example properties require different evidence:

| Property | Example violation to investigate |
| --- | --- |
| Agreement | Two correct clients accept incompatible finalized histories |
| Validity | Correct replicas accept an operation forbidden by application rules |
| Availability | Eligible requests cannot complete after the stated recovery conditions hold |
| Confidentiality | A party learns data it is not permitted to read |
| Inclusion | An eligible transaction is persistently excluded despite a stated inclusion guarantee |
| Recovery authenticity | A returning node accepts an unauthorized starting state |

The PBFT paper explicitly separates its replication guarantees from access control and confidentiality. Consistently executing an authorized client's damaging write is compatible with agreement, and a faulty replica may disclose the state it holds. [Castro and Liskov, 1999, section 3](https://static.usenix.org/publications/library/proceedings/osdi99/full_papers/castro/castro_html/node3.html).

For a document service, therefore, “all replicas agree the document was deleted” is insufficient. The application must define who can delete it, which approvals are required, and what recovery promise applies. Those are additional specifications to evaluate.

## Specify capabilities before counting faults

A useful threat model answers these questions:

- Can the adversary stop a process, corrupt its memory, erase its disk, or use its signing keys?
- Can it delay selected links, isolate a node, or prevent a majority from communicating indefinitely?
- Is its budget measured in replicas, voting weight, computational resources, or independent operators?
- Is the faulty set fixed, or can compromise move between members over time?
- Which recovery procedures, administrators, software distributions, and checkpoint sources are trusted?

PBFT's model allows coordinated arbitrary behavior by faulty replicas, subject to its cryptographic assumptions; its fault bound and progress assumptions remain essential. The paper also discusses independent failure assumptions and implementation diversity. [Castro and Liskov, 1999, sections 2–3](https://static.usenix.org/publications/library/proceedings/osdi99/full_papers/castro/castro_html/node2.html).

A crash-tolerant protocol needs a different review when a supposedly correct member's credentials and process are compromised. The attacker may send authenticated messages that violate the protocol's rules. Authentication establishes an identity; the fault model determines what behavior must be tolerated from that identity.

## Worked example: seven validators, three keys

Consider a hypothetical seven-member BFT service configured for at most two Byzantine replicas, using five-member decision certificates and the required protocol voting rules. A reviewer counts seven virtual machines and concludes that there are seven independent security boundaries.

Now map control instead of addresses:

| Members | Administrative control | Consequence of compromise |
| --- | --- | --- |
| A, B, C | One deployment account can replace software and access all three keys | One account compromise can create three faulty replicas |
| D, E | Separate operators and key custody | Analyze each boundary independently |
| F, G | Separate operators, shared network provider | Examine correlated loss of connectivity |

Three compromised replicas exceed this example's two-fault assumption. That observation invalidates the original guarantee for that scenario; it does not, by itself, demonstrate a particular successful attack.

If A, B, and C merely stop responding, the four remaining members cannot produce a five-member certificate. Stopping in this situation may preserve safety. Calling it an agreement failure would misclassify the symptom.

The useful review output is a control map, a revised fault assumption, and a recovery plan. Adding more process names under the same compromised account would not repair the assumed independence.

## Identity, transport, and resource budgets

Douceur's Sybil analysis explains why many apparent identities need not represent many independent entities. A public key is an identity handle, not proof that its owner controls only one handle. An admission or resource-allocation rule must explain how voting influence is bounded. [Douceur, *The Sybil Attack* (2002)](https://www.microsoft.com/en-us/research/wp-content/uploads/2002/01/IPTPS2002.pdf).

For permissionless protocols, inspect the unit that actually affects selection or voting: mining power, eligible stake, or another specified resource. The number of network connections or registered names is not a substitute for that model. Continue with [Proof of Work](https://github.com/onConsensus/website/wiki/Proof-of-Work) and [Proof of Stake and Finality](https://github.com/onConsensus/website/wiki/Proof-of-Stake-and-Finality).

Transport protection has a separate role. etcd documents distinct TLS configuration for client traffic and peer traffic, including certificate-based authentication. [etcd v3.6 transport security](https://etcd.io/docs/v3.6/op-guide/security/). In a deployment review, inspect both paths and the authority that can issue credentials. Encrypted communication still carries whatever messages a compromised endpoint chooses to send.

## Network views, incentives, and historical state

Three research examples reveal assumptions that a quorum formula alone omits:

**Eclipse attacks:** Heilman and colleagues studied an attacker monopolizing a Bitcoin node's peer connections, thereby controlling its view of the network. Their experiments concern the historical implementation described in the 2015 paper, including Bitcoin Core 0.9.3. Use the paper to understand the threat; assess current software separately. [Original paper](https://www.usenix.org/system/files/conference/usenixsecurity15/sec15-paper-heilman.pdf).

**Strategic participation:** Eyal and Sirer's selfish-mining analysis shows that prescribed behavior need not maximize a miner's relative revenue under their model. Its thresholds depend on the model's mining and propagation assumptions. Incentive compatibility is therefore a separate question from a protocol's agreement theorem. [Original paper, 2014](https://www.cs.cornell.edu/~ie53/publications/btcProcFC.pdf).

**Returning nodes:** Ethereum's weak-subjectivity documentation explains why a new or long-offline node needs a recent trusted checkpoint to distinguish the intended history. The source of that checkpoint belongs in the recovery trust model. [Ethereum documentation](https://ethereum.org/developers/docs/consensus-mechanisms/pos/weak-subjectivity/), reviewed 3 December 2026.

## Apply the model to an AI deployment

An ML release may involve several different authorities. Training workers submit updates, a registry orders promotions, an evaluator signs test results, and a serving process loads an artifact. Trace a promotion in [Consensus for model registries](https://github.com/onConsensus/website/wiki/Consensus-for-Model-Registries) and match its approved digest to the evidence in [Model provenance and supply-chain integrity](https://github.com/onConsensus/website/wiki/Model-Provenance-and-Supply-Chain-Integrity). Use [Byzantine-robust learning](https://github.com/onConsensus/website/wiki/Byzantine-Robust-Learning) to examine what the gradient aggregation rule assumes about faults and variability in honest workers’ data.

For a service that reads protected records or can take an external action, follow one request in [Threat modeling an AI service](https://github.com/onConsensus/website/wiki/Threat-Modeling-an-AI-Service). Identify the identity and policy at each boundary. [Confidential computing and attested inference](https://github.com/onConsensus/website/wiki/Confidential-Computing-and-Attested-Inference) and [Retrieval-augmented generation and access control](https://github.com/onConsensus/website/wiki/Retrieval-Augmented-Generation-and-Access-Control) give examples of two decisions with different evidence — whether to release a private input to a workload, and whether an editor may read a source document.

## Check your understanding

**Does a valid signature prove that a message follows the protocol?** It authenticates the signer under the cryptographic assumptions; the protocol must still validate the message and its context.

**Does exceeding the advertised fault bound prove an attack succeeded?** No. It means the associated guarantee cannot be invoked for that execution.

**Can a safe system be unavailable?** Yes. Progress has its own assumptions, and some failures leave insufficient participants to continue safely.

Apply this review to the [Protocol Design Worksheet](https://github.com/onConsensus/website/wiki/Protocol-Design-Worksheet) and compare implementation evidence in [Formal Verification and Model Checking](https://github.com/onConsensus/website/wiki/Formal-Verification-and-Model-Checking).

## Primary sources

- [Castro and Liskov — *Practical Byzantine Fault Tolerance* (1999)](https://www.usenix.org/conference/osdi-99/presentation/practical-byzantine-fault-tolerance)
- [Douceur — *The Sybil Attack* (2002)](https://www.microsoft.com/en-us/research/wp-content/uploads/2002/01/IPTPS2002.pdf)
- [Heilman, Kendler, Zohar, and Goldberg — *Eclipse Attacks on Bitcoin's Peer-to-Peer Network* (2015)](https://www.usenix.org/conference/usenixsecurity15/technical-sessions/presentation/heilman)
- [Eyal and Sirer — *Majority Is Not Enough: Bitcoin Mining Is Vulnerable* (2014)](https://www.cs.cornell.edu/~ie53/publications/btcProcFC.pdf)
- [etcd v3.6 — Transport security model](https://etcd.io/docs/v3.6/op-guide/security/)
- [Ethereum — Weak subjectivity](https://ethereum.org/developers/docs/consensus-mechanisms/pos/weak-subjectivity/)
