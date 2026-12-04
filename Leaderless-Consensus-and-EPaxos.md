Two readers ask different library branches to reserve the same copy of a book. A third reader wants a different book. Which requests must every branch handle in the same order? Egalitarian Paxos (EPaxos) starts from that question. Any replica can coordinate an incoming command. Replicas agree on the ordering constraints that matter to the application, giving clients in different regions a way to submit work locally. [Moraru, Andersen and Kaminsky, SOSP 2013](https://www.cs.cmu.edu/~dga/papers/epaxos-sosp2013.pdf)

## Which commands interfere?

Two commands **commute** if swapping them preserves both the resulting state and the reply each caller receives, for every reachable starting state. One counterexample establishes **interference**. Two read-only requests for the same book can commute. Reserving a copy and reading its availability can interfere even though only one command writes. A service can conservatively classify an uncertain pair as interfering. That choice introduces extra ordering work. Overlooking a real conflict can give readers incompatible answers. [Original EPaxos paper, §§4.1 and 5](https://www.cs.cmu.edu/~dga/papers/epaxos-sosp2013.pdf)

The application’s promises determine this classification. Reservations for separate copies are independent if each operation inspects just its own copy. Introduce a rule that each member may hold only one reservation, and requests by the same member now share a piece of state. Different book identifiers alone no longer establish independence.

## From a proposal to an executable command

A replica acts as leader for the command it receives. It proposes dependencies and a sequence number. Peers compare these with commands they already know and report their ordering information. Matching information from the required fast quorum can allow a commit after one inter-replica round trip. When peers report different dependencies, the coordinator can combine them and seek acceptance in an additional round. The original design assumes crash failures. Its progress condition requires a reachable majority and messages that eventually arrive within the relevant timeouts. [Original EPaxos paper, §§4.2–4.4](https://www.cs.cmu.edu/~dga/papers/epaxos-sosp2013.pdf)

Commit fixes a command and its ordering information. Execution may still wait for a dependency to commit. Dependencies can even form a cycle when concurrent commands name each other. Replicas group mutually reachable commands into a *strongly connected component*. They process prerequisite components first, then order commands inside each component by sequence number with a common tie-break rule. A later performance study measured delays between commit and execution, including for commands committed on the fast path. [EPaxos execution algorithm, §4.3.2](https://www.cs.cmu.edu/~dga/papers/epaxos-sosp2013.pdf) · [Tollman, Park and Ousterhout, NSDI 2021](https://www.usenix.org/conference/nsdi21/presentation/tollman)

## Worked example — two books, three readers

Suppose each copy is initially free and the service enforces only one rule, that each copy has at most one holder. A successful reservation returns “reserved” and gives that reader the copy. A later attempt returns “already taken.”

| Command | Request | One possible committed dependency set |
| --- | --- | --- |
| A | Ada reserves copy 7 | Empty |
| B | Ben reserves copy 7 | A |
| C | Chen reserves copy 9 | Empty |

These are overlapping requests. Suppose the replicas have agreed on the table. One branch may execute C, A, B. Another may execute A, B, C. Both give copy 7 to Ada and copy 9 to Chen, and both tell Ben that copy 7 is taken. Executing B before A would give Ben the book and change two readers’ replies. If a branch learns that B committed while it still lacks A, the dependency tells it exactly which command it needs before it can answer Ben.

## What later correctness work established

Recovery matters when a command’s coordinator stops midway. Pierre Sutra identified a case in the original TLA+ specification and Go implementation where replicas could disagree on a command’s dependencies across ballots, breaking linearizability. Ryabinin, Gotsman and Sutra later presented **EPaxos\***, a distinct variant with a revised recovery procedure and a correctness proof. The proof applies to that variant. [Sutra, 2019](https://arxiv.org/abs/1906.10917) · [Ryabinin, Gotsman and Sutra, OPODIS 2025](https://doi.org/10.4230/LIPIcs.OPODIS.2025.22)

## Exercise

Two clients increment the same unbounded integer counter, initially 10. Each call returns the new value. Can the service treat the commands as commuting? What changes if both calls return only a fixed acknowledgement?

**Answer.** Either order produces 12. In the first version, whichever client runs first receives 11 and the other receives 12. Swapping them changes each caller’s result. With a fixed acknowledgement and no other side effects, both orders produce the same state and the same replies, so the two increments commute.

Related reading · [Paxos](https://github.com/onConsensus/website/wiki/Paxos) · [Atomic broadcast and group communication](https://github.com/onConsensus/website/wiki/Atomic-Broadcast-and-Group-Communication)