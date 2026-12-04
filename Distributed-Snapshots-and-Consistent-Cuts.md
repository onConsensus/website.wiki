Suppose two warehouses transfer stock by sending messages. A dashboard reads each warehouse and adds its available units. If it reads the sender after a dispatch and the receiver before delivery, an entire shipment disappears from the total. A distributed snapshot solves this accounting problem by recording local states **and the messages in flight between them**.

## What makes a cut consistent?

A cut selects a prefix of each process's event history. In a consistent cut, every included receive has its corresponding send in the sender's prefix. A send can be included while its receive lies outside the cut. That message belongs to the recorded channel. These rules let a reader reconstruct a possible global state even when the processes recorded at different times. [Chandy and Lamport, §§2–4](https://lamport.azurewebsites.net/pubs/chandy.pdf)

## Following one snapshot round

Assume a fixed set of processes and reliable, first-in, first-out (FIFO) directed channels. For this round to finish, each process must be reachable from an initiator, keep running, and eventually process its markers. An initiator saves its local state and sends a marker on each outgoing channel before sending any more application messages on that channel. The first marker at another process triggers the same local recording and outgoing markers. That first incoming channel is recorded as empty. Each process records arrivals on its other incoming channels from its local recording until the marker on each channel arrives. The initiator follows that rule for all its incoming channels. [Chandy and Lamport, §§3.2–3.3](https://lamport.azurewebsites.net/pubs/chandy.pdf)

Consider warehouses East and West, with a channel in each direction and no other activity. A dispatch debits the sender and sends the shipment in one local event. Receipt credits the destination in one local event. East starts with 10 units, West with 6.

| Event | Live inventory | What the snapshot records |
| --- | --- | --- |
| West starts the round and sends a marker to East. | East 10, West 6 | West saves 6 and starts recording arrivals from East. |
| East dispatches 4 units before its marker arrives. | East 6, West 6 | The shipment travels toward West. |
| West receives the shipment. | East 6, West 10 | West records the 4 units as a channel arrival. Its saved local value stays 6. |
| East receives the marker and sends its own. | East 6, West 10 | East saves 6. The channel from West is recorded empty. |
| West receives East's marker. | East 6, West 10 | West closes its record of the channel from East. |

The 6 units at East, 6 at West, and 4 in transit account for all 16 units. Compare a cut that includes West's receipt and excludes East's dispatch. It would report 10 units at each site. The included receipt has no send, so that proposed cut fails the consistency test.

## From a cut to a recoverable checkpoint

A stream operator that reads two inputs can use FIFO barriers to define which records belong to a checkpoint. In the acyclic dataflow algorithm of Carbone and colleagues, an operator that sees the first barrier pauses that input while it consumes the others. After all barriers arrive, it snapshots its state, forwards a barrier, and resumes the paused inputs. A slow input therefore holds up processing on an otherwise ready input. The paper gives a separate algorithm for cycles, where waiting on every input could deadlock. [Carbone et al., §§4.2–4.3](https://arxiv.org/pdf/1506.08603)

To assess a recovery plan, identify the source position from which each input can replay and the state to restore with it. Then follow an output already delivered before the crash. For example, replaying a dispatch may recreate the same shipment notification. A receiver that stores the shipment ID along with its effect can recognize that replay.

## Exercise

West saved its local state after receiving shipment A. It then received shipment B, East's marker, and shipment C, in that order on the same channel. Which shipments belong to the channel snapshot?

**Solution.** Only B. West's saved local state already reflects A. B arrived after West recorded and before East's marker, so its send belongs to the cut and its receive falls outside it. FIFO ordering places C's send after East's marker. Restoring West's saved state and applying B once reconstructs the effect of the included shipments.

Related reading · [State Machine Replication in Practice](https://github.com/onConsensus/website/wiki/State-Machine-Replication-in-Practice) · [Formal Verification and Model Checking](https://github.com/onConsensus/website/wiki/Formal-Verification-and-Model-Checking)