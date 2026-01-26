---
id: "1131322412798066848"
title: "Next.js TypeScript examples with Superfluid and wagmi/RainbowKit"
date: 2023-07-19
category: sdk
tags: [Next.js, TypeScript, wagmi, RainbowKit, examples]
asker: jaibo0217
answered_by: phiand
is_team_answer: false
resolved: true
---

## Question

Hey @Vijay, I have a question about building in Next.js and TypeScript on Superfluid. Currently, the examples in the docs are vanilla JS components and I've got them to work for our stablecoin living in Polygon. Now, I want to transform these React components and I'm wondering if you could point me to a repo or resource that could help me see a TypeScript implementation with Next.js?

Why I get ignored?

## Answer

**Answered by: Miao | Superfluid**

Unfortunately there is no public examples using wagmi or RainbowKit. If you could formulate some specific question, we may be able to have people helping you. Also keep in mind that it's July, some people are off for a week or two.

Meanwhile you can always check out https://github.com/superfluid-finance/superfluid-console - there may be something helpful there.

**Answered by: phi**

@JaiBo Miao is correct but you might be able to get some inspiration from our checkout widget examples where we use wagmi and RainbowKit: https://github.com/superfluid-finance/widget/blob/master/examples/widget-vite-react-rainbowkit/src/App.tsx

**jaibo0217 responded:** Thanks @Miao | Superfluid and @phi that is helpful actually. I have been studying the widget builder repo this morning and the example you shared Phillip might be the one I need so thank you for that. Will pour through that code and come back to you later. We have a stablecoin pegged to the MXN peso and I want to add that widget to our frontend.

## Follow-up

**Next.js + TypeScript + Superfluid resources:**

**1. Widget example with wagmi + RainbowKit:**
- https://github.com/superfluid-finance/widget/blob/master/examples/widget-vite-react-rainbowkit/src/App.tsx
- Shows TypeScript setup
- Uses wagmi v1 + RainbowKit
- Production-ready pattern

**2. Console repo (TypeScript):**
- https://github.com/superfluid-finance/superfluid-console
- Full TypeScript implementation
- Next.js app
- Good reference for patterns

**3. Adapting vanilla JS examples to TypeScript:**

```typescript
import { Framework } from "@superfluid-finance/sdk-core";
import { ethers } from "ethers";

// Type the signer
const signer: ethers.Signer = /* your signer */;

// Framework with types
const sf = await Framework.create({
  chainId: 137,
  provider: signer.provider as ethers.providers.Provider
});

// SuperToken with types
const daix = await sf.loadSuperToken("DAIx");

// Flow creation with typed parameters
const createFlowOperation = daix.createFlow({
  receiver: "0x..." as string,
  flowRate: "1000000000000000" as string
});

await createFlowOperation.exec(signer);
```

**Key differences for TypeScript:**
- Import types from SDK packages
- Type your providers and signers
- Use `as` for type assertions where needed
- Most SDK methods are already typed

The widget examples are the best starting point for modern TypeScript + wagmi setup!
