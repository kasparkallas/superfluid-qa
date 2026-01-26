---
id: "1139196468922687488"
title: "IDA distributions require approval - pending until claimed or approved"
date: 2023-08-10
category: distributions
tags: [IDA, approval, claim, pending-distribution, subscription]
asker: ialberquilla
answered_by: Kaspar | Superfluid
is_team_answer: true
resolved: true
---

## Question

Hey! I've been playing around with instant distribution, I have deployed a contract on a testnet that implements distribute. After calling distribute I see the tokens moving out the contract, but the destination wallets looks like there is a pending approval.

What should I do to allow receivers get their tokens?

## Answer

**Answered by: Kaspar | Superfluid**

When the receivers *approve* the subscription then the distributions start to show up in their Super Token balance automatically.

Until then, they'd need to manually claim the tokens that were distributed to show up in the balance.

## Follow-up

**IDA distribution flow:**

**Two states for receivers:**

**1. Not approved (default):**
- Distributions are pending
- Tokens held in IDA contract
- Must manually claim
- Balance doesn't update automatically

**2. Approved:**
- Distributions are automatic
- Balance updates instantly
- No manual claiming needed
- Tokens appear immediately

**Approving a subscription (receiver side):**

```typescript
import { Framework } from "@superfluid-finance/sdk-core";

const sf = await Framework.create({ chainId: 80001, provider });
const daix = await sf.loadSuperToken("DAIx");

// Receiver approves subscription
const approveOp = daix.approveSubscription({
  indexId: "0", // The index ID from publisher
  publisher: publisherAddress
});

await approveOp.exec(receiverSigner);
```

**After approval:**
- All pending distributions are claimed automatically
- Future distributions appear in balance immediately
- No gas cost for future distributions

**Claiming without approval:**

```typescript
// Receiver can claim without approving subscription
const claimOp = daix.claim({
  indexId: "0",
  publisher: publisherAddress
});

await claimOp.exec(receiverSigner);
```

**This claims:**
- Only current pending amount
- Still need to claim future distributions
- Or approve subscription for automatic distribution

**Publisher distributing tokens:**

```typescript
// Publisher creates index
const createIndexOp = daix.createIndex({
  indexId: "0"
});
await createIndexOp.exec(publisherSigner);

// Add subscribers with units
const updateSubscriptionOp = daix.updateSubscriptionUnits({
  indexId: "0",
  subscriber: receiver1Address,
  units: "100"
});
await updateSubscriptionOp.exec(publisherSigner);

// Distribute tokens
const distributeOp = daix.distribute({
  indexId: "0",
  amount: ethers.utils.parseEther("1000").toString()
});
await distributeOp.exec(publisherSigner);
```

**What happens:**
- Tokens leave publisher's balance immediately
- If receiver approved: tokens appear in balance
- If receiver not approved: tokens pending until claimed

**Checking subscription status:**

```typescript
// Check if receiver has approved
const subscription = await daix.getSubscription({
  publisher: publisherAddress,
  indexId: "0",
  subscriber: receiverAddress,
  providerOrSigner: provider
});

console.log({
  approved: subscription.approved,
  units: subscription.units,
  pendingDistribution: subscription.pendingDistribution
});
```

**Viewing pending distributions:**

In Superfluid Console:
- Navigate to account page
- "Distributions" tab
- Shows pending amounts for unapproved subscriptions
- Click "Claim" to receive tokens

**Best practices:**

**For publishers:**
1. Communicate to receivers about approving subscriptions
2. Provide UI for approval in your dApp
3. Consider distributing small test amount first

**For receivers:**
1. Approve subscriptions you trust for automatic distribution
2. Claim manually for untrusted sources
3. Can revoke approval anytime

**Revoking approval:**

```typescript
const revokeOp = daix.revokeSubscription({
  indexId: "0",
  publisher: publisherAddress
});

await revokeOp.exec(receiverSigner);
```

**After revoking:**
- Stops automatic distributions
- Back to manual claiming
- Pending distributions must be claimed

**Gas costs:**

- **Approve**: One-time gas cost by receiver
- **Distribute (approved)**: Gas paid by publisher, tokens appear automatically
- **Claim**: Gas cost every time receiver claims

Approving subscriptions provides the smoothest UX for recurring distributions!
