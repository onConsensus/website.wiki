A release board must decide how many witnesses should sign before operators accept a new validator client or model bundle. Six public keys appear on the roster. One organization controls three of them. Does requiring four signatures protect against conflicting releases if that organization fails? This experiment compares two signing rules and lets you reproduce the result with Python 3.

## The two rosters

Four organizations, A, B, C and D, witness a release. A controls keys A1, A2 and A3. The others control B1, C1 and D1 respectively. **Rule 1** accepts any four of the six keys. **Rule 2** designates A1, B1, C1 and D1 as voting keys and accepts any three. Both use the same four organizations.

A signature covers a fixed slot (project, release channel and sequence number) and the digest of the release manifest. An honest key signs at most one digest per slot and remembers that decision across restarts. Each key keeps its own record. Even at the same honest organization, two keys may see different proposals and sign once each. A shared organization-wide signing record would change this model. When an organization is faulty, all of its keys may sign two incompatible statements. For the separate outage test, all of its keys withhold signatures. Assume a fixed roster, authenticated signatures, and reachable, willing signers outside the unavailable set.

## Follow one organization through both tests

Under Rule 1, the sets **{A1, A2, A3, B1}** and **{A1, A2, C1, D1}** can each certify a release. Their common keys, A1 and A2, both belong to A. If A signs two digests for the same slot, B can sign the first while C and D sign the second. Every honest key keeps its promise, yet two clients can accept different releases. If A simply goes offline, only B1, C1 and D1 remain. That also stops a release under Rule 1.

Under Rule 2, any two groups of three from four share at least two voting keys, each controlled by a different organization. With one faulty organization, an honest key in the intersection would have to sign twice for both releases to pass. If one organization instead withholds, the other three have enough signatures to proceed.

## Run the experiment

Copy this block into `witness_quorums.py` and run `python3 witness_quorums.py`. It enumerates every set of faulty organizations and every minimum-size quorum. Those quorums suffice because any accepted larger set contains one. The conflict test includes pairing a quorum with itself, which matters if faulty operators control an entire quorum.

```python
from itertools import combinations, product

organizations = ("A", "B", "C", "D")
owner = {"A1": "A", "A2": "A", "A3": "A", "B1": "B", "C1": "C", "D1": "D"}
rules = [
    ("four of six", tuple(owner), 4),
    ("three of four", ("A1", "B1", "C1", "D1"), 3),
]

for name, keys, threshold in rules:
    quorums = [set(group) for group in combinations(keys, threshold)]
    print(name)
    print("faulty organizations | cases | conflict possible | can still sign")
    for size in range(len(organizations) + 1):
        cases = conflicts = available = 0
        for affected in combinations(organizations, size):
            faulty_keys = {key for key in keys if owner[key] in affected}
            cases += 1
            conflicts += any(
                (left & right) <= faulty_keys
                for left, right in product(quorums, repeat=2)
            )
            available += any(quorum.isdisjoint(faulty_keys) for quorum in quorums)
        print(size, cases, conflicts, available, sep=" | ")
```

## Results

Each cell counts **sets of organizations** of the given size. “Can still sign” means the remaining keys could form a quorum if the affected organizations withheld. The two tests ask different questions about the same set.

| Affected organizations | Cases | Four of six: conflict possible | Four of six: can still sign | Three of four: conflict possible | Three of four: can still sign |
|---:|---:|---:|---:|---:|---:|
| 0 | 1 | 0 | 1 | 0 | 1 |
| 1 | 4 | 1 | 3 | 0 | 4 |
| 2 | 6 | 6 | 3 | 6 | 0 |
| 3 | 4 | 4 | 0 | 4 | 0 |
| 4 | 1 | 1 | 0 | 1 | 0 |

The counts describe this roster. Inferring how often a conflict or an outage will occur would require evidence about each organization's behavior and shared dependencies. For a real release review, record who controls key recovery, who can restore signer state from a backup, and whether ostensibly separate organizations depend on the same administrator. The experiment studies release certification. Selecting a leader, propagating a proposal, changing the roster and arranging recovery require additional protocol rules.

## Exercise

B and C have a joint outage. Which rule can still authorize a release? Could B and C, if they both signed twice instead, permit competing certificates under that same rule?

**Answer.** Rule 1 still has A1, A2, A3 and D1. Rule 2 has only A1 and D1. Under Rule 1, B1 and C1 can also be the entire intersection of two quorums, for example {B1, C1, A1, A2} and {B1, C1, A3, D1}. The same pair of organizations can therefore be unnecessary for forming one release and still occupy every shared position between two particular certificates.

## Sources and related reading

- Malkhi and Reiter treat quorum intersection and availability as separate requirements under explicit failure assumptions. The rosters and enumeration above are a teaching example. [Byzantine Quorum Systems (1998)](https://users.ece.cmu.edu/~reiter/papers/1998/DC.pdf)
- For what a witness actually checks before signing, see [Witness Cosigning and Collective Authority](https://github.com/onConsensus/website/wiki/Witness-Cosigning-and-Collective-Authority). To identify the artifact being certified, see [Content-Addressed Model Bundles](https://github.com/onConsensus/website/wiki/Content-Addressed-Model-Bundles).