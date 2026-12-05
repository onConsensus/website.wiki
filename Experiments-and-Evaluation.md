**A credible evaluation connects a stated guarantee to an observable failure condition and a reproducible workload.**

This page proposes learning exercises and a research reporting method. **The experiments below have not been run as part of this wiki. There are no benchmark results to infer from them.** Use a disposable local cluster or simulator whose implementation and configuration you record.

## Decide what a result would mean

Separate four questions before collecting numbers:

| Question | Example evidence | What it cannot establish alone |
| --- | --- | --- |
| Does the protocol preserve its invariant? | A proof or model-checking result within stated assumptions | That an arbitrary implementation matches the model |
| Does the implementation obey its contract in the tested history? | Operation history and consistency checker | Correctness for every possible execution |
| Does the system recover under a chosen fault? | Fault timeline, restored quorum, observed progress | Liveness under every network schedule |
| Is performance acceptable for this workload? | Latency distribution, successful completion rate, resources | A universal ranking across workloads or security models |

Jepsen's [testing framework](https://github.com/jepsen-io/jepsen) records workloads and faults and evaluates observed histories. Its [checker API](https://jepsen-io.github.io/jepsen/jepsen.checker.html) distinguishes successful validation, failure, and cases where a checker cannot establish a result. Treat an unknown or timed-out analysis as inconclusive.

## Exercise 1 — Majority partition

**Question:** can the system keep one coherent committed history while some machines cannot communicate?

Use a disposable five-voting-node etcd cluster, recording its exact version and configuration, and a client that records every request and response. Start with a stable leader and successful writes. Partition the nodes into groups of three and two, leaving the old leader in the smaller group. Continue issuing requests to both groups. Heal the partition and compare committed histories.

**Expected behavior under the model:** the two-node side cannot form a majority to commit new entries. The three-node side can progress after leader election when communication and timing permit it. A previously committed entry must not be replaced by a conflicting entry. Uncommitted suffixes can differ and later be repaired. These expectations are described in [etcd's documented failure modes](https://etcd.io/docs/v3.6/op-guide/failures/); verify the documentation for the version you run.

Record more than whether requests succeeded. Keep the election terms, commit indexes, durable-log events, client retries, and the time at which communication was restored. Specify the read mode: a permitted stale local read is different from a violated linearizable-read contract.

## Exercise 2 — The reply that never arrives

**Question:** what happens if a command commits but its response is lost?

Use an increment operation with a stable request identifier. Drop the response after the system applies the command, then retry with the same identifier. Inspect the resulting state and the duplicate-detection record. Repeat after a leader change and after restoring a node from a snapshot.

The proposed application contract is one logical increment for one request identifier, including retries. If the system does not offer this contract, document the actual behavior instead of calling it a consensus violation. Request deduplication and replicated client state are discussed in [Ongaro's dissertation, chapter 6](https://web.stanford.edu/~ouster/cgi-bin/papers/OngaroPhD.pdf).

**Worked example:** starting at zero, request `client-7/42` asks for `+1`. A lost response followed by a retry should leave the counter at one under the stated deduplication contract. A second request, `client-7/43`, should take it to two. Consensus can consistently order two copies of a command; the application must decide whether those copies represent one logical request.

## Exercise 3 — Check a history, not just final state

For a register starting at zero, record:

| Event order | Operation |
| --- | --- |
| 1 | Client A invokes `write(1)` |
| 2 | Client A receives success |
| 3 | Client B invokes `read()` |
| 4 | Client B receives `0` |

With no other write, this history violates a linearizable-register contract: the completed write must precede the later read. If the read overlaps the write instead, returning zero may be legal. [Herlihy and Wing's original paper](https://cs.brown.edu/~mph/HerlihyW90/p463-herlihy.pdf) defines linearizability; [Jepsen's explanation](https://jepsen.io/consistency/models/linearizable) makes the real-time constraint explicit.

A final value of one does not repair the illegal observation. Include invocation and completion events, distinguish timeouts from definite failures, and preserve unresolved operations for the checker rather than discarding them.

## Exercise 4 — Quorum evidence under equivocation

In a teaching model with four equal-weight validators and a three-vote certificate, let one validator sign conflicting proposals. Enumerate every three-member signer set and their intersections. Show that any two such sets intersect in at least two validators, so at least one intersection member is honest if at most one is faulty.

Then ask what voting and locking rules prevent that honest member from supporting incompatible certificates across rounds. Intersection is necessary evidence, but it is not an entire protocol. Use [Byzantine consensus](https://github.com/onConsensus/website/wiki/Byzantine-Consensus) and its primary sources for the rules; this enumeration does not prove an implementation safe.

## Report performance without hiding the workload

Record the implementation commit, configuration, hardware, topology, node and fault counts, payload size, transaction validation cost, batching, offered load, run duration, warm-up, independent repetitions, and random seeds. Separate submitted, accepted, committed, and finalized operations. Report unsuccessful and unresolved operations alongside successful ones.

At minimum, show throughput and p50/p95/p99 latency against offered load, with the measurement endpoint defined. Compare like-for-like guarantees. Report CPU, memory, disk, and network use when they explain the bottleneck. These are this wiki's proposed reporting conventions, not claims of a standardized benchmark.

## Evaluate a protected ML service

Use [Reproducible experiments for secure machine learning](https://github.com/onConsensus/website/wiki/Reproducible-Experiments-for-Secure-Machine-Learning) to separate the floating-point baseline, a plaintext reference for the encoded model, and the protected implementation. Run all three on the same cases. Record output agreement, task performance, and end-to-end latency separately.

For a detector, also record the unit that receives a label and the analyst’s daily review capacity. The [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab) includes a six-session, runnable comparison at a fixed review budget. [Evaluating machine learning for intrusion detection](https://github.com/onConsensus/website/wiki/Evaluating-Machine-Learning-for-Intrusion-Detection) and [Security monitoring for model drift](https://github.com/onConsensus/website/wiki/Security-Monitoring-for-Model-Drift) show why a change in population or traffic mix can change the apparent result.

## Reusable result template

```text
Question and falsifiable claim:
Protocol/version and implementation commit:
Failure, timing, cryptographic, and trust assumptions:
Workload and measurement endpoints:
Hardware, topology, configuration, and seeds:
Fault schedule and recovery conditions:
Safety oracle and liveness observation window:
Observed result, checker status, and raw artifacts:
Repetitions, uncertainty, and excluded data:
Limitations and next experiment:
```

For formal study, begin with Lamport's [Specifying Systems](https://lamport.azurewebsites.net/tla/book.html) and its TLC material. Keep a model's bounds and fairness assumptions with its results. Passing bounded exploration does not establish behavior outside that model.

**Self-check:** Does “all nodes ended with the same value” establish linearizability? **No.** Does a timed-out request definitely have no effect? **No.** Does a stopped minority necessarily indicate a bug? **No; withholding a commit may be required for safety.**

[Next: Research library](https://github.com/onConsensus/website/wiki/Research-Library) · [Home](https://github.com/onConsensus/website/wiki/Home)
