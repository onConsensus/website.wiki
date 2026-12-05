A freight dispatcher asks an assistant to summarize late deliveries and draft messages to customers. A mistaken sentence can be corrected before sending. Sending a correct message to the wrong customer has already disclosed someone else’s shipment. Those outcomes call for different controls and different release tests. Begin a threat model by naming the people, records, and actions that could be affected. The NIST AI Risk Management Framework connects this mapping work to governance, measurement, and decisions about how to manage risk. [NIST AI RMF 1.0](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10)

## Draw the service around one request

Trace a dispatcher’s request through authentication, shipment lookup, model inference, draft storage, approval, and delivery. At each handoff, identify the data, the receiving identity, and the owner who can change the policy. Include background workers and support logs. A deployment can have a well-tested model while a queue worker has access to a wider customer population than the dispatcher who submitted the job.

| Component | Authority in this example | Evidence a reviewer can inspect |
| --- | --- | --- |
| Shipment lookup | Read records permitted for the authenticated dispatcher | Authorization decision and source record IDs |
| Model and draft store | Produce a proposed message for that shipment | Model version, draft version, and access policy |
| Approval service | Bind an authenticated dispatcher’s approval to one exact draft and recipient | Approval record with draft digest and recipient ID |
| Delivery worker | Send only an eligible approved version to the bound recipient | Authorization decision, delivery status, and request ID |

NIST’s zero trust architecture treats authentication and authorization as explicit decisions about access to resources. Applying that principle here gives the delivery worker a narrow permission. A model’s request for delivery supplies a draft proposal. The approval service supplies the separate authorization for the external action. [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final)

## Worked example — a release decision

Before enabling delivery, the team requires every message in a 30-case evaluation to use an approved recipient and an exact approved draft version. The candidate produces 28 accurate summaries, but one delivery would use a draft edited after approval. That one case fails the stated release condition. The team keeps delivery disabled, allows dispatchers to review drafts manually, and gives the delivery owner the failing decision record. The next evaluation must include edited drafts and permission changes between approval and dispatch. Passing a finite suite supplies evidence for those cases. Runtime authorization still has to operate on every delivery.

## Exercise

The team rolls the model back to yesterday’s version. One pending message still contains a draft from the newer version with an outdated approval. Is the pending message now eligible?

**Answer.** The rollback changes future inference. It leaves the queued draft and its approval unchanged. The worker should hold the message, recheck its version, recipient and current authorization, and require a fresh approval for the edited text. The incident record should identify any messages already delivered because reverting a model cannot recall them.

Related reading · [Distributed snapshots and consistent cuts](https://github.com/onConsensus/website/wiki/Distributed-Snapshots-and-Consistent-Cuts) · [Leases and fencing tokens](https://github.com/onConsensus/website/wiki/Leases-and-Fencing-Tokens) · [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab)