Suppose a community has two seats on a protocol review council. Members can mark every candidate they would accept. The same approval ballots can answer two different questions. Which candidates received the most marks? Which pair gives voters the highest combined score when a first approved representative counts more than a second?

## Compare two rules

Under **multiwinner approval voting**, also called approval-at-large here, count the marks for each candidate and fill the seats in descending order, using the declared rule for ties. This maximizes the total number of approval marks attached to elected candidates. A voter who approves both winners contributes two marks to that total. [1]

Under **proportional approval voting** (PAV), evaluate each possible committee of the required size. A voter with zero approved representatives contributes zero. One representative earns one point, two earn `1 + 1/2`, and three earn `1 + 1/2 + 1/3`. Sum these harmonic scores across voters and select a committee with the highest total. A procedure that adds one candidate at a time using marginal scores is called sequential PAV and can produce a different result. [2]

## Worked example with overlapping approvals

Ten equally weighted members elect two people from three eligible candidates, A, B, and C. Assume all three pairs are allowed and each member casts one ballot. Six members approve A and B, three approve C alone, and one approves A and C.

Candidate totals are A with seven approvals, B with six, and C with four. Approval-at-large chooses A and B. Six voters then see both of their approved choices elected, one voter sees one, and three see none.

| Committee | Six A-and-B ballots | Three C-only ballots | One A-and-C ballot | Total PAV score |
|---|---:|---:|---:|---:|
| A and B | 6 × 1.5 | 0 | 1 | 10 |
| A and C | 6 × 1 | 3 × 1 | 1.5 | 10.5 |
| B and C | 6 × 1 | 3 × 1 | 1 | 10 |

PAV chooses A and C. Replacing B with C costs half a point on each of the first six ballots, for a loss of three. The three C-only voters gain one point each, and the A-and-C voter gains half a point. The net gain of half a point explains the result.

## Interpret representation claims

For `n` voters and `k` seats, **justified representation** requires that whenever at least `n/k` voters share an approved candidate, at least one voter in that group has an approved candidate elected. Exact PAV satisfies this property in the approval-ballot model. Here the threshold is five voters. The three C-only voters fall below it. Their preferred candidate wins because of the actual scores and overlapping approvals. [2]

An election report can publish candidate totals for the approval-at-large result. Reproducing PAV also requires information about approvals appearing together. When individual ballots are sensitive, choose an audit procedure that can establish committee scores under the election's ballot privacy rules. Document eligibility, the seat count, the tie procedure, and any constraints on who can serve together.

## Exercise

The single A-and-C voter changes their ballot to B alone. Which committees maximize the PAV score now?

**Answer.** A and B score `6 × 1.5 + 1 = 10`. B and C score `6 + 3 + 1 = 10`. A and C score `6 + 3 = 9`. The two maximum-score committees tie. Naming a single elected pair requires the tie procedure declared for this election.

## Primary sources

1. Martin Lackner and Piotr Skowron compare total approval and voter coverage as objectives for multiwinner rules. [Utilitarian Welfare and Representation Guarantees of Approval-Based Multiwinner Rules, Artificial Intelligence, 2020](https://arxiv.org/abs/1801.01527)
2. Haris Aziz and coauthors define justified representation and establish representation properties for PAV. [Justified Representation in Approval-Based Committee Voting, Social Choice and Welfare, 2017](https://arxiv.org/abs/1407.8269)

For voting eligibility and the elected council's mandate, see [Quorum rules and voting power](https://github.com/onConsensus/website/wiki/Quorum-Rules-and-Voting-Power) and [Governance models and constitutions](https://github.com/onConsensus/website/wiki/Governance-Models-and-Constitutions).
