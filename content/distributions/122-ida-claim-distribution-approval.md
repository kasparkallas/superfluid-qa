---
id: "1162547259913805934"
title: "IDA distributions disappear until claimed or approved"
date: 2023-10-14
category: distributions
tags: [IDA, distribution, claim, approval, pending, subscription]
asker: Deleted User
answered_by: 0xdavinchee
is_team_answer: true
resolved: true
---

## Question

Tx - https://mumbai.polygonscan.com/tx/0x7eb9d80445993b0eee264f3a493742ae7e814bfce0095521ec9b18f699ef0181#eventlog

I'm calling IDA and tokens seem to be disappearing from contract, but I can't track them. There's no transaction to/from the contract, nor to/from the caller of the function.

Kind of confused which functions I need.

Edit: just went further down in docs. So user has to claim the distribution?

## Answer

**Answered by: Vincent | Superfluid**

[Answer provided in thread]

## Follow-up

**IDA distribution flow - claim vs approve:**

**What happens when you distribute:**

```typescript
// Publisher distributes tokens
const distributeOp = daix.distribute({
  indexId: "0",
  amount: ethers.utils.parseEther("1000").toString()
});

await distributeOp.exec(publisherSigner);
```

**Result:**
1. Tokens leave publisher's balance immediately
2. Tokens are held by IDA contract
3. **Subscribers don't see balance increase yet**
4. Distribution is "pending" until claimed or approved

**Two ways to receive distributions:**

**Option 1: Manual claim (no approval)**

```typescript
// Subscriber claims their pending distribution
const claimOp = daix.claim({
  indexId: "0",
  publisher: publisherAddress
});

await claimOp.exec(subscriberSigner);
```

**Characteristics:**
- Must claim after each distribution
- Tokens move to subscriber's balance
- Gas paid by subscriber for each claim
- Good for untrusted publishers

**Option 2: Approve subscription (automatic)**

```typescript
// Subscriber approves subscription
const approveOp = daix.approveSubscription({
  indexId: "0",
  publisher: publisherAddress
});

await approveOp.exec(subscriberSigner);
```

**After approval:**
- All pending distributions immediately credited
- Future distributions automatic (no claim needed)
- Balance updates instantly on distribution
- Gas paid by publisher, not subscriber
- Trustless - can revoke anytime

**Complete IDA flow example:**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import {
    ISuperToken
} from "@superfluid-finance/ethereum-contracts/contracts/interfaces/superfluid/ISuperToken.sol";
import {
    IInstantDistributionAgreementV1
} from "@superfluid-finance/ethereum-contracts/contracts/interfaces/agreements/IInstantDistributionAgreementV1.sol";

contract IDAExample {
    ISuperToken public token;
    IInstantDistributionAgreementV1 public ida;
    uint32 public constant INDEX_ID = 0;

    // Publisher creates index
    function createIndex() external {
        ida.createIndex(token, INDEX_ID, new bytes(0));
    }

    // Publisher adds subscribers with units
    function addSubscriber(address subscriber, uint128 units) external {
        ida.updateSubscription(
            token,
            INDEX_ID,
            subscriber,
            units,
            new bytes(0)
        );
    }

    // Publisher distributes tokens
    function distribute(uint256 amount) external {
        token.transferFrom(msg.sender, address(this), amount);

        // Approve IDA to spend tokens
        token.approve(address(ida), amount);

        // Distribute to all subscribers
        ida.distribute(token, INDEX_ID, amount, new bytes(0));
    }

    // Subscriber approves subscription
    function approveSubscription() external {
        ida.approveSubscription(
            token,
            address(this), // publisher
            INDEX_ID,
            new bytes(0)
        );
    }

    // Subscriber claims pending distribution
    function claimPending() external {
        ida.claim(
            token,
            address(this), // publisher
            INDEX_ID,
            msg.sender,
            new bytes(0)
        );
    }
}
```

**SDK version with balances:**

```typescript
import { Framework } from "@superfluid-finance/sdk-core";

