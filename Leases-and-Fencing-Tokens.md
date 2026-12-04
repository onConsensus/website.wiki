A lock service grants Mira's worker exclusive access to a catalog. Mira sends a request to replace the catalog's active version. While the request waits in a queue, Mira's lease expires and another worker takes over. Can the queued request still change the catalog? The answer depends on what the catalog checks when it applies the request.

## The promise made by a lease

A lease grants a specified right for a limited time. In Gray and Cheriton's file-cache design, a server can let clients read cached data while their leases hold. To change the data, the server obtains approval from holders of conflicting leases or waits for the leases to expire. After a restart the server must still honor grants that could be valid. With duration-based leases, the design assumes a known bound on clock drift. An engineer using the design must account for that bound when deciding how long the client may use its grant. [Gray and Cheriton, §§2 and 5](https://web.stanford.edu/class/cs240/readings/leases.pdf)

That contract names the participants whose behavior it controls. In the catalog example, a worker might check its clock just before sending, yet the request can wait in transit while another worker acquires the lease. Chubby addresses this problem with a *sequencer* identifying a lock, mode, and generation. A client can attach it to a request so the recipient can validate the claimed authority. [Burrows, §2.4](https://research.google/pubs/the-chubby-lock-service-for-loosely-coupled-distributed-systems/)

## Following a handoff at the catalog

In this teaching design a single logical grant service assigns a strictly increasing generation on every new exclusive grant for a given catalog. Generations survive failover and are never reused for that catalog. The catalog authenticates the grant and its scope. In the same durable transaction as the version change, it rejects any generation below the highest it has accepted and records any advance. All writers use this path. The catalog starts at generation 17.

| Event | Catalog result |
| --- | --- |
| Mira holds generation 17 and sends `activate(blue, 17)`. The network delays it. | The request has made no change. |
| Mira's lease expires. Leo acquires generation 18. | The grant service knows 18. The catalog still records 17. |
| Leo sends `activate(green, 18)`. | The catalog commits active version `green` and generation 18 together. |
| Mira's delayed request arrives. | The catalog rejects 17. Version `green` remains active. |

Here the **fencing token** is the grant generation. Once this catalog has committed 18, it will reject subsequent changes from 17, even after a restart. The transaction matters. If Mira could read 17, pause, then write after Leo committed 18, checking the generation in a separate read would have left the original race intact.

## Where does the handoff take effect?

Switch the order of the last two deliveries. Mira's delayed request can now succeed while the catalog still records 17, even though Leo already holds 18. If the application promises that an old writer cannot change the catalog after Leo *announces takeover*, Leo can first install generation 18 at the catalog, wait for its durable acknowledgment, and only then announce. With two independent catalogs, an acknowledgment from one tells Leo nothing about the other. The takeover promise has to identify every resource it covers.

## Exercise

At generation 18, Leo sends `increment_revision` twice because the first reply timed out. The catalog accepts writes whose token equals its stored generation. What happens? Would requiring a strictly greater generation on every write fix the problem?

**Solution.** Both requests can increment the revision. They belong to the same valid grant. Requiring a greater generation would also reject Leo's second *distinct* operation under that grant. Give each logical increment a request ID, carry the same ID on retries, and atomically store the applied ID and result with the increment. The catalog can return the recorded result on retry. If IDs expire, specify how long a retry can rely on that record. The generation identifies the grant under which Leo acted. The request ID identifies the particular increment he wants applied once.

Related reading · [Time, Clocks, and Failure Detectors](https://github.com/onConsensus/website/wiki/Time-Clocks-and-Failure-Detectors) · [Protocol Design Worksheet](https://github.com/onConsensus/website/wiki/Protocol-Design-Worksheet)