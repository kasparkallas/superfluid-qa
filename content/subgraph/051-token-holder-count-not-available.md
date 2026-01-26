---
id: "1085296457155874826"
title: "Get token holder count from subgraph"
date: 2023-03-14
category: subgraph
tags: [subgraph, token-holders, accountTokenSnapshots, balanceUntilUpdatedAt]
asker: seliqui
answered_by: Sam F
is_team_answer: false
resolved: false
---

## Question

Is there also an option to get the current amount of token holders?

(According to the BlockExplorer it should be "1249" currently. Unfortunately the Etherscan BlockExplorer API has problems with proxies.)

Later: I guess I still run into the 100 results limit there when querying accountTokenSnapshots.

## Answer

**Answered by: Sam F**

Hey nothing out of the box no.

But you might be able to use accountTokenSnapshots for this? Maybe try filtering by balanceUntilUpdatedAt?

Yes unfortunately [100 result limit].

I'll give our protocol team feedback on this though. I think it's feasible for us to add a property to the subgraph to track token holders. What are you using this for exactly? That could help me build a case for it.

## Follow-up

Token holder count is not directly available in the subgraph. The 100 result limit makes it difficult to count via accountTokenSnapshots. Feature request has been communicated to the protocol team for potential addition to the subgraph.
