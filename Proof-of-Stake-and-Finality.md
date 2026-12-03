Proof of stake uses ownership committed to a protocol as a basis for participation and voting weight. It describes a family of designs. To understand a particular system, identify its leader selection, fork choice, finality rule, penalties, and joining procedure.

**Learn:** the difference between choosing a current head and finalizing history, how stake-weighted quorums work, and why a returning node may need a trusted checkpoint. **Prerequisites:** [Byzantine consensus](https://github.com/onConsensus/website/wiki/Byzantine-Consensus) and [Proof of work](https://github.com/onConsensus/website/wiki/Proof-of-Work).

## 1. A participation mechanism is not the entire protocol

Two protocols can both use stake while relying on different security arguments. Ouroboros Praos, for example, studies an honest-stake-majority chain protocol with adaptive corruption and a semi-synchronous network. Its model should not be replaced with the threshold or finality description of Ethereum. [David et al., Ouroboros Praos](https://eprint.iacr.org/2017/573)

The rest of this page uses Ethereum's Gasper design as a concrete example. The research paper explicitly presents an idealized protocol; production behavior must be checked against the applicable specifications and network fork. [Buterin et al., Combining GHOST and Casper](https://arxiv.org/abs/2003.03052)

## 2. Ethereum: three responsibilities

| Responsibility | Question answered |
|---|---|
| Block proposal and validation | Which candidate block is offered, and are its state transitions valid? |
| Fork choice | Which valid branch should this node treat as the current head? |
| Checkpoint finality | Which earlier history has obtained the required finality evidence? |

Ethereum validators propose blocks when selected and submit attestations. Execution clients check transaction execution, while consensus clients maintain consensus state and apply fork choice. Stake does not exempt a proposed block from validity checks. [Ethereum proof-of-stake documentation](https://ethereum.org/developers/docs/consensus-mechanisms/pos/)

Gasper combines LMD-GHOST fork choice with Casper FFG checkpoint finality. In broad terms, fork choice follows attestation weight through the viable block tree; FFG uses supermajority links between checkpoints. A visible chain tip can advance while the latest finalized checkpoint stays unchanged. [Ethereum Gasper documentation](https://ethereum.org/developers/docs/consensus-mechanisms/pos/gasper/)

Do not implement this description as pseudocode. The [fork-choice specification](https://github.com/ethereum/consensus-specs/blob/master/specs/phase0/fork-choice.md) includes filtering, timing, weighting, and other rules that a simple “choose the most votes” sentence omits.

## 3. Justified and finalized are different states

FFG distinguishes checkpoints that have acquired the necessary support from checkpoints whose relationship to later supported checkpoints establishes finality. The familiar consecutive-checkpoint path is useful for intuition, but the deployed state-transition rules include several justification-history cases. Read the actual conditions rather than assuming every pair of supported checkpoints finalizes both endpoints. [Beacon-chain justification and finalization specification](https://github.com/ethereum/consensus-specs/blob/master/specs/phase0/beacon-chain.md#justification-and-finalization)

In the ordinary threshold calculation, eligible attesting balance must reach **at least two-thirds** of total active balance. The relevant unit is effective voting balance, not the number of computers or validator keys.

## 4. Worked example: 100 units of voting weight

Freeze membership and balances for this exercise, and assume each weight unit is indivisible. A two-thirds threshold requires at least 67 units:

$$
\left\lceil\frac{2\times100}{3}\right\rceil=67
$$

If 30 units are offline, the other 70 can still reach the threshold if they vote consistently and messages arrive. If 40 are offline, only 60 remain, so this snapshot cannot reach it.

Two sets containing 67 units each overlap in at least `67 + 67 − 100 = 34` units. This illustrates the intersection behind accountable safety. Under Casper's rules and assumptions, conflicting finalizations imply slashable behavior by at least one-third of the relevant stake; identifying that behavior requires the actual voting rules, including double-vote and surround-vote conditions. [Buterin and Griffith, Casper FFG](https://arxiv.org/abs/1710.09437)

The exercise deliberately holds balances fixed. It does not model validator churn, evolving penalties, or long partitions. Reusing its arithmetic indefinitely after the voting population changes would be a mistake.

## 5. Economic accountability and recovery

Ethereum distinguishes missed participation from specific slashable violations. Ordinary downtime is not synonymous with double-signing. Slashing rules, rewards, and an inactivity leak serve different purposes; the leak changes balances during extended failures to finalize. Exact amounts and timing are protocol-version details. [Ethereum rewards and penalties](https://ethereum.org/developers/docs/consensus-mechanisms/pos/rewards-and-penalties/)

Economic accountability means violations can expose collateral to penalties under the system's rules. It does not prove that attacks are impossible or that an external application will be compensated. For a deployment assessment, separately examine key custody, correlated client failures, operator concentration, and emergency recovery decisions.

## 6. Long-range histories and weak subjectivity

An old validator set may no longer have slashable collateral at risk. A new or long-offline node cannot always decide between apparently valid old histories using signatures alone. Ethereum therefore uses **weak-subjectivity checkpoints**: a sufficiently recent trusted reference from which the node verifies onward. Cross-checking independently operated sources reduces reliance on a single provider. A checkpoint is a trust input, not a replacement for subsequent verification. [Ethereum weak subjectivity](https://ethereum.org/developers/docs/consensus-mechanisms/pos/weak-subjectivity/)

A finalized checkpoint and a trusted synchronization checkpoint play related but different roles. Record which kind is being discussed whenever an article says “checkpoint.”

## Check your understanding

1. **Does proof of stake always mean Ethereum's finality mechanism?** No. Compare named protocols and assumptions.
2. **Can the current head change while finalized history stays fixed?** Yes. Fork choice and checkpoint finality answer different questions.
3. **Do 67 validator keys necessarily represent two-thirds of stake?** No. Their effective voting weights determine the fraction.

## Primary sources

- David et al., [Ouroboros Praos](https://eprint.iacr.org/2017/573), EUROCRYPT 2018.
- Buterin and Griffith, [Casper the Friendly Finality Gadget](https://arxiv.org/abs/1710.09437), 2017; revised 2019.
- Buterin et al., [Combining GHOST and Casper](https://arxiv.org/abs/2003.03052), 2020.
- Ethereum, [Consensus specifications](https://github.com/ethereum/consensus-specs), living specifications; checked 3 December 2026. Select the relevant release and fork for implementation work.
- Ethereum, [Gasper](https://ethereum.org/developers/docs/consensus-mechanisms/pos/gasper/) and [Weak subjectivity](https://ethereum.org/developers/docs/consensus-mechanisms/pos/weak-subjectivity/).

**Continue:** [Protocol comparison](https://github.com/onConsensus/website/wiki/Protocol-Comparison) · [Governance and upgrades](https://github.com/onConsensus/website/wiki/Governance-and-Upgrades)
