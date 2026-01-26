---
id: "1097238155805077554"
title: "MATICx wrapping - approve step can be skipped for native token"
date: 2023-04-16
category: super-tokens
tags: [MATIC, MATICx, upgrade, approve, native-token, wrapper]
asker: rsaraf
answered_by: Fran | Superfluid
is_team_answer: true
resolved: true
---

## Question

Hello everyone! I'm interested in using Superfluid for subscription-based payments on my application. Before users can start a new subscription, I want them to be able to wrap their Matic into MATICx. I've been trying to make sense of the example provided in the Superfluid documentation.

In this code snippet of the approve function mentioned in the example sandbox, I switched out the Goerli address with the Mumbai one:

```javascript
const DAI = new ethers.Contract(
    "0x96B82B65ACF7072eFEb00502F45757F254c2a0D4",
    daiABI,
    signer
);
```

But I am not sure of the address I am supposed to write in the "approve" function:

```javascript
await DAI.approve(????????, ethers.utils.parseEther(amountToApprove));
```

## Answer

**Answered by: Fran | Superfluid**

When using a blockchain's native token (i.e. ETH on Ethereum / MATIC on Polygon) then the **approve step can be skipped**, and the ETH/MATIC transferred directly to the wrapper contract.

For normal ERC20s, on the other hand, this is necessary!

The first parameter of approve should be the wrapper contract. So for DAI, the contract of DAIx on the same network.

**rsaraf responded:** Amazing thanks! Made it work!

## Follow-up

**Native tokens (MATIC, ETH):**
- Skip the `approve()` step entirely
- Send directly to the wrapper contract with value

**ERC20 tokens (DAI, USDC, etc):**
- Must call `approve(superTokenAddress, amount)` first
- Then call `upgrade(amount)` on the SuperToken contract

For MATIC → MATICx, you can directly call `upgradeByETH()` with msg.value, no approval needed.
