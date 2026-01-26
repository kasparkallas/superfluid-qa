---
id: "1185141878933430292"
title: "How Superfluid streaming works - calculation-based balances without signing"
date: 2023-12-15
category: general
tags: [streaming, architecture, balances, transactions, CFA]
asker: jashwanthp
answered_by: vijay.eth, tudorboto, youssea
is_team_answer: false
resolved: true
---

## Question

hi guys, I was wondering how superfluid works under the hood, can some one please explain how we are able to send such a micro transactions without the user signing everytime

How are the balances of the accounts updated automatically in the metamask time to time

User don't have to sign the transaction on key events also, how does superfluid manages that?? Is it you first get approval from the user to spend his assets when signing the create flow txn??

## Answer

**Answered by: Tudor**

This might shed some light: https://docs.superfluid.finance/superfluid/protocol-overview/in-depth-overview/super-agreements/constant-flow-agreement-cfa#computation

They essentially calculate the stream based on time and update the chain on key events.

**Answered by: Vijay**

Key events are always initiated by the user. However, streams that are currently active do not require any additional intervention to continue streaming, as the balances for sender and receiver take account of these ongoing flowrates when read.

The only approval required is to upgrade ERC20 tokens to Superfluid tokens.

**Answered by: Youssef | Superfluid**

I believe Metamask calls the method `balanceOf` every block or every few blocks and updates the balances shown.

## Follow-up

**How Superfluid streaming works:**

**Core concept: Calculation-based balances**

Instead of creating transactions for every micro-payment, Superfluid calculates balances mathematically when they're read.

**Formula:**
```
current_balance = last_settled_balance + (net_flow_rate × time_elapsed)
```

**No continuous transactions needed:**

```solidity
// ISuperToken.sol - balanceOf implementation
function balanceOf(address account) public view returns (uint256) {
    // Get last settled balance and time
    (int256 availableBalance, uint256 deposit, uint256 owedDeposit, uint256 timestamp) =
        realtimeBalanceOf(account, block.timestamp);

    return uint256(availableBalance);
}

function realtimeBalanceOf(address account, uint256 time) public view returns (
    int256 availableBalance,
    uint256 deposit,
    uint256 owedDeposit,
    uint256 timestamp
) {
    // Get net flow rate (inflows - outflows)
    int96 netFlowRate = getNetFlowRate(account);

    // Get last settled state
    (int256 staticBalance, uint256 lastUpdated,,) = getAccountBalance(account);

    // Calculate time elapsed
    uint256 timeElapsed = time - lastUpdated;

    // Calculate current balance
    availableBalance = staticBalance + (int256(netFlowRate) * int256(timeElapsed));

    return (availableBalance, deposit, owedDeposit, timestamp);
}
```

**User interactions (requiring signatures):**

**1. Create flow (one-time):**
```typescript
// User signs ONCE to start streaming
const createFlowOp = daix.createFlow({
  receiver: receiverAddress,
  flowRate: "1000000000000000" // tokens/second
});

await createFlowOp.exec(signer); // ← User signs here
// After this, NO MORE SIGNATURES needed for streaming!
```

**2. Update flow (when changing rate):**
```typescript
// User signs to change rate
const updateFlowOp = daix.updateFlow({
  receiver: receiverAddress,
  flowRate: newFlowRate
});

await updateFlowOp.exec(signer); // ← User signs
```

**3. Delete flow (to stop):**
```typescript
// User signs to stop stream
const deleteFlowOp = daix.deleteFlow({
  sender: senderAddress,
  receiver: receiverAddress
});

await deleteFlowOp.exec(signer); // ← User signs
```

**Between these events - NO signatures:**

```
Time: 0s → User creates flow (signs tx)
Time: 1s → Balance updates automatically (no tx)
Time: 2s → Balance updates automatically (no tx)
Time: 3s → Balance updates automatically (no tx)
...
Time: 86400s → Balance updates automatically (no tx)
Time: 86401s → User deletes flow (signs tx)
```

**How balances update in wallet:**

```
Metamask → Calls balanceOf() every ~10 seconds
↓
SuperToken contract calculates:
  - Last settled balance: 100 tokens
  - Net flow rate: -1 token/second (outflow)
  - Time elapsed: 50 seconds
  - Current balance = 100 - (1 × 50) = 50 tokens
↓
Metamask shows: 50 tokens (and decreasing)
```

**Example scenario:**

