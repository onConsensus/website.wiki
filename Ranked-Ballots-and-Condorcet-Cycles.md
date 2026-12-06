A protocol team has funding for one of three incompatible upgrades. Each reviewer can put all three in order. A natural test asks whether one upgrade would beat each of the others in a head-to-head vote. An option that wins every such contest is a **Condorcet winner**. What decision should the team record when the comparisons form a circle?

## Count each pair

Consider eleven equally weighted reviewers choosing among A, a faster release schedule, B, a longer support window, and C, an extra compatibility test. In this fictional election each reviewer submits a strict, complete ranking.

| Number of ballots | First choice | Second choice | Third choice |
|---:|---|---|---|
| 5 | A | B | C |
| 4 | B | C | A |
| 2 | C | A | B |

Seven reviewers prefer A to B, because both the first and third rows put A above B. Nine prefer B to C, from the first and second rows. Six prefer C to A, from the second and third rows. Each reviewer supplied a consistent order. The three majorities came from different combinations of reviewers.

| Comparison | Votes for the first option | Votes for the second option | Result |
|---|---:|---:|---|
| A against B | 7 | 4 | A wins |
| B against C | 9 | 2 | B wins |
| C against A | 6 | 5 | C wins |

This **Condorcet cycle** gives the agenda setter considerable influence under a sequence of elimination votes. Start with A against B and let the survivor face C. C wins. Start with B against C and let the survivor face A. A wins. The ballots stayed fixed throughout.

## Apply a declared cycle rule

Suppose the group chose the winning-votes version of the Schulze method before voting. Draw an arrow for each strict pairwise victory and weight it by the number who preferred its winner. A path's strength equals its smallest arrow weight. For each ordered pair of options, take the strongest available path, assigning strength zero if none exists. An option wins if every rival's strongest path to it is at most as strong as its path back to that rival. Several options can meet this condition. [1]

Here A reaches C through B with strength `min(7, 9) = 7`. C reaches A directly with strength 6. A also reaches B directly with strength 7, while B's return path through C has strength `min(9, 6) = 6`. A therefore wins both path comparisons and is the unique Schulze winner. The recorded six-to-five direct preference for C over A remains visible in the pairwise table.

## Specify the ballot contract

For an actual decision, document whether voters may give equal ranks or omit options, how the tally treats those choices, and how a final tie is resolved. Debian's constitution illustrates the level of detail involved. Its procedure defines the treatment of omitted options and comparisons against a default option that can affect which choices advance. Reproducing a particular Debian election requires the applicable rules and ballot notice. [2]

## Exercise

Suppose one reviewer who had ranked B, C, A instead ranks A, C, B. Does the new profile contain a Condorcet winner?

**Answer.** Yes. A now beats B by 8 to 3 and C by 6 to 5. B still beats C by 8 to 3. A wins both of its direct comparisons, so this tally has a Condorcet winner.

## Primary sources

1. Markus Schulze develops the strongest-path method, several comparison conventions, and worked elections. [The Schulze Method of Voting, 2018](https://arxiv.org/abs/1804.02973)
2. The Debian Project specifies its own option eligibility and ranked-ballot counting rules in Appendix A.5. [Constitution for the Debian Project, v1.9](https://www.debian.org/devel/constitution)

For participation thresholds and the authority attached to a winning proposal, see [Quorum rules and voting power](https://github.com/onConsensus/website/wiki/Quorum-Rules-and-Voting-Power) and [Governance models and constitutions](https://github.com/onConsensus/website/wiki/Governance-Models-and-Constitutions).
