A museum’s lighting controller publishes one setting, either **day** or **night**. A wall panel and a technician’s tablet both read it. Suppose the panel reports night and the tablet asks for the setting a minute later. With no intervening change back to day, the tablet should see night too. How can three servers keep that promise if one has heard about a change and the other two still have yesterday’s setting?

## A register with one writer

An atomic register behaves as though its reads and writes occurred one at a time in a single order that respects real time. If two operations overlap, the explanation can place either first when their results allow it. A write that starts and loses its reply can still appear in that explanation. Attiya, Bar-Noy and Dolev (ABD) implement this abstraction for one writer and many readers in an asynchronous network. Consider their crash-stop model with a fixed set of replicas and a communicating majority. [Attiya, Bar-Noy and Dolev, §4 and Figure 2](https://groups.csail.mit.edu/tds/papers/Attiya/JACM95.pdf)

The writer gives each setting a strictly increasing integer tag, broadcasts the tagged value, and waits for a majority to acknowledge. Every replica keeps the value with the highest tag it has seen. A reader first queries a majority and chooses the highest tag returned. It then broadcasts that pair and waits for a majority of acknowledgments before returning the value. This second round is called *write-back*. A replica that already holds a higher tag retains it. The acknowledgment then establishes that this replica is at least as far along as the reader.

## Worked example — one server has heard the news

Replicas A, B and C all start with **day, tag 4**. The writer sends **night, tag 5**. Initially only A receives it. The write is still in progress.

| Event | Observation |
| --- | --- |
| The panel queries A and B. | A reports 5 and B reports 4. The panel selects night. |
| The panel writes the pair back. | B and C receive tag 5 and acknowledge. The panel returns night. |
| The tablet then queries A and C. | C has at least tag 5. With no later writes, the tablet selects night and completes its own write-back. |

Imagine the panel instead returned immediately after its first query. The tablet could then query B and C while both still held day. The two reads did not overlap. Placing the write before the panel’s night result and after the tablet’s later day result would be impossible. Write-back closes that gap because any two majorities share a replica. The panel may make an unfinished write visible even before the writer learns whether it succeeded.

## Exercise

Expand the register to five replicas. A read completes its write-back with acknowledgments from A, B and C. A and B then stop. Can a later reader complete, and which replica carries the earlier guarantee into its query?

**Answer.** C, D and E form a majority. C already holds the chosen tag or a higher one, so the new query sees at least the tag returned by the earlier read. If C also stops before the query, only two replicas remain. They cannot complete either majority round under this protocol.

Related reading · [Fault models and quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums) · [Consistency and CAP](https://github.com/onConsensus/website/wiki/Consistency-and-CAP)