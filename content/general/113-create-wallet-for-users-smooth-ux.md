---
id: "1136456715840274494"
title: "Creating wallets on behalf of users for smooth UX - EOA or contract wallets"
date: 2023-08-03
category: general
tags: [wallet, UX, EOA, contract-wallet, seed-phrase, onboarding]
asker: renan___
answered_by: vijay.eth, Sunny Jaycer
is_team_answer: false
resolved: true
---

## Question

Can I create a crypto wallet on behalf of my user and then initiate the CFA? The seed phrase will only be visible to him, of course. I really need the functionality to make a smooth UX for non crypto people to use my app.

## Answer

**Answered by: Vijay**

Yes you can send to any EOA or contract wallet. The receiving wallet cannot be an exchange deposit address.

**Answered by: Sunny Jaycer**

Yes you can! This project by @markcarey might provide some inspo: https://devfolio.co/projects/sidedoor-7dcc

## Follow-up

**Creating wallets for users - smooth onboarding:**

**Option 1: EOA with encrypted seed phrase**

```typescript
import { ethers } from "ethers";

// Generate new wallet
const wallet = ethers.Wallet.createRandom();

// Encrypt with user password
const encryptedJson = await wallet.encrypt(userPassword);

// Store encrypted JSON in database
await db.users.update({
  userId,
  encryptedWallet: encryptedJson
});

// Show seed phrase to user ONCE
return {
  address: wallet.address,
  seedPhrase: wallet.mnemonic.phrase, // User must save this!
  privateKey: wallet.privateKey // Optional - for advanced users
};
```

**Decrypt and use wallet:**
```typescript
// When user logs in with password
const encryptedJson = await db.users.get(userId).encryptedWallet;
const wallet = await ethers.Wallet.fromEncryptedJson(
  encryptedJson,
  userPassword
);

// Create stream
const sf = await Framework.create({ chainId, provider });
const daix = await sf.loadSuperToken("DAIx");

await daix.createFlow({
  receiver: recipientAddress,
  flowRate: flowRate
}).exec(wallet);
```

**Option 2: Smart contract wallets (better UX)**

```typescript
import { BiconomySmartAccountV2, DEFAULT_ENTRYPOINT_ADDRESS } from "@biconomy/account";
import { Bundler } from "@biconomy/bundler";

// Create smart account for user
const bundler = new Bundler({
  bundlerUrl: "https://bundler.biconomy.io/api/v2/80001/nJPK7B3ru.dd7f7861-190d-41bd-af80-6877f74b8f44",
  chainId: 80001
});

const smartAccount = await BiconomySmartAccountV2.create({
  signer: walletSigner, // Backend signer or user's social login
  bundler,
  entryPointAddress: DEFAULT_ENTRYPOINT_ADDRESS
});

// User's smart contract wallet address
const smartAccountAddress = await smartAccount.getAccountAddress();

// Create stream from smart contract wallet
const createFlowTx = await daix.createFlow({
  receiver: recipientAddress,
  flowRate: flowRate
}).getPopulatedTransactionRequest();

const userOp = await smartAccount.buildUserOp([createFlowTx]);
const response = await smartAccount.sendUserOp(userOp);
```

**Option 3: Social login (Web2-like UX)**

Using Web3Auth or Privy:

```typescript
import { Web3Auth } from "@web3auth/modal";

const web3auth = new Web3Auth({
  clientId: "YOUR_CLIENT_ID",
  chainConfig: {
    chainNamespace: "eip155",
    chainId: "0x89", // Polygon
    rpcTarget: "https://rpc.polygon.technology"
  }
});

await web3auth.initModal();

// User logs in with Google/Twitter/Email
const provider = await web3auth.connect();

// Get wallet
const ethersProvider = new ethers.providers.Web3Provider(provider);
const signer = ethersProvider.getSigner();
const address = await signer.getAddress();

// Now use like normal wallet
await daix.createFlow({ receiver, flowRate }).exec(signer);
```

**Important security considerations:**

1. **Seed phrase visibility:**
   - Show seed phrase to user only ONCE
   - Force user to confirm they saved it
   - Never store unencrypted seed phrases
   - Use strong encryption (user password + salt)

2. **Not exchange addresses:**
   - Exchanges use deposit addresses with internal routing
   - Streams to exchange addresses will fail/get lost
   - Check if address is EOA or contract before streaming

3. **Gas sponsorship:**
   - New users need gas tokens
   - Consider gasless transactions (ERC-4337)
   - Or provide small amount of gas tokens

**Gasless transactions example:**

```typescript
import { Gelato } from "@gelatonetwork/relay-sdk";

const relay = new Gelato("YOUR_API_KEY");

// Create flow without user having gas
const createFlowTx = await daix.createFlow({
  receiver: recipientAddress,
  flowRate: flowRate
}).getPopulatedTransactionRequest();

const response = await relay.sponsoredCall({
  chainId: 137,
  target: createFlowTx.to,
  data: createFlowTx.data,
  user: userAddress
});
```

**Reference projects:**

- **SideDoor**: https://devfolio.co/projects/sidedoor-7dcc
  - Creates wallets for users
  - Stream-gated access
  - Smooth onboarding

**Best practices:**

1. Use smart contract wallets for best UX (account abstraction)
2. Encrypt EOA keys with user passwords
3. Support social logins (Web3Auth, Privy)
4. Sponsor gas for new users
5. Never stream to exchange deposit addresses
6. Show seed phrase recovery flow prominently

This approach makes crypto feel like Web2 while maintaining security!
