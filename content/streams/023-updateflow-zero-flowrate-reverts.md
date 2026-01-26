---
id: "1068070393258184744"
title: "updateFlow with zero flowRate will revert"
date: 2023-01-26
category: streams
tags: [updateFlow, flowRate, zero, deleteFlow, revert]
asker: rashtrakoff
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

I see that passing `flowRate` as 0 to `updateFlow`, it will not delete the existing stream as per notes in `IConstantFlowAgreementV1` interface:

```solidity
* @custom:note
* - Only the flow sender may update the flow rate
* - Even if the flow rate is zero, the flow is not deleted
* from the system
* - Deposit amount will be adjusted accordingly
* - No new gas fee is charged
*/
function updateFlow
```

Does this mean agreement termination hooks are also not called?

Context: After each termination the outgoing flowrate (of a superapp) needs to be decreased. However, I can't always use `updateFlow` as the new outgoing flowrate can be 0 and hence in such a case I will have to use `deleteFlow`.

None of this is problematic but I was just curious as to why `updateFlow` can take 0 as flowrate.

## Answer

**Answered by: Sam F**

Hey @rashtrakoff - that comment is actually a little misleading. Trying to update the flowRate with a value of zero will revert. We'll fix this so that it's more clear.

You can see this in `_createOrUpdateFlowCheck`, which runs when a flow is created or updated.

Do you have a situation where you're trying to pass a flowRate of zero? Or just handling edge cases?

**rashtrakoff clarified:** So after each termination the outgoing flowrate (of a superapp) needs to be decreased. However, I can't always use updateFlow as the new outgoing flowrate can be 0 and hence in such a case I will have to use deleteFlow.

**Sam F:** Got you - makes sense. The short answer is that it can't - sorry for confusion.

## Follow-up

The documentation comment is misleading and will be fixed. In practice, `updateFlow` with a zero flowRate will revert. Use `deleteFlow` when you need to set flowRate to zero.
