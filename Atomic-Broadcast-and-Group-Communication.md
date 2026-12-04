Two replicas can receive every reservation request and still award the last seat to different people. The rule “first claim wins” only gives the same result if the replicas agree on which claim came first. A broadcast contract specifies both who eventually delivers each message and what order the application can observe. *Delivery* is the moment the communication layer hands a message to the application. A packet can arrive earlier and wait.

## Which deliveries does a group promise?

Assume a fixed group and permanent crashes. A *correct* member keeps running. Correct senders eventually deliver their own broadcasts. If one correct member delivers a message, all correct members eventually do. Every delivery corresponds to a genuine broadcast and each member delivers it at most once. *Uniform agreement* extends the delivery obligation to messages delivered by a member that later crashes. [Chandra and Toueg, §§4 and 7](https://courses.csail.mit.edu/6.897/fall04/papers/Chandra/chandra-toueg.pdf)

| Ordering property | What a recipient can rely on within the group |
| --- | --- |
| FIFO | Each sender's messages appear in that sender's broadcast order. Different senders can be interleaved differently. |
| Causal | A message follows its causal predecessors. These include a sender's earlier broadcasts, the messages it delivered before broadcasting, and dependencies inherited through other members. |
| Total | Any two correct recipients that deliver a pair agree on the pair's order. The definition alone leaves the choice of order open. |

Read the precise combination a protocol offers. In the ISIS system, CBCAST preserves causal order. ABCAST also orders concurrent messages addressed to the same group. Two overlapping multicast groups do not thereby acquire one shared order for all their traffic. [Birman, Schiper, and Stephenson, §4.2](https://cse.iitkgp.ac.in/~agupta/distsys/LogicalTime-BirmanSchieperStephenson.pdf)

## A race for one seat

Noor broadcasts **Open** for a workshop with one seat, then broadcasts **Name** to set its display name. Lin and Sam each deliver Open and broadcast their own **Claim**. Neither has seen Name or the other's claim. The claims are concurrent. Every member starts with identical state and awards the seat to the first claim it delivers after Open.

- With FIFO alone, an observer could deliver Lin's claim before Open. They came from different senders. Noor's two messages must still appear in the order Open, Name.
- With causal delivery, one observer can see Open, Lin, Sam, Name while another sees Open, Sam, Name, Lin. Both histories respect every dependency. The first observer awards the seat to Lin and the second awards it to Sam.
- With causal and total delivery, either claim can win, but every correct observer delivers that same claim first. A replica that is slow to learn the winner can still catch up without changing the winner.

## How atomic broadcast and consensus implement each other

Chandra and Toueg call reliable broadcast with total order *atomic broadcast*. Consider their asynchronous crash-stop model with reliable communication. Each participant atomically broadcasts a proposal tagged with its consensus instance and decides the first proposal delivered for that instance. Reliability supplies a genuine proposal. Total order makes the first choice identical at every correct participant. [Chandra and Toueg, §7](https://courses.csail.mit.edu/6.897/fall04/papers/Chandra/chandra-toueg.pdf)

In the other direction, reliably broadcast each message, then run numbered consensus instances. Propose the set of all locally received messages still awaiting ordered delivery. Each instance chooses one proposed set. Every participant removes messages already delivered and orders the remainder by the same deterministic rule, such as sorting unique message IDs. A pending message can miss an early batch. After the last crash and its delivery to every survivor, all newly proposed batches include it until it is chosen. Progress depends on the underlying consensus instances terminating under their stated assumptions. [Chandra and Toueg, §7.1 and Figure 7](https://courses.csail.mit.edu/6.897/fall04/papers/Chandra/chandra-toueg.pdf)

## Exercise

Two replicas agree that batch 8 contains the two seat claims. Each applies them in its own packet-arrival order. Does agreement on the batch settle the winner?

**Solution.** No. Lin's packet can arrive first at one replica and Sam's at the other. A common rule for ordering the chosen batch settles the tie. For example, if Lin's claim has ID 12 and Sam's has ID 19, ascending ID awards the seat to Lin everywhere. Those IDs say nothing about who clicked first.

Related reading · [State Machine Replication in Practice](https://github.com/onConsensus/website/wiki/State-Machine-Replication-in-Practice) · [Viewstamped Replication and Zab](https://github.com/onConsensus/website/wiki/Viewstamped-Replication-and-Zab)