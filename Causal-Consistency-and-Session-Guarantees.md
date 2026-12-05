An editor adds a floor plan to an exhibition catalog. Another editor opens it and posts a correction referring to room 12. A visitor then sees the correction at a different site, where the original plan is still missing. The visitor has observed a consequence before its cause. Following one editor across replicas and following dependencies between editors address two different parts of this problem.

## Four promises to a moving client

A session is a sequence of operations whose history the service carries forward for a client. Terry and colleagues describe four guarantees that can be requested individually. A replica serving a later operation may have to catch up with earlier writes. An implementation can also route the operation to a suitable replica or report that the requested guarantee is unavailable. [Terry and colleagues, §§3 and 5](https://www.cs.utexas.edu/~dahlin/Classes/GradOS/papers/SessionGuaranteesPDIS.pdf)

| Guarantee | What the catalog owes this editor |
| --- | --- |
| Read your writes | After uploading the plan, later reads in the session use a history that includes the upload. A subsequent revision may have superseded it. |
| Monotonic reads | After seeing the correction, later reads use a history that includes the writes previously observed. |
| Monotonic writes | If an editor submits a correction and then a withdrawal, every site applying the withdrawal must already include the correction in its history and order the withdrawal after it. |
| Writes follow reads | If an editor reads the plan and then writes a correction, sites applying the correction must account for the writes on which that read depended. |

A mobile client might carry identifiers for the writes it needs a server to have seen. Signing in on a second device with no transferred session history may start a different session. To give the editor continuity across devices, the application needs to associate the relevant history with the new device’s work.

## Worked example — the correction overtakes the plan

Let **P** be the plan and **C** the correction. Editor Ana publishes P at the east site. Editor Bo reads P there and then publishes C. Independently, a third editor at the west site publishes a new photograph **F**, having seen neither P nor C.

1. The west site receives C while its copy of P is still in transit. A dependency check holds C back from local readers.
2. West can show F. Nothing in this history makes F depend on the plan or its correction.
3. P arrives and becomes visible at west. C’s dependency is now satisfied, so west can expose C. An east reader may have seen P before F, while a west reader saw F before P.

COPS implements causal consistency with convergent handling of concurrent updates. It tracks dependencies across keys and checks them at a receiving datacenter before exposing a dependent version. A set of independent reads can still span different moments. The paper introduces a separate COPS-GT operation for reading a consistent group of keys. [Lloyd and colleagues, §§3–5](https://doi.org/10.1145/2043556.2043593)

## Exercise

Ana has read her own upload, but her phone reconnects to west before P arrives. West has F. May it answer a request for the plan with “no plan” while promising read-your-writes? Must an unrelated visitor wait to view F?

**Answer.** Ana’s session requires a history containing P, so west must wait, redirect her, or report that it cannot meet the guarantee. The visitor can view F immediately under the stated history. No dependency connects that photograph to Ana’s upload.

Related reading · [Consistency and CAP](https://github.com/onConsensus/website/wiki/Consistency-and-CAP) · [Time, clocks, and failure detectors](https://github.com/onConsensus/website/wiki/Time-Clocks-and-Failure-Detectors)