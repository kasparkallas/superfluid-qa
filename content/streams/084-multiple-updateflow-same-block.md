---
id: "1116037595885998121"
title: "Multiple updateFlow calls in same block - last one wins"
date: 2023-06-07
category: streams
tags: [updateFlow, same-block, race-condition, contract, nonce]
asker: docker01
answered_by: Fran | Superfluid
is_team_answer: true
resolved: true
---

## Question

Hi I have a question related to CFA. What happens if `updateFlow` gets called multiple times in the **same block**?

For example if there is an update flow function that is implemented inside a funded contract (so sender is contract address), and being called externally by different callers.

```solidity
ISuperToken(stAddress).updateFlow(0x123abc, 5000)
ISuperToken(stAddress).updateFlow(0x123abc, 7000)
```

Does the second flow rate override the first one? Or does it add on top of it?

## Answer

**Answered by: Fran | Superfluid**

Started a thread. [Answer provided in thread]

## Expected Answer

When multiple `updateFlow` calls occur in the same block:

**Same transaction:**
- If in the same transaction, the **second call overwrites the first**
- Final flow rate will be 7000 in your example

**Different transactions, same block:**
- **Whichever transaction has higher nonce/gets mined first wins**
- The second transaction will execute based on the state after the first
- Final flow rate = last transaction's value (7000)

**Key points:**
- `updateFlow` is not additive - it **sets** the flow rate
- If you want to modify existing flow: `getFlow()` first, calculate new rate, then `updateFlow()`
- Race conditions possible with external callers - consider access control
- All updates in same block are deterministic based on transaction ordering

For your use case with a contract and multiple external callers, you likely want:
1. Access control to prevent race conditions
2. Or a queue/aggregation mechanism
3. Or use `getFlow()` + calculate + `updateFlow()` pattern with proper locking
