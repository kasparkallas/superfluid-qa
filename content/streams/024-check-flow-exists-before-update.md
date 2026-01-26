---
id: "1068251976883785778"
title: "How to check if flow exists before calling updateFlow"
date: 2023-01-26
category: streams
tags: [updateFlow, createFlow, getFlowInfo, flowRate, flow-existence]
asker: Archisman Das
answered_by: Godspower Eze
is_team_answer: false
resolved: true
---

## Question

I had a doubt regarding `createFlow` and `updateFlow`. If there is no existing stream from a sender to recipient, and the `updateFlow` function is executed, will a new stream be created or will it revert the transaction?

If it reverts, can I check beforehand that if the stream exists or not, then call the required function?

## Answer

**Answered by: Sam F**

`updateFlow` will revert if the flow does not already exist.

**Answered by: Godspower Eze**

Yes, you can check if a stream exists in the contract itself using the `getFlowInfo` function. It takes `sender` and `receiver` as arguments.

The function returns the `timestamp`, `flowRate`, `deposit` and `owedDeposit`. If the `flowRate` is `0` that means no stream is currently ongoing from the `sender` to the `receiver`.

**Fran | Superfluid** gave XP for the perfect precise answer.

## Follow-up

The questioner thanked and confirmed they'll try using `getFlowInfo` to check flow existence before deciding whether to call `createFlow` or `updateFlow`.
