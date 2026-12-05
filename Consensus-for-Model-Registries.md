A delivery company serves a demand forecast through a model named `weekday`. Two teams finish candidate models on the same morning. A warehouse wants to know which candidate was approved, whether it downloaded the approved bytes, and whether its forecasting process has started using them. Those are three observations a release system must make separately.

## What a registry entry represents

A registry can give a model versions and a movable alias such as `production`. MLflow documents how its aliases point to specific registered versions and can be reassigned. Consider a teaching design that implements such an alias with a replicated log. Its release rules, conditional updates and three-server architecture below are design choices for the example. MLflow supplies the vocabulary for versions and aliases. [MLflow Model Registry](https://mlflow.org/docs/latest/ml/model-registry/)

The teaching registry stores the alias generation, model version, and digest of an immutable bundle manifest. The manifest lists the expected files and their digests. Each candidate also has an evaluation record tied to that manifest, a dataset version, and an approval policy. Before requesting promotion, the team uploads the bundle and records its evaluation. Registry replicas apply committed commands in the same order using a deterministic rule. A durable artifact store and a serving process perform the separate tasks of keeping and loading the files. [Ongaro and Ousterhout, §§2 and 5](https://raft.github.io/raft.pdf)

## Worked example — two promotions arrive together

Initially the alias points to model 40 at generation 11. Team Blue proposes version 41. Team Green proposes version 42. Each requests promotion only if the current generation is still 11. Assume both requests are authorized, the referenced evidence passed the same approval policy, and the registry commits Blue’s command before Green’s.

| Log position | Condition when applied | Recorded result |
| --- | --- | --- |
| 201, promote 41 | Generation is 11 | Alias becomes version 41 at generation 12. |
| 202, promote 42 | Generation is now 12 | Condition fails. Alias remains on version 41. |

A fresh read with a linearizable read guarantee can now return generation 12. One warehouse may still serve version 40. Its process must observe the new generation, fetch the manifest and files, check their digests, load the model, and report the version it actually uses. If a file cannot be retrieved, the operator can report the blocked deployment and keep the previously loaded version available under an explicit fallback policy. The committed command establishes the intended release. Measuring forecast error for that release requires evaluation or observations of predictions.

## Exercise

Team Green receives a timeout after submitting its request and subsequently sees version 41 at generation 12. Can it conclude that its submission never reached the registry? What information would let it learn the outcome of this specific request?

**Answer.** The observed state fits both a lost request and the recorded condition failure at position 202. Give each submission a stable request identifier and durably record that identifier with its outcome as part of applying the command. Green can then query or retry the same identifier and distinguish the recorded rejection from an unknown outcome within the system’s retention policy.

Related reading · [Raft](https://github.com/onConsensus/website/wiki/Raft) · [State machine replication in practice](https://github.com/onConsensus/website/wiki/State-Machine-Replication-in-Practice) · [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab)