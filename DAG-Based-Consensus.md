A directed acyclic graph (DAG) records relationships between messages. Byzantine consensus designs can use it to separate distributing transaction data from deciding its order. **A DAG supplies a partial order; consensus still needs rules that make correct participants choose a compatible final order.**

**Prerequisites:** [Byzantine Consensus](https://github.com/onConsensus/website/wiki/Byzantine-Consensus) and [Data Availability and Rollups](https://github.com/onConsensus/website/wiki/Data-Availability-and-Rollups). **After reading:** distinguish availability certificates from finality and explain why asynchronous and partially synchronous DAG protocols have different liveness assumptions.

## Scope and assumptions

This page covers the Narwhal, Tusk, DAG-Rider, and Bullshark research family; other DAG ledgers can use different mechanisms.

The cited protocols use a known committee with fewer than one third Byzantine participants. Their graphs are built through specified broadcast or certification mechanisms; receiving arbitrary hash-linked messages is insufficient. The asynchronous models still require eventual delivery between correct parties. Randomized consensus also depends on its shared-coin construction. A graph cannot compensate for violating these assumptions. [DAG-Rider, sections 2 and 4](https://arxiv.org/html/2102.08325v2).

The examples keep committee membership fixed; reconfiguration requires additional rules.

## Narwhal: make data retrievable before ordering it

Narwhal provides a distributed mempool with availability and causal-history properties. Validators disseminate batches and obtain certificates; later messages can refer to digests instead of repeating entire payloads. Its design separates a validator's primary from workers distributing batches. A certificate supports later retrieval under the fault assumptions.

References identify a vertex's causal history without deciding the execution order of every pair of concurrent transactions. Narwhal can therefore serve a separate ordering protocol, including the paper's Narwhal-HotStuff construction. [Danezis et al., sections 2–4](https://arxiv.org/html/2105.11827v4).

Imagine two available batches containing competing transfers from the same balance. Availability answers whether their bytes can be obtained. Ordering decides which is considered first; application execution decides whether each transfer succeeds. Calling both batches “available” cannot make two mutually incompatible expenditures valid.

## Which protocol provides which property?

| Design | Role and timing distinction |
| --- | --- |
| Narwhal | Dissemination, availability, and causal history; not a complete total-order consensus protocol by itself |
| Tusk | Adds randomized asynchronous ordering to Narwhal; a shared coin helps choose leaders after relevant DAG structure exists |
| DAG-Rider | Asynchronous Byzantine atomic broadcast built from reliable broadcast, a structured DAG, and shared randomness |
| Full Bullshark | Asynchronous protocol with a path optimized for timely communication and a randomized fallback |
| Partially synchronous Bullshark | Separate deterministic variant whose progress requires eventual synchrony; timers influence DAG advancement |

Tusk's order is computed by interpreting the DAG rather than adding a conventional vote exchange after every data batch. “No additional ordering messages” does not remove broadcast, certificate, or randomness costs. [Narwhal and Tusk, section 5](https://arxiv.org/html/2105.11827v4).

The distinction between Bullshark variants is explicit in the original paper. The simplified partially synchronous presentation should not be cited as evidence of deterministic termination in a fully asynchronous network. [Spiegelman et al., Bullshark, sections 5–6](https://arxiv.org/pdf/2201.05677).

## How a DAG carries ordering evidence

In the simplified partially synchronous Bullshark presentation, a round contains at most one vertex per participant. A vertex references at least `n − f` vertices from the preceding round. Correct local views must include a vertex's causal history, and cannot disagree about the contents of the same participant's vertex in the same round.

Designated vertices in even rounds act as anchors. Edges from the following round can support an anchor. The algorithm checks that support through later vertices, then walks backward through anchor reachability and orders previously unordered history deterministically. These steps keep a slower observer from skipping an anchor that another observer may already have committed. [Bullshark: The Partially Synchronous Version, section 2](https://sonnino.com/papers/bullshark-simple.pdf).

## Worked trace: evidence hidden inside references

This original example instantiates that ordering rule with seven validators, A–G, and `f = 2`. Every new vertex has at least five preceding-round references. Assume all earlier anchors are already ordered.

| Observation | What it establishes |
| --- | --- |
| E's round-8 vertex is the designated anchor | It is a candidate ordering point, not yet a decision |
| A9, C9 and F9 each reference E8 | Three distinct round-9 vertices support E8 |
| An observer has received only A9 and C9 | Its local evidence is incomplete |
| The observer admits a round-10 vertex referencing A9, B9, C9, D9 and F9 | The required causal history includes the three supporting vertices |
| The round-10 check finds those three votes | It reaches the `f + 1` support condition for E8 |

Any five-member round-9 parent set intersects the three-member supporting set: `5 + 3 − 7 = 1`. Every round-10 vertex consequently has a path back to E8, and that path propagates to subsequent rounds.

Three arbitrary signatures would be an inadequate replacement: the argument also requires consistent vertices, complete causal histories, and prescribed ordering rules.

For two concurrent batches in E8's history, observers must use the same deterministic traversal, rather than arrival order. Otherwise, they could execute competing transfers in opposite orders. The graph gives common evidence; traversal turns it into reproducible execution input.

## Limits and experiments

**Availability is not finality.** Record separate timestamps for batch receipt, certification, ordering, and application execution. This proposed measurement exposes where waiting occurs instead of reporting all stages as one “confirmation” number.

**Parallel dissemination is not automatically parallel execution.** Use two workloads: independent account updates and conflicting updates to one account. Compare what the executor can safely parallelize after ordering.

**Storage policy affects inclusion claims.** Bullshark discusses the tension between discarding old DAG data and guaranteeing inclusion despite arbitrarily delayed messages. Its bounded-memory fairness claims require timing qualifications. Avoid promising every submitted transaction a fixed deadline merely because batches are certified. [Bullshark, section 7](https://arxiv.org/pdf/2201.05677).

**Local computation still matters.** Track signature verification, missing-history retrieval, and backlog. Distribution can continue while ordering or execution falls behind. These are proposed experiments, not benchmark results.

## Check your understanding

**Does a certificate mean a transaction executed successfully?** No; retrieval, ordering, and application success are different properties.

**Can two valid DAG topological orders differ?** Yes. Concurrent vertices can be arranged differently, which is why a shared ordering rule is required.

**Does partially synchronous Bullshark inherit asynchronous liveness from its full variant?** No. Use the assumptions and proof of the selected variant.

## Continue and primary sources

Design a comparison using [Experiments and Evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation), then record assumptions in the [Protocol Design Worksheet](https://github.com/onConsensus/website/wiki/Protocol-Design-Worksheet).

- [Danezis et al. — Narwhal and Tusk (EuroSys 2022)](https://arxiv.org/abs/2105.11827)
- [Keidar et al. — All You Need is DAG (PODC 2021)](https://arxiv.org/abs/2102.08325)
- [Spiegelman et al. — Bullshark (CCS 2022)](https://arxiv.org/abs/2201.05677)
- [Spiegelman et al. — Bullshark: The Partially Synchronous Version (2022)](https://arxiv.org/abs/2209.05633)
