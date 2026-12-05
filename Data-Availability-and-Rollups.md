A system can agree on a hash without giving users the data behind it. It can also verify a computation without making that computation's inputs retrievable. Rollups make these distinctions practical: users need to know who orders transactions, who checks execution, where data is published, and how they can leave.

**Prerequisites:** [Consensus fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals) and [cryptography and zero knowledge](https://github.com/onConsensus/website/wiki/Cryptography-and-Zero-Knowledge). **Learning goals:** separate four guarantees and trace a withdrawal through the assumptions it needs.

## Four questions to ask separately

| Property | The question | A possible failure |
| --- | --- | --- |
| Ordering | Which transactions precede which others? | Conflicting orders or censorship. |
| Validity | Does execution follow the specified rules? | An unauthorized transfer or incorrect state update. |
| Data availability | Can the required data be obtained when needed? | A published commitment with withheld data. |
| Settlement/finality | When may dependent systems rely on the result? | Treating a tentative result as irreversible. |

This table is an analytical checklist. A real design may implement several properties together, but one check should never silently stand in for another. A signature on a data commitment, for example, is not the same observation as retrieving the data.

## How rollups divide the work

Rollups execute transactions outside a base chain and use that chain for settlement and data publication. A **sequencer** orders transactions; a proposer submits state claims; a proving or challenge mechanism checks them. These roles may belong to different actors.

An **optimistic rollup** lets state claims become accepted through a dispute process. Its security argument needs an effective challenger able to reconstruct execution, detect an invalid claim, and get a successful challenge processed before the relevant deadline. The exact permissions and timing are deployment-specific. [Ethereum's optimistic-rollup documentation](https://ethereum.org/developers/docs/scaling/optimistic-rollups/).

A **validity rollup**, often called a ZK-rollup, supplies a cryptographic proof of a permitted state transition. It still publishes the data needed to reconstruct its state. “The proof verifies” and “users can recover their balances” answer different questions. Generating a proof can take time, and settlement still depends on base-chain inclusion and finality. [Ethereum's ZK-rollup documentation](https://ethereum.org/developers/docs/scaling/zk-rollups/).

| Design | Execution assurance | Data location and added assumption |
| --- | --- | --- |
| Optimistic rollup | Disputes/fault proofs under the implemented challenge rules. | Required data on the base chain; effective challenge participation. |
| Validity rollup | Validity proof checked by the settlement contract. | Required reconstruction data on the base chain; correct verifier and proof system. |
| Validium | Validity proof checked by the settlement contract. | Data outside the base chain; additional availability assumptions. |

In a validium, a data committee or another external mechanism may attest that data is available. If the needed state data is withheld, users can lose their ability to construct withdrawal proofs even without an invalid state transition. [Ethereum's validium documentation](https://ethereum.org/developers/docs/scaling/validium/).

## Data availability sampling

Downloading every byte is expensive for small clients. Data availability sampling combines encoded data with random requests for portions of it. The aim is evidence that enough data is retrievable to reconstruct the block, under stated networking and adversary assumptions. Erasure coding, commitments, and the behavior of other clients all matter. The foundational paper explicitly analyzes these assumptions. [Al-Bassam, Sonnino, and Buterin, 2018/2019](https://arxiv.org/abs/1809.09044).

For a deliberately simplified probability exercise, suppose a fixed fraction $u$ of chunks is unavailable and each sample is independent and uniformly distributed. The chance of missing all unavailable chunks after $k$ samples is

$$P(\text{miss})=(1-u)^k.$$

With $u=1/2$ and $k=10$, this is $1/1024$. This arithmetic is **not** a deployed security estimate: selective responses, correlated samples, network isolation, and reconstruction thresholds violate or add to the toy assumptions.

Availability at publication also differs from permanent archival storage. EIP-4844 introduced Ethereum blob transactions with commitments accessible to execution while blob contents are handled separately and retained for a limited protocol window. Applications must plan long-term storage separately. Do not reuse the original EIP's capacity constants as today's network limits. [EIP-4844](https://eips.ethereum.org/EIPS/eip-4844).

## Worked example: “Can I withdraw if the operator disappears?”

For a hypothetical rollup, trace a 20-unit withdrawal through these questions:

1. Which settled root contains the balance, and can the user retrieve the data needed for a proof?
2. Can the withdrawal be submitted without the sequencer? Does the escape route have an enforceable deadline?
3. Must a state claim survive a challenge window or receive a validity proof first?
4. Which bridge contract releases the asset, and can upgrade administrators change that contract?
5. What base-chain finality does the receiving application wait for?

These are evaluation questions, not claims that every rollup has the same exit mechanism. A fast sequencer receipt cannot answer them. Inspect the actual contracts, versioned specifications, and operational permissions of the deployment being evaluated.

## Verify a rollup receipt in three steps

1. **Authenticate the header.** Read [Light clients and verification](https://github.com/onConsensus/website/wiki/Light-Clients-and-Verification) and identify the client’s trust anchor. An inclusion path for a particular header still leaves the client to establish why it accepts that header.
2. **Check a particular value.** In [Polynomial commitments and KZG](https://github.com/onConsensus/website/wiki/Polynomial-Commitments-and-KZG), a publisher answers a query about one row. Trace how the verifier connects the row, the opening proof, and the commitment to the intended data.
3. **Ask what data other readers can recover.** [Erasure coding and data availability sampling](https://github.com/onConsensus/website/wiki/Erasure-Coding-and-Data-Availability-Sampling) calculates how often all three sample requests can succeed even when recovery needs more shares than are available. Compare its distinct draws with the independent-sample formula above.

## Check your understanding

- **Can valid data be unavailable?** Yes. A correctly proven transition does not force anyone to serve its underlying state data.
- **Does an availability committee remove trust?** No. It introduces a defined trust assumption about committee behavior.
- **Does one successful sample prove the whole block is available?** No. Sampling provides probabilistic evidence under its model.

## Primary sources

- Al-Bassam, Sonnino, and Buterin: [fraud and availability proofs](https://arxiv.org/abs/1809.09044), 2018/2019.
- Ethereum documentation: [optimistic rollups](https://ethereum.org/developers/docs/scaling/optimistic-rollups/), [validity rollups](https://ethereum.org/developers/docs/scaling/zk-rollups/), and [validium](https://ethereum.org/developers/docs/scaling/validium/); checked 3 December 2026.
- Buterin and coauthors: [EIP-4844](https://eips.ethereum.org/EIPS/eip-4844), created 2022.

**Continue:** [Governance and upgrades](https://github.com/onConsensus/website/wiki/Governance-and-Upgrades) · [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) · [Research library](https://github.com/onConsensus/website/wiki/Research-Library).
