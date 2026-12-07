A log operator signs a checkpoint containing its latest tree size and root hash. A reader can authenticate the operator’s statement. A second reader might still receive a different signed checkpoint. A witness can narrow that risk by remembering an earlier checkpoint and checking each proposed successor. The guarantee a reader receives depends on which witnesses it trusts, what those witnesses check, and which combinations of signatures it accepts.

## What the witnesses sign

In the CoSi research protocol, an authority proposes a statement and witnesses contribute to a collective signature. A communication tree aggregates their contributions. The verifier can identify the participants using the configured roster and the participation information conveyed with the signature. An application can then require a particular number or combination of witnesses. Their participation means they observed the statement. Stronger conclusions depend on the validation each witness actually performed before signing. [Syta and colleagues, IEEE Symposium on Security and Privacy](https://dedis.cs.yale.edu/dissent/papers/witness-abs/)

The C2SP transparency log witness protocol gives a concrete example of a narrower witness duty. A witness authenticates the log’s checkpoint and checks that it extends the history the witness last accepted. At equal tree sizes the roots must match. On acceptance the witness saves its new checkpoint before returning its cosignature. The state check and update must be atomic so simultaneous submissions cannot create incompatible local histories. The log can collect individual witness signatures using this protocol. CoSi’s collective signing round is a separate construction. [C2SP Transparency Log Witness Protocol, version 1.1.0](https://c2sp.org/tlog-witness@v1.1.0)

## Worked example

A consortium publishes checkpoints for a registry of protocol changes. Clients trust the same four witnesses, A, B, C, and D, and require three signatures. Suppose at most one witness can sign conflicting histories. Every other witness preserves its state and cosigns only consistent extensions from the same starting history.

One client accepts a checkpoint signed by A, B, and C. Another accepts one signed by B, C, and D. B and C occur in both sets. At least one of them must enforce the consistency rule. If the checkpoints belong to conflicting branches, that honest witness would have had to accept both, contradicting the rule. The argument applies to any two groups of three among four because they share at least two members. It covers forks even when their tree sizes differ.

## What else readers need

The same policy permits progress with one unavailable witness, provided the other three cooperate and can reach the log. Two unavailable or withholding witnesses can stall acceptance. The operator can also omit a proposed registry change while continuing to publish valid extensions. A signature on an extension says nothing about a proposal the witness never saw. A consortium that promises timely inclusion needs separate evidence, such as receipts recording submissions and a process for comparing them with published entries.

Roster changes also matter. Two successive rosters can individually meet their signature thresholds while sharing no operators. A governance review should document how clients authenticate the transition, which checkpoint incoming witnesses adopt, and how the old and new policies connect. Four public keys controlled by one operator also give the consortium a different failure model from four separately administered witnesses.

## Exercise

The consortium lowers the threshold to two of four while retaining the assumption that at most one witness signs inconsistently. Can the original argument still establish a single history?

**Answer.** No. A and B could witness one branch while C and D witnessed another. Each pair could faithfully extend the last checkpoint it saw. Both branches would satisfy the two-signature rule, and no witness would have seen both. Lowering the threshold improves availability but removes the guaranteed honest overlap on which the original argument depended.

## Related pages

- [Threshold Signatures and FROST](https://github.com/onConsensus/website/wiki/Threshold-Signatures-and-FROST)
- [Merkle Trees and Transparency Logs](https://github.com/onConsensus/website/wiki/Merkle-Trees-and-Transparency-Logs)
- [Key Transparency and CONIKS](https://github.com/onConsensus/website/wiki/Key-Transparency-and-CONIKS)
- [Release Witness Quorum Experiment](https://github.com/onConsensus/website/wiki/Release-Witness-Quorum-Experiment)