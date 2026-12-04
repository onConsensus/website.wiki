Two ticket offices can count visitors independently. Each office can also promise a customer the last seat. Both records can converge after the network recovers, but only one of those applications can honor everything it promised. To decide where coordination belongs, write down what a successful operation promises the person who requested it.

## Worked example — counting arrivals

Suppose two entrances, East and West, each record arrivals for an exhibition. They use a *grow-only counter*, a state-based conflict-free replicated data type (CRDT). Each replica holds a copy of the state and periodically merges state received from its peers. The counter has two components, one per entrance. Each entrance increments only its own component. A reader adds the components. When replicas exchange their state, they keep the larger value in each position.

| Event | East replica | West replica |
| --- | --- | --- |
| Both entrances have exchanged counts | (3, 1) | (3, 1) |
| The link goes down. East records two more arrivals and West records three. | (5, 1) | (3, 4) |
| West receives East’s snapshot | (5, 1) | (5, 4) |
| East receives West’s updated snapshot | (5, 4) | (5, 4) |

The final total is nine. Adding the two snapshots from the second row would count their four shared arrivals twice. Taking the larger component retains the latest count from each entrance. An older snapshot arriving tomorrow cannot reverse the result. This merge is associative, commutative and idempotent, so grouping, delivery order and repeated delivery leave the result unchanged. Eventual convergence still requires each surviving replica to learn the updates. [Shapiro and colleagues, *Conflict-free Replicated Data Types*](https://perso.lip6.fr/Marc.Shapiro/papers/2011/CRDTs_SSS-2011.pdf#page=1)

The writer identity matters. If two restarted East devices both start from five and independently advance to six, merging their snapshots produces six. One arrival disappears. A replacement needs exclusive use of the recovered component or a fresh component identity. A second distinction matters at the entrance itself. Replaying a snapshot is safe. Processing the same admission request twice can increment the component twice. An application promising one count per ticket needs a way to recognize that ticket on retry.

## Test the promise before accepting a write

An *invariant* is a condition every valid application state must satisfy. To test *invariant confluence*, start with a common valid state. Let two replicas independently execute allowed transactions, each preserving the condition locally. Merge the results. For the transactions to be invariant confluent, every reachable pair with a common ancestor must still satisfy the condition after merging. A single failing pair establishes a coordination boundary for those operations and that merge rule. [Bailis and colleagues, *Coordination Avoidance in Database Systems*, §4](https://www.vldb.org/pvldb/vol8/p185-bailis.pdf)

Take one unreserved seat. East confirms it to Ada while West confirms it to Bo. Each replica stores one confirmation. Set union preserves both confirmations and violates the rule that a seat has at most one confirmed holder. A deterministic tie-breaker could eventually show Ada on every screen, but Bo already received a confirmation. If the product can offer tentative requests, it can acknowledge receipt locally and issue confirmation after choosing a holder. That changes what the first response promises.

## Exercise — allocating a fixed supply

East and West must issue at most ten admission passes between them during a network outage. Before the outage, six uniquely numbered passes go to East and four to West. Each entrance has exclusive, durable control of its own passes. East issues six, West issues two, and a seventh customer arrives at East. Can East immediately confirm admission? Can West serve another customer?

**Answer.** East has exhausted its six rights. It can queue the request, direct the customer to West, or wait for a transfer. West can serve two more. Local issuance stays within the global limit because the entrances spend disjoint rights. A transfer must make a pass unspendable at the sender before the recipient can spend it, including across retries and crashes. The cost of allocating rights in advance is visible here. Two unused passes exist, and the partition determines who can use them.

Related reading · [Consistency and CAP](https://github.com/onConsensus/website/wiki/Consistency-and-CAP) · [Transaction Commit and Consensus](https://github.com/onConsensus/website/wiki/Transaction-Commit-and-Consensus)