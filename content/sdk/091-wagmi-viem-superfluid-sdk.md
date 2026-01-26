---
id: "1120311144314314822"
title: "Wagmi/viem v1.1 compatibility with Superfluid SDK"
date: 2023-06-19
category: sdk
tags: [wagmi, viem, SDK, ethers, adapters, compatibility]
asker: 0xsero
answered_by: Kaspar | Superfluid
is_team_answer: true
resolved: true
---

## Question

I'm doing an SF integration for ethTurbo, problem is they're using viem/wagmi 1.1 and the way they do public providers there isn't compatible with the way SF SDK works. Wondering if anyone has run up to this problem and if they have how did you solve it?

Would be really nice for pure token deployer as well since they allow you to deploy contracts from react. Thanks for looking into it!

## Answer

**Answered by: Vijay**

@Kaspar | Superfluid has been looking into this, we might need to write something up!

Also reposting: [link to thread]

**Answered by: Kaspar | Superfluid**

Which conversion do you need? wagmi -> Ethers or Ethers -> wagmi?

If wagmi -> Ethers then the adapters are documented here: https://wagmi.sh/react/ethers-adapters

**0xsero responded:** This is perfect thank you.

## Follow-up

**Using Wagmi/viem with Superfluid SDK:**

The Superfluid SDK uses ethers.js, but wagmi uses viem. To bridge them:

**Wagmi → Ethers (for SF SDK):**
```typescript
import { useWalletClient } from 'wagmi';
import { walletClientToSigner } from 'wagmi/ethers';

const { data: walletClient } = useWalletClient();
const signer = walletClientToSigner(walletClient);

// Use with SF SDK
const sf = await Framework.create({
  chainId: 137,
  provider: signer.provider
});
```

**Key points:**
- Use wagmi's official ethers adapters
- Documentation: https://wagmi.sh/react/ethers-adapters
- Converts wagmi `WalletClient` to ethers `Signer`
- Converts wagmi `PublicClient` to ethers `Provider`

**For pure token deployer / ethTurbo:**
- Same adapter pattern works
- Wrap viem providers/clients with ethers adapters
- Pass to SF SDK as normal ethers providers/signers

The adapters are maintained by the wagmi team and ensure compatibility.