// Publisher side
async function publisherFlow() {
  const sf = await Framework.create({ chainId: 80001, provider });
  const daix = await sf.loadSuperToken("DAIx");

  // Create index
  await daix.createIndex({
    indexId: "0"
  }).exec(publisherSigner);

  // Add subscribers
  await daix.updateSubscriptionUnits({
    indexId: "0",
    subscriber: subscriber1Address,
    units: "100" // 100 units
  }).exec(publisherSigner);

  await daix.updateSubscriptionUnits({
    indexId: "0",
    subscriber: subscriber2Address,
    units: "50" // 50 units
  }).exec(publisherSigner);

  // Distribute 1500 tokens
  // subscriber1 gets 1000 (100/150 * 1500)
  // subscriber2 gets 500 (50/150 * 1500)
  await daix.distribute({
    indexId: "0",
    amount: ethers.utils.parseEther("1500").toString()
  }).exec(publisherSigner);

  console.log("Distribution sent!");
}

// Subscriber side - Option 1: Claim
async function subscriberClaim() {
  const sf = await Framework.create({ chainId: 80001, provider });
  const daix = await sf.loadSuperToken("DAIx");

  // Check pending amount
  const subscription = await daix.getSubscription({
    publisher: publisherAddress,
    indexId: "0",
    subscriber: subscriber1Address,
    providerOrSigner: provider
  });

  console.log(`Pending: ${ethers.utils.formatEther(subscription.pendingDistribution)}`);

  // Claim it
  await daix.claim({
    publisher: publisherAddress,
    indexId: "0"
  }).exec(subscriber1Signer);

  console.log("Claimed!");
}

// Subscriber side - Option 2: Approve
async function subscriberApprove() {
  const sf = await Framework.create({ chainId: 80001, provider });
  const daix = await sf.loadSuperToken("DAIx");

  // Approve subscription
  await daix.approveSubscription({
    publisher: publisherAddress,
    indexId: "0"
  }).exec(subscriber1Signer);

  console.log("Subscription approved - all future distributions automatic!");
}
```

**Tracking distributions:**

**Query subscription status:**
```typescript
const subscription = await daix.getSubscription({
  publisher: publisherAddress,
  indexId: "0",
  subscriber: subscriberAddress,
  providerOrSigner: provider
});

console.log({
  approved: subscription.approved,
  units: subscription.units,
  pendingDistribution: ethers.utils.formatEther(subscription.pendingDistribution),
  totalDistributed: ethers.utils.formatEther(subscription._totalUnitsReceived)
});
```

**Subgraph query:**
```graphql
query GetPendingDistributions($subscriber: String!) {
  indexSubscriptions(
    where: {
      subscriber: $subscriber,
      approved: false
    }
  ) {
    index {
      id
      indexId
      publisher {
        id
      }
      token {
        symbol
      }
    }
    units
    totalAmountReceivedUntilUpdatedAt
    indexValueUntilUpdatedAt
  }
}
```

**Why tokens "disappear":**

```
Publisher balance: 1000 tokens
↓ distribute(1000)
Publisher balance: 0 tokens
IDA contract holds: 1000 tokens (pending)

Subscriber1 balance: 0 tokens (not approved)
Subscriber1 pending: 666 tokens

Subscriber2 balance: 0 tokens (not approved)
Subscriber2 pending: 334 tokens

After Subscriber1 approves:
Subscriber1 balance: 666 tokens ✓
Subscriber1 pending: 0 tokens

After Subscriber2 claims:
Subscriber2 balance: 334 tokens ✓
Subscriber2 pending: 0 tokens
```

**Best practices:**

**For publishers:**
- Encourage subscribers to approve subscriptions
- Saves subscribers gas on claims
- Better UX (instant distributions)

**For subscribers:**
- Approve trusted publishers (DAO treasuries, employers)
- Claim manually for untrusted sources
- Monitor pending distributions

**Approve vs Claim comparison:**

| Aspect | Approve | Claim |
|--------|---------|-------|
| Gas cost | Publisher pays | Subscriber pays |
| Distribution speed | Instant | Manual |
| Trust required | Higher | Lower |
| UX | Better | More control |
| Revocable | Yes | N/A |

**Revoking approval:**
```typescript
const revokeOp = daix.revokeSubscription({
  publisher: publisherAddress,
  indexId: "0"
});

await revokeOp.exec(subscriberSigner);
// Back to manual claiming for future distributions
```

The tokens don't disappear - they're held in IDA until claimed or auto-distributed after approval!
