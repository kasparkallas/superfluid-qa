---
id: "1136180337706279012"
title: "FlowScheduler is a SuperApp to enable batch calls"
date: 2023-08-02
category: super-apps
tags: [FlowScheduler, SuperApp, batch-calls, scheduling]
asker: benlive_
answered_by: Kaspar | Superfluid
is_team_answer: true
resolved: true
---

## Question

Hi, everyone, I have a question about the FlowScheduler contract. Why does it need to be a SuperApp if it doesn't have any callbacks implemented and is not going to have incoming or outgoing streams?

## Answer

**Answered by: Kaspar | Superfluid**

It's a SuperApp to be compatible with Superfluid's Batch Calls: https://docs.superfluid.finance/superfluid/developers/batch-calls

For example, that enables us to start a stream and schedule an end date in a *single* transaction.

## Follow-up

**Why FlowScheduler is a SuperApp:**

**Reason: Batch Call compatibility**

Batch calls allow multiple Superfluid operations in a single transaction, but can only include:
1. Direct CFA/IDA operations
2. Calls to registered SuperApps

**Example - Schedule end date when creating flow:**

```typescript
import { Framework } from "@superfluid-finance/sdk-core";

const sf = await Framework.create({ chainId: 137, provider });
const daix = await sf.loadSuperToken("DAIx");

// Get FlowScheduler
const flowScheduler = "0x..."; // FlowScheduler address

// Create flow + schedule end in SINGLE transaction
const batchCall = sf.batchCall([
  // 1. Start the stream
  daix.createFlow({
    receiver: receiverAddress,
    flowRate: "1000000000000000" // ~2.6 DAI/month
  }),

  // 2. Schedule automatic termination (only works because FlowScheduler is SuperApp)
  {
    populateTransactionPromise: flowSchedulerContract.populateTransaction.createFlowSchedule(
      daix.address,
      receiverAddress,
      Math.floor(Date.now() / 1000) + 2592000, // 30 days from now
      "0x" // empty userData
    )
  }
]);

await batchCall.exec(signer);
```

**Without SuperApp registration:**

```typescript
// ❌ This would require TWO transactions
// Transaction 1: Create flow
await daix.createFlow({
  receiver: receiverAddress,
  flowRate: "1000000000000000"
}).exec(signer);

// Transaction 2: Schedule end
await flowScheduler.createFlowSchedule(
  daix.address,
  receiverAddress,
  endDate,
  "0x"
);
```

**FlowScheduler SuperApp characteristics:**

**Minimal SuperApp:**
```solidity
contract FlowScheduler is SuperAppBase {
    // No callbacks implemented
    // afterAgreementCreated - not used
    // afterAgreementUpdated - not used
    // afterAgreementTerminated - not used

    // Just needs SuperApp registration for batch call compatibility
}
```

**Benefits of being a SuperApp:**

1. **Atomic operations**: Create + schedule in one tx
2. **Better UX**: Single wallet confirmation
3. **Gas efficient**: One transaction instead of two
4. **Safer**: No intermediate state

**Other batch call examples with FlowScheduler:**

**Delete flow + cancel schedule:**
```typescript
const batchCall = sf.batchCall([
  daix.deleteFlow({
    sender: senderAddress,
    receiver: receiverAddress
  }),
  {
    populateTransactionPromise: flowScheduler.populateTransaction.deleteFlowSchedule(
      daix.address,
      senderAddress,
      receiverAddress
    )
  }
]);
```

**Update flow + reschedule:**
```typescript
const batchCall = sf.batchCall([
  daix.updateFlow({
    receiver: receiverAddress,
    flowRate: newFlowRate
  }),
  {
    populateTransactionPromise: flowScheduler.populateTransaction.deleteFlowSchedule(
      daix.address,
      senderAddress,
      receiverAddress
    )
  },
  {
    populateTransactionPromise: flowScheduler.populateTransaction.createFlowSchedule(
      daix.address,
      receiverAddress,
      newEndDate,
      "0x"
    )
  }
]);
```

**SuperApp registration levels:**

FlowScheduler uses minimal registration:
- No callbacks needed
- Just needs to be in SuperApp registry
- Allows inclusion in batch calls

This design pattern enables atomic multi-step operations without requiring callback implementations!
