Tendermint reaches agreement on a block through repeated rounds of proposals and two kinds of votes. CometBFT provides an implementation and an interface for connecting consensus to an application. **A final block requires enough voting power to support the same block; merely receiving a proposal or passing a local transaction check does not finalize it.**

**Prerequisites:** [Byzantine Consensus](https://github.com/onConsensus/website/wiki/Byzantine-Consensus) and [Proof of Stake and Finality](https://github.com/onConsensus/website/wiki/Proof-of-Stake-and-Finality). **After reading:** calculate a weighted quorum, trace a failed round, and explain why locks and application determinism matter.

## Assumptions and scope

The Tendermint paper assumes authenticated messages, less than one third Byzantine voting power, and gossip connectivity among correct participants. Safety does not require a known message-delay bound. Its termination argument uses partial synchrony: communication eventually becomes sufficiently timely, with the paper's additional gossip-delivery property. A permanent partition need not permit progress. [Buchman, Kwon and Milosevic, section II](https://arxiv.org/html/1807.04938v3).

The validator set and voting powers must be agreed for the height being decided. How a chain assigns that power is an application and membership question. Connecting additional peer nodes does not automatically create additional votes. CometBFT allows an application to establish and update its validator set; those changes follow specified activation rules. [ABCI application requirements](https://github.com/cometbft/cometbft/blob/main/spec/abci/abci%2B%2B_app_requirements.md).

## Height, round, and step

A **height** identifies a block position. A **round** is an attempt to fill that position. A **step** identifies what a validator is doing within the attempt.

| Step | Evidence and action |
| --- | --- |
| Propose | The designated proposer distributes a candidate block |
| Prevote | Validators vote for an acceptable block or `nil` |
| Precommit | A matching prevote supermajority justifies precommitting the block; otherwise a validator may precommit `nil` |
| Commit | More than two thirds of voting power precommits the same block at the same height and round |

Failed rounds can lead to another proposer and longer timeouts. Votes are tied to their height, round, and type; combining unrelated votes does not produce a commit. A supermajority of `nil` votes permits round progression, not an empty-block decision. An actual empty block is a block with its own identity. [CometBFT consensus specification](https://github.com/cometbft/cometbft/blob/main/spec/consensus/consensus.md).

## Why there are locks

Quorum intersection alone does not explain agreement across different rounds. The protocol must constrain what an honest validator may support after observing strong evidence for an earlier candidate.

A validator records a locked value and round when the required prevote evidence justifies its precommit. A later proposer cannot simply ask it to forget that history. The paper's `validValue` and `validRound` let later proposals refer to earlier supporting evidence; validators must verify that evidence and apply the lock rules. A lock can change under the protocol's conditions, so “always vote for your first candidate” is not an adequate substitute. [Tendermint paper, section III](https://arxiv.org/html/1807.04938v3).

CometBFT's specification also describes proof-of-lock-change evidence, abbreviated PoLC. Follow one complete specification and release; mixing timeout or unlocking rules from different presentations does not establish a correct protocol.

## Worked trace: one failed round, one final block

Consider this invented committee, with total voting power 10:

| Validator | Power |
| --- | ---: |
| A | 4 |
| B | 3 |
| C | 2 |
| D | 1 |

The threshold is **strictly greater than** `20/3`, so integer power 7 suffices. A and B together reach it. B, C and D together do not, even though they are three of the four validators. Node count and voting power answer different questions.

Assume D is Byzantine and all other validators follow the protocol. At height 52, round 0, D is proposer but withholds its proposal. A, B and C time out and prevote `nil`. Their combined power is 9. After the required messages and step transitions, they precommit `nil` and advance to round 1. Height 52 is still undecided.

In round 1, B proposes valid block X. A, B and C receive X, prevote it, and each obtains the matching power-9 prevote evidence. They lock X and precommit it. Once a participant has the matching precommits and block, it can commit X and move to height 53. D's cooperation was unnecessary.

Change the experiment by disconnecting A before round 1. B and C together supply only 5; even D's participation would raise the total to only 6. The committee cannot reach 7. Lowering the threshold to make the demonstration continue would change its safety argument.

For the arithmetic behind that argument, any two power-7 subsets of this power-10 committee overlap in at least 4 power. Under the stated fault bound, that overlap cannot consist entirely of Byzantine power. Locks carry the implications of that intersection across rounds. These numbers illustrate the mechanism; they are not performance measurements.

## Where the application enters

ABCI separates several responsibilities. `CheckTx` filters transactions entering a local mempool. `PrepareProposal` lets the proposer construct a candidate. `ProcessProposal` checks a proposal. `FinalizeBlock` executes the decided block, and `Commit` persists application state. The consensus engine does not infer application business rules from transaction bytes. [ABCI basic concepts](https://github.com/cometbft/cometbft/blob/main/spec/abci/abci%2B%2B_basic_concepts.md).

The distinction matters for a payment example. Two transactions can each appear affordable against an earlier balance, yet their combined expenditure can exceed it. A successful mempool check therefore cannot promise successful execution after other transactions are ordered first.

Consensus-critical execution and responses must be deterministic. Proposal preparation may contain permitted nondeterministic choices, but replicas must agree on the effect of the block ultimately selected. Reading an unrecorded external price independently on each replica would leave the same ordered inputs capable of producing different balances. [ABCI determinism requirements](https://github.com/cometbft/cometbft/blob/main/spec/abci/abci%2B%2B_basic_concepts.md).

Applications may see several candidate proposals at one height. They must distinguish speculative candidate state from the state installed after decision and persisted at `Commit`. Review restart and replay behavior alongside consensus, particularly when optimizing execution. [ABCI candidate states and crash recovery](https://github.com/cometbft/cometbft/blob/main/spec/abci/abci%2B%2B_app_requirements.md).

## Check your understanding

**Is exactly two thirds enough to commit?** No; the threshold is more than two thirds.

**Does a `nil` round decide a block containing no transactions?** No. It records no block decision for that round.

**Can finality survive arbitrary validator-key compromise?** The guarantee is conditional on the fault bound and protocol assumptions. It does not cover an unlimited adversary.

## Continue and primary sources

Use [Consensus Security and Threat Models](https://github.com/onConsensus/website/wiki/Consensus-Security-and-Threat-Models) to examine key compromise and correlated faults, or compare dissemination and ordering in [DAG-Based Consensus](https://github.com/onConsensus/website/wiki/DAG-Based-Consensus).

- [Buchman, Kwon and Milosevic — The latest gossip on BFT consensus (2018; revised 2019)](https://arxiv.org/abs/1807.04938)
- [CometBFT — Consensus specification](https://github.com/cometbft/cometbft/blob/main/spec/consensus/consensus.md)
- [CometBFT — ABCI basic concepts](https://github.com/cometbft/cometbft/blob/main/spec/abci/abci%2B%2B_basic_concepts.md)
- [CometBFT — ABCI application requirements](https://github.com/cometbft/cometbft/blob/main/spec/abci/abci%2B%2B_app_requirements.md)

Implementation links track `main`; use matching release documentation for a deployment.
