---
id: "1065233855084249270"
title: "FlowScheduler createFlowSchedule failing - invalid start time"
date: 2023-01-18
category: streams
tags: [FlowScheduler, createFlowSchedule, timestamp, Tenderly, debugging]
asker: 0xVaibhav
answered_by: Vijay
is_team_answer: false
resolved: true
---

## Question

I was exploring Superfluid scheduling today and I am unable to create a new flow schedule. Can someone help me?

I have provided the permission to the scheduler and can confirm it in Superfluid console but still my transaction failed. I set the startAmount to 0 so I don't think I need to provide an approval of ERC20 token.

Transaction links:
- https://console.superfluid.finance/subgraph (showing permissions)
- https://mumbai.polygonscan.com/tx/0x7b6b9d96ab4c553e81acc5a0f7d1237e4911c83b323c12652e93e7aebb37b83e

## Answer

**Answered by: Vijay**

Hey, can you paste the URLs too? It will be easier to debug.

BTW, I often find that Tenderly is helpful to decode reverts.

If you expand it, it highlights the line it reverted at. Looks like you might have put an invalid start time.

I'll try to look into it more later.

## Follow-up

**0xVaibhav:** No problem I got it - I didn't set the time correctly. Thanks for the help!

The issue was resolved by fixing the timestamp parameter in the createFlowSchedule call.
