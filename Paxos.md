Paxos is a family of protocols for agreeing on values despite crashes and uncertain message delivery. Its central idea is preservation: **a new proposal must respect evidence that an earlier value could already have been chosen.** Learning this rule is more useful than remembering a sequence of message names.

**Prerequisites:** [Fault Models and Quorums](https://github.com/onConsensus/website/wiki/Fault-Models-and-Quorums). **After reading:** trace a single decision through a leader change and explain how repeated decisions form a log.

## Model and terminology

Classic Paxos assumes non-Byzantine participants. Messages may be delayed, duplicated, or lost; processes may crash and recover, retaining required durable state. A **proposer** initiates a numbered proposal, **acceptors** keep promises and accepted proposals, and **learners** discover what was chosen. One machine can perform several roles. In the usual majority configuration, a value is chosen when a majority accepts the same numbered proposal. [Lamport, *Paxos Made Simple*, sections 2.1–2.3](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf); [Chandra and colleagues, *Paxos Made Live*, section 4](https://research.google.com/archive/paxos_made_live.pdf).

Three states must remain distinct:

| Word | Meaning in this guide |
| --- | --- |
| Proposed | A participant is attempting to choose a value |
| Accepted | An individual acceptor recorded a proposal |
| Chosen | A decision quorum accepted the proposal |

A chosen value need not yet be known to every learner or to the client.

## The two phases

1. **Prepare and promise.** A proposer chooses a unique, higher ballot number and requests promises from a quorum. Each reply includes the acceptor's highest accepted proposal, if any, and promises not to accept lower ballots.
2. **Accept.** From those replies, the proposer selects the value attached to the highest accepted ballot. If none reports an accepted value, it may choose a new proposed value. It requests acceptance; acceptors comply only if they have not promised a higher ballot.

Promise and accepted-state records must survive the failures the model allows. The important restriction is on the **highest accepted ballot**, not the most popular value among replies. [Lamport, *Paxos Made Simple*, sections 2.2 and 2.5](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf); [*The Part-Time Parliament*, section 2](https://lamport.azurewebsites.net/pubs/lamport-paxos.pdf).

## Worked example: recovering an uncertain decision

This teaching trace uses five acceptors A–E and quorums of three. The ballot numbers are illustrative.

| Step | Event | What follows |
| --- | --- | --- |
| 1 | Proposer P completes prepare for ballot 11 | P can proceed according to the returned evidence |
| 2 | A, B, and C accept `(11, blue)` | Blue is chosen |
| 3 | P crashes before the client hears success | The client's uncertainty does not undo the choice |
| 4 | Proposer Q gathers ballot-12 promises from C, D, and E | C reports `(11, blue)`; D and E report no accepted proposal |
| 5 | Q issues an accept request at ballot 12 | Q must carry blue forward |

Q cannot conclude that D and E's empty replies outvote C. Empty replies mean those acceptors have no recorded acceptance; they do not prove that another quorum never accepted a value. C is the bridge between the two quorums.

Now change the example: only A accepted blue at ballot 11, and Q collects promises from B, D, and E. None reports an acceptance. Q may choose another value. The higher promises prevent the old ballot from subsequently assembling a majority. The lesson is that an isolated acceptance and a completed quorum are different facts.

## From single-decree Paxos to Multi-Paxos

One decision is insufficient for a database. Repeated instances can select commands for numbered log slots. A stable leader can establish its ballot across multiple slots and avoid repeating the preparation work for each fresh command. On takeover, it must recover prior accepted values and handle gaps before exposing a coherent execution order. Competing leaders may impede progress without invalidating the safety rules. Progress needs a sufficiently stable proposer and responsive quorum; safety does not imply termination under every message schedule. The original paper develops the transition from one decree to a multi-decree parliament. [Lamport, *The Part-Time Parliament*, sections 2–3](https://lamport.azurewebsites.net/pubs/lamport-paxos.pdf).

This is why “Paxos is two round trips” is an incomplete performance description. Ask whether the measurement covers preparation, stable leadership, client communication, persistence, batching, or recovery.

## What implementation adds

The engineering report *Paxos Made Live* describes the distance between a compact consensus algorithm and a working replicated database, including recovery, software defects, operational mistakes, and testing. It is a practical companion to the proof-oriented papers. [Chandra, Griesemer, and Redstone, 2007](https://research.google.com/archive/paxos_made_live.pdf).

Use the following original review exercise when reading an implementation:

- Kill a proposer after quorum acceptance but before its response. Which record lets the client recover the outcome?
- Restart an acceptor after it made a promise. Is the promise still present before it processes another message?
- Inject duplicate client requests. Where does the application recognize that a logical operation has already executed?
- Replace a member. Which protocol step establishes the new voting configuration?

These questions expose assumptions that a diagram of the happy path can hide. They are proposed investigations, not claims that this wiki has run an implementation test.

## Check your understanding

**May a new proposer select whichever reported value has the most votes?** No. It follows the highest-accepted-ballot rule.

**Does loss of the client response mean the command failed?** No. Its outcome may already be chosen.

**Does classic Paxos tolerate an acceptor lying about its history?** No. That violates its non-Byzantine model.

## Continue

Compare the organization of the protocol with [Raft](https://github.com/onConsensus/website/wiki/Raft). Read the [onConsensus Paxos paper guide](https://onconsensus.com/papers/paxos-made-simple/) and explore the original papers through the [Research Library](https://github.com/onConsensus/website/wiki/Research-Library).

## Primary sources

- [Lamport — Paxos Made Simple (2001)](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf)
- [Lamport — The Part-Time Parliament (1998)](https://lamport.azurewebsites.net/pubs/lamport-paxos.pdf)
- [Chandra, Griesemer, and Redstone — Paxos Made Live (2007)](https://research.google.com/archive/paxos_made_live.pdf)
