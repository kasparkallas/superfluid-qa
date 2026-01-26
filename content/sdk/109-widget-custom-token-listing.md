---
id: "1132373664650760314"
title: "Adding custom token to widget - extend tokenlist.json"
date: 2023-07-22
category: sdk
tags: [widget, custom-token, tokenlist, XOC, configuration]
asker: jaibo0217
answered_by: sure1618, vijay.eth
is_team_answer: false
resolved: true
---

## Question

Hey @sure, sorry to bother again, but I have tried adding my supertoken to the paymentOptions.ts but it doesn't recognize it. Is there somewhere else where we have to whitelist it to appear in the dropdown?

Token address: 0x36d9a149895d905D117C38F3090f4344B76Ec9F4 (XOCx on Polygon)

## Answer

**Answered by: sure (Toki)**

We will list your token soon, but until then what you can do, is to take the tokenlist.json (https://github.com/superfluid-finance/tokenlist/blob/main/superfluid.tokenlist.json this is how it looks like) and do something like this:

```javascript
const tokenListExtendedWithXOC = {
  ...superfluidTokenList,
  tokens: [
    ...superfluidTokenList.tokens,
    {
      chainId: 137,
      address: "0x36d9a149895d905D117C38F3090f4344B76Ec9F4",
      name: "Super XOC",
      symbol: "XOCx",
      decimals: 18,
      logoURI: "https://your-logo-url.com/xoc.png"
    }
  ]
};
```

## Follow-up

**Adding custom tokens to widget:**

**Step 1: Extend the tokenlist**

```typescript
import superfluidTokenList from '@superfluid-finance/tokenlist';

// Add your custom token
const customTokenList = {
  ...superfluidTokenList,
  tokens: [
    ...superfluidTokenList.tokens,
    {
      chainId: 137, // Polygon
      address: "0x36d9a149895d905D117C38F3090f4344B76Ec9F4",
      name: "Super XOC",
      symbol: "XOCx",
      decimals: 18,
      logoURI: "https://path-to-logo.png",
      extensions: {
        superTokenInfo: {
          type: "Wrapper",
          underlyingTokenAddress: "0x..." // XOC token address
        }
      }
    }
  ]
};
```

**Step 2: Pass to widget**

```tsx
import { SuperfluidWidget } from '@superfluid-finance/widget';

<SuperfluidWidget
  productDetails={productDetails}
  paymentDetails={paymentOptions}
  tokenList={customTokenList} // Use extended list
  type="dialog"
  walletManager={walletManager}
>
  {/* Your trigger button */}
</SuperfluidWidget>
```

**Step 3: Configure payment option**

```typescript
// paymentOptions.ts
export const paymentOptions = [
  {
    chainId: 137,
    receiverAddress: "0xYourAddress",
    superToken: {
      address: "0x36d9a149895d905D117C38F3090f4344B76Ec9F4"
    },
    flowRate: {
      amountEther: "100",
      period: "month"
    }
  },
  // ... other options
];
```

**Getting token officially listed:**

**1. Create issue in assets repo:**
```
https://github.com/superfluid-finance/assets/issues
```

**2. Provide token information:**
- Token address
- Chain ID
- Symbol and name
- Logo (SVG preferred)
- Underlying token info (if wrapper)

**3. Token appears in official list:**
- Superfluid Console
- Default widget tokenlist
- Subgraph indexing

**Multiple custom tokens:**

```typescript
const myTokens = [
  { chainId: 137, address: "0x...", symbol: "XOCx", ... },
  { chainId: 137, address: "0x...", symbol: "MXNx", ... },
  { chainId: 10, address: "0x...", symbol: "USDCx", ... },
];

const extendedTokenList = {
  ...superfluidTokenList,
  tokens: [...superfluidTokenList.tokens, ...myTokens]
};
```

**Logo requirements:**
- SVG format preferred
- Transparent background
- Square aspect ratio (1:1)
- Hosted on IPFS or CDN
- Size: ~200x200px

Until your token is officially listed, use the extended tokenlist approach shown above!
