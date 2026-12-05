A directory has six replicas. One learns a new service address and tells a peer. The peer can now tell others. A client that visits two replicas a few moments apart may see the new address on one and the old address on the other. Which part of that behavior can a gossip protocol improve, and what would it take to tell the client the update is complete?

## Three ways to spread an update

In a **push** exchange a replica offers information it knows. In a **pull** exchange it asks a peer for information it lacks. A push–pull exchange lets both sides learn during one contact. Demers and colleagues distinguished periodic **anti-entropy**, in which replicas compare their data and repair differences, from **rumor spreading**, in which nodes forward recent updates and eventually stop forwarding them. If forwarding stops while one replica is disconnected, a later comparison can repair the gap as long as a reachable peer retains the information. [Demers et al., *Epidemic Algorithms for Replicated Database Maintenance*](https://www.cs.cornell.edu/courses/cs6464/2009sp/papers/demers87.pdf)

## Worked example — who has revision 12?

Assume a single directory publisher assigns increasing revision numbers. A replica retains the greatest revision it has seen for this record. At the beginning only A knows revision 12. Every replica informed at the start of a round pushes once. The table gives one possible choice of contacts. All messages arrive during their round.

| Round | Contacts | Replicas holding revision 12 at the end |
| --- | --- | --- |
| 1 | A contacts B | A, B |
| 2 | A and B both contact C | A, B, C |
| 3 | A contacts D, B contacts A, C contacts E | A, B, C, D, E |

Counting transmissions would overstate coverage. Two messages reached the same recipient in round 2, and B repeated information already held by A in round 3. F may still read revision 11. If F later pulls from C, it learns revision 12 in one exchange. The revision rule also explains why an old, delayed copy of 11 cannot undo 12. With concurrent publishers, the application would need its own rule for reconciling updates.

The temporary delivery pattern above permits different replies to a lookup. A client that requires proof that a particular group stored revision 12 needs acknowledgments from the required members. A claim that every update receives a single agreed position in a log needs an ordering protocol. Gossip can carry the messages for either design.

## What a membership rumor means

SWIM uses randomized direct probes and, when necessary, asks other members to try an indirect probe. It spreads membership updates by attaching them to routine protocol messages. Its suspicion mechanism gives a responsive member an opportunity to refute a suspicion before it is declared failed. During propagation, peers can legitimately have different membership views. An observation that F is unresponsive can inform routing or trigger investigation. Changing the voters in a consensus group requires the group’s own membership decision. [Das, Gupta and Motivala, *SWIM*](https://research.google/pubs/swim-scalable-weakly-consistent-infection-style-process-group-membership-protocol/)

## Exercise

C tells a client “revision 12 is present.” The last two peers the client contacted both still had revision 11. Can the client infer that C is wrong? What observation would establish that F has received 12?

**Answer.** All three observations fit the trace if the reads occurred before the older replicas learned the update. A reply from F identifying revision 12 establishes receipt at F at that time. Eventual propagation also requires continued contact across the network and at least one surviving source of the update.

Related reading · [Time, clocks, and failure detectors](https://github.com/onConsensus/website/wiki/Time-Clocks-and-Failure-Detectors) · [CRDTs and coordination avoidance](https://github.com/onConsensus/website/wiki/CRDTs-and-Coordination-Avoidance)