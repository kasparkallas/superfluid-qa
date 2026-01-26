---
id: "1141279375938043944"
title: "Setting gas overrides in SDK-core operations"
date: 2023-08-16
category: sdk
tags: [SDK, gas, overrides, maxPriorityFeePerGas, gasLimit, ethers]
asker: 0xsero
answered_by: Kaspar | Superfluid, 0xdavinchee
is_team_answer: true
resolved: true
---

## Question

I'm trying to set manual gas overrides: specifically to "max priority fee", since it's automatically being set to 1.5.

This is in the TS SDK (sdk-core).

Any links to docs or examples would be appreciated.

The suggestions for max base fee and gas limit are good, the issue is max priority fee, which is stuck at 1.5 when it needs to be 30.

## Answer

**Answered by: Kaspar | Superfluid**

When creating any of the SDK-core's Operations then you can always pass in the Ethers v5 `Overrides` through the `overrides` property which should include all the gas related overrides you need. In the Ethers repository the properties are defined on `TransactionRequest`: https://github.com/ethers-io/ethers.js/blob/32915634befb2b6f0d2e37b69ecefda8e9ca121e/packages/abstract-provider/src.ts/index.ts#L67

I believe it's called "gasLimit", not "gas" on Ethers V5.

**Answered by: Vincent | Superfluid**

gm - could you share some code or share where you are trying to override? normally it is just passing in something that looks like: `{ gasLimit: 500000 }`

## Follow-up

**Gas overrides in SDK-core:**

**Available override parameters (Ethers v5):**

```typescript
interface Overrides {
  gasLimit?: BigNumberish;
  gasPrice?: BigNumberish; // Legacy transactions
  maxFeePerGas?: BigNumberish; // EIP-1559
  maxPriorityFeePerGas?: BigNumberish; // EIP-1559
  nonce?: BigNumberish;
  type?: number; // 0 = Legacy, 2 = EIP-1559
  value?: BigNumberish;
}
```

**Basic gas override example:**

```typescript
import { Framework } from "@superfluid-finance/sdk-core";
import { ethers } from "ethers";

const sf = await Framework.create({ chainId: 137, provider });
const daix = await sf.loadSuperToken("DAIx");

// Create flow with gas overrides
const createFlowOp = daix.createFlow({
  receiver: receiverAddress,
  flowRate: "1000000000000000",
  overrides: {
    gasLimit: 500000,
    maxPriorityFeePerGas: ethers.utils.parseUnits("30", "gwei"),
    maxFeePerGas: ethers.utils.parseUnits("100", "gwei")
  }
});

await createFlowOp.exec(signer);
```

**EIP-1559 gas parameters:**

```typescript
const overrides = {
  gasLimit: ethers.BigNumber.from(500000),

  // Max priority fee (tip to miner)
  maxPriorityFeePerGas: ethers.utils.parseUnits("30", "gwei"), // 30 gwei

  // Max total fee (base fee + priority fee)
  maxFeePerGas: ethers.utils.parseUnits("100", "gwei") // 100 gwei
};

await operation.exec(signer, { overrides });
```

**Legacy gas (Type 0 transactions):**

```typescript
const overrides = {
  gasLimit: 500000,
  gasPrice: ethers.utils.parseUnits("50", "gwei"), // 50 gwei
  type: 0 // Force legacy transaction
};
```

**All SDK operations support overrides:**

```typescript
// Create flow
await daix.createFlow({
  receiver,
  flowRate,
  overrides: { maxPriorityFeePerGas: ethers.utils.parseUnits("30", "gwei") }
}).exec(signer);

// Update flow
await daix.updateFlow({
  receiver,
  flowRate: newFlowRate,
  overrides: { gasLimit: 400000 }
}).exec(signer);

// Delete flow
await daix.deleteFlow({
  sender,
  receiver,
  overrides: { maxFeePerGas: ethers.utils.parseUnits("80", "gwei") }
}).exec(signer);

// Distribute (IDA)
await daix.distribute({
  indexId: "0",
  amount,
  overrides: { gasLimit: 600000 }
}).exec(signer);
```

**Dynamic gas pricing:**

```typescript
// Get current gas prices
const feeData = await provider.getFeeData();

console.log({
  gasPrice: feeData.gasPrice, // Legacy
  maxFeePerGas: feeData.maxFeePerGas, // EIP-1559
  maxPriorityFeePerGas: feeData.maxPriorityFeePerGas // EIP-1559
});

// Add buffer to priority fee
const priorityFeeWithBuffer = feeData.maxPriorityFeePerGas.mul(150).div(100); // +50%

await daix.createFlow({
  receiver,
  flowRate,
  overrides: {
    maxPriorityFeePerGas: priorityFeeWithBuffer,
    maxFeePerGas: feeData.maxFeePerGas.mul(150).div(100)
  }
}).exec(signer);
```

**Batch calls with overrides:**

```typescript
const batchCall = sf.batchCall([
  daix.createFlow({ receiver: receiver1, flowRate: flowRate1 }),
  daix.createFlow({ receiver: receiver2, flowRate: flowRate2 })
]);

// Apply overrides to entire batch
await batchCall.exec(signer, {
  overrides: {
    gasLimit: 800000,
    maxPriorityFeePerGas: ethers.utils.parseUnits("30", "gwei")
  }
});
```

**Common issues:**

**❌ Wrong parameter name:**
```typescript
// Wrong - uses "gas" instead of "gasLimit"
overrides: { gas: 500000 }

// Correct
overrides: { gasLimit: 500000 }
```

**❌ Wrong unit:**
```typescript
// Wrong - uses wei directly
maxPriorityFeePerGas: 30

// Correct - convert gwei to wei
maxPriorityFeePerGas: ethers.utils.parseUnits("30", "gwei")
```

**❌ Passing overrides incorrectly:**
```typescript
// Wrong
await operation.exec(signer, maxPriorityFeePerGas);

// Correct
await operation.exec(signer, {
  overrides: { maxPriorityFeePerGas }
});
```

**Polygon-specific gas considerations:**

```typescript
// Polygon often needs higher priority fees
const polygonOverrides = {
  maxPriorityFeePerGas: ethers.utils.parseUnits("30", "gwei"), // 30+ gwei
  maxFeePerGas: ethers.utils.parseUnits("150", "gwei"), // Adjust based on network
  gasLimit: 500000
};
```

**Gas estimation:**

```typescript
// Estimate gas for operation
const txRequest = await operation.getPopulatedTransactionRequest(signer);
const estimatedGas = await provider.estimateGas(txRequest);

// Add buffer (20%)
const gasLimitWithBuffer = estimatedGas.mul(120).div(100);

await operation.exec(signer, {
  overrides: { gasLimit: gasLimitWithBuffer }
});
```

All SDK-core operations support Ethers v5 override parameters for full gas control!
