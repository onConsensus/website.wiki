A storage service adds a server while clients continue to write. For a particular key, the operator needs to answer three questions. Which servers should hold it under the new configuration? Which ones already have its latest acknowledged value? Which servers may acknowledge its next write? Consistent hashing answers the placement question given a membership view. The remaining answers depend on the service’s replication and handoff protocols.

## Worked example — one server joins a ring

Number a ring from 0 through 99. Servers A, B and C own tokens at 10, 40 and 70 respectively. To place a key, start at its hash and walk clockwise to the first token, including a token at the starting position. Wrap from 99 to 0. Store a second copy on the next distinct server. Now add D at 55, leaving all existing tokens in place.

| Key hash | Ordered replicas before D joins | Ordered replicas after D joins |
| --- | --- | --- |
| 25 | B, C | B, D |
| 47 | C, A | D, C |
| 83 | A, B | A, B |

D takes primary responsibility for hashes 41 through 55. Key 25 shows why counting primary moves can underestimate copying work. Its primary stays at B, but D needs a replica. For key 47, C remains a replica and A can eventually retire its copy. Key 83 needs no transfer under these rules. Karger and colleagues developed consistent hashing for distributed caches, including clients with different views of the available caches. Adding a server can move primary assignments to that server while keeping assignments between old servers stable. The data movement in the table follows from adding our second-copy policy. [Karger and colleagues, *Consistent Hashing and Random Trees*](https://people.csail.mit.edu/karger/Papers/web.pdf)

## How Dynamo handles unavailable replicas

Amazon’s original Dynamo uses multiple token positions per physical server. Its preference list skips repeated physical servers when selecting replicas. Under failure, a request can use reachable servers farther down that list. A temporary holder can keep a hint identifying the intended recipient and send the data back when that recipient recovers. This *hinted handoff* addresses temporary unavailability. A permanent membership change also requires transferring the ranges assigned by the new configuration. [DeCandia and colleagues, *Dynamo*, §§4.2–4.3, 4.6 and 4.9](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)

Consider two clients with different reachability. They can write concurrent versions of the same key through different available replicas. Dynamo tracks causal relationships using vector clocks and can return multiple versions for reconciliation. A replica count alone cannot tell a reader which write followed the other. In particular, the arithmetic behind read and write quorum overlap assumes a common replica set. Dynamo’s fallback choices can change the servers that actually answer. [*Dynamo*, §§4.4–4.6](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)

## If the service promises one write order

Suppose a different service requires one authoritative write history for key 47. It can use a consensus-backed configuration log to agree that D takes over from C in a new epoch, a numbered configuration. Even unanimous agreement on that entry leaves a separate question. Has D received every write the service already acknowledged?

One simple, deliberately blocking handoff stops old-epoch writes, waits for in-flight writes to finish, and records a durable cutover position. D obtains the state through that position before serving the new epoch. The write path must enforce the epoch so a delayed request cannot persuade C to acknowledge an old-epoch write after cutover. This example temporarily sacrifices write availability for the moving range. If C fails before transfer completes, recovery depends on a surviving copy of the acknowledged history and evidence of the cutover position.

## Exercise — a stale router sends a write

A router still sends key 47 to C after D has taken over. C finds a local copy. Is that enough evidence for C to acknowledge the write under the single-history promise?

**Answer.** No. C’s copy establishes that it has data. Its current authority to acknowledge writes is a separate fact. The old epoch must be fenced. C can reject the stale request or route it through D’s current write path. If the client retries after losing a reply, a stable request identifier can let that path recognize a previously completed operation.

Related reading · [Leases and fencing tokens](https://github.com/onConsensus/website/wiki/Leases-and-Fencing-Tokens) · [State Machine Replication in Practice](https://github.com/onConsensus/website/wiki/State-Machine-Replication-in-Practice)