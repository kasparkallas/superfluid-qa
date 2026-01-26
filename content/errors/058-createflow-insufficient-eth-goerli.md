---
id: "1090613650940768306"
title: "createFlow error - insufficient ETH for gas on Goerli"
date: 2023-03-29
category: errors
tags: [createFlow, gas, Goerli, Mumbai, Sepolia, ETH]
asker: vrajdesai
answered_by: vrajdesai
is_team_answer: false
resolved: true
---

## Question

Hey I tried to run example of creating a flow from codesandbox and it gives me this error while creating flow.

I run the example of creating flow from here: https://docs.superfluid.finance/superfluid/developers/constant-flow-agreement-cfa/money-streaming-1

I already checked on console, that no outgoing stream is there from my wallet also I have enough fDAIx token.

## Answer

**Self-answered by: vrajdesai**

Solved it, actually, I didn't have enough Goerli to make a transaction, now really need a support for Sepolia.

**Sunny Jaycer suggested:** Try Mumbai testnet! Much easier to get testnet MATIC to work with there.

**Sam F added:** Working on it! re: Sepolia

**Context about Goerli issues from another user:**

Yeah I have my project live since 3 months and now it is showing cannot estimate gas with my account which has 0.8 ETH while starting the stream. But if I try the same with 2 ETH balance then its showing no error.

Goerli gas fees are so damn high these days.📈📈📈

## Follow-up

Goerli testnet has become problematic due to:
- Extremely high gas fees
- Difficulty obtaining testnet ETH
- Losing support amongst infrastructure providers

Recommended alternatives:
- **Polygon Mumbai** (easiest, has faucets)
- Avalanche Fuji
- Arbitrum Goerli
- Optimism Goerli
- Sepolia (planned, waiting for The Graph deployment)
