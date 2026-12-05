Four organizations run a shared registry. Three validators sign a proposed update. Can a reader now treat the update as final? In HotStuff the answer depends on exactly what those validators signed. A signature covers a particular vote. The protocol decides which sequence of votes makes an update irreversible under its fault assumptions.

## Reading a quorum certificate

The original HotStuff protocol uses a fixed set of authenticated replicas. With 3f + 1 replicas, it tolerates up to f Byzantine replicas and requires 2f + 1 votes for a quorum certificate (QC). In Basic HotStuff, the signed statement identifies the proposal, numbered view, and voting phase. A verifier needs the corresponding committee public key or keys and must check the certificate against that statement. [Yin and colleagues, *HotStuff*, §§3–4](https://arxiv.org/pdf/1803.05069)

Take the four validators Alder, Birch, Cedar, and Elm. One certificate might come from Alder, Birch, and Cedar. Another might come from Birch, Cedar, and Elm. The sets share two members. Even if one behaves arbitrarily, at least one shared member follows the voting rules. Counting signatures explains the overlap. The rules governing how an honest member votes across phases and views explain why that overlap protects a decision.

## Following one registry update

In a single successful view of **Basic HotStuff**, a leader proposes an update assigning a registry name to Imani. It extends the branch named by the leader's justification. Suppose every certificate in the table is valid and refers to this proposal and view.

| Evidence a replica receives | What the replica does in the basic protocol |
| --- | --- |
| A proposal justified by a prepare QC from an earlier view | Checks its voting rule. It can prepare-vote if the proposal extends its locked branch or the justification comes from a view higher than its lock. |
| A prepare QC for Imani’s update | Sends a pre-commit vote. A reader with this QC has evidence that the prepare phase succeeded. |
| A pre-commit QC for the update | Locks on the proposal and sends a commit vote. That lock constrains which later proposals the replica can support. |
| A decide message carrying the commit QC | Decides the branch and executes previously unexecuted commands through this update. |

If the leader becomes unavailable just after forming the prepare QC, a reader may have seen three signatures while the registry has yet to execute the update. A timeout advances a replica to another view. It supplies no missing commit votes. For progress, the protocol assumes that messages eventually have bounded delays and that correct replicas spend enough time in a view with a correct leader. [Basic HotStuff, Algorithms 1–2](https://arxiv.org/pdf/1803.05069)

## Reading the chained version

Chained HotStuff overlaps the phases across successive proposals. Picture four blocks A, B, C, and D. B directly extends A and carries A’s QC. C does the same for B, and D for C. When a replica sees this three-link chain, it can commit A and any uncommitted ancestors. D is the newest proposal in the picture. A is the block whose commitment the picture establishes. Later designs can have different rules. Jolteon combines a two-chain rule with a different view-change procedure. [Chained HotStuff, §5](https://arxiv.org/pdf/1803.05069) · [Gelashvili and colleagues, *Jolteon and Ditto*](https://arxiv.org/abs/2106.10362)

## Exercise

A dashboard shows QCs for three blocks. The first two form a parent and child. The third belongs to a sibling branch. Can it report the first block committed using the chained example?

**Answer.** No. The dashboard can report that those blocks acquired certificates. To establish commitment by the three-link rule, it needs the proposal and certified parent links forming the required single chain. Three signatures on each of several disconnected blocks do not supply that ancestry.

Related reading · [Byzantine Consensus](https://github.com/onConsensus/website/wiki/Byzantine-Consensus) · [Tendermint and CometBFT](https://github.com/onConsensus/website/wiki/Tendermint-and-CometBFT)