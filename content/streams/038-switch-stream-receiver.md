---
id: "1074024482387279942"
title: "Switch stream receiver from B to C without sender action"
date: 2023-02-11
category: streams
tags: [deleteFlow, createFlow, batch-call, ACL, receiver-change]
asker: 0xVaibhav
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

Hey I wanted to ask something. Is it possible to switch a user stream to someone else's account? For example if A is sending stream to B and somehow using ACL permissions or whatever can we switch that stream from A to C without A making any modifications to the stream?

Context: Just an idea I read in Superfluid ideas suggestions for this month wavepool called salary bonds.

## Answer

**Answered by: Sam F**

What's the use case for this?

What you'd have to do here is:
a) delete stream from A > B
b) create stream from A > C with same flow rate as the one from A > B

Using our SDK, you could create a batch call which would do this in a single transaction. It would look like this:

```javascript
const daix = await sf.loadSuperToken('DAIx');

const deleteFlowOperation = daix.deleteFlow({
  sender: addressA,
  receiver: addressB
});

const createFlowOperation = daix.createFlow({
  receiver: addressC,
  flowRate: previousAtoBFlowRate
});

await sf.batchCall([deleteFlowOperation, createFlowOperation]).exec(signer);
```

**0xVaibhav added:** So I think the way it will work now is A will stream to B and then B will simultaneously stream to C.

## Follow-up

To redirect a stream from one receiver to another, you need to delete the old stream and create a new one. This can be done atomically in a single transaction using batch calls. The sender would need to grant ACL permissions for this operation.
