Two services can each be healthy while the work they coordinate makes no progress. One transaction holds a resource needed by another, while waiting for a resource that the other holds. A wait-for graph describes these dependencies, but its edges must represent the actual waiting rule and a compatible view of the execution.

## Define the waiting model

Write P → Q when P is blocked on an action or resource controlled by Q. The following examples assume noncrashing processes, reliable FIFO communication, and no external cancellation or forced resource release. Resource holders release resources when their application execution permits it. A process blocked on application work can still participate in deadlock detection.

In an AND wait, P needs every outstanding dependency satisfied. With single-instance resources and these assumptions, a directed cycle blocks its members. In an OR wait, any one alternative can allow progress. A cycle is insufficient if a process has an alternative that can still complete. Chandy, Misra, and Haas distinguish resource and communication models and give different distributed detection procedures in [Distributed Deadlock Detection](https://cse.iitkgp.ac.in/~agupta/distsys/Deadlock-ChandyMishraHaas.pdf).

Mixed conditions, such as “A and either B or C,” require their logical structure to be represented. Flattening every request into an ordinary cycle test loses that information.

## Worked example: a cycle with an escape

Suppose P waits for a response from either Q or R. Q waits for P. R is running and can send the requested response independently.

| Process | Waiting condition | Relevant consequence |
|---|---|---|
| P | Q OR R | R can unblock P. |
| Q | P | P can later unblock Q. |
| R | None | R supplies an escape from the apparent cycle. |

The graph contains P → Q → P, but that cycle does not establish deadlock. After R responds, P resumes and can satisfy Q.

Now change P's condition to Q AND R. R's response removes only one dependency; P still needs Q, and Q still needs P. Under the stated model, neither can perform the action that releases the other.

For the OR case, a sound detector must account for every possible escape, including relevant messages already in transit. A closed set of blocked processes whose alternatives all depend on that same set, with no enabling message in transit, supplies the necessary kind of evidence.

## How a phantom cycle appears

Consider a second illustrative execution involving exclusive resources X and Y:

1. P holds Y and waits for X, held by Q. A collector records P → Q.
2. Q releases X. Its grant reaches P; P resumes and acknowledges receipt.
3. After that acknowledgment, Q requests Y and waits for P. The collector records Q → P while retaining its old P → Q edge.

The collector reports a cycle even though these two waits never coexist. This is a phantom deadlock created by combining observations from incompatible times. P is running and can release Y.

Chandy and Lamport's [Distributed Snapshots](https://lamport.azurewebsites.net/pubs/chandy.pdf) treats deadlock as a stable-property detection problem under the relevant execution assumptions. A snapshot records process states and channel states. A collection of local graphs without their communication context is insufficient. Deadlock-specific algorithms instead propagate probes or queries while maintaining the dependency and waiting-state conditions their proofs require.

## Detection and recovery

Detection establishes a condition; recovery changes the execution. For a transaction service, record the affected transaction identifiers and current dependency evidence before requesting an abort. Resource release must follow the transaction manager's recovery rules. A timeout can trigger investigation without proving that a dependency cycle exists.

## Exercise

P waits for Q OR R, while both Q and R wait for P. All three are blocked, and no enabling message is in transit. Can the earlier escape argument still apply?

**Answer.** No. Both alternatives now lead back to P. Under the stated assumptions, none can resume to supply the action another needs. External cancellation or failure recovery could change the situation, but those actions are outside this deadlock model.

Related reading · [Distributed Snapshots and Consistent Cuts](https://github.com/onConsensus/website/wiki/Distributed-Snapshots-and-Consistent-Cuts) · [Transaction Commit and Consensus](https://github.com/onConsensus/website/wiki/Transaction-Commit-and-Consensus)
