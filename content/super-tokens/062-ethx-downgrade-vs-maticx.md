---
id: "1095002608252489878"
title: "ETHx downgrade not supported like MATICx downgrade to WMATIC"
date: 2023-04-10
category: super-tokens
tags: [ETHx, MATICx, downgrade, downgradeToETH, native-asset]
asker: mikeg1126
answered_by: Sunny Jaycer
is_team_answer: false
resolved: true
---

## Question

Is there a reason why downgrade on ETHx isn't supported while downgrade on MATICx to WMATIC is supported? I just found an issue in my contracts because of this variation.

## Answer

**Answered by: Sunny Jaycer**

I think this is a downgradeByETH thing: https://docs.superfluid.finance/superfluid/developers/super-tokens/super-tokens-solidity#native-asset-functions

Cc'ing @Didi | Superfluid here.

## Follow-up

The difference relates to native asset wrapper functions. ETHx and MATICx have slightly different downgrade methods:
- **MATICx**: Has `downgrade()` which returns WMATIC, and `downgradeToETH()` which returns native MATIC
- **ETHx**: Uses `downgradeToETH()` for native ETH

Refer to the native asset functions documentation for the specific methods available for each native asset SuperToken.
