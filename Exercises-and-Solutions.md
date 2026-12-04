**Practice identifying the exact guarantee a trace supports. Every exercise includes its assumptions and a worked solution.**

These are original teaching exercises, not benchmark results or an implementation test suite. Try each problem before reading its solution. The linked wiki pages explain the relevant definitions and primary sources.

## 1. Majority arithmetic

**Model.** Seven fixed replicas; each quorum contains four distinct replicas. The problem concerns set intersection only.

**Question.** What is the smallest intersection of two quorums? Give a concrete pair that attains it. Would this arithmetic alone establish Byzantine safety against one faulty replica?

**Solution.** Two four-element subsets of a seven-element universe overlap in at least `4 + 4 - 7 = 1` member. `{A,B,C,D}` and `{D,E,F,G}` attain the bound. If D is Byzantine, that entire intersection can be faulty. Majority arithmetic alone therefore supplies no honest witness common to these two certificates. A protocol must specify both its intersection requirement and what honest witnesses remember and refuse to sign.

**Extension.** With five-member quorums, the intersection is at least three. If at most two replicas are Byzantine, at least one intersection member is honest. This is one ingredient of a safety argument; round transitions still need rules. See [Fault models and quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums).

## 2. A read history with one forbidden answer

**Model.** A linearizable register starts at `x=0`. Only the operations below occur.

| Event | Observation |
| --- | --- |
| 1 | Client A invokes `write(1)` |
| 2 | A receives success |
| 3 | Client B invokes `read()` |
| 4 | B receives `0` |

**Question.** Can any legal linearization explain the history? What changes if B's read started before event 2 and overlapped the write?

**Solution.** In the listed history, the completed write must precede the later read. There is no intervening write of zero, so the read cannot return zero. If the operations overlap, the read may be ordered before the write and return zero, provided the full history admits that ordering. Wall-clock response order alone does not order overlapping operations.

