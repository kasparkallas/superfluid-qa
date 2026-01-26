---
id: "1070687512172957746"
title: "createFlow gas estimation error - insufficient ETH for gas"
date: 2023-02-02
category: errors
tags: [gas-estimation, createFlow, ETH, faucet, Goerli]
asker: sagarvd01
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

I'm getting gas estimation error while executing createFlow on Goerli. This is the payload.

The same error happens in the sample fiddle in documentation too.

I have 1000 DAIx and also no existing stream to the receiver address (0xee6).

My address: https://console.superfluid.finance/goerli/accounts/0xe80A22ceCba7650E9212089c76B27E6e8a06a409

## Answer

**Answered by: Sam F**

The two most likely reasons that this failed:
1) You don't have enough DAIx in your wallet to create the stream. Do you have DAIx?
2) The flow you're trying to create already exists. Do you have a flow of DAIx already created to 0xee6?

**After checking address:**

Hmm - you're fairly low on ETH: https://goerli.etherscan.io/address/0xe80A22ceCba7650E9212089c76B27E6e8a06a409

Can you hit our faucet here and try one more time? https://docs.superfluid.finance/superfluid/developers/super-tokens/super-token-faucet

## Follow-up

**sagarvd01:** It worked. Thanks.

The issue was insufficient ETH for gas fees, not lack of DAIx tokens. After using the faucet to get more ETH, the transaction succeeded.
