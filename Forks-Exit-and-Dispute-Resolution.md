Governance disputes can concern rules, authority, or the interpretation of a decision. A protocol can order valid transactions while participants disagree about future rules. Resolving that disagreement requires a governance process beyond its consensus algorithm.

This educational framework does not prescribe onConsensus policy or assume every community can resolve disagreement through a fork.

## Distinguish three kinds of change

A software fork copies a codebase and permits independent development. A protocol upgrade changes the rules accepted by participating nodes. A persistent chain split occurs when incompatible histories or rules continue to have supporting participants. These outcomes are related, but copying code alone does not produce a functioning alternative network or migrate its users and dependencies.

Ethereum's July 2016 DAO-fork announcement described a specific state transition into a recovery contract and acknowledged users following the non-fork chain. It also warned about transaction replay. The example shows why describing a contentious fork merely as “undoing a transaction” omits both the new state rules and the separate operational choices facing participants. [1]

EIP-155 adds a chain identifier to the signing domain for its protected legacy transaction format. This can separate signatures across chains that enforce different identifiers, but the specification also preserves unprotected legacy signatures. Domain separation must therefore be checked against the transaction types and validation rules actually accepted; declaring a new chain name is insufficient. [2]

## A dispute process before an exit decision

This original teaching template limits powers to those a community has actually delegated.

| Stage | Main question | Record to preserve |
|---|---|---|
| Intake | Which decision, rule, or execution is disputed? | Identified action and requested remedy |
| Evidence review | Which claims are supported or contested? | Reproducible evidence and missing information |
| Authority review | Who may interpret, amend, pause, or reverse it? | Applicable rule and conflicts of interest |
| Response | Can clarification, amendment, or mediation resolve it? | Options, effects, and reasons |
| Appeal | Was the process or substantive reasoning defective? | Independent review and disposition |
| Exit preparation | What can participants realistically migrate? | Dependency and transition assessment |

Time limits help keep review usable, but an appeal body should not acquire unlimited power by interpreting its own mandate. State whether an appeal suspends execution, who can grant temporary relief, and when that relief ends. A rejected appeal should retain a reasoned record rather than disappear from the history.

## Worked example: duplicated state, limited backing

In a fictional network, branches A and B share state through height H. At H+1, A applies an approved upgrade while B continues the previous rules. Each copied state contains 100 wrapped reserve units. The external reserve still holds only 100 underlying units, and its operator's announced redemption process recognizes A only.

The two ledgers now display 200 wrapped units in total, but copying their records has not created another 100 units of backing. Under the stated assumption, B's holders do not obtain A's redemption path simply because their balances exist on B. Validators cannot settle that external dependency by agreeing on B's internal ledger.

Suppose a signed message authorizing a transfer omits the branch identity and both branches accept it. Broadcasting it on A may allow someone to replay it on B. A transition plan must address the actual message domains, including application permits and bridge messages, rather than checking only the network's ordinary transaction format.

Each branch can satisfy its own consensus rules without establishing a canonical state for every application. Bridges and services must identify which branch they follow and how users verify that choice.

## Evaluate whether exit is usable

Assess custody, withdrawal delays, portability, software maintenance, validator participation, data availability, and external dependencies. Copying public data need not confer authority to move pooled resources. Controlling a private key need not ensure support from services that recognize only one branch.

Treat rollback as a specific intervention with defined authority and scope. Rewriting ledger state cannot automatically retract disclosed information, reverse an external payment, or make independently operated systems forget actions they already performed. A migration can also impose costs on people who never voted.

Publishing these constraints helps participants assess remaining, appealing, or leaving. An exit option alone does not demonstrate fair representation or remove the need for accountable decisions.

## Exercise

Branches A and B use the same chain identifier and accept the same signed transaction format. Their websites have different names. Does that separation prevent replay, and does copying a bridge balance guarantee redemption on both?

**Answer.** Neither follows. Different website names do not change the signed domain or validation rules. Replay protection must be established in the accepted message formats. Redemption depends on the bridge's backing and recognition process; copying a balance does not duplicate the underlying reserve or create an additional redemption mechanism.

## Primary sources

1. Buterin, Vitalik. [Hard Fork Completed](https://blog.ethereum.org/2016/07/20/hard-fork-completed). Ethereum Foundation, 20 July 2016; contemporaneous account of the DAO fork.
2. Buterin, Vitalik. [EIP-155: Simple replay attack protection](https://eips.ethereum.org/EIPS/eip-155). Ethereum Improvement Proposals, October 2016.

Related: [governance models](https://github.com/onConsensus/website/wiki/Governance-Models-and-Constitutions), [emergency powers](https://github.com/onConsensus/website/wiki/Emergency-Powers-and-Recovery), and [reconfiguration](https://github.com/onConsensus/website/wiki/Reconfiguration-and-Joint-Consensus).
