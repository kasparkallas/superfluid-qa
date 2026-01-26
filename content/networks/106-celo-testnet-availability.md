---
id: "1131161499172352021"
title: "Superfluid not available on Celo testnet"
date: 2023-07-19
category: networks
tags: [Celo, testnet, alfajores, network-support]
asker: sauravrao637
answered_by: vijay.eth
is_team_answer: false
resolved: true
---

## Question

Can I work with streams on Celo testnets? The builder doesn't show option for it also shows wrong parameter when manually changing the chain id to celo alfajores testnet's (44787)

## Answer

**Answered by: Vijay**

No, superfluid is not available on Celo testnet

## Follow-up

**Celo network availability:**

**Mainnet:**
- ✓ Celo mainnet is supported
- Available Super Tokens: CELOx, cUSDx, cEURx, cREALx

**Testnet:**
- ✗ Celo Alfajores testnet NOT supported
- Cannot test streams on Celo testnet
- Need to use mainnet for Celo development

**Alternative testing options:**

**1. Use other supported testnets:**
- Polygon Mumbai (testnet)
- Ethereum Goerli (testnet)
- Optimism Goerli (testnet)
- Avalanche Fuji (testnet)
- Arbitrum Goerli (testnet)

**2. Use Celo mainnet directly:**
- Low transaction costs on Celo mainnet
- Can test with small amounts
- Production environment

**Finding supported networks:**
```typescript
// Check console for supported networks
// https://console.superfluid.finance/

// Or use SDK
import { Framework } from "@superfluid-finance/sdk-core";

const sf = await Framework.create({
  chainId: 42220, // Celo mainnet
  provider
});
```

**Celo mainnet token addresses:**
- CELOx: `0x671425Ae1f272Bc6F79beC3ed5C4b00e9c628240`
- cUSDx: `0x3AcB9A08697b6Db4cD977e8Ab42b6f24722e6D6e`
- cREALx: `0x7A5F9c3e43AaDc62647AB5d41802dB33DC7d8c4b`
- cEURx: `0xd9f9a02e49225c7Ab5B40fce8D44D256b0e984fB`

For Celo development, use mainnet directly given low gas costs.
