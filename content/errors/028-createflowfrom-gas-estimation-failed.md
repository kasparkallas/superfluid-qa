---
id: "1070025734204170330"
title: "createFlowFrom gas estimation failed - permission issue"
date: 2023-01-31
category: errors
tags: [createFlowFrom, gas-estimation, permissions, ACL, msg.sender]
asker: Ankush
answered_by: Godspower Eze
is_team_answer: false
resolved: true
---

## Question

I was trying to use the `createFlowFrom` function of CFA to create a stream but came across this issue of "Gas Estimation Failed".

I gave all the necessary approvals. I am using the `createOperator` function in the contract.

Contract code: https://github.com/Ankush523/FlowFinance/blob/master/src/SmartContracts/contracts/Flow.sol (line 97)

## Answer

**Answered by: Sam F**

Hey is this in the moneyRouter example?

Did your EOA grant the contract the permission to create a stream on behalf of msg.sender?

Does msg.sender have enough super tokens in their wallet?

**Answered by: Godspower Eze**

How are you granting the contract the necessary permissions? Are you using the SDK or are you using the createOperator function in your contract?

I think that might be the issue. Using that function makes your contract the caller so you are actually giving the contract permission to itself. And, then when you try to create a flow it still fails because your EOA hasn't set the right permissions for the contract.

Try using the SDK to give your contract the right permissions. That way you are giving the contract permissions directly from your EOA.

## Follow-up

The issue was that calling `createOperator` from within the contract means the contract is granting permissions to itself (msg.sender is the contract). The permissions need to be granted by the user's EOA, which should be done via the SDK or frontend, not from within the contract.
