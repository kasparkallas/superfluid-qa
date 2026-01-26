---
id: "1079036561036955679"
title: "Subgraph balance doesn't include active streams"
date: 2023-02-25
category: subgraph
tags: [balance, realTimeBalance, netFlow, lastUpdatedTime, calculation]
asker: AayushCodes
answered_by: Fran | Superfluid
is_team_answer: true
resolved: true
---

## Question

I was trying to get token balances for accounts and for some reason, it is not working consistently. I tried querying token balances and it does not show balance for tokens except fDAIx. However I have other tokens as well.

Is there not any endpoint that tells you exact balance? I've done operations only on DAI.

## Answer

**Answered by: Fran | Superfluid**

Keep in mind this doesn't show you the balance. It shows you the balance at a specific timestamp. It doesn't count active streams. I assume in these other currencies you are receiving streams, but haven't done any operations yourself?

To calculate the exact balance you'll need to pull more data (`netFlow` and `lastUpdatedTime`) and calculate the difference.

No, not at the moment! Such an endpoint as a lambda function would make for a great Hackathon project though 🙂

## Follow-up

The subgraph returns `balanceUntilUpdatedAt` which is a snapshot at a specific timestamp and doesn't account for active streams. To get the current real-time balance, you need to:
1. Query `balanceUntilUpdatedAt`
2. Query `netFlow` (net incoming/outgoing flow rate)
3. Query `lastUpdatedTime`
4. Calculate: `currentBalance = balanceUntilUpdatedAt + (netFlow * (currentTime - lastUpdatedTime))`

Creating a lambda function endpoint for real-time balances would be a useful project.
