Six members of a research cooperative have 60 credits to allocate among shared projects. Several members approve the same project, and some approve more than one. How can the tally account for the share of the budget their earlier choices have already used?

Participatory budgeting gives eligible participants a role in choosing funded projects. The **Method of Equal Shares** starts each voter with an equal virtual balance. Its decisions depend on which projects each voter supports, each project’s cost and the specified interpretation of a vote. The worked example uses the basic rule with unit approval utility. Each approved project gives its supporter one unit of modeled benefit. The paper also studies cost-based utility, which can give a different allocation. [Proportional Participatory Budgeting with Additive Utilities](https://proceedings.neurips.cc/paper/2021/hash/69f8ea31de0c00502b2ae571fbab1f95-Abstract.html)

## Calculate the price for each project

For an eligible project, find the smallest per-supporter price that pays its full cost. Each approving voter contributes the smaller of their remaining balance and that price. If the supporters’ combined balances fall below the cost, the project is unaffordable in that round. Fund the affordable project with the lowest price, deduct the contributions and repeat. A community must choose a tie rule in advance when equally priced projects can compete for the same balances.

## A worked allocation

In this fictional round, each of six verified voters starts with ten virtual credits. Organizers have accepted four projects. Each must be funded in full, and several supporters can share its cost. The costs are fixed and the projects can operate independently. Each voter can approve any number of projects.

| Project | Cost | Approving voters | Initial price per supporter |
| --- | ---: | --- | ---: |
| A. Archive | 20 | 1, 2, 3, 4 | 5 |
| B. Benchmark | 18 | 1, 2, 5 | 6 |
| C. Captions | 8 | 3 | 8 |
| D. Documentation | 12 | 4, 6 | 6 |

1. **Fund A.** Its four supporters pay five apiece. Their balances fall to five. Voters 5 and 6 still have ten each.
2. **Compare the new prices.** B requires payments of 5, 5 and 8, giving a price of eight. D requires 5 and 7, giving a price of seven. C’s sole supporter has only five. Fund D, paying twelve credits from voters 4 and 6.
3. **Fund B.** Its supporters still hold 5, 5 and 10, so the price remains eight. After deducting 5, 5 and 8, the final balances in voter order are 0, 0, 5, 0, 2 and 3.

The cooperative has allocated 20 + 12 + 18 = 50 credits and has ten left. C costs only eight, but its single supporter can contribute five. The basic rule stops here.

## Decide what happens to unused funds

The method’s authors describe several completion policies, including rerunning with larger virtual shares while checking the real spending cap and carrying funds into a later round. Publishing the chosen policy before voting lets participants reproduce the result. The cooperative could also publish a round-by-round allocation with anonymous ballot identifiers and a separate ledger showing when approved work was delivered and paid. [Completion of the Method of Equal Shares](https://equalshares.net/implementation/completion/) · [Treasury governance and grant accountability](https://github.com/onConsensus/website/wiki/Treasury-Governance-and-Grant-Accountability)

## Exercise

Repeat the original election after voter 6 also approves C. All four costs, the other approvals and the basic stopping rule stay the same.

**Answer.** C now comes first at a price of four. A follows at five, leaving voter 3 with one credit and voter 4 with five. D’s supporters together hold only 5 + 6 = 11 credits for a project costing twelve. B remains affordable at eight and receives eighteen. The cooperative funds C, A and B for 46 credits, leaving fourteen. An additional approval changes both the first selection and the affordability of a later project.
