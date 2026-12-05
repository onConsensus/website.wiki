A faulty proposer can send different payloads to different validators. Reliable broadcast gives the validators a shared interpretation of that proposer's contribution: correct recipients cannot deliver conflicting values for the same broadcast instance. This is useful before a separate consensus step chooses which contributions enter a log.

## State the delivery contract

Assume a fixed membership, authenticated point-to-point channels, at most f Byzantine participants, and n = 3f + 1 participants. Messages between correct participants eventually arrive, although their delay has no known bound. Every message identifies the designated sender and broadcast instance; repeated messages from one participant count once.

The reliable-broadcast contract used in [The Honey Badger of BFT Protocols](https://eprint.iacr.org/2016/199) includes three properties:

| Property | Guarantee for one instance |
|---|---|
| Validity | If the sender is correct and supplies v, every correct participant eventually delivers v. |
| Agreement | Correct participants never deliver different values. |
| Totality | If one correct participant delivers, every correct participant eventually delivers that value. |

A faulty sender that never starts can leave everyone waiting indefinitely. Totality is conditional on a correct participant delivering. It does not require every faulty sender's instance to finish or permit recipients to infer an abort from silence.

## Understand the relay thresholds

[Bracha's broadcast construction](https://doi.org/10.1016/0890-5401(87)90054-X) uses ECHO and READY messages. For the n = 3f + 1 setting, a common presentation works as follows. A recipient echoes the first value received from the designated sender. Receiving 2f + 1 matching ECHOs triggers READY; receiving f + 1 matching READYs also triggers READY. Delivery requires 2f + 1 matching READYs. A correct participant sends at most one value in each of its ECHO and READY roles.

The thresholds have different jobs. Large ECHO sets establish agreement; the smaller READY threshold propagates an established value to participants that have not collected enough ECHOs themselves. Authentication identifies the distinct participants counted by each rule.

## Worked trace with four participants

Let A, B, and C be correct and D be Byzantine, so f = 1. Messages carry value x and one fixed instance identifier. Consider this illustrative schedule:

| Observation | Correct action |
|---|---|
| A receives ECHO(x) from A, B, and D | A sends READY(x). |
| B receives ECHO(x) from A, B, and D | B sends READY(x). |
| C receives READY(x) from A and B, but lacks three ECHOs | C sends READY(x). |
| A, B, and C receive all three correct READYs | Each delivers x. |

Here, A and B's own messages count locally. D can stop sending after its ECHOs without preventing completion: three correct participants now relay READY.

Why could a conflicting value y not establish another three-participant ECHO set? Two sets of size three among four participants overlap in at least two identities. At most one is Byzantine, leaving a correct participant that would have to echo both values. Its one-value rule prevents that. The READY propagation preserves the value established by this argument.

## Dissemination, ordering, and cost

Run separate instances for contributions x and z. One correct participant may deliver x before z while another delivers z before x. Both histories satisfy reliable broadcast. [Atomic broadcast](https://github.com/onConsensus/website/wiki/Atomic-Broadcast-and-Group-Communication) adds ordering across contributions.

HoneyBadger's construction uses erasure-coded fragments and Merkle proofs to reduce payload communication. A recipient must obtain enough consistent fragments to reconstruct the value; accepting a root alone does not supply the payload. Measure bytes, reconstruction work, and retained evidence when comparing dissemination designs.

## Exercise

C has not sent READY and now receives READY(x) from A and B. What happens next if C counts its own messages locally?

**Answer.** C first sends READY(x), because two distinct READYs meet the relay threshold. It can then count its own READY alongside A's and B's, reaching three and delivering x. Relaying and delivery are separate rules, even when one immediately enables the other. One received READY alone would meet neither threshold.

Related reading · [Asynchronous Consensus and HoneyBadgerBFT](https://github.com/onConsensus/website/wiki/Asynchronous-Consensus-and-HoneyBadgerBFT) · [Atomic Broadcast and Group Communication](https://github.com/onConsensus/website/wiki/Atomic-Broadcast-and-Group-Communication)
