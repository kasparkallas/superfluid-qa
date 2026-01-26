---
id: "1131563107387461652"
title: "Widget stalls - need to configure RPC URLs in wagmi"
date: 2023-07-20
category: sdk
tags: [widget, wagmi, RPC, configuration, Infura, Alchemy]
asker: jaibo0217
answered_by: sure1618
is_team_answer: false
resolved: true
---

## Question

I got it to finally run in my localhost but the request just stalls at the end... Any idea where to tweak that?

I am trying to use the widget through my Trust wallet in Chrome and it doesn't even react. I try using my Coinbase wallet on Brave, also doesn't react.

[Later] Awesome! I was able to get it to work on Brave using Coinbase Wallet. For some reason Trust wallet is not working, there is an error that just doesn't allow me to sign tx.

1st of all, thank you so much @sure!

## Answer

**Answered by: sure (Toki)**

May I ask what kind of RPC are you using?

Can I take a look at the source somewhere?

I'd bet on using a wrong/slow RPC though.

@JaiBo So from what I'm seeing, the wagmi config in its current state won't do. You will probably have to define your RPC URLs for every network you want to support using something like Infura or Alchemy.

See the picture below, this is what we're doing:

Not necessarily, you just have to configure RPC URLs for all the networks you want to use - it's not very complex:

```typescript
export const rpcURLs = {
  [arbitrum.id]: "https://rpc.url.xyz/arbitrum-one",
  [avalanche.id]: "https://rpc.url.xyz/avalanche-c",
  [avalancheFuji.id]: "https://rpc.url.xyz/avalanche-fuji",
  [bsc.id]: "https://rpc.url.xyz/bsc-mainnet",
  [goerli.id]: "https://rpc.url.xyz/eth-goerli",
  [mainnet.id]: "https://rpc.url.xyz/eth-mainnet",
  [optimism.id]: "https://rpc.url.xyz/optimism-mainnet",
  [polygon.id]: "https://rpc.url.xyz/polygon-mainnet",
  [polygonMumbai.id]: "https://rpc.url.xyz/polygon-mumbai",
};
```

## Follow-up

**Widget performance issues - RPC configuration:**

**Problem:**
- Widget stalls/hangs during transactions
- Default public RPCs are slow/unreliable
- Need dedicated RPC endpoints

**Solution - Configure wagmi with quality RPCs:**

```typescript
import { configureChains, createConfig } from 'wagmi';
import { polygon, polygonMumbai } from 'wagmi/chains';
import { jsonRpcProvider } from 'wagmi/providers/jsonRpc';

// Configure with Alchemy/Infura
const { chains, publicClient, webSocketPublicClient } = configureChains(
  [polygon, polygonMumbai],
  [
    jsonRpcProvider({
      rpc: (chain) => ({
        http: `https://polygon-mainnet.g.alchemy.com/v2/${ALCHEMY_KEY}`,
      }),
    }),
  ]
);

const config = createConfig({
  autoConnect: true,
  publicClient,
  webSocketPublicClient,
});
```

**RPC provider options:**
1. **Alchemy** - https://www.alchemy.com/ (recommended)
2. **Infura** - https://www.infura.io/
3. **QuickNode** - https://www.quicknode.com/
4. **Public RPCs** - Free but slow/unreliable

**Key points:**
- Don't rely on default public RPCs for production
- Configure all networks you support
- Use environment variables for API keys
- Fallback RPCs improve reliability

**After fixing RPC config:**
- Widget should respond quickly
- Transactions shouldn't stall
- Better user experience overall

Good RPC configuration is essential for widget performance!
