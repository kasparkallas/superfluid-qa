---
id: "1133504407456202883"
title: "Token approval with SDK - use approve().exec() on frontend"
date: 2023-07-26
category: sdk
tags: [approval, allowance, transferFrom, SDK, frontend]
asker: sauravrao637
answered_by: sure1618
is_team_answer: false
resolved: true
---

## Question

```solidity
function sendLumpSumToContract(ISuperToken token, uint256 amount) external {
    if (!accountList[msg.sender] && msg.sender != owner) revert Unauthorized();

    token.transferFrom(msg.sender, address(this), amount);
}
```

Do we have to approve from frontend to avoid "token transfer exceeds allowance"? Or we can do it in contract itself?

If both, which is better?

So to avoid multiple confirmation (one for allowance and one for function call), it should be called in contract right?

`token.approve(address(this), amount);` should work fine right?

## Answer

**Answered by: sure (Toki)**

I'm not a protocol developer, but it should be the same thing. Meaning the frontend will call the token to add allowance to the spender contract, or you can call the token contract directly.

Well the easiest way is if you try it out on Mumbai for example with fUSDC/fUSDCx.

**Resolution:**

Used `daix.approve({receiver: XYZ, amount: XYZ}).exec(signer)` and it worked!!

## Follow-up

**Token approval patterns:**

**Frontend approval (recommended):**

```typescript
import { Framework } from "@superfluid-finance/sdk-core";

const sf = await Framework.create({ chainId: 80001, provider });
const daix = await sf.loadSuperToken("DAIx");

// Approve before transferFrom
const approveOp = daix.approve({
  receiver: contractAddress,
  amount: ethers.utils.parseEther("100").toString()
});

await approveOp.exec(signer);

// Now contract can call transferFrom
await myContract.sendLumpSumToContract(daix.address, amount);
```

**Why frontend approval is better:**

1. **User control**: User explicitly approves allowance
2. **Security**: Contract can't self-approve arbitrary amounts
3. **Standard pattern**: Follows ERC20 approval flow
4. **Transparency**: User sees what they're approving

**Contract cannot self-approve:**

```solidity
// This WON'T work - contract can't approve for msg.sender
function sendLumpSumToContract(ISuperToken token, uint256 amount) external {
    // ❌ This tries to approve contract spending from contract
    token.approve(address(this), amount);

    // This still fails - no allowance from msg.sender to contract
    token.transferFrom(msg.sender, address(this), amount);
}
```

**Two-step flow is required:**

```typescript
// Step 1: User approves contract
await daix.approve({
  receiver: contractAddress,
  amount: amount
}).exec(signer);

// Step 2: Contract transfers
await contract.sendLumpSumToContract(daix.address, amount);
```

**Infinite approval pattern:**

```typescript
// Approve once with large amount to avoid repeated approvals
const MAX_UINT256 = ethers.constants.MaxUint256.toString();

await daix.approve({
  receiver: contractAddress,
  amount: MAX_UINT256
}).exec(signer);

// Now user can call contract multiple times without re-approving
await contract.sendLumpSumToContract(daix.address, amount1);
await contract.sendLumpSumToContract(daix.address, amount2);
```

**Batch call alternative (single transaction):**

```typescript
import { Framework } from "@superfluid-finance/sdk-core";

const sf = await Framework.create({ chainId: 80001, provider });

// Combine approve + contract call in batch
const batchCall = sf.batchCall([
  daix.approve({
    receiver: contractAddress,
    amount: amount
  }),
  // Add custom contract call
  {
    populateTransactionPromise: contract.populateTransaction.sendLumpSumToContract(
      daix.address,
      amount
    )
  }
]);

await batchCall.exec(signer); // Single transaction!
```

**Testing tokens (Mumbai):**
- fUSDC: `0xbe49ac1eadac65dccf204d4df81d650b50122ab2`
- fUSDCx: Available through Console
- Can mint fUSDC at: https://mumbai.polygonscan.com/token/0xbe49ac1eadac65dccf204d4df81d650b50122ab2

Frontend approval is the standard and secure pattern for ERC20 token transfers!