**Extension.** Add `write(2)` overlapping the read. Enumerate the possible positions of the read in the legal sequential history. State which returned values each position permits. See [Consistency and CAP](https://github.com/onConsensus/website/wiki/Consistency-and-CAP).

## 3. A timeout and a duplicated charge counter

**Model.** A fictional replicated service executes `increment(invoice_count)` exactly as written. Its counter starts at 10. A request commits and increments it, but its reply is lost. The client retries with a new request ID; that request also commits.

**Question.** What is the final value? Has consensus necessarily failed? How could the API make this retry safe?

**Solution.** The value is 12. Both commands can occupy one perfectly consistent history; agreement does not imply that two submissions represent one business intent. Give the logical operation a stable identifier. Atomically store that identifier, its result, and the business mutation. A repeated identifier with the same parameters returns the stored outcome; a repeated identifier with different parameters must be rejected or otherwise handled by an explicit contract.

The retention rule matters. If the service forgets the identifier while a retry is still permitted, the old request may become executable again. State when clients may retry and when deduplication records may be removed. See [State-machine replication in practice](https://github.com/onConsensus/website/wiki/State-Machine-Replication-in-Practice).

## 4. Two prepared participants

**Model.** A basic two-phase commit transaction has coordinator C and participants P and Q. Both participants have durably prepared and voted yes. C becomes unreachable. P has no durable final decision or other evidence of a decision.

**Question.** Can P safely decide to abort solely because its timeout expired?

**Solution.** No. P cannot distinguish a coordinator that failed before deciding from one that durably committed and informed Q before becoming unreachable. An unconditional local abort could conflict with Q's commit. P needs the protocol's recovery procedure and decision evidence. Replicating the coordinator's state can improve its recoverability, but that is an additional mechanism, not information supplied by a timeout.

**Extension.** Change the trace so P has not voted yes and can still reject preparation under the protocol. Explain why that state carries a different obligation from “durably prepared.” See [Transaction commit and consensus](https://github.com/onConsensus/website/wiki/Transaction-Commit-and-Consensus) and [Gray and Lamport, Consensus on Transaction Commit](https://arxiv.org/pdf/cs/0408036).

## 5. Weighted certificates

**Model.** Four validators have weights A=40, B=30, C=20, D=10. A certificate requires **strictly more than** two-thirds of total weight. Each validator's weight is counted once.

**Question.** Which pairs form certificates? Can exactly two-thirds be sufficient? What does a pair's cardinality tell you?

**Solution.** Total weight is 100, so the threshold is greater than `66⅔`. Only A+B reaches it among pairs, with 70. A+C has 60; A+D and B+C have 50; B+D has 40; C+D has 30. Exactly two-thirds is insufficient under the stated strict inequality. Counting two validator names is not a substitute for summing their voting weights.

Two qualifying sets overlap in more than one-third of total weight by inclusion-exclusion. Turning that fact into a safety theorem still requires an adversarial-weight bound and the protocol's voting and locking rules. See [Tendermint and CometBFT](https://github.com/onConsensus/website/wiki/Tendermint-and-CometBFT).

## 6. Changing membership

**Model.** An old configuration is `{A,B,C}` and a proposed new configuration is `{C,D,E}`. A naive implementation immediately accepts any majority of either configuration, without a transition protocol.

**Question.** Exhibit disjoint quorums and explain the missing safety obligation.

**Solution.** `{A,B}` is an old majority and `{D,E}` is a new majority. They are disjoint even though the full configurations share C. The implementation has not ensured that a decision authorized under one configuration constrains later decisions under the other. It needs a defined reconfiguration protocol, including when the new configuration becomes effective and how decision history transfers. “There is one shared member” does not establish quorum intersection.

See [Governance and upgrades](https://github.com/onConsensus/website/wiki/Governance-and-Upgrades). Do not invent a configuration change by combining rules from different protocol variants.

## 7. Logical time is not a delivery receipt

**Model.** Process A stamps a local event with Lamport time 12. Process B stamps an event with Lamport time 19. No communication history is supplied.

**Question.** Does `12 < 19` prove A's event caused B's event? Does B's timestamp prove a quorum accepted anything?

**Solution.** Neither conclusion follows. Lamport clocks preserve the direction of the happened-before relation, but comparing scalar timestamps does not establish its converse. A timestamp is also not a quorum certificate. To justify either claim, supply the relevant message dependencies or acknowledgments and the protocol rules interpreting them. See [Time, clocks, and failure detectors](https://github.com/onConsensus/website/wiki/Time-Clocks-and-Failure-Detectors) and [Lamport, 1978](https://lamport.azurewebsites.net/pubs/time-clocks.pdf).

## 8. Availability evidence and ordering evidence

**Model.** A hypothetical DAG-based protocol has a valid certificate establishing that a batch can be retrieved under its stated fault model. Its ordering mechanism has not yet decided where that batch belongs.

**Question.** May the application declare the batch's position final? What additional evidence is missing?

**Solution.** The certificate establishes the defined availability property. It does not, under this model, select a unique final position. The application needs the ordering protocol's decision evidence, including the rules that prevent conflicting orders across rounds. A DAG edge, data certificate, execution result, and finalized ordering are different objects. See [DAG-based consensus](https://github.com/onConsensus/website/wiki/DAG-Based-Consensus).

## 9. A green model-checker run

**Model.** You exhaustively explored a finite model containing three replicas, two commands, and no restarts. The checker found no invariant violation.

**Question.** Which claim is justified: correctness of the explored model, correctness for arbitrary cluster sizes, or correctness of a production implementation with restart recovery?

**Solution.** The result supports the checked invariant over the explored model, subject to the correctness of the model, configuration, and checker. It does not supply a parameterized proof or validate transitions omitted from the model. Add a recovery transition only when you can state the persisted state and the information lost on restart. Preserve the original configuration and result when reporting the expanded run. See [Formal verification and model checking](https://github.com/onConsensus/website/wiki/Formal-Verification-and-Model-Checking).

## Assess your answers

For each exercise, award yourself one point for naming the model, one for identifying the decisive event or inequality, and one for stating what remains unproved. This is a study rubric, not a certification. Revisit any answer that relies on “eventually,” “confirmed,” “majority,” or “exactly once” without specifying the relevant rule.

For hands-on work, continue to [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation). For a larger synthesis exercise, complete the [Protocol design worksheet](https://github.com/onConsensus/website/wiki/Protocol-Design-Worksheet).
