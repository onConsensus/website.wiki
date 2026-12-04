**Use this worksheet to turn “we use consensus” into a design whose assumptions, guarantees, and failure behavior can be reviewed.**

The blank questions apply to many systems; the completed example below is a fictional teaching design. It has not been implemented, benchmarked, or approved for production. Start with [Consensus fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals) and [Protocol comparison](https://github.com/onConsensus/website/wiki/Protocol-Comparison).

## Part 1 — Define the contract

| Field | Questions to answer | Evidence to attach |
| --- | --- | --- |
| User operation | What business action is one command? What does success mean? | API request and response examples |
| State and invariant | Which data must agree? Which state is forbidden? | A precise predicate and an example violation |
| Participants | Who may propose, vote, read, and change membership? | Membership and authorization rules |
| Fault model | Crashes, restarts, data loss, arbitrary behavior, or combinations? | Explicit assumptions and exclusions |
| Timing model | What enables progress? Does safety depend on a clock bound? | Timeout, lease, and clock assumptions |
| Decision evidence | What makes a value committed or final? | The actual protocol rule and version |
| Persistence | What must reach durable storage before an acknowledgment? | Write ordering and crash-recovery trace |
| Reads | Which observations are authoritative? May stale reads be served? | Read consistency and cache contract |
| Retries | How is an ambiguous outcome resolved? | Request identity and retention policy |
| Reconfiguration | How does authority transfer between memberships? | Transition protocol and recovery procedure |
| External effects | Which operations occur outside the replicated state machine? | Receiver-side deduplication or fencing contract |
| Validation | Which evidence could falsify the claim? | Model, test history, checker, and reproduction instructions |

Do not fill a field with a product name alone. For example, “Raft” does not identify your application's reply point, cache behavior, or handling of an external side effect. The Raft paper distinguishes log replication, commitment, application, and client interaction; an integration must preserve those distinctions. [Source: Ongaro and Ousterhout, 2014](https://raft.github.io/raft.pdf).

## Part 2 — Completed example: a job-assignment register

### Scope and state

Assume five authorized replicas in one fixed configuration, distributed across three failure domains with placement 2–2–1. Processes may crash and restart. Durable storage retains acknowledged protocol state; arbitrary replica behavior and simultaneous destruction of a quorum's storage are outside this model. The network may delay or partition messages; progress requires an eventually communicating majority and the protocol's timing conditions.

The application stores, for each job:

```text
job_id
generation
current_owner
status
request_results
```

Its command is `assign(job, expected_generation, new_owner, request_id)`. After checking authorization, the application checks whether the request ID already has a recorded result. Matching parameters return that result; conflicting parameters are rejected. Only a new request proceeds to the expected-generation check. If that check succeeds, the application atomically advances the generation and records the owner and result. Application decisions use ordered state, not the local machine's clock or a new random choice during replay.

**Invariant:** for a particular job and generation, the replicated state contains at most one owner. Generations never decrease. The result recorded for a request ID never changes.

This invariant does not assert that only one operating-system process is running. It says what the assignment register authorizes. Enforcement at the worker is a separate part of the design below.

### Agreement, replies, and reads

Use a maintained Raft implementation with a documented version and storage integration. A successful assignment reply is sent only after the command is committed and applied, including its saved request result. Three voting replicas form a majority; the implementation's election and commitment rules determine which entries qualify, not a standalone count of arbitrary acknowledgments.

The authoritative `get_assignment(job)` uses the implementation's documented linearizable read path and waits until the relevant committed state is applied. A monitoring dashboard may expose a separately labeled cached observation. It must display its observed generation and must not use that observation to authorize work.

The placement can preserve three replicas after losing either two-replica failure domain, assuming the other replicas remain connected. It does not tolerate every combination of two domain failures. Draw each proposed failure as a set of remaining voters before assigning an availability target.

### A worked ambiguous-outcome trace

| Step | Event | Required behavior |
| --- | --- | --- |
| 1 | Client submits request R to assign job J at expected generation 7 | Command includes R and its full parameters |
| 2 | The command commits and applies | State records generation 8, the owner, and R's result atomically |
| 3 | The reply is lost and the leader fails | Client treats the outcome as unknown |
| 4 | A new leader takes over; client resends R | The stored result is returned without advancing the generation again |
| 5 | Client reuses R with a different owner | The service rejects the conflicting reuse |

For this teaching design, request-result records are retained for the lifetime of the job. A production design that needs garbage collection must add a protocol defining when delayed retries can no longer occur or how expired identities are rejected. Capacity planning alone is not a correctness rule for deleting them.

### External worker enforcement

A worker-facing storage gateway maintains a durable highest accepted generation for each job. At the protected mutation's linearization point, it atomically checks the generation, rejects a lower one, advances the remembered generation if necessary, and applies the mutation. Equivalent serialization is acceptable; a check followed by an independently scheduled mutation is insufficient because an older command could resume after a newer one. Commands within a generation have their own deduplication IDs if retrying them could repeat a business effect.

Be precise about this guarantee: an old owner can still reach the gateway before the gateway has observed the newer generation. Fencing blocks stale generations after the receiver has advanced. If the requirement is to forbid every action immediately upon reassignment, the design needs stronger coordination with the receiver, such as making assignment and action authorization part of one transactional authority. A token label alone cannot establish that property.

This version of the example has no time-based expiration. Adding leases would introduce additional timing and renewal questions from [Time, clocks, and failure detectors](https://github.com/onConsensus/website/wiki/Time-Clocks-and-Failure-Detectors).

## Part 3 — Validate the claims

Before accepting the design, prepare the following evidence:

1. **State-machine examples:** two competing assignments with the same expected generation; duplicate and conflicting request IDs; replay of the same ordered commands.
2. **Failure histories:** lost replies, a paused former leader, crash after persistence but before response, and a minority partition attempting an authoritative read.
3. **Recovery checks:** restore a snapshot and replay the remaining log; verify assignments and request results survive together.
4. **Receiver checks:** deliver generations out of order and retry an external mutation after losing its response.
5. **Scope checks:** describe what happens after permanent quorum data loss or key compromise. Mark these as recovery or security procedures, not guarantees of the crash model.

These are proposed checks. Report an outcome only after running a specified implementation and preserving the evidence. Use [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) for reporting and [Formal verification and model checking](https://github.com/onConsensus/website/wiki/Formal-Verification-and-Model-Checking) for model scope.

## Review questions and answers

**Which guarantee is weakest in the example?** The boundary between assignment and external execution needs a separate, explicit receiver contract. A consistent register cannot by itself prevent an old process from acting elsewhere.

**Why retain request results inside the same replicated state?** The business mutation and its retry evidence must recover together. Otherwise a retry may be treated as new after the mutation already survived.

**What must be supplied before implementation?** A concrete library version, persistence and read integration, authorization policy, membership-change procedure, operational limits, and validation artifacts. This worksheet deliberately exposes those decisions for review.

## Continue

Read [State-machine replication in practice](https://github.com/onConsensus/website/wiki/State-Machine-Replication-in-Practice), [Consensus security and threat models](https://github.com/onConsensus/website/wiki/Consensus-Security-and-Threat-Models), and [Consensus case studies](https://github.com/onConsensus/website/wiki/Consensus-Case-Studies). Add the completed worksheet to a design review alongside its evidence, and revise it whenever the system's assumptions change.
