A security team can investigate 40 alerts a day. Its research report says a new classifier detects 90% of confirmed incidents and sounds a false alarm on just 1% of benign observations. Could the team handle its output? The answer depends on how many observations arrive, how common incidents are, and what the researchers counted as one observation. Axelsson’s analysis of intrusion detection explains why even a low false-positive rate can generate a long queue when incidents are rare. [Axelsson, *The Base-Rate Fallacy and the Difficulty of Intrusion Detection*](https://people.scs.carleton.ca/~soma/id-2007w/readings/axelsson-base-rate.pdf)

## Worked example — one day at the review desk

Suppose the service scores 10,000 distinct sessions. A retrospective investigation independently labels 100 as incident-related and 9,900 as benign. At a fixed threshold, the classifier flags 90 of the incident-related sessions and 99 of the benign ones. Assume each alert consumes one review slot.

| Later adjudication | Flagged | Unflagged | Total |
| --- | ---: | ---: | ---: |
| Incident-related session | 90 | 10 | 100 |
| Benign session | 99 | 9,801 | 9,900 |

Recall is 90/100, or 90%. Precision is 90/189, about 47.6%. The false-positive rate is 99/9,900, or 1%. The queue receives 189 alerts and can serve 40, leaving 149 pending at day’s end if it started empty. The table cannot tell the team how many of its first 40 reviews will uncover incidents. That requires the actual priority order and the labels of those sessions. Multiple flagged sessions may also belong to one incident, so the number of distinct incidents detected requires a separate count.

## Design the test around deployment

Choose the unit of analysis and label window first. Fit the model on older observations, select its threshold on a separate validation period, then evaluate on a later period held out from both steps. Keep duplicate records from the same session together. Report per-site and per-period results alongside totals. Keep track of sessions without an adjudicated outcome. Treating every unreviewed session as benign would make it especially hard to estimate missed incidents. Sommer and Paxson discuss the practical difficulties of finding representative data and interpreting anomaly-detector output on operational networks. [Sommer and Paxson, IEEE Symposium on Security and Privacy](https://doi.org/10.1109/SP.2010.25)

## Exercise

Consider a week with 100,000 sessions and only 100 incident-related sessions. If the classifier achieves the same recall and false-positive rate, how many alerts should analysts expect, and what fraction would be incident-related?

**Answer.** It flags 90 incident-related sessions. Among 99,900 benign sessions it flags 999. That gives 1,089 alerts and a precision of 90/1,089, about 8.3%. The change in the population alone accounts for the difference. These figures assume that recall and the false-positive rate stay fixed across the two settings.

Related reading · [Experiments and evaluation](https://github.com/onConsensus/website/wiki/Experiments-and-Evaluation) · [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab)