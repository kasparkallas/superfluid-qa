---
id: "1122620081076187300"
title: "SDK initialization chainId must be number not string"
date: 2023-06-25
category: sdk
tags: [SDK, initialization, chainId, Framework, error]
asker: namngrg
answered_by: Vijay
is_team_pass: false
resolved: true
---

## Question

Hi, does anyone know why this error is occurring and how can I solve this?

I have used this snippet before but didn't face any error then but I don't know why it is coming now.

[Screenshot showing SDK initialization error]

I found it here: https://docs.superfluid.finance/superfluid/developers/super-tokens/super-token-operations

## Answer

**Answered by: Fran | Superfluid**

Try using `chainId: 137` instead [of string].

**Answered by: Vijay**

Where did you find this snippet from?

From the docs for SDK Core: https://docs.superfluid.finance/superfluid/developers/sdk-core/sdk-core-initialization#initializing-the-sdk-core

When creating the framework, you'll use `Framework.create()` like so:

```javascript
const sf = await Framework.create({
  chainId: Number, // i.e. 137 for Matic
  provider: ethersProvider
});
```

**namngrg:** Still facing the error 😢

[Shows continued error]

## Follow-up

**SDK initialization - chainId type:**

**Correct usage:**
```javascript
const sf = await Framework.create({
  chainId: 137,  // ✓ Number
  provider: provider
});
```

**Incorrect usage:**
```javascript
const sf = await Framework.create({
  chainId: "matic",  // ✗ String network name
  provider: provider
});
```

**Valid chainId values:**
- **Polygon**: 137
- **Mumbai**: 80001
- **Ethereum**: 1
- **Goerli**: 5
- **Optimism**: 10
- **Arbitrum**: 42161
- etc.

**If still getting errors after fixing chainId:**
- Check provider is properly initialized
- Ensure ethers version compatibility
- Verify network is supported by Superfluid
- Check console for more specific error messages

The chainId must always be a number (the chain ID integer), not a string network name.
