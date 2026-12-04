**A replicated log becomes a reliable service only when storage, application execution, client retries, and recovery obey one coherent contract.** This guide follows that boundary from an accepted proposal to a result a client can safely use.

**Prerequisites:** [Raft](https://github.com/onConsensus/website/wiki/Raft) or [Paxos](https://github.com/onConsensus/website/wiki/Paxos), plus [Consistency and CAP](https://github.com/onConsensus/website/wiki/Consistency-and-CAP). **Scope:** a deterministic application over a crash-tolerant replicated log. Byzantine replicas require additional protocol assumptions.

## Name the stages precisely

These are useful distinctions when reviewing an implementation:

| Stage | What it establishes | What remains unresolved |
| --- | --- | --- |
| Proposed | A node received a command | Whether it will enter the agreed history |
| Persisted locally | This node stored the required state | Whether the protocol committed it |
| Committed | The protocol fixed the entry in its history | Whether this replica has executed it |
| Applied | The application executed the committed prefix | Whether the response reached the client |
| Acknowledged to the client | The client received a result | Whether an external side effect also completed |

Keep the log index, commit index, applied index, and client request identifier separately in traces. A dashboard that merges them into one “success” counter hides the place where a failure occurred.

## Respect the library's storage contract

The `etcd-io/raft` library leaves networking and persistent storage to its caller. Its `Ready` interface supplies state changes, entries, messages, and committed entries; the integration must obey the documented ordering constraints. In particular, outbound messages depend on required persistent state, and snapshots must be processed together with the application state they represent. There are permitted parallelization optimizations, so follow the selected version's exact contract instead of inventing a blanket ordering rule. [Official integration documentation](https://github.com/etcd-io/raft), reviewed 3 December 2026.

Ask a concrete recovery question at every acknowledgement: **if this process loses power immediately afterward, what evidence survives?** “Written to a buffer” and “durable under the promised failure model” are different claims. The disk and filesystem behavior must match the storage interface's promises.

Application execution also needs a stable meaning. A command that independently reads each replica's wall clock or calls an external service can produce different results despite identical log order. Capture the necessary input in the command, or use an explicitly coordinated mechanism. [Ongaro, 2014, chapter 2](https://ongardie.net/var/blurbs/pubs/dissertation.pdf).

## Define retries at the API boundary

A timeout leaves the outcome uncertain. Repeating a logical operation therefore needs an identity that survives retries and leader changes. Amazon's idempotency guidance uses caller-provided request identifiers, atomic recording of the identifier with the mutation, and validation when the same identifier arrives with different parameters. It also treats identifier retention as part of the API contract. [Featonby, *Making retries safe with idempotent APIs*](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/).

For a replicated application, keep the relevant duplicate-detection state in replicated state. A cache that exists only on the old leader cannot preserve this behavior after failover. [Ongaro, 2014, chapter 6](https://ongardie.net/var/blurbs/pubs/dissertation.pdf).

## Worked example: retry after snapshot recovery

Consider a hypothetical reservation service with eight seats. Its contract says one `(customer, request_id)` identifies one reservation attempt, and a repeated identifier with changed parameters is rejected. The ordered command performs both the availability check and the mutation.

| Event | Application state or response |
| --- | --- |
| Request `q/17` reserves two seats at log index 72 | Six seats remain; `q/17` records the parameters and successful result |
| The response is lost | The client knows only that it timed out |
| A coherent snapshot through index 72 is installed during recovery | Both the six-seat balance and the `q/17` record survive |
| The client retries `q/17`, still asking for two seats | Return the recorded result; six seats remain |
| The client sends `q/17` asking for three seats | Reject the parameter mismatch |
| A new request `q/18` reserves one seat | Five seats remain |

This is a teaching trace, not an executed test. If recovery restores the balance but omits the request record, a retry could reserve two more seats. Every replica might agree on that mistake: agreement alone does not establish the intended API semantics.

If a notification provider is involved, specify its retry contract separately. A committed reservation does not reveal whether a notification whose response was lost was delivered.

## Make snapshots represent a coherent prefix

A snapshot replaces an earlier log prefix. In Raft, its boundary includes the last included index and term, plus the membership information needed for recovery. The application snapshot must correspond to that same boundary. [Ongaro, 2014, chapter 5](https://ongardie.net/var/blurbs/pubs/dissertation.pdf).

For the reservation example, restoring “seats as of index 72” with “request records as of index 69” is inconsistent. Likewise, restoring a state already containing index 72 and applying that command again can double its effect. Design the restore procedure around an explicit boundary, then replay the appropriate committed suffix.

Retiring request records requires a rule too. For this example, choose and document a session or retention boundary after which old requests are rejected or lose the original deduplication guarantee. An undocumented cache eviction policy cannot support an indefinite promise.

## Reads and membership remain protocol operations

etcd v3.6 documents durable completed KV operations and default linearizable reads. Optional `serializable` reads can be stale, and watches have separate guarantees. [API guarantees](https://etcd.io/docs/v3.6/learning/api_guarantees/). Expose the selected semantics clearly to callers; a local read from a lagging replica does not become current because writes use consensus.

Membership affects the quorum itself. etcd's reconfiguration guidance calls for a functioning majority and incremental changes; a learner receives replicated state before promotion to a voting member, with promotion checks for catch-up. [Runtime reconfiguration, v3.6](https://etcd.io/docs/v3.6/op-guide/runtime-configuration/). A learner should not be counted as an extra vote while planning failure tolerance.

## Check your understanding

**A command is committed but not applied locally. Is this replica's application state necessarily current?** No. Its applied state still lacks that command; reads must satisfy their execution and freshness requirements.

**Does deduplication belong in the snapshot?** Yes, when the promised retry semantics depend on records from the compacted prefix.

**Does identical final state prove correct retry behavior?** No. Inspect client outcomes and the complete sequence of operations as well.

Continue with [Experiments and Evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation), [Formal Verification and Model Checking](https://github.com/onConsensus/website/wiki/Formal-Verification-and-Model-Checking), and the [Protocol Design Worksheet](https://github.com/onConsensus/website/wiki/Protocol-Design-Worksheet).

## Primary sources

- [Ongaro — *Consensus: Bridging Theory and Practice* (2014), chapters 2, 5, and 6](https://ongardie.net/var/blurbs/pubs/dissertation.pdf)
- [etcd-io/raft — Integration documentation](https://github.com/etcd-io/raft)
- [Featonby — *Making retries safe with idempotent APIs*](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
- [etcd v3.6 — API guarantees](https://etcd.io/docs/v3.6/learning/api_guarantees/)
- [etcd v3.6 — Runtime reconfiguration](https://etcd.io/docs/v3.6/op-guide/runtime-configuration/)
