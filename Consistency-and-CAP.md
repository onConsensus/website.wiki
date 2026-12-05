**Prerequisites:** [Consensus fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals) and [fault models and quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums).

**Learning goals:** distinguish operation ordering from transaction isolation, explain the CAP trade-off precisely, and turn a consistency claim into an observable test.

## Start with the client contract

“The database uses consensus” does not specify everything a client can observe. Ask which operations the guarantee covers, whether several operations form one transaction, and what happens to requests during a partition. A precise contract makes it possible to identify a violating execution.

This guide assumes non-malicious servers, asynchronous communication, and a documented sequential meaning for each operation. Examples use a read/write register or transactions over several records. They are teaching scenarios, not measurements of a deployed system.

## Three guarantees with different scopes

| Guarantee | Unit being ordered | Required relationship |
| --- | --- | --- |
| Linearizability | Operations on an object | Each operation fits somewhere between its invocation and response; non-overlapping operations retain real-time order. |
| Serializability | Whole transactions | The committed execution is equivalent to some serial transaction order. Real-time order is not an additional requirement of serializability alone. |
| Strict serializability | Whole transactions | A serial explanation also respects real-time precedence between transactions. |

The operation-level definition comes from [Herlihy and Wing](https://www.cs.columbia.edu/~wing/publications/HerlihyWing90.pdf). PostgreSQL's [isolation documentation](https://www.postgresql.org/docs/18/transaction-iso.html) explains serializability; Google's [external-consistency documentation](https://docs.cloud.google.com/spanner/docs/true-time-external-consistency) illustrates the additional real-time requirement for transactions.

Linearizable access to individual keys does not group a sequence of application calls into one atomic transaction. For example, separately reading an inventory count and then writing a decremented count leaves an interleaving between those calls. State the transaction boundary explicitly.

## Worked example: when may a read return the old value?

Consider one configuration register, initially `mode = 0`, with no other writes:

| Event | Observer's time |
| --- | --- |
| Client A invokes `write(1)` | 10 |
| Client B invokes `read()` | 12 |
| A receives success | 14 |
| B receives its result | 16 |
| Client C invokes another `read()` | 17 |

B may return either `0` or `1`: its operation overlaps A's write. Returning `0` can be explained by placing B's read before the write within their overlapping intervals. C must return `1`, because the completed write precedes C's invocation. These numbers describe an external observer's trace; the servers need not share these timestamps.

This also shows why “every read returns the newest value at response time” is too strong a description. A concurrent write can finish while a valid read is already in progress. Linearizability concerns a legal placement within each operation's interval, as defined by [Herlihy and Wing](https://www.cs.columbia.edu/~wing/publications/HerlihyWing90.pdf).

## A transaction anomaly is a different question

Suppose two service operators, Ada and Ben, are both on call. The invariant is that at least one remains available. Each transaction reads both records and turns its own record off only if the other operator is available.

Both transactions read `(Ada = on, Ben = on)`. Ada's transaction writes only Ada's record; Ben's writes only Ben's. If both commit from that shared snapshot, the result is `(off, off)`. No serial execution of these programs produces that result: whichever runs second must see the first operator off and stay on.

This original example illustrates a serialization anomaly. Atomic commitment of both writes would not repair it. PostgreSQL documents that its Repeatable Read level can allow serialization anomalies, while Serializable may reject a transaction and require a retry. Those are version-specific isolation semantics, not interchangeable meanings of “consistent.” [PostgreSQL 18](https://www.postgresql.org/docs/18/transaction-iso.html)

## What CAP actually rules out

For a replicated read/write object, CAP's consistency condition is linearizability. Its availability condition requires every request received by a non-failing node to terminate with the specified operation's response, even during a partition. It does not impose a fixed response deadline. The network model permits messages between components to be lost indefinitely. Under these assumptions, both guarantees cannot hold in every execution. [Gilbert and Lynch, 2002](https://cs.nyu.edu/~apanda/classes/sp25/papers/gilbert02brewers.pdf)

Imagine a theatre seat whose state is replicated in East and West. During complete disconnection, East acknowledges a change from `free` to `reserved`. A later read reaches West. West cannot distinguish this execution from one where East performed no update. Returning `free` violates the acknowledged update's real-time order; guessing `reserved` fails in the no-update execution. Waiting for communication preserves the possibility of a correct answer, but may never finish.

Refusing the request or returning an unavailable error does not implement an available successful read. It can still be the appropriate application behavior.

Partition tolerance is a condition under which the guarantees are examined. Choosing a “CA” label does not prevent cables, routers, or communication paths from failing. A design can instead explicitly exclude partitions from its operating assumptions. Also, CAP does not prohibit every useful service from remaining available: a constant-value service needs no coordination. Gilbert and Lynch discuss these scope limits in [Perspectives on CAP](https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer2.pdf).

## Translate the theory into an API review

A service that succeeds on 999,990 of 1,000,000 measured requests has 99.999% success in that sample. This statistic does not establish CAP availability for every allowed execution. Conversely, an eventual response with no latency bound may satisfy the formal condition while failing a practical deadline.

Review each endpoint independently. For example, etcd's `serializable` read option may return data stale relative to the quorum, while watch operations have a separate contract. Its option name is not a substitute for specifying a database transaction's isolation level. [etcd v3.6 API guarantees](https://etcd.io/docs/v3.6/learning/api_guarantees/)

Record invocation, completion, result, and transaction boundaries when testing. Include overlapping requests and partitioned clients. Use [formal verification and model checking](https://github.com/onConsensus/website/wiki/Formal-Verification-and-Model-Checking) to examine the specification, and [experiments](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) to investigate implementations.

## Choose a history to trace

- **One value, two readers.** In [Atomic registers and ABD](https://github.com/onConsensus/website/wiki/Atomic-Registers-and-ABD), a reader first sees a value that has reached only one server. Remove the read’s write-back round and try to put the two completed reads into a legal real-time order.
- **One editor, two replicas.** In [Causal consistency and session guarantees](https://github.com/onConsensus/website/wiki/Causal-Consistency-and-Session-Guarantees), a phone changes sites before the floor plan arrives. Identify the history the new site must include before it can answer that editor. Then repeat the question for an unrelated visitor.
- **Two partitions, one booking.** In [Deterministic transaction ordering](https://github.com/onConsensus/website/wiki/Deterministic-Transaction-Ordering), an earlier booking changes what a later customer can be told even though a subsequent cancellation frees the same seat. Compare the final database state with the results returned to each customer.

## Check your understanding

**Can a linearizable read return an earlier value while a write overlaps it?** Yes, if a legal ordering places that read before the write.

**Does committing a distributed transaction atomically prevent write skew?** No. Atomic commitment and isolation require separate reasoning; continue to [transaction commit](https://github.com/onConsensus/website/wiki/Transaction-Commit-and-Consensus).

**Does rejecting requests preserve CAP availability?** Rejection can preserve safety, but it does not satisfy the successful read/write service specification used here.

## Primary references

- Herlihy and Wing, [Linearizability](https://www.cs.columbia.edu/~wing/publications/HerlihyWing90.pdf), 1990.
- Gilbert and Lynch, [Brewer's Conjecture](https://cs.nyu.edu/~apanda/classes/sp25/papers/gilbert02brewers.pdf), 2002; [Perspectives on CAP](https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer2.pdf), 2012.
- PostgreSQL, [Transaction Isolation, version 18](https://www.postgresql.org/docs/18/transaction-iso.html).
- Google Cloud, [TrueTime and external consistency](https://docs.cloud.google.com/spanner/docs/true-time-external-consistency).
- etcd, [API guarantees, version 3.6](https://etcd.io/docs/v3.6/learning/api_guarantees/).
