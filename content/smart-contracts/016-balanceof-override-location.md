---
id: "1065176113673941033"
title: "Where is balanceOf function overridden in Superfluid"
date: 2023-01-18
category: smart-contracts
tags: [balanceOf, realTimeBalances, SuperToken, CFA]
asker: dskweb3
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

I'm reading docs, and I have one question. I read that the `balanceOf` function is overridden, but I cannot find it on a code basis in Solidity. Please tell me on a code basis.

## Answer

**Answered by: Sam F**

Super agreement `realTimeBalances` are used to calculate token balances (in addition to standard balanceOf functionality you're used to on token transfers).

https://github.com/superfluid-finance/protocol-monorepo/blob/dev/packages/ethereum-contracts/contracts/agreements/ConstantFlowAgreementV1.sol#L110
