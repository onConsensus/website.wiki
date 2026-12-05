A client asks a replicated dispatch service to reserve loading bay 3. One replica replies “reserved.” A second replica is still waiting for a previous dispatch to finish. In Practical Byzantine Fault Tolerance (PBFT), a client and a replica need different evidence before they can act. Following one request shows why two matching replies can be enough for the client while a replica needs three matching commit messages.

## Follow a request through four replicas

Use the original paper’s normal-case protocol with four authenticated replicas and at most one Byzantine fault. The primary for this view is A. B, C, and D are backups. Suppose the client sends a valid request, the primary assigns it sequence number 18, and every message below refers to the same view, sequence number, and request digest. Each correct replica runs the same deterministic service. [Castro and Liskov, *Practical Byzantine Fault Tolerance*, §§3–4](https://www.usenix.org/conference/osdi-99/practical-byzantine-fault-tolerance)

| What B has observed | What B can do |
| --- | --- |
| The request and A’s valid pre-prepare assigning slot 18 | If its acceptance checks pass, record the assignment and multicast a prepare. |
| The request, the pre-prepare, and matching prepares from B and C | Mark the request *prepared* at B and send a commit. The original rule counts two distinct backups’ prepares here, including B’s. |
| B is prepared and has matching commits from A, B, and C | Mark slot 18 *committed locally*. At least two of these three commit senders are correct. |
| Slots through 17 have executed and slot 18 is committed locally | Execute the reservation and send the result to the client. |

A commit sender following the protocol must first have prepared that request. With three commit senders, at least two correct replicas therefore hold prepared evidence. That matters if the primary fails. A new primary must collect and account for view-change evidence when selecting assignments. Restarting the numbering with a new primary could discard an operation that a correct replica had already executed. A delayed slot 17 also matters. If it assigned bay 3 to another client, executing 18 first could return the wrong result even though the digest for 18 was agreed. [Castro and Liskov, §§4.2–4.4](https://static.usenix.org/publications/library/proceedings/osdi99/full_papers/castro/castro_html/node4.html)

## What the client counts

The ordinary reply rule is $f+1$ matching authenticated replies from distinct replicas for the same request, where $f$ bounds the faulty replicas. In this example, two matching results include at least one correct reply. That correct replica has already executed the request in sequence. The inference relies on deterministic execution, authenticated sender identities, and the assumed fault bound. Safe ordering can survive long delays. Progress also depends on messages eventually getting through sufficiently promptly for a correct primary to complete its work. [Castro and Liskov, §§2–4](https://www.usenix.org/conference/osdi-99/practical-byzantine-fault-tolerance)

## Exercise

The client receives one “reserved” reply from B and an identical retransmission from B. It also receives a prepare from C for slot 18. Can it finish the call?

**Answer.** It has one replying identity. The retransmission supplies no second replica. C’s prepare supports an assignment to slot 18 but gives no result from executing the earlier dispatches and the reservation. A matching execution reply from C or another distinct replica would satisfy the client rule.

Related reading · [Byzantine consensus](https://github.com/onConsensus/website/wiki/Byzantine-Consensus) · [HotStuff and quorum certificates](https://github.com/onConsensus/website/wiki/HotStuff-and-Quorum-Certificates)