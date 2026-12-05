A security operations team notices that a neural classifier is sending more than twice as many events for review. A change in traffic mix, a telemetry update, a policy change, or a change in the underlying incident rate could all affect that count. The team first needs to identify which observation changed. Input drift concerns the distribution of features. A change in scores concerns the model’s outputs. A change in the relationship between features and actual incident labels concerns the model’s task itself.

## Worked example — the overall rate doubles

A service scores events from two authenticated application clients, Desktop and Mobile. The same model version and review threshold serve both weeks. Each week contains 10,000 events. The counts below are invented so the arithmetic can be checked without access to private security logs.

| Client | Week 1 events | Week 1 flagged | Week 2 events | Week 2 flagged |
| --- | ---: | ---: | ---: | ---: |
| Desktop | 8,000 | 80 | 3,000 | 30 |
| Mobile | 2,000 | 120 | 7,000 | 420 |
| All clients | 10,000 | 200 | 10,000 | 450 |

The flag rate rose from 2% to 4.5%. Within Desktop it remained 1%, and within Mobile it remained 6%. Applying week 1’s client-specific rates to week 2’s population gives 3,000 × 1% plus 7,000 × 6%, or 450. The mix change accounts for the entire observed difference in the overall flag rate. The team can estimate the extra review work immediately. It needs incident labels to estimate how many of the flagged events are true positives and how many incidents were missed.

## Establish what the monitor observed

Rabanser, Günnemann, and Lipton evaluated methods for detecting distribution shifts from samples, including tests based on model outputs. Test sensitivity depended on the shift, representation, and sample size. A detected difference warrants investigation. Its operational importance depends on the task and outcomes. Keep a reference window and the fields needed to compare like populations. [Rabanser and colleagues, NeurIPS 2019](https://proceedings.neurips.cc/paper/2019/hash/846c260d715e5b854ffad5f70a516c88-Abstract.html)

For the example, the team can compare client-version counts with independent service records, check feature availability and preprocessing versions, and record when the review threshold last changed. When adjudicated outcomes arrive, it can compare precision and recall within both clients, allowing for label delay and how cases were selected for review. Breck and colleagues describe tests for monitoring inputs, training/serving differences, and failures in production ML pipelines. [Breck and colleagues, *The ML Test Score*](https://research.google/pubs/the-ml-test-score-a-rubric-for-ml-production-readiness-and-technical-debt-reduction/)

## Exercise

Week 3 returns to the original traffic mix. Desktop still flags 1% of its events, while Mobile flags 9%. What total would you expect, and what would you investigate first?

**Answer.** Expect 80 Desktop flags and 180 Mobile flags, or 260 total. The 60 above week 1 all come from the Mobile slice. Compare telemetry, missing features, deployments, and eventual adjudicated outcomes within Mobile. The increased rate alone supplies no finding about the cause or the number of real incidents.

Related reading · [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) · [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab)