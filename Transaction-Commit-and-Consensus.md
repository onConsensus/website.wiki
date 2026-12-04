**Prerequisites:** [Paxos](https://github.com/onConsensus/website/wiki/Paxos) and [consistency and CAP](https://github.com/onConsensus/website/wiki/Consistency-and-CAP).

**Learning goals:** explain two-phase commit's prepared state, locate its blocking uncertainty, and separate replication, atomic commitment, isolation, and safe retries.

## Four questions behind one transaction

Consider transferring 20 units between accounts on different database shards. The application needs more than agreement about one log entry. It must decide whether both changes take effect, preserve relevant business rules under concurrency, recover durable results, and handle an interrupted client connection.

Use these questions to review a design:

| Concern | Question to ask |
| --- | --- |
| Replication | Which copies retain and agree on each shard's state? |
| Atomic commitment | Can one participant commit while another aborts? |
| Isolation | What interleavings are allowed between different transactions? |
| Client semantics | What does an ambiguous response mean, and how are retries identified? |

These distinctions are a design checklist. A system may integrate their implementations, but an explanation of one concern is not evidence that all four are satisfied.

## Assumptions and the commit decision

Assume a fixed, known participant set, crash failures rather than Byzantine behavior, and durable recovery records. Messages may be delayed or lost. A participant can prepare only after it has made the commitments required by its local transaction implementation.

Atomic commitment requires a common final outcome across participants. [Skeen's formulation](https://www.cs.purdue.edu/homes/bb/cs542-23Fall/readings/reliability/Nonblock-Skeen-81.pdf) makes that requirement explicit. Preparation must cover every required participant before commitment; PostgreSQL's transaction-manager guidance describes this check. A majority of willing participants cannot replace it. [PostgreSQL preparation](https://www.postgresql.org/docs/18/sql-prepare-transaction.html)

For the transfer, a majority vote cannot authorize taking 20 units from an account that failed its balance constraint. Such a decision might be agreed upon perfectly and still violate the transaction's specification.

## Two phases and an important promise

In classic two-phase commit, a coordinator collects participant votes, then communicates a commit or abort decision. An affirmative vote moves a participant into an intermediate state whose outcome may still be unknown. The difficulty is preserving the final agreement when failures interrupt that process. [Skeen, 1981](https://www.cs.purdue.edu/homes/bb/cs542-23Fall/readings/reliability/Nonblock-Skeen-81.pdf)

PostgreSQL provides a concrete example of preparation: `PREPARE TRANSACTION` stores transaction state on disk so another session can later finish it with `COMMIT PREPARED` or `ROLLBACK PREPARED`. The prepared transaction retains its locks. Its documentation therefore expects an external transaction manager to track and promptly resolve prepared work. [PostgreSQL 18](https://www.postgresql.org/docs/18/sql-prepare-transaction.html)

The following original trace uses a simplified coordinator protocol and durable decision records:

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant A as Account A shard
    participant B as Account B shard
    C->>A: Prepare transfer T
    C->>B: Prepare transfer T
    A-->>C: Prepared
    B-->>C: Prepared
    Note over C: Record COMMIT durably
    C->>A: Commit T
    Note over C: Crash before contacting B
    Note over B: Prepared; outcome unknown
```

Initially A has 70 units and B has 30. The intended final balances are 50 and 50. At the crash point, A has learned the commit outcome and B has not. B cannot safely decide to abort merely because its timer expires: that would contradict A's committed decision. Recovery must discover and propagate the recorded outcome.

If neither participant can reach a decision record or another authoritative outcome, being alive is insufficient to finish. The uncertainty is about a decision, not simply about local computation. Skeen's analysis identifies this blocking problem in two-phase commit. [Nonblocking Commit Protocols](https://www.cs.purdue.edu/homes/bb/cs542-23Fall/readings/reliability/Nonblock-Skeen-81.pdf)

## What consensus contributes

Consensus can protect decision-related state from the loss of one coordinator machine. Gray and Lamport's Paxos Commit runs agreement on whether each participant prepared or aborted; with `2F + 1` coordinators it can tolerate `F` failures under the protocol's progress assumptions. It is more specific than replacing every occurrence of “two-phase commit” with “Paxos.” [Gray and Lamport](https://arxiv.org/pdf/cs/0408036)

As a concrete composition, the 2012 Spanner design uses Paxos replication within groups and two-phase commit across participating groups, with transaction-manager state replicated. [Spanner, §2.1](https://www.usenix.org/system/files/conference/osdi12/osdi12-final-16.pdf)

For a hypothetical three-replica coordinator group, two surviving replicas can provide the required majority. If the sole reachable replica lacks that majority, adding replication has not granted it permission to invent an outcome. Likewise, an unavailable participant group can still prevent preparation or recovery. Availability must be evaluated across every group the transaction actually requires.

The word “nonblocking” is always model-dependent. Skeen's original analysis assumes reliable communication between operational sites and reliable detection of site failure. Its guarantees should not be transplanted unchanged into an arbitrarily partitioned asynchronous network. [Skeen, assumptions in §1](https://www.cs.purdue.edu/homes/bb/cs542-23Fall/readings/reliability/Nonblock-Skeen-81.pdf)

## Replicating an invalid interleaving preserves the problem

Suppose two concurrent withdrawals each read a balance of 50, each decide that withdrawing 40 is allowed, and each write a replacement balance of 10. An implementation might atomically commit every transaction's writes and durably replicate the result, yet fail the intended accounting rule.

The missing argument concerns concurrency control: locking, validation, or another mechanism must enforce the promised isolation and constraints. Serializable execution has a serial explanation; PostgreSQL's implementation can abort transactions that cannot safely fit that explanation. Applications must be prepared to retry the complete transaction. [PostgreSQL isolation](https://www.postgresql.org/docs/18/transaction-iso.html)

For this example, running the transactions serially allows the first withdrawal and rejects the second for insufficient funds. A correct serial outcome differs from blindly accepting both decisions based on the original balance.

## The client can still be uncertain

A lost reply may leave a client unable to tell whether a commit succeeded. FoundationDB documents this explicitly through `commit_unknown_result` and explains why retrying without idempotence can repeat an effect. [Developer guide](https://apple.github.io/foundationdb/developer-guide.html#transactions-with-unknown-results)

For transfer `T`, retain a stable request identifier across attempts. Within one serializable transaction with the balance changes, check and record whether `T` has already completed. A retry can then return the recorded outcome. A separate, non-transactional “done” flag would introduce another crash window. External effects also need their own delivery and deduplication contract.

## Check your understanding

**Do three “yes” votes out of four authorize commit?** No. Every required participant must satisfy preparation requirements.

**Can a prepared participant abort because its timeout expired?** Not unilaterally when the protocol permits an already-recorded commit elsewhere.

**Does consensus automatically provide serializable transactions?** No. Specify and verify the transaction execution and isolation rules as well.

Continue with [state machine replication in practice](https://github.com/onConsensus/website/wiki/State-Machine-Replication-in-Practice) and [case studies](https://github.com/onConsensus/website/wiki/Consensus-Case-Studies).

## Primary references

- Gray and Lamport, [Consensus on Transaction Commit](https://arxiv.org/pdf/cs/0408036), 2004 manuscript; journal publication 2006.
- Skeen, [Nonblocking Commit Protocols](https://www.cs.purdue.edu/homes/bb/cs542-23Fall/readings/reliability/Nonblock-Skeen-81.pdf), 1981.
- PostgreSQL 18: [preparation](https://www.postgresql.org/docs/18/sql-prepare-transaction.html) and [isolation](https://www.postgresql.org/docs/18/transaction-iso.html).
- Corbett et al., [Spanner](https://www.usenix.org/system/files/conference/osdi12/osdi12-final-16.pdf), 2012.
- FoundationDB, [transactions with unknown results](https://apple.github.io/foundationdb/developer-guide.html#transactions-with-unknown-results).
