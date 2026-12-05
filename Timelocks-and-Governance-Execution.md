A governance timelock creates a waiting period before an authorized operation can execute. Its practical value depends on what people can observe and do during that interval. A long countdown supplies little protection when nobody notices a harmful change or when another administrator can make the same change immediately.

This guide develops an original execution review worksheet. Its example delays and controls are teaching choices, not adopted onConsensus policy or recommended values for every protocol.

## Identify the actual execution path

OpenZeppelin's `TimelockController` separates scheduling, cancellation, execution, and role administration. An operation identifier binds the target, value, encoded call, predecessor, and salt. A ready operation still needs an execution transaction. With `GovernorTimelockControl`, the relevant permissions and governed assets must be assigned to the timelock; additional proposers or cancellers introduce authority outside the usual vote. Check the exact deployed configuration [1].

Draw every path that can modify the protected resource. Include proxy administrators, emergency roles, module installation, parameter setters, and upgradeable dependencies. For each path, identify who authorizes it, what delay applies, and which component enforces that delay. A governance vote cannot secure a resource that remains writable through an overlooked administrator.

An execution package should specify the chain, executor, target addresses, transferred values, ordered calls, proposal version, and expected state changes. Human explanations should be tied to this package. “Upgrade the registry” is too ambiguous to tell whether the eventual transaction matches the decision.

## Worked example: time available for intervention

Consider a fictional research registry whose ordinary governance can change an upload limit. A proposal raises the limit from 20 to 30 units. Its approved operation enters a 48-hour timelock on Monday at 12:00 UTC, becoming executable on Wednesday at 12:00 UTC.

The review team discovers that the proposal's accompanying explanation omitted a second permission change. Its response budget is:

| Step | Elapsed time needed | Cumulative time since queueing |
|---|---:|---:|
| Notice and retrieve the operation | 30 hours | 30 hours |
| Reproduce the unexpected effect | 8 hours | 38 hours |
| Obtain cancellation authorization | 5 hours | 43 hours |
| Submit and obtain inclusion | 6 hours | 49 hours |

The response finishes one hour after execution becomes possible. A dashboard saying “48-hour protection” would obscure that failure. If observation takes 18 hours instead, the same sequence needs 37 hours and leaves 11 hours of margin. These are assumed durations; transaction inclusion and human availability are not guaranteed.

The exercise suggests concrete design questions: who receives alerts, who can decode the full operation, and who can cancel it? If cancellation authority is itself unavailable, detecting the problem is insufficient. If cancellation is too broad, its holders may suppress legitimate decisions indefinitely. Review both failure modes.

## Recheck meaning, not only bytes

Suppose the registry's implementation or relevant state changes while the operation waits. The same encoded call may now produce a different outcome. A proposal record should therefore include assumptions that execution depends on, and the design should specify how invalidated assumptions block or renew approval. Where appropriate, enforce those conditions in the executed operation rather than relying solely on a last-minute checklist.

For the fictional registry, reviewers might require the current implementation identifier and old limit to match the reviewed values. A failed check should produce a visible failure, with a documented path for a fresh proposal. Simulating a transaction at one state helps reviewers understand that state; it does not establish what execution will do after unrelated changes.

| Review question | Evidence to retain |
|---|---|
| Did voters approve this exact package? | Proposal version and decoded call comparison |
| Can another role bypass the delay? | Complete permission and upgrade map |
| Can responders act before readiness? | Measured alert, review, and inclusion durations |
| Can an old operation execute much later? | Explicit expiry and cancellation behavior |
| Did the intended effect occur? | Execution receipt and checked resulting state |

Expiry is implementation-specific. Compound's published `Timelock` source checks both an earliest execution time and a latest time derived from `GRACE_PERIOD`; the inspected source sets that period to 14 days [2]. Do not assume an unrelated timelock has the same rule, or that repository code identifies a particular live deployment.

## Exercise

The registry adopts a seven-day timelock, but a separate administrator retains immediate permission to replace its implementation. Does every registry upgrade now receive seven days of review?

**Answer.** No. The administrator provides an alternative execution path. Review must include that path's authority and constraints. Increasing the ordinary governance delay does not change the administrator's permissions.

## Primary sources

1. OpenZeppelin. [Contracts 5.x governance API: TimelockController and GovernorTimelockControl](https://docs.openzeppelin.com/contracts/5.x/api/governance). Living documentation, consulted 6 December 2026.
2. Compound Finance. [compound-protocol: Timelock.sol](https://github.com/compound-finance/compound-protocol/blob/master/contracts/Timelock.sol). Repository source, consulted 6 December 2026.

## Related guides

[Governance and Upgrades](https://github.com/onConsensus/website/wiki/Governance-and-Upgrades) · [Proposal Lifecycles and Decision Records](https://github.com/onConsensus/website/wiki/Proposal-Lifecycles-and-Decision-Records) · [Emergency Powers and Recovery](https://github.com/onConsensus/website/wiki/Emergency-Powers-and-Recovery)
