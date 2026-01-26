---
id: "1098969708981661716"
title: "Safe module creating flow - use SuperTokenV1Library"
date: 2023-04-21
category: smart-contracts
tags: [Safe, Gnosis-Safe, module, SuperTokenV1Library, createFlow, host]
asker: mahikajaguste
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

I am trying to build a Safe module that will let anyone start a stream from the Safe to themselves if they fulfill certain criteria. In the attached code snippet, the first two calls work correctly. However, the createFlow call gives an error:

```
Error: VM Exception while processing transaction: reverted with reason string 'Could not execute flow creation'
```

## Answer

**Answered by: Sam F**

Does the contract you're trying to send funds from currently have super tokens?

And you can do this in a much simpler way using our libraries as opposed to via the host: https://docs.superfluid.finance/superfluid/developers/constant-flow-agreement-cfa/cfav1-library

You're looking for the **SuperTokenV1Library**. Example contract is here: https://github.com/superfluid-finance/super-examples/blob/main/projects/tradeable-cashflow/contracts/RedirectAll.sol

**mahikajaguste responded:** I was able to sort it out, thank you!

## Follow-up

When building contracts that create flows (including Safe modules), use the **SuperTokenV1Library** instead of calling the host contract directly. This provides a much simpler interface and handles the complexity of interacting with the protocol correctly.

Example:
```solidity
using SuperTokenV1Library for ISuperToken;

token.createFlow(receiver, flowRate);
```

Much simpler than constructing callAgreement calls to the host!
