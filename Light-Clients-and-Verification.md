A merchant receives a receipt containing a transaction, a Merkle path and a block header. The path checks out. What has the merchant learned? The transaction is represented under the root in that header, assuming the proof checks use the prescribed encoding and hash function. Whether the header belongs to the chain the merchant accepts is a separate verification step. Two classic light-client designs answer that question differently.

## Following proof of work

Bitcoin’s original simplified payment verification (SPV) design follows linked block headers and checks a Merkle branch for the payment. The client checks proof of work under the header rules and compares competing header chains by cumulative work. Later blocks add work on top of the block containing the payment. This provides increasing confidence under the paper’s honest-hash-power and network assumptions. The Merkle branch remains the same length as later headers arrive. It answers a question about inclusion in its original block. [Nakamoto, *Bitcoin*, §§4 and 8](https://bitcoin.org/bitcoin.pdf)

For the merchant, a peer presenting a valid inclusion path could still have shown a block from a branch that later loses. A client also needs access to an adequate view of competing chains. Reading headers and a payment proof leaves checks such as verifying all prior spends and executing every rule in the block to full nodes. Confirmation depth, inclusion and independent validation describe three different parts of the receipt.

## Following a changing validator set

The 2020 Tendermint light-client paper starts with a recent trusted header. That header commits to the next validator set. The model assumes that more than two thirds of the voting power of that set behaves correctly for a limited trusting period. For a jump over nonadjacent heights, the client checks a commit for the target and asks whether its signers also carry enough voting power in the trusted set. Validator identities may persist while their weights change. Each tally uses the weights from its own set. Other checks include header times, signatures and the association between the candidate header and its validator set. [Braithwaite et al., *A Tendermint Light Client*, version 2, §§4–6](https://arxiv.org/abs/2010.07031v2)

## Worked example — the same signers, two tallies

Suppose the trusted header’s next set has A with weight 3, B with 3, C with 2 and D with 2. A later target has A with 2, B with 1, X with 4 and Y with 3. Both totals are 10. Assume all other checks pass and the trusted header is fresh. For this nonadjacent jump the paper requires over two thirds of target voting power and over one third of the trusted voting power among the signers.

| Signers | Target weight | Trusted weight | Result |
| --- | --- | --- | --- |
| A, X, Y | 9 of 10 | 3 of 10 | The target commit has sufficient weight. The direct jump has insufficient overlap. |
| A, B, X, Y | 10 of 10 | 6 of 10 | Both voting-power tests pass. |

In the first case the client can request an intermediate height. If verified from the original anchor, the intermediate header supplies a newer trusted set for a subsequent jump. This explains how the number of headers required can depend on validator turnover. [Braithwaite et al., §§6–7](https://arxiv.org/abs/2010.07031v2)

## Exercise

The merchant finds a valid payment path after the only trusted Tendermint header has passed its trusting period. Can the path renew that header?

**Answer.** No. The path still authenticates inclusion relative to its particular root. Restarting verification under the paper’s model requires a fresh, independently trusted starting header. Another inclusion path under the same root supplies no evidence about the current validator set.

Related reading · [Proof of work](https://github.com/onConsensus/website/wiki/Proof-of-Work) · [Tendermint and CometBFT](https://github.com/onConsensus/website/wiki/Tendermint-and-CometBFT)