Suppose four validators help decide the next ledger entry. Each operator can name the combinations of validators it trusts. Whether the network can reach agreement now depends on how those choices fit together. **Federated Byzantine agreement** (FBA) is the model David Mazières introduced to describe that relationship. The Stellar Consensus Protocol (SCP) uses it to reach agreement on a value for each slot. [Mazières, *The Stellar Consensus Protocol*, §§3 and 6](https://stellar.org/papers/stellar-consensus-protocol.pdf)

## From one validator’s slices to a network quorum

A **quorum slice** is a set a particular validator considers sufficient to support a statement. Every slice includes the validator choosing it. A validator may choose several alternative slices. A **quorum** is a nonempty set in which every member can find at least one of its own slices entirely inside the set. To test a proposed quorum, take each member in turn and check its choices. A list that satisfies one member can still leave another waiting for someone outside the list. [Mazières, §3.1](https://stellar.org/papers/stellar-consensus-protocol.pdf)

**Quorum intersection** means that every two quorums overlap. In a Byzantine setting, a shared validator might send contradictory statements. To reason about safety, one must ask who remains in the overlap under the assumed failures. Availability raises a separate question. Which validators can still find a quorum when specific peers stop responding? The formal literature calls a validator *intact* when it belongs to a surviving group that retains the quorum and intersection properties required by the protocol. Even a correctly behaving validator can lose that protection through its trust choices. [García-Pérez and Gotsman, *Federated Byzantine Quorum Systems*, §3](https://doi.org/10.4230/LIPIcs.OPODIS.2018.17)

## Worked example — four validators with different dependencies

Each cell in the second column lists complete alternatives. For example, A can use either the first three-member set or the second one.

| Validator | Available slices |
| --- | --- |
| A | {A, B, C} or {A, C, D} |
| B | {A, B, C} |
| C | {A, B, C} or {A, C, D} |
| D | {A, C, D} |

Start with {A, B, C}. A and C can both use their first choice, and B’s only slice also fits. This group is a quorum. The same check gives another quorum, {A, C, D}. The four-member set works too. No pair can be a quorum because every slice requires three members. The remaining triples each omit A or C, which appears in every slice. We have found all the quorums, and each contains both A and C.

Now take B offline. A, C and D still have a quorum they can use if they can exchange messages and the protocol’s timing conditions hold. Bring B back and take A offline instead. Three validators again remain, but each needs A in every slice. They cannot form a quorum. A single outage therefore has two different consequences depending on which validator fails.

## How SCP uses the trust structure

SCP’s nomination protocol identifies candidate values for a slot. Its ballot protocol uses federated voting to converge on a value a node can **externalize**, meaning it can deliver that value as the slot’s decision. The table above lets us check which groups can participate in these decisions. Predicting a particular decision also requires the proposed values and the protocol’s voting history. A formal analysis of SCP explains how federated voting supports agreement and why progress guarantees apply to intact participants under the stated timing assumptions. [Mazières, §6](https://stellar.org/papers/stellar-consensus-protocol.pdf) · [García-Pérez and Schett, *Deconstructing Stellar Consensus*](https://doi.org/10.4230/LIPIcs.OPODIS.2019.5)

## Exercise

Keep the original slices and give D one additional choice, {D}. What happens to quorum intersection? Can A, B and C still form a quorum?

**Answer.** D alone is now a quorum because its new slice fits inside the singleton set. A, B and C retain their original quorum. Those two quorums have no member in common. Their ability to form independently removes the structural overlap that previously linked their decisions. It also illustrates why a single operator changing its configuration can alter the network’s agreement assumptions even when every other operator keeps the same settings.

Related reading · [Byzantine Consensus](https://github.com/onConsensus/website/wiki/Byzantine-Consensus) · [Fault Models and Quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums)