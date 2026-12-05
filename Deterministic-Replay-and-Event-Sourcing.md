After a registry database is lost, an event log can reconstruct which model releases were approved, withdrawn, or superseded. Event sourcing records state changes as an ordered history and rebuilds state by applying that history. The useful invariant is precise: a defined initial state, event sequence, and interpretation produce a defined result. Martin Fowler's [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html) develops this approach and its complications around external interactions.

## Define what replay reproduces

Assume an authoritative, retained event stream with stable event identifiers, an ordering rule, and documented schema versions. Scope ordering explicitly: per-model sequence numbers establish a model's history; independent streams require additional coordination if their combined order affects a shared invariant.

A historical event records an accepted fact, such as `ModelReleaseApproved`. A command asks for an action and can be rejected. Replaying old commands through today's authorization policy could produce a different history. Preserve the facts needed to explain the accepted decision.

Projectors should interpret those facts deterministically. Their inputs must not silently depend on today's clock, random choices, network responses, or current configuration. Fowler describes retaining historical external-query responses and preventing replay from repeating external updates. Those requirements become particularly relevant when an event contains an ML-assisted decision.

## Worked example: an ML review queue

Consider an illustrative security-review service. Its durable history contains these records for model M:

| Sequence | Recorded fact | Projection result |
|---|---|---|
| 41 | Candidate M registered | M is pending. |
| 42 | Review flag recorded: score 0.82, threshold 0.80, flag true | M requires review. |
| 43 | Human review approved M | M is approved. |

Record the inference model's content digest, feature representation version, threshold policy, and decision alongside the score. Preserve authorized access to the necessary historical inputs if later investigation requires them. A digest identifies data but does not make missing data recoverable.

During projection replay, apply the recorded flag and approval. Suppose the current classifier would score the same candidate 0.73. Substituting that output would change the meaning of event 42. A new evaluation belongs in a new event with its own provenance.

Reproducing the numerical inference itself is a separate experiment. It requires the historical model, preprocessing, inputs, and relevant runtime behavior. Saving model weights alone does not establish identical floating-point execution. Recording the accepted decision lets the registry recover its operational history even when a fresh experiment differs.

## Snapshots, duplicates, and external effects

A snapshot accelerates recovery only when it identifies the stream position and interpretation it represents. Restore that state, then apply the following events. Evolving schemas need explicit compatibility handling. Consumers must also account for repeated event delivery. Microsoft's [Event Sourcing pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing) discusses snapshots, versioning, and idempotent handlers.

For this example, persist the projector's state and last-applied position together, or use equivalent transactional deduplication. A crash between saving an incremented counter and its cursor must not increment the counter again on restart.

Keep historical rebuilds from sending approval emails or triggering deployments again. Live delivery retries still need a stable effect identifier and a recipient that can recognize duplicates, or a reconciliation process. A deterministic local projector cannot by itself guarantee that a remote effect happened exactly once.

## Exercise

A snapshot includes sequence 42. Recovery replays sequences 42 and 43. Its projector increments a review counter whenever it sees event 42. What is wrong, and what should the final model status be?

**Answer.** Recovery reapplies an event already represented by the snapshot. Start after sequence 42, or detect the duplicate using an atomic application record. Apply sequence 43 once. M ends approved, with only one recorded review flag; replay sends no new approval notification.

Related reading · [State Machine Replication in Practice](https://github.com/onConsensus/website/wiki/State-Machine-Replication-in-Practice) · [Model Provenance and Supply Chain Integrity](https://github.com/onConsensus/website/wiki/Model-Provenance-and-Supply-Chain-Integrity) · [Deterministic Transaction Ordering](https://github.com/onConsensus/website/wiki/Deterministic-Transaction-Ordering)
