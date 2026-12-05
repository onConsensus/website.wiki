A theater’s box seats are sold out. A booking request and a cancellation arrive at two replicas in opposite orders. If one replica sees the cancellation first, a booking that would otherwise fail might succeed. A deterministic transaction system can agree on the input order before executing the transactions. The replicas then use that order to decide which customer gets which result.

## Order first, execute where the data lives

Calvin separates sequencing, scheduling, and storage. A sequencing layer establishes a replicated sequence of transaction inputs. Each partition’s scheduler arranges local access to records so the result agrees with that sequence. Records at different partitions can be read and updated by one transaction. A partition that needs another partition’s read result must still receive it. Determinism eliminates a source of disagreement while leaving ordinary communication and storage costs in place. [Thomson and colleagues, §§2–3](https://dsf.berkeley.edu/cs286/papers/calvin-sigmod2012.pdf)

For the basic scheduling scheme, the transaction identifies which records it will read and write in advance. The scheduler requests locks for those records in transaction order. Conflicting operations therefore encounter one another in a predictable order. Transactions touching disjoint records can execute at the same time, even when their input positions differ. The contract concerns the result that a serial execution of the given order would produce.

## Worked example — two partitions and one seat

Partition A stores the available seat count. Partition B stores one reservation record per customer. Initially there is one seat, and neither Imani nor Luis has a reservation. Every participant receives the same ordered input.

| Position | Transaction | Result required by the order |
| --- | --- | --- |
| 21 | Book one seat for Imani if one remains. | Count changes from 1 to 0. Imani’s booking succeeds. |
| 22 | Book one seat for Luis if one remains. | The count is already 0. Luis receives “sold out.” |
| 23 | Change a poster caption on partition C. | The caption changes without reading seats or bookings. |
| 24 | Cancel Imani’s booking if present. | Imani’s booking is cleared and the count returns to 1. |

Partition B might receive a message about Luis first. Its scheduler must still respect the earlier seat claim and the read result that controls Luis’s outcome. The final count is one, yet Luis’s earlier reply remains “sold out.” Replaying only the final count would miss an outcome the application promised a customer. Meanwhile, a worker can edit the caption as soon as it has the sequenced input and the resources it needs.

## Exercise

Suppose Luis requests the cheapest seat, and the database can discover its seat ID only by reading a changing price index. What is wrong with declaring the cheapest seat seen a moment ago as the transaction’s definitive write target?

**Answer.** An earlier transaction in the agreed order may have changed which seat is cheapest. Calvin describes a preliminary read that discovers a likely read/write set. The sequenced transaction rechecks the discovery result against its ordered state and can restart deterministically if the predicted set is wrong. Any other input that affects the outcome, such as a timestamp used for pricing, must also have an agreed value across replicas. [Thomson and colleagues, §3.2.1](https://dsf.berkeley.edu/cs286/papers/calvin-sigmod2012.pdf)

Related reading · [Transaction commit and consensus](https://github.com/onConsensus/website/wiki/Transaction-Commit-and-Consensus) · [State-machine replication in practice](https://github.com/onConsensus/website/wiki/State-Machine-Replication-in-Practice)