---
id: "1065705527276994620"
title: "approve() and increaseAllowance() don't work inside constructor"
date: 2023-01-19
category: smart-contracts
tags: [approve, allowance, constructor, msg.sender, transferFrom]
asker: Archisman Das
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

I added these two lines in the constructor:
```solidity
spreaderToken.approve(address(this), initialAmount);
spreaderToken.increaseAllowance(address(this), initialAmount);
```

But I don't know why this is not working. Just after this I have a separate function that uses `transferFrom` of the SuperToken which fails due to insufficient allowance.

But once I call the same allowance from Etherscan and then transfer using the same function it works.

Does that mean approve/allowance doesn't work inside constructor?

## Answer

**Answered by: Sam F**

Calling `spreaderToken.approve(address(this), initialAmount)` inside of your contract will attempt to grant an approval to the contract itself.

The `msg.sender` on this call is the contract, not the contract's deployer or the caller of the function (if you moved it outside of the contract). If you want to allow a user to give an approval to the contract, you'll need to use either a script or a function that's called from a UI i.e. with ethers or Superfluid SDK Core.

**rashtrakoff** explained: The thing is the contract doesn't have a code (codesize is 0) during construction. Could this mean the ERC20 tokens don't work for them? BTW, where are you triggering the increaseAllowance? If it's inside the contract which needs the allowance, that might not work.

**rashtrakoff** suggested: I would either use an initializer function which can only be called by contract owner or else use CREATE2 if you don't want any owner.

**Aditya** linked to the docs: https://docs.superfluid.finance/superfluid/developers/solidity-examples/interacting-with-superfluid-smart-contracts#common-mistakes

## Follow-up

The questioner confirmed understanding. The issue is that calling `approve()` from within the contract means `msg.sender` is the contract itself, not the user. Approvals need to be granted by the user's EOA, either through a frontend or initialization function.
