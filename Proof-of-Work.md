Proof of work makes proposals costly to produce and comparatively cheap to check. Bitcoin combines it with transaction validation, a peer-to-peer network, and a rule for selecting among competing valid histories.

**Learn:** how mining changes the participation model, why accumulated work matters, and why confirmations provide probabilistic settlement. **Prerequisite:** [Consensus fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals).

## 1. The problem Bitcoin addresses

A digital signature can authorize a payment, but it does not by itself establish which of two conflicting authorized spends came first. Nakamoto's proposal orders transactions in a chain of blocks and makes rewriting the chain require renewed work. Influence follows computational work rather than a count of easily created identities. This is a defense against cheap identity multiplication, often called a Sybil attack. [Nakamoto, 2008, sections 2–4](https://bitcoin.org/bitcoin.pdf)

Keep three questions separate:

| Question | What answers it? |
|---|---|
| Is this transaction allowed? | Transaction and state-validation rules |
| Does this block meet the work requirement? | Checking its header hash against the target |
| Which competing valid history should this node follow? | The chain-selection rule |

A successful mining calculation does not make an invalid transaction acceptable.

## 2. How the mining loop works

A miner constructs a candidate block, varies header inputs, and repeatedly hashes them. A result meeting the network target can be broadcast with the block. Mining pools coordinate work and use easier “share” targets to account for participants' contributions; most shares are not valid network blocks. [Bitcoin developer guide: mining](https://developer.bitcoin.org/devguide/mining.html)

Nodes independently validate received blocks. If competing valid branches exist, Bitcoin follows the branch with the greatest accumulated proof of work. “Longest chain” is convenient shorthand only when it does not obscure differences in difficulty. It is not a vote among IP addresses or a rule to accept the branch containing the most transactions. [Bitcoin developer guide: block chain](https://developer.bitcoin.org/devguide/block_chain.html)

## 3. Worked example: a toy hash lottery

Assume independent, uniformly distributed eight-bit hash outputs, so each attempt produces an integer from 0 to 255. Accept outputs at most 15. There are 16 winning outputs:

$$
p = \frac{16}{256} = \frac{1}{16}
$$

The expected number of attempts to obtain one success is `1/p = 16`. This is an average, not a deadline. The probability of at least one success in 32 attempts is:

$$
1-(1-p)^{32} = 1-(15/16)^{32} \approx 0.873
$$

One worker can succeed on the first attempt while another makes many attempts without success. Giving a miner twice the independent hash attempts roughly doubles its expected successes over a fixed interval under this simplified model.

This example explains the lottery and the role of a target. It is not Bitcoin's actual hash size, difficulty, or a measurement of mining hardware. It also assumes the hash behaves ideally; real security analysis must state that assumption.

## 4. Confirmations and settlement

Two miners can discover different valid blocks before learning about one another. Nodes can temporarily disagree near the tip. Additional work extending one branch makes an alternative history harder to overtake under the assumed attacker and network conditions. No fixed block count creates an unconditional, deterministic finality guarantee. [Nakamoto, sections 5 and 11](https://bitcoin.org/bitcoin.pdf)

The Bitcoin Backbone analysis formalizes properties such as a **common prefix** and **chain quality**. Its security bounds depend on adversarial hashing power relative to network synchronization. “Honest majority” should therefore never be detached from the timing model or treated as a guarantee against every attack. [Garay, Kiayias, and Leonardos](https://eprint.iacr.org/2014/765)

When explaining settlement, specify the confirmation depth, assumed attacker resources, network conditions, and consequence of a reversal. Do not relabel a risk policy as a theorem.

## 5. Security includes incentives and connectivity

**Selfish mining:** withholding and selectively releasing blocks can change a coalition's expected revenue. The original analysis shows that incentive compatibility requires more care than merely asserting that attackers have less than half the hash power. Revenue advantage and a successful double spend are different outcomes. [Eyal and Sirer](https://arxiv.org/abs/1311.0243)

**Eclipse attacks:** an attacker that controls a node's peer connections can distort what that node sees. The original research demonstrates why an isolated victim's view cannot simply be equated with the global network's view. [Heilman et al., 2015](https://www.usenix.org/conference/usenixsecurity15/technical-sessions/presentation/heilman)

**Operational concentration:** compare independently controlled infrastructure and block-template decisions, not merely public node counts. Pooling reduces payout variance, but a pool's visible hash share does not directly reveal every participant's ownership or ability to leave. Treat those as separate research questions.

## 6. A useful experiment

Build a local simulation with a fixed random seed. Vary propagation delay while keeping expected mining rate constant. Record branch disagreements, stale blocks, and how long observers disagree at each depth. Then vary attacker hash share separately. This is a proposed exercise; this wiki reports no measured results.

The experiment should distinguish “a transaction appeared in a block” from “the transaction stayed in the eventual common history.” See [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) for reporting requirements.

## Check your understanding

1. **Can a miner with abundant hash power make an invalid spend valid for an honest full node?** No. Work and transaction validity are separate checks.
2. **Does an expected 16 attempts mean the sixteenth attempt must succeed?** No. Each attempt remains probabilistic in the toy model.
3. **Why is “six blocks means irreversible” inaccurate?** Confirmation depth changes risk under assumptions; it does not remove all possible reorganizations.

## Primary sources

- Nakamoto, [Bitcoin: A Peer-to-Peer Electronic Cash System](https://bitcoin.org/bitcoin.pdf), 2008.
- Bitcoin developer documentation, [Block chain](https://developer.bitcoin.org/devguide/block_chain.html) and [Mining](https://developer.bitcoin.org/devguide/mining.html).
- Garay, Kiayias, and Leonardos, [The Bitcoin Backbone Protocol](https://eprint.iacr.org/2014/765), EUROCRYPT 2015; revised ePrint available.
- Eyal and Sirer, [Majority is not Enough](https://arxiv.org/abs/1311.0243), 2013 preprint / Financial Cryptography 2014.
- Heilman et al., [Eclipse Attacks on Bitcoin's Peer-to-Peer Network](https://www.usenix.org/conference/usenixsecurity15/technical-sessions/presentation/heilman), 2015.

**Continue:** [Proof of stake and finality](https://github.com/onConsensus/website/wiki/Proof-of-Stake-and-Finality)
