---
id: "1059163973976596480"
title: "FlowScheduler vs ACL for Gelato automation"
date: 2023-01-01
category: streams
tags: [FlowScheduler, ACL, Gelato, automation, deleteFlow, permissions]
asker: docker01
answered_by: axe1395
is_team_answer: false
resolved: true
---

## Question

I'm trying to automate stream deletion with Gelato. I don't understand why I need to use `createFlowSchedule` and `executeDeleteFlow`. What does the FlowScheduler contract do that I cannot already do using the normal CFA contract?

My goal is to automate the delete flow operation. Ideally, I want to call this in the same call when calling `createFlow` (using OZ's `multicall`). I want to do all this from the frontend without creating more contracts.

My thought process without FlowScheduler:
1. encode `createFlow (CFAV1)`
2. encode `deleteFlow (CFAV1)`
3. encode `createTask (gelato ops)` with (2) as input
4. grant OZ's `multicall` contract permission to create flow for user
5. grant gelato ops automation contract permission to delete flow for user
6. use OZ's `multicall` contract to call both (1) and (3) in one function call
7. flow should start and end at specified timestamp

I tried this and it failed. Does this workflow not work in theory? How is using `FlowScheduler` different?

UPDATE: OZ's `multicall` does not work if calling external contract functions. Only works with functions where the contract inherits `multicall`.

Also asking: What is the use case for the `ByOperator` functions? When do I use `deleteFlowByOperator` vs `deleteFlow`? I granted Gelato ops contract permission via `updateFlowOperatorPermissions`, then passed `deleteFlow` to `createTask`, and it executed - shouldn't it only work with `deleteFlowByOperator`?

## Answer

**Answered by: axe1395**

You can use ACL if you know the address of the operator (account executing the operation) and you trust that address. You have methods with `ByOperator` so that account can execute operations (create, update, etc) in your name.

You use Scheduler to allow **anyone** to execute the operation, not just the operator itself.

### Why FlowScheduler Contract?

Imagine you don't want to give ACL permissions to a specific account, but instead you want to give the ability to anyone to create/delete if conditions are met. You give ACL permissions to FlowScheduler contract and lock execution to some conditions called **Schedule**. In this version, conditions are only by time (e.g., open stream after X, close stream after Y).

**Steps:**
1. Create the Schedule constraints (conditions that allow execution) in FlowScheduler contract: `createFlowSchedule`
2. **Any address calls FlowScheduler contract** to execute the desired operation `createFlow` or `deleteFlow`. This will check your constraints (step 1) and if everything is ok, execute the operation, else revert.

Using this contract allows you to abstract the caller and set conditions - not just the address from ACL can execute, but any address. This allows integrating with any automation backend you want to use.

### About ByOperator Functions

`ByOperator` is always ACL. If you use the CFAv1Library, the method would be `deleteFlow(sender, receiver, superToken)`. If not using the library, you use `deleteFlowByOperator`.

**Important:** For deleteFlow specifically, it's different from create/update because of liquidations. At the protocol level, you can call `deleteFlow` without `ByOperator` and it will also check ACL permissions. So both methods will work for delete operations. If you want to be clear about it, use `ByOperator`.

## Follow-up

CFAv1Library is to help integrations, not to implement SF itself. It avoids you ending up writing complex code - it's just easier for devs to call `deleteFlow`.

The questioner confirmed understanding and thanked for clarification.
