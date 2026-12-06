Seven members choose among three proposals. Each member ranks all three, giving six possible rankings per person. How often can a tie in an early round of instant-runoff voting change the eventual winner? This lab enumerates every possible set of ballots in that small election. You can reproduce the counts with Python 3.8 or newer and its standard library.

## Fix the rules before counting

Give each member one equally weighted, complete ranking. In each round, count every ballot for its highest remaining choice. A candidate with a strict majority wins. Otherwise eliminate one candidate with the lowest count, transfer votes, and repeat. When several candidates share that minimum, each is an allowable elimination. Explore **every** permitted choice of whom to eliminate. The possible winners for a profile are the union of the winners reached on those branches. A strict Condorcet winner is a candidate who beats each rival head-to-head on the original ballots.

Wang and colleagues study this way of tracing possible winners under different tie resolutions. Here we use a small enough electorate to enumerate the outcomes exactly. [Practical Algorithms for Multi-Stage Voting Rules with Parallel Universes Tiebreaking](https://arxiv.org/abs/1901.09791)

## Trace one election by hand

Three members rank A above B above C, two rank B above C above A, and two rank C above B above A. First choices give A three, B two, and C two. Eliminating B transfers its two ballots to C, who wins 4–3. Eliminating C sends its ballots to B, who wins 4–3. B beats A head-to-head 4–3 and beats C 5–2. A record that simply says “B won” is missing the tie decision that selected that branch.

## Run the experiment

The six rankings and seven labeled voters give `6**7 = 279936` ordered profiles. The loop below groups profiles that differ only in the ordering of voters. For a group of seven ballots, the multinomial weight restores exactly how many ordered profiles it represents. This lets a reader reproduce the calculation by counting 792 groups.

```python
from collections import Counter
from itertools import combinations_with_replacement, permutations
from math import factorial, prod

candidates = "ABC"
rankings = ["".join(p) for p in permutations(candidates)]

def outcomes(ballots, active):
    counts = dict.fromkeys(active, 0)
    for ballot in ballots:
        counts[next(c for c in ballot if c in active)] += 1
    leader = max(active, key=counts.get)
    if 2 * counts[leader] > len(ballots):
        return {leader}
    lowest = min(counts.values())
    return set().union(*(outcomes(ballots, active.replace(c, ""))
                         for c in active if counts[c] == lowest))

def beats(ballots, a, b):
    return 2 * sum(r.index(a) < r.index(b) for r in ballots) > len(ballots)

totals = Counter()
for ballots in combinations_with_replacement(rankings, 7):
    weight = factorial(7) // prod(factorial(n) for n in Counter(ballots).values())
    winners = outcomes(ballots, candidates)
    cw = next((a for a in candidates
               if all(beats(ballots, a, b) for b in candidates if b != a)), None)
    totals["profiles"] += weight
    totals["tie_sensitive"] += weight * (len(winners) > 1)
    totals["condorcet"] += weight * (cw is not None)
    totals["condorcet_unreachable"] += weight * (cw is not None and cw not in winners)

for name, count in totals.items():
    print(name, count)
```

## Read the results

| Printed measure | Count | What the count includes |
| --- | ---: | --- |
| `profiles` | 279,936 | Every ordered profile in the defined space |
| `tie_sensitive` | 35,280 | At least two distinct candidates can win under allowable tie decisions |
| `condorcet` | 258,936 | One candidate wins every direct pairwise comparison |
| `condorcet_unreachable` | 840 | A strict Condorcet winner exists and loses on every instant-runoff branch |

A tie **can change the winner** on 35,280 of 279,936 profiles, or about 12.60%. The hand example belongs to that count. It falls outside the 840 because B wins on one branch. A tie that always resolves to the same eventual winner falls outside the 35,280, even if it creates multiple elimination orders.

To interpret 12.60% as a probability, specify how voters choose their rankings. Independent, uniform choices assign equal probability to the ordered profiles counted here. An electorate with correlated preferences can produce a different probability. To study an actual community, record how it collected ballots, which rankings were permitted, and how often particular preferences occurred. PrefLib documents different ballot formats and the provenance of individual datasets. Restrict any extension to a compatible format or explain how its interpretation changes the count. [PrefLib format documentation](https://preflib.github.io/PrefLib-Jekyll/format)

## Exercise

In the hand example, one of the two C-first voters changes from C, B, A to B, C, A. What should an implementation report?

**Answer.** The first-choice totals become 3, 3, and 1. C is the unique lowest candidate and its remaining ballot transfers to B. The possible-winner set is now just B, with four votes. A regression test can keep both profiles to check that the implementation explores both branches when a tie matters and removes only C when the minimum is unique.

**Related reading.** [Ranked ballots and Condorcet cycles](https://github.com/onConsensus/website/wiki/Ranked-Ballots-and-Condorcet-Cycles) · [Measuring governance health](https://github.com/onConsensus/website/wiki/Measuring-Governance-Health)
