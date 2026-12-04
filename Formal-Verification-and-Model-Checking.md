**Formal verification makes the system's rules and the property being checked precise enough for systematic reasoning.** Its value depends on that specification matching the question you actually care about.

**Prerequisites:** [Consensus Fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals), [Fault Models and Quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums), and one protocol guide. **After reading:** distinguish a checked model from a verified implementation, interpret a counterexample, and state the limits of a verification claim.

## Separate the specification, model, and implementation

| Object | Its purpose | Example |
| --- | --- | --- |
| Property | States what must hold | At most one value is decided for a slot |
| Behavioral specification | Defines allowed initial states and transitions | Voting, message delivery, crashes, and recovery |
| Model instance | Chooses concrete parameters and exploration settings | Three replicas, two values, one slot |
| Implementation | Runs the service | Code, storage integration, serialization, and runtime |

TLA+ represents system behavior through states and steps, with temporal formulas for properties over behavior. TLC can check invariants and temporal properties of a specified model; its configuration identifies the behavior to explore and the values assigned to constants. [Lamport, *Specifying Systems* (2002)](https://lamport.azurewebsites.net/tla/book.html); [TLC model documentation](https://tla.msr-inria.inria.fr/tlatoolbox/doc/model/overview-page.html).

This separation makes an assertion reviewable. “Verified consensus” is ambiguous. “The specified agreement invariant holds for the explored three-replica model, including crash recovery that preserves votes” identifies both the claim and a critical assumption.

## Worked counterexample: a vote forgotten on restart

The following is an original, deliberately incomplete teaching model. It has one decision slot, replicas A, B, and C, and values red and blue. It is not an implementation of Raft or Paxos.

Each replica starts with `vote = none`. A `Vote(replica, value)` action is allowed only when that replica has no recorded vote. Two votes for a value allow a `Decide(value)` action that adds it to the persistent observation set `decided`. The intended invariant is:

```text
Agreement: the set decided contains at most one value.
```

Suppose the model mistakenly makes votes volatile and allows a restart to erase them:

| Step | Action | Votes A, B, C | Decided values |
| --- | --- | --- | --- |
| 0 | Initialize | none, none, none | none |
| 1 | A votes red | red, none, none | none |
| 2 | B votes red | red, red, none | none |
| 3 | Decide red | red, red, none | red |
| 4 | B crashes and restarts, losing its vote | red, none, none | red |
| 5 | B votes blue | red, blue, none | red |
| 6 | C votes blue | red, blue, blue | red |
| 7 | Decide blue | red, blue, blue | red and blue |

The final state violates the invariant. The two majorities intersect at B, but the model lets B forget its earlier commitment. Merely checking that each decision had two votes misses the problem.

For this single-slot teaching model, preserving votes across restart prevents this trace: two different two-member voter sets must intersect, and their shared replica cannot vote twice. A complete protocol must also explain progress, new rounds, membership changes, and the meaning of recovery. Fixing this small model does not supply those mechanisms.

**Status:** this trace is reasoned through on paper. No TLC execution or machine-checked proof is claimed for it.

## Read a model-checking result carefully

A counterexample is a sequence allowed by the model that contradicts the checked property. First inspect whether its actions represent permitted implementation behavior. An impossible modeled action may reveal an abstraction error; a plausible trace may reveal a design defect. Preserve the trace before changing either the property or the model.

TLC is an explicit-state checker that can check safety and liveness. [Official TLA+ tools description](https://lamport.org/tla/tools.html). A complete finite-state exploration can cover arbitrarily long executions within that finite model; it differs from searching only a bounded number of steps. Neither establishes a larger or differently constrained model without an additional argument.

For the example above, excluding crashes would remove the counterexample while leaving the recovery question unanswered. Similarly, a result for three replicas says nothing automatically about a reconfiguration mechanism absent from the specification. Record model constants, constraints, disabled actions, properties, tool version, and whether exploration completed.

## Safety and liveness need different questions

An invariant describes a condition that must remain true. A progress property asks whether something eventually happens. Weak fairness rules out indefinitely ignoring an action that remains continuously enabled; strong fairness addresses actions enabled repeatedly. Neither is an automatic property of the network or scheduler. [Lamport, *Specifying Systems*, chapter 8](https://lamport.azurewebsites.net/tla/book.html).

In the teaching model, all replicas could remain idle forever while agreement still holds. A progress claim must specify what work is eventually scheduled and delivered. Avoid assuming the desired conclusion itself, such as adding “a decision eventually occurs” as an environmental assumption when that is the property under investigation.

## Connecting proofs to running code

**Verdi** implements and verifies distributed systems in Coq using explicit network semantics and verified system transformers. Its 2015 paper supports safety verification; it does not claim liveness support for that version. Its trusted computing base includes the specification, correspondence between network semantics and reality, runtime shim, extraction, compiler, and runtime. [Wilcox and colleagues, PLDI 2015](https://homes.cs.washington.edu/~mernst/pubs/verify-distsystem-pldi2015.pdf).

**IronFleet** combines refinement between specification and protocol with verification of implementation code. Its 2015 results include safety and liveness for a replicated state-machine library and a sharded store. The paper states trusted-code and platform assumptions, message-integrity assumptions, and additional scheduling and network conditions for progress. [Hawblitzel and colleagues, SOSP 2015](https://www.microsoft.com/en-us/research/wp-content/uploads/2015/10/ironfleet.pdf).

These approaches make the connection to code an explicit proof obligation. When evaluating another implementation, ask which connection has actually been established. A model supplied beside a repository is useful evidence, but its presence alone does not demonstrate that every code path implements it.

## Check your understanding

**Can an agreement proof permit a system that never decides?** Yes; agreement is a safety property. Progress needs a separate claim and assumptions.

**What would deleting the crash action prove in the example?** A narrower claim about executions without that crash behavior, leaving recovery unresolved.

**Does a successful finite-model run establish every cluster size?** No. Generalization requires a proof, a justified abstraction, or another appropriate argument.

Continue with [Experiments and Evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) to connect properties with observable histories, and [State Machine Replication in Practice](https://github.com/onConsensus/website/wiki/State-Machine-Replication-in-Practice) to inspect implementation boundaries.

## Primary sources

- [Lamport — *Specifying Systems* (2002), especially chapters 8 and 14](https://lamport.azurewebsites.net/tla/book.html)
- [TLA+ tools — TLC and related verification tools](https://lamport.org/tla/tools.html)
- [TLA+ Toolbox — Model overview](https://tla.msr-inria.inria.fr/tlatoolbox/doc/model/overview-page.html)
- [Wilcox and colleagues — *Verdi* (2015)](https://homes.cs.washington.edu/~mernst/pubs/verify-distsystem-pldi2015.pdf)
- [Hawblitzel and colleagues — *IronFleet* (2015)](https://www.microsoft.com/en-us/research/wp-content/uploads/2015/10/ironfleet.pdf)
