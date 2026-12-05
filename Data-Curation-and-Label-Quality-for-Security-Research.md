**Question. What must be true about a dataset before a detector's score means what the researcher claims?**

A label is an observation produced by a process. An analyst may confirm an incident, close a ticket without a full investigation, or never see a low-scoring event. Treating all three outcomes as equally reliable ground truth can make a precise metric answer the wrong question. Begin by specifying the target: incident, suspicious session, policy violation, or operational failure.

## Describe how the data came to exist

Datasheets for Datasets proposes documentation covering motivation, composition, collection, preprocessing, intended uses, distribution, and maintenance. Apply those categories to a security corpus: identify collection periods and environments, event retention, excluded records, label sources, and who can correct a disputed label. The datasheet is evidence about how to interpret data; completing it does not itself validate the data. [Gebru et al., 2021](https://arxiv.org/abs/1803.09010)

Keep the raw event reference, feature version, label version, adjudication reason, and observation cutoff connected in a reproducible manifest. Avoid placing personal identifiers or secrets in a public research release. State which redactions or transformations could affect the phenomena being studied. See [Reproducible experiments](https://github.com/onConsensus/website/wiki/Reproducible-Experiments-for-Secure-Machine-Learning) and [Model provenance](https://github.com/onConsensus/website/wiki/Model-Provenance-and-Supply-Chain-Integrity).

## Work through a labeling mistake

Suppose an invented corpus contains 1,000 sessions. Analysts reviewed 200 selected by an existing rule, confirming 40 incidents and closing 160 as benign. The remaining 800 were never investigated.

If a new model flags exactly those 40 confirmed incidents, it has 100% recall **within the reviewed subset**. Its recall across all 1,000 sessions is unknown because incidents may exist among the unreviewed sessions. Coding every unreviewed case as benign silently changes “unknown” into “negative.” That change does not create evidence.

Now randomly select 80 of the 800 unreviewed sessions for independent adjudication and find 8 incidents. The sample proportion is `8/80 = 10%`. Multiplying by 800 suggests an estimated 80 incidents in that population, with sampling uncertainty and assumptions about adjudication accuracy. It does not identify which of the remaining sessions are incidents. Preserve the sampling design and report uncertainty rather than treating the estimate as 80 confirmed labels.

## Prevent downstream confusion

The Data Cascades study describes how neglected data issues can propagate through development and deployment. Its evidence comes from interviews with practitioners in several high-stakes domains; it is not a measured prevalence estimate for cybersecurity datasets. Its lesson motivates checking handoffs between collection, annotation, and modeling teams. [Sambasivan et al., 2021](https://research.google/pubs/everyone-wants-to-do-the-model-work-not-the-data-work-data-cascades-in-high-stakes-ai/)

For the example above, an experiment could predeclare a review sampling policy, permit an “uncertain” label, record disagreement before adjudication, and hold out later sessions. Keep windows from the same incident together. Fit data-dependent preprocessing on training data, and distinguish unavailable features from observed zeros. These are proposed controls for this study, with tradeoffs in cost and coverage that should be recorded.

A cryptographic digest anchored in a trusted record can show that the evaluated label file matches a recorded version. It cannot show that the labels are accurate. Likewise, a [consensus-backed model registry](https://github.com/onConsensus/website/wiki/Consensus-for-Model-Registries) preserves approval decisions without making those decisions scientifically correct.

## Exercise

A ticket is labeled “benign” when it is still open at the evaluation cutoff. One week later, investigation confirms an incident. Should the original evaluation report be silently replaced?

**Answer.** Preserve the original cutoff and label snapshot, issue a versioned correction, and recompute affected metrics. Explain whether the task uses evidence available at alert time or later adjudicated outcomes. Future datasets should represent unresolved cases explicitly so that workflow delay does not become a false negative label.
