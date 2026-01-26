---
id: "1118139851385085952"
title: "Creating flow from contract - contract needs SuperToken balance"
date: 2023-06-13
category: smart-contracts
tags: [createFlow, contract, balance, createFlowFrom, SuperTokenV1Library]
asker: rixcian
answered_by: Sunny Jaycer
is_team_answer: false
resolved: true
---

## Question

Hey guys, I'm having an issue with creating a flow from my own contract.

```solidity
// Flowsender.sol
...
/// @dev creates a stream from this contract to desired receiver at desired rate
function createStream(int96 flowRate, address receiver) external {
    // Create stream
    daix.createFlow(receiver, flowRate); // line 47, where revert happens
}
```

But what if I wanted to create stream between `msg.sender` and `receiver` in this contract? Do I have to use `daix.createFlowFrom(msg.sender, receiver, flowRate)` instead?

Or `createFlowFrom()` method is deprecated/removed? Because I didn't find any source code for this function in Superfluid. Only six months old example here: https://github.com/superfluid-finance/super-examples/blob/0b90a34602dc9cab4a10ac59aefebef1bf5384cd/projects/money-streaming-intro/money-streaming-intro-foundry/src/MoneyRouter.sol#L72

I only found `createFlowByOperator()` which I think is the new version.

## Answer

**Answered by: Sunny Jaycer**

Since you're creating a flow from the flowSender contract to another address, the flowSender contract needs to have a balance of DAIx in order to start the stream. Can you verify that you've given the flowSender contract some DAIx?

**Answered by: Kaspar | Superfluid**

Started a thread. [Provided detailed answer about createFlowFrom vs createFlowByOperator]

## Follow-up

**Creating flows from contracts - two patterns:**

**1. Contract as sender (what you tried):**
```solidity
function createStream(int96 flowRate, address receiver) external {
    daix.createFlow(receiver, flowRate);
}
```
- ✓ Contract must have DAIx balance
- ✓ Stream flows from contract → receiver
- ✓ Contract pays for the stream

**2. User as sender (createFlowFrom pattern):**
```solidity
function createStreamForUser(address sender, int96 flowRate, address receiver) external {
    // User must grant ACL permissions to this contract first
    daix.createFlowFrom(sender, receiver, flowRate);
}
```
- ✓ User must have DAIx balance
- ✓ User must grant ACL permissions to contract
- ✓ Stream flows from user → receiver
- ✓ User pays for the stream

**Method naming update:**
- `createFlowFrom()` → deprecated in favor of `createFlowByOperator()`
- Both do the same thing - create flow on behalf of another address
- Requires ACL permissions from the sender

Choose pattern based on who should pay for the stream: the contract or the user.
