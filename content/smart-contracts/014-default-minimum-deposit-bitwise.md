---
id: "1063949658487009321"
title: "DEFAULT_MINIMUM_DEPOSIT bitwise operation explanation"
date: 2023-01-15
category: smart-contracts
tags: [deposit, bitwise, app-credit, super-app, clipping]
asker: shafu
answered_by: Sam F
is_team_answer: false
resolved: false
---

## Question

Could someone explain this line from ConstantFlowAgreementV1.sol in more detail?

https://github.com/superfluid-finance/protocol-monorepo/blob/f80a180ffe55dc4951e9553637a6aa60803d25a8/packages/ethereum-contracts/contracts/agreements/ConstantFlowAgreementV1.sol#L54

Follow-up question: Why do we use:
```solidity
uint256(uint96(1 << 32))
```
when it's equivalent to:
```solidity
uint256(1 << 32)
```

## Answer

**Answered by: Sam F**

Good question. The short answer is that there is a bit clipping issue that this DEFAULT_MINIMUM_DEPOSIT helps to mitigate against when streaming into a super app. We're using a bitwise operation to actually get the number (which is really just 2^32 I believe).

Note that this is different from the minimum deposit amount that is required for creating a flow in general - this is specifically related to super apps and the App Credit system.

You can read more about the App Credit system and the clipping here: https://github.com/superfluid-finance/protocol-monorepo/wiki/About-App-Credit

**For the follow-up question about the double cast:**

This is a good question actually, because I think you're right that it's equivalent (I think that the result of a bitwise operation is a uint). Paging @Vincent | Superfluid on this one - maybe he'll have a better answer from the protocol side.

## Follow-up

The second part of the question about why the double cast `uint256(uint96(1 << 32))` is used remains partially unanswered, pending input from the protocol team.
