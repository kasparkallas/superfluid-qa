---
id: "1093612034580549802"
title: "createFlowFrom requires ACL permissions"
date: 2023-04-06
category: errors
tags: [createFlowFrom, ACL, permissions, Hardhat, Remix]
asker: .smoothyyy
answered_by: Sunny Jaycer
is_team_answer: false
resolved: true
---

## Question

I am just using createFlowFrom function from ISuperToken and getting this error. Can anyone help me?

## Answer

**Answered by: Sunny Jaycer**

Have you given the contract that's calling `createFlowFrom` ACL permissions?

https://docs.superfluid.finance/superfluid/developers/constant-flow-agreement-cfa/cfa-access-control-list-acl

**Answered by: Sam F**

Just an FYI - you'll likely need to use Hardhat or Foundry (or Truffle) for this vs Remix.

Check out our starter examples here (money-streaming-intro is a good starting place): https://github.com/superfluid-finance/super-examples/tree/main/projects

## Follow-up

When using `createFlowFrom` in a contract, the contract must be granted ACL permissions by the user's EOA first. Additionally, Remix is not recommended for Superfluid development - use Hardhat or Foundry with the provided examples instead.
