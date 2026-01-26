---
id: "1095699992745873429"
title: "Monitor stream status and react when stopped"
date: 2023-04-12
category: general
tags: [monitoring, webhooks, subgraph, SuperApp, callbacks, Alchemy]
asker: labsterx
answered_by: geoty
is_team_answer: false
resolved: true
---

## Question

I'm thinking about building a Web3 app at the Hackathon using Superfluid. For this project I might need to keep checking whether one account is still streaming money to another account and take immediate actions once the streaming has stopped. What would be the best way to do so? Do you have any code examples?

Without using Alchemy custom webhooks, I will basically need to setInterval() and check the flow using API or subgraph, right? Would it be too costly for API calls?

One more question: I can use the Superfluid subgraph via API calls without API key or quota limit, right?

## Answer

**Answered by: geoty**

Subgraph is one way, you can see if an account flow has changed or gone to zero. If you need to react in Solidity a super-app callback is another way (onFlowUpdated or deleted).

Additionally you can subscribe using newly released Alchemy custom webhooks, and have that call your own endpoint on every event.

You could also do a lambda in AWS that runs every minute (this would be free). Alchemy has also free tier so it might be free. Also Moralis has also webhooks but only on mainnets.

**Sam F:** @georgety would know more, is SF sponsoring these subgraphs? [regarding quota limits]

## Follow-up

To monitor stream status changes:

**On-chain (immediate):**
- SuperApp callbacks (`afterFlowUpdated`, `afterFlowDeleted`)

**Off-chain (polling/webhooks):**
- **Subgraph polling**: Query at intervals (free, no quota limits)
- **Alchemy webhooks**: React to events in real-time (has free tier)
- **Moralis webhooks**: Mainnet only
- **AWS Lambda**: Run checks every minute (free tier available)
- **Gelato Web3 Functions**: 1-minute interval automation

Choose based on whether you need immediate on-chain reactions or can work with off-chain monitoring.
