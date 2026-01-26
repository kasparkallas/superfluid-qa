---
id: "1096361323513794642"
title: "Calculate total amount flowed so far in Solidity"
date: 2023-04-14
category: smart-contracts
tags: [getFlow, flowRate, timestamp, total-amount, calculation]
asker: docker01
answered_by: Fran | Superfluid
is_team_answer: true
resolved: true
---

## Question

Hi quick question, how can I get the "total amount that has flowed so far" for CFA in Solidity?

## Answer

**Answered by: Fran | Superfluid**

Do `getFlow`, and you'll receive the flowrate and the time the stream started (at that flowrate).

Multiply `flowrate` by (`block.timestamp - start-time`).

Keep in mind that this will only give you the last "stream period". If the stream was updated (changing the flowrate) then a more complex setup would be needed to do this accurately on-chain.

## Follow-up

To calculate total flowed amount:

```solidity
(uint256 timestamp, int96 flowRate, , ) = cfa.getFlow(token, sender, receiver);
uint256 totalFlowed = uint256(int256(flowRate)) * (block.timestamp - timestamp);
```

**Important limitation**: This only works for the current stream period. If the stream was ever updated with a different flow rate, you would need to track historical flow rates and their durations separately to get an accurate total.