```typescript
// Initial state
// Alice balance: 1000 tokens
// Bob balance: 0 tokens

// Time: 0s - Alice creates stream to Bob
await daix.createFlow({
  receiver: bobAddress,
  flowRate: "1000000000000000" // ~2.6 tokens/month
}).exec(aliceSigner);
// Alice signs: ✓ (creates stream on-chain)

// Time: 1s
console.log(await daix.balanceOf({ account: aliceAddress }));
// 999.999999 tokens (no tx, just calculation!)

console.log(await daix.balanceOf({ account: bobAddress }));
// 0.000001 tokens (no tx, just calculation!)

// Time: 100s
console.log(await daix.balanceOf({ account: aliceAddress }));
// 999.9999 tokens (no tx, just calculation!)

// Time: 1000s - Alice updates flow rate
await daix.updateFlow({
  receiver: bobAddress,
  flowRate: "2000000000000000" // double the rate
}).exec(aliceSigner);
// Alice signs: ✓ (updates flow on-chain)

// Time: 1001s
console.log(await daix.balanceOf({ account: aliceAddress }));
// Balance calculated with NEW rate (no tx!)
```

**On-chain state vs calculated balance:**

**On-chain (stored):**
```solidity
struct FlowData {
    uint256 timestamp;       // Last update time
    int96 flowRate;          // Tokens per second
    uint256 deposit;         // Buffer
    uint256 owedDeposit;
}

struct AccountBalance {
    int256 staticBalance;    // Balance at last update
    uint256 settledAt;       // When last settled
    int96 netFlowRate;       // Total inflow - outflow
}
```

**Calculated (when read):**
```solidity
// This is computed, not stored!
function balanceOf(address account) returns (uint256) {
    // Formula: staticBalance + (netFlowRate × timeElapsed)
    return calculateRealtimeBalance(account, block.timestamp);
}
```

**Gas efficiency:**

**Traditional micro-payments:**
```
Payment every second:
  - 86,400 transactions per day
  - ~21,000 gas each
  - Total: ~1,814,400,000 gas/day
  - Cost at 50 gwei: ~90 ETH/day 🔥💸
```

**Superfluid streaming:**
```
One stream for entire day:
  - 1 transaction to start
  - 1 transaction to stop
  - Total: ~200,000 gas
  - Cost at 50 gwei: ~0.01 ETH 💪

Savings: 99.999% reduction!
```

**Approvals required:**

**Only ONE approval needed:**
```typescript
// Approve SuperToken to spend underlying ERC20 (for wrapping)
await underlyingToken.approve(
  superTokenAddress,
  ethers.constants.MaxUint256
).exec(signer);

// Wrap tokens
await daix.upgrade({
  amount: ethers.utils.parseEther("1000").toString()
}).exec(signer);

// Now can stream - NO MORE APPROVALS!
await daix.createFlow({ receiver, flowRate }).exec(signer);
// Stream runs forever without additional approvals
```

**Key points:**

1. **One signature** to start streaming
2. **No signatures** while streaming
3. **Balances calculated** on every read
4. **Wallets poll** balanceOf() to show updates
5. **Only approval**: ERC20 → SuperToken wrapping

**Visual representation:**

```
┌─────────────────────────────────────────┐
│  Alice creates stream to Bob            │
│  ↓ Signs transaction ONCE               │
└─────────────────────────────────────────┘
                 ↓
┌─────────────────────────────────────────┐
│  On-chain state stored:                 │
│  - flowRate: 1 token/second             │
│  - timestamp: T₀                        │
│  - Alice staticBalance: 1000            │
└─────────────────────────────────────────┘
                 ↓
┌─────────────────────────────────────────┐
│  Time passes (no transactions!)         │
│                                         │
│  T₀ + 1s → balanceOf() calculates      │
│    Alice: 1000 - (1 × 1) = 999         │
│    Bob: 0 + (1 × 1) = 1                │
│                                         │
│  T₀ + 10s → balanceOf() calculates     │
│    Alice: 1000 - (1 × 10) = 990        │
│    Bob: 0 + (1 × 10) = 10              │
│                                         │
│  T₀ + 100s → balanceOf() calculates    │
│    Alice: 1000 - (1 × 100) = 900       │
│    Bob: 0 + (1 × 100) = 100            │
└─────────────────────────────────────────┘
```

This mathematical approach enables continuous payments without continuous transactions!
