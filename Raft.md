Raft organizes a replicated log around an elected leader. Its teaching advantage is a clear separation between choosing a leader, copying log entries, and preserving previously committed decisions. **The leader coordinates the work; the protocol's voting and log rules establish its authority.**

**Prerequisites:** [Consensus Fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals) and [Fault Models and Quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums). **After reading:** trace a write and identify the risks in failover, reads, persistence, and retries.

## Model and boundaries

Raft targets a configured group of non-Byzantine servers that can crash and recover with required durable state. The standard five-member configuration can make progress with a communicating majority of three when timing permits stable leadership. It does not require every replica to respond to each operation. Delayed members can catch up later. [Raft project introduction](https://raft.github.io/).

A malicious node forging its log or intentionally breaking voting rules is outside basic Raft's model. So is an implementation that loses state the algorithm requires to survive restart.

## Mechanism in four steps

1. **Election:** a follower times out, becomes a candidate, increments its term, and requests votes. A majority elects a leader. Randomized timeouts reduce repeated split votes.
2. **Voting restriction:** each server votes at most once per term and rejects a candidate whose log is less up to date. Compare the final entry's term first, then its index.
3. **Replication:** the leader sends `AppendEntries`; followers check the preceding entry's index and term before accepting the new suffix.
4. **Commitment:** the leader can commit a current-term entry after majority replication. Earlier entries become committed with that prefix. It must not infer commitment of an old-term entry solely by counting its replicas.

Committed commands are applied in log order. A server that sees a higher term updates its term and becomes a follower. These rules work together; a majority count without the election restriction is insufficient. [Ongaro and Ousterhout, 2014, sections 5.2–5.4](https://raft.github.io/raft.pdf).

## Worked example: a successful write and a partition

Consider A–E. A is leader in term 8. The next command is `set colour = green` at index 27. Assume the write and all protocol acknowledgements obey the implementation's durability requirements.

| Event | State to inspect |
| --- | --- |
| A appends entry `(27, term 8)` | The entry is present locally; that alone is insufficient |
| B and C acknowledge matching replication | A, B, and C form a majority |
| A commits and applies index 27 | The state machine can return the operation's result |
| A becomes isolated with B | A's title does not give it a majority |
| C, D, and E elect an eligible leader | The new leadership must preserve the committed prefix |

This is an illustrative trace, not a measured benchmark. The interesting observation is that commitment concerns a particular entry and configuration, while a node's belief that it is leader can be stale.

### Follow the successful write

This diagram expands the write above. D and E are omitted because A, B, and C already form three of the five voters. The entry is from A's current term; persistence happens before the acknowledgments on which commitment depends.

```mermaid
sequenceDiagram
    participant U as Client
    participant A as Leader A
    participant B as Follower B
    participant C as Follower C
    U->>A: Set colour to green
    A->>A: Persist entry 27 in term 8
    par Replicate to B
        A->>B: Append entry 27
        B->>B: Check prefix and persist
        B-->>A: Replication accepted
    and Replicate to C
        A->>C: Append entry 27
        C->>C: Check prefix and persist
        C-->>A: Replication accepted
    end
    A->>A: Commit with three voters and apply
    A-->>U: Return operation result
    A->>B: Announce updated commit index
    A->>C: Announce updated commit index
```

The client response does not require every follower to have applied the command already. A follower applies committed entries once it learns the relevant commit index and reaches that point in its state-machine execution.

Try changing one condition at a time. What if only B acknowledged? What if A's response to the client was lost? What if D has a longer log but its last entry is from an earlier term? Write down both the durable state and the client's knowledge; they are not the same thing.

## Reads need their own protocol

A leader isolated from newer leadership must not return an old value as a linearizable read. Ongaro's dissertation describes checking current authority and ensuring that the state machine has applied the necessary committed prefix. It also explains client request tracking for retries. These are service-level requirements beyond accepting a log proposal. [Ongaro, 2014, chapter 6](https://web.stanford.edu/~ouster/cgi-bin/papers/OngaroPhD.pdf).

For a concrete API example, etcd v3.6 distinguishes default linearizable key-value operations from optional `serializable` reads that can be served locally and may be stale. Its watch API has separate guarantees. Choosing a read mode changes application semantics, not just latency. [etcd v3.6 API guarantees](https://etcd.io/docs/v3.6/learning/api_guarantees/).

## A library does not supply the entire system

The `etcd-io/raft` library leaves network and disk I/O to its caller. Integrators must process persistence, outbound messages, committed entries, and snapshots in the required order. Its documentation also distinguishes quorum-checked reads from lease-based optimizations that add clock assumptions. Read the selected library version's integration contract before optimizing the sequence. [Official library README](https://github.com/etcd-io/raft).

For a learning implementation, keep a trace with term, role, log index, commit index, and applied index. Record crashes separately from dropped messages. Use a deliberately slow replica to see whether the cluster progresses, then remove a majority to observe loss of progress. After restoring communication, compare applied commands rather than assuming that similar log lengths imply equal contents. This is a proposed exercise; no results are asserted here.

Membership changes and snapshots deserve dedicated review. A configuration change alters who may form a quorum. A snapshot changes how an earlier log prefix is represented. Neither is safely implemented by deleting files or editing an address list during an experiment.

## Check your understanding

**Can a follower safely serve any local value as a linearizable read?** No. It needs the appropriate freshness and authority protocol.

**Can an old-term entry be declared committed just because a majority now stores it?** Basic Raft uses the current-term commitment rule instead.

**Does a timed-out client know its command was never applied?** No. Retry handling must account for an uncertain outcome.

## Continue

Compare with [Paxos](https://github.com/onConsensus/website/wiki/Paxos), investigate [Governance and Upgrades](https://github.com/onConsensus/website/wiki/Governance-and-Upgrades), and use [Experiments and Evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) to design meaningful tests. The [onConsensus Raft paper guide](https://onconsensus.com/papers/in-search-of-an-understandable-consensus-algorithm/) connects this introduction to the original paper.

## Primary sources

- [Ongaro and Ousterhout — Raft extended paper (2014)](https://raft.github.io/raft.pdf)
- [Ongaro — Consensus: Bridging Theory and Practice (2014)](https://web.stanford.edu/~ouster/cgi-bin/papers/OngaroPhD.pdf)
- [Raft project — Introduction](https://raft.github.io/)
- [etcd-io/raft — Integration documentation](https://github.com/etcd-io/raft)
- [etcd v3.6 — API guarantees](https://etcd.io/docs/v3.6/learning/api_guarantees/)
