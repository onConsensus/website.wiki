Two conflicting payments, Blue and Amber, spend the same digital coin. Validators first learned about them in different orders. How could many validators settle on one payment while asking only a few peers at a time? The Snow family explores repeated random polling. A validator learns its peers’ current preferences, updates its own state, and answers later polls from that new state. An early preference can spread through this feedback.

## Follow one validator through five polls

Begin with **Snowflake**, the binary protocol in Figure 5 of the authors’ revised paper. For this teaching example, sample five distinct peers per poll. Four matching replies make a successful poll. Three consecutive successful polls for the same choice cause acceptance. The small numbers make the trace readable. They carry no claimed security level. [Team Rocket and colleagues, *Scalable and Probabilistic Leaderless BFT Consensus through Metastability*, §§3–4](https://arxiv.org/pdf/1906.08936)

| Poll | Replies for Blue and Amber | Local preference after poll | Consecutive successes |
| --- | --- | --- | --- |
| Start | — | Amber | 0 |
| 1 | 4 Blue, 1 Amber | Blue | 1 |
| 2 | 3 Blue, 2 Amber | Blue | 0 |
| 3 | 4 Blue, 1 Amber | Blue | 1 |
| 4 | 5 Blue, 0 Amber | Blue | 2 |
| 5 | 4 Blue, 1 Amber | Blue | 3, accept Blue |

Poll two matters. Blue received more replies than Amber, yet the poll missed the threshold of four. The validator keeps its preference and loses its streak. After poll five, the validator can identify its own acceptance event. Another validator might still be collecting replies. A remote observer cannot infer that everyone saw these samples or accepted at the same instant.

## What one sample can tell us

Freeze ten eligible peers for a moment and suppose seven prefer Blue while three prefer Amber. A uniformly random five-peer sample has 252 possible sets. Exactly four Blue replies arise in 35 × 3 = 105 sets. All five replies are Blue in another 21 sets. Thus only 126 of 252 samples, exactly half, meet the four-Blue threshold. A local poll can easily miss the threshold even when seven out of ten peers prefer Blue.

That calculation assumes a fixed population, distinct peers within the sample, and honest reporting. During a run, peers update preferences and messages take time to arrive. Multiplying the one-poll result by itself would describe a different experiment. A protocol-level error probability requires a model of sampling, participants, message timing, and the stopping rule.

## From one conflict to many transactions

**Snowball** also tracks how many successful polls each option has accumulated, which lets an established preference survive some contrary evidence. The paper’s original **Avalanche** design organizes transactions in a directed acyclic graph. A favorable query about a transaction can also contribute support to its ancestors. A validator must consider conflicting transactions and their ancestry when evaluating a payment. Later research such as **Frosty** studies stronger progress guarantees for a member of the Snow family using an additional mechanism. Specify the variant and network assumptions when citing a guarantee. [Snow family paper, §§3 and 5](https://arxiv.org/pdf/1906.08936) · [Buchwald and colleagues, *Frosty*](https://arxiv.org/abs/2404.14250)

## Exercise

Suppose the fifth poll instead returns four Amber replies and one Blue. What does this Snowflake validator do? Can an observer decide which payment the network will eventually accept?

**Answer.** It switches its preference to Amber and starts an Amber streak at one. Neither choice has reached the acceptance rule in this trace. The observer would need additional information about other validators and future polls to predict the eventual outcome.

Related reading · [Byzantine Consensus](https://github.com/onConsensus/website/wiki/Byzantine-Consensus) · [DAG-Based Consensus](https://github.com/onConsensus/website/wiki/DAG-Based-Consensus)