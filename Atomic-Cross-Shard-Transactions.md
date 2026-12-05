A transaction can require objects managed by several shards. Each shard can agree internally and still disagree with another shard about whether the transaction succeeded. Atomic commitment supplies the shared outcome: all participating shards commit the transaction, or all abort it. The challenge includes establishing that every required input was available and valid when the transaction prepared.

## Scope and protocol model

Chainspace's Sharded Byzantine Atomic Commit (S-BAC) combines agreement inside each shard with commitment across shards managing existing inputs and references. Its honest-shard model permits at most f Byzantine members per shard of at least 3f + 1 members. Progress requires communication and the underlying Byzantine protocol's liveness conditions. A permanently unavailable shard falls outside that premise.

At preparation, a shard sequences the request, checks its relevant objects and contract rules, and publishes authenticated commit-or-abort preparation evidence. A positive preparation locks the relevant objects. Evidence that every concerned shard prepared to commit permits commitment; evidence that any concerned shard prepared to abort permits abortion. Commit consumes inputs and arranges creation of outputs. Abort releases locks. These are distinct stages of the [Chainspace protocol, sections IV–V](https://arxiv.org/pdf/1708.03778).

## Worked example: consuming two permits

Consider an illustrative workflow that consumes a dataset-use permit P on shard A and a compute permit Q on shard B, creating a training-job authorization J on shard C. Assume both permits are single-use objects and the contract requires both. No new authorization may become usable from only one permit.

| Situation | Consequence for this example |
|---|---|
| A and B both prepare to commit | Their combined preparation evidence supports the commit decision and creation of J. |
| A prepares to commit; B rejects an already consumed Q | The transaction aborts; A releases its lock on P. |
| A prepares to commit; B's response is delayed | The observer cannot infer an abort merely from silence. |
| Commit is established; C has not yet created J | Report pending output availability and recover delivery of the committed result. |

The last row matters operationally. Suppose the caller receives no success response and submits another request. Assign a stable transaction identity and reconcile its recorded outcome before initiating a replacement. Otherwise the application can mistake a delayed response for a failed operation.

Likewise, a reader querying A and C at different times might observe a consumed permit before the authorization appears in its view. The application needs a defined read policy, such as waiting for the required outcome and output evidence. Atomic agreement does not make remote observations simultaneous.

## Compare the failure models

The underlying all-or-abort requirement also appears in ordinary distributed databases. Gray and Lamport analyze how classic two-phase commit can block after coordinator failure and how Paxos Commit replicates the decision process under crash failures. That model helps explain why replication of a decision matters, while S-BAC additionally addresses Byzantine participants within its stated shard limits. See [Consensus on Transaction Commit](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-2003-96.pdf).

[S-BAC recovery](https://arxiv.org/pdf/1708.03778) uses timeouts to have other nodes perform an unresponsive initiator's idempotent action. It preserves the evidence-driven decision rule. Discarding a prepared lock on timeout would require a separate protocol argument.

## Exercise

A has locked P. The client times out while B is unreachable. An operator proposes freeing P and issuing a replacement job. Is that justified by the observed timeout?

**Answer.** No. The observation is compatible with B having prepared to commit and its evidence being delayed. Recover the transaction's decision through the protocol. Releasing P independently could let a replacement consume a resource already committed to the original job. Permanent loss of required progress cannot be repaired by guessing the outcome.

Related reading · [Transaction Commit and Consensus](https://github.com/onConsensus/website/wiki/Transaction-Commit-and-Consensus) · [Byzantine Consensus](https://github.com/onConsensus/website/wiki/Byzantine-Consensus) · [Consensus for Model Registries](https://github.com/onConsensus/website/wiki/Consensus-for-Model-Registries)
