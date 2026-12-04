**Prerequisites:** [fault models and quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums), plus the safety/liveness distinction in [consensus fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals).

**Learning goals:** interpret logical timestamps, reason about clock uncertainty, and identify the assumptions that turn timeout-based suspicion into eventual progress.

## Which question should the clock answer?

A timestamp, a deadline, and evidence of failure answer different questions. This guide considers non-Byzantine processes communicating by messages. For causal examples, messages are the only communication channel and participants are fixed. Timing guarantees are stated separately.

| Mechanism | Useful question | What it does not establish alone |
| --- | --- | --- |
| Physical clock | Approximately when did an event occur? | Exact global order without uncertainty assumptions |
| Lamport clock | Is an ordering compatible with causal precedence? | Whether every ordered pair is causally related |
| Vector clock | Are two recorded events causally ordered? | A shared decision or a unique winner |
| Failure detector | Which processes should currently be suspected? | Infallible knowledge merely from silence |

These distinctions follow the different models studied by [Lamport](https://lamport.azurewebsites.net/pubs/time-clocks.pdf), [Mattern](https://vs.inf.ethz.ch/publ/papers/VirtTimeGlobStates.pdf), and [Chandra and Toueg](https://www.dsc.ufcg.edu.br/~fubica/papers/FD/CT1996.pdf).

## Logical time preserves causality

The happened-before relation includes local program order, message-send before message-receive, and their transitive consequences. A Lamport clock increments for local events and advances past a received timestamp. Thus `a → b` implies `L(a) < L(b)`. The converse does not hold. Adding a process identifier breaks timestamp ties to produce an order compatible with causality; it does not create communication or agreement about unseen events. [Lamport, 1978](https://lamport.azurewebsites.net/pubs/time-clocks.pdf)

For example, two disconnected workers can independently obtain counters 8 and 12. The numerical comparison alone tells us nothing about whether the first worker's action influenced the second. A sorting rule is useful, but a replica must still know which events exist before it can safely declare a complete prefix.

## Worked example: reconstructing causal order

Use two vector components, one for process P and one for Q, initially `[0,0]`. Increment the local component for each event. On receive, merge components using maximum and then increment the receiver's component. This is a standard vector-clock convention; Mattern develops the partial-order representation. [Virtual Time and Global States](https://vs.inf.ethz.ch/publ/papers/VirtTimeGlobStates.pdf)

| Event | P's vector | Q's vector |
| --- | --- | --- |
| P sends message M | `[1,0]` | `[0,0]` |
| Q receives M | `[1,0]` | `[1,1]` |
| P performs local action A | `[2,0]` | `[1,1]` |
| Q performs local action B | `[2,0]` | `[1,2]` |

To compare vectors, require every component to be no larger and at least one to be smaller. M's send precedes B because `[1,0] < [1,2]`. A and B are incomparable: A has the larger P component, while B has the larger Q component. They are concurrent in this message history, even if a wall-clock observer saw one happen first.

Now let Q send its state to P. Q's send becomes `[1,3]`; P's receive becomes `max([2,0],[1,3]) + [1,0] = [3,3]`. That receive follows both A and B. This original trace shows why merging knowledge differs from choosing which application value should win.

Full vectors require one component per tracked participant; see [Fidge's timestamp construction](https://www.cs.uky.edu/~manivann/cs570/Fidge.pdf). Dynamic membership and omitted communication channels complicate interpretation. Logical causality cannot capture an unmodeled business relationship.

## Physical time needs an uncertainty contract

Suppose clock A reports an interval `[100,104]` milliseconds and clock B reports `[103,107]`, each guaranteed to contain the true time of its event. Their overlap prevents inferring an order from those intervals alone. If A instead reports `[100,102]` and B `[105,107]`, the disjoint intervals establish A's event before B's, provided the bounds are valid.

Spanner's 2012 design exposes clock uncertainty through TrueTime and waits past a selected commit timestamp before making the commit visible. [Spanner, §§3–4](https://www.usenix.org/system/files/conference/osdi12/osdi12-final-16.pdf)

The interval arithmetic above is a teaching example, not a latency claim about Spanner. A clock that merely looks synchronized supplies no declared error bound. If a protocol's safety argument relies on a bound, violating it invalidates that argument. Clock hardware is useful because of the contract it supports, not because a timestamp itself is proof.

## A timeout creates suspicion

Imagine a leader whose heartbeats normally arrive within 40 ms. A follower suspects it after 200 ms, but a process pause lasts 350 ms. The timeout cannot distinguish that pause from a crash on the evidence available. Increasing the threshold changes the response to this execution; it does not create a universal crash oracle.

Failure-detector theory makes the needed properties explicit. **Strong completeness** eventually makes every correct observer permanently suspect every crashed process. **Eventual weak accuracy** means that, after some time, at least one correct process is never suspected by any correct process. Chandra and Toueg show consensus with these properties, reliable communication between correct processes, and a correct majority. Mistakes about other processes can continue. [Unreliable Failure Detectors](https://www.dsc.ufcg.edu.br/~fubica/papers/FD/CT1996.pdf)

The detector is an additional assumption or abstraction. Arbitrarily chosen timeouts in a completely asynchronous execution do not automatically satisfy it. Suspecting an old leader must not independently authorize conflicting commits; the protocol's voting and recovery rules still matter.

## Partial synchrony explains eventual progress

Dwork, Lynch, and Stockmeyer examine models between known synchrony and complete asynchrony. In one, timing bounds exist but are initially unknown. In another, known bounds hold only after an unknown stabilization time. These are alternative formulations, not promises that a deployment announces when it has stabilized. [DLS, 1988](https://courses.csail.mit.edu/6.897/fall04/papers/Dwork/consensus-in-ps.pdf)

For a protocol relying on eventual synchrony, repeated elections before stabilization need not contradict its liveness theorem. Permanent disruption falls outside the eventual-progress premise. Review the actual bounds on communication and process execution, and distinguish them from separately assumed bounds on physical-clock error or drift.

Test delayed messages, process pauses, and clock problems separately. Identify which safety, recovery, or liveness assumption each fault tests in the [protocol design worksheet](https://github.com/onConsensus/website/wiki/Protocol-Design-Worksheet).

## Check your understanding

**Does a larger Lamport timestamp prove causal dependence?** No; the implication runs from causality to timestamp order.

**Do vector clocks solve consensus?** No. Identifying concurrency leaves the application's agreement rule to be implemented.

**Does eventual accuracy mean no future suspicion mistakes at all?** Not eventual *weak* accuracy: it protects at least one correct process after stabilization, not necessarily every correct process.

## Primary references

- Lamport, [Time, Clocks, and the Ordering of Events](https://lamport.azurewebsites.net/pubs/time-clocks.pdf), 1978.
- Mattern, [Virtual Time and Global States](https://vs.inf.ethz.ch/publ/papers/VirtTimeGlobStates.pdf), 1989 proceedings publication.
- Fidge, [Timestamps in Message-Passing Systems](https://www.cs.uky.edu/~manivann/cs570/Fidge.pdf), 1988.
- Corbett et al., [Spanner](https://www.usenix.org/system/files/conference/osdi12/osdi12-final-16.pdf), 2012.
- Chandra and Toueg, [Unreliable Failure Detectors](https://www.dsc.ufcg.edu.br/~fubica/papers/FD/CT1996.pdf), 1996.
- Dwork, Lynch, and Stockmeyer, [Consensus in the Presence of Partial Synchrony](https://courses.csail.mit.edu/6.897/fall04/papers/Dwork/consensus-in-ps.pdf), 1988.
