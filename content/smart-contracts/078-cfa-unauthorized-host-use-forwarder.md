---
id: "1107965232732721213"
title: "Calling CFA directly gives unauthorized host - use host.callAgreement or CFAv1Forwarder"
date: 2023-05-16
category: smart-contracts
tags: [CFA, unauthorized-host, host, callAgreement, CFAv1Forwarder, ethers]
asker: salmandev
answered_by: axe1395
is_team_answer: false
resolved: true
---

## Question

Hey guys, it may be dumb question. I'm trying to call the `createFlow` function directly from the CFA contract using ethers with CFA ABI, and CFA address on a specific chain. But end up getting an "unauthorised host" error. Is it the only way we call that through the host contract? How do we do that? I don't wanna use SDK in the frontend just to make a simple call.

## Answer

**Answered by: axe1395**

Get the right host and CFA for your network something like:

```javascript
const host = new ethers.Contract(HOST_ADDRESS, ISuperfluid.abi, wallet);

const txData = cfaInterface.encodeFunctionData("createFlow", [
    SUPER_TOKEN_ADDRESS,
    RECEIVER_ADDRESS,
    FLOW_RATE,
    "0x",
]);

const tx = await host.callAgreement(CFA_V1_ADDRESS, txData, "0x");
```

Also if you need to get all deployed addresses: https://github.com/superfluid-finance/metadata/blob/master/networks.json (we keep this updated)

**Answered by: Sam F**

Take a look at the **CFA Forwarder** here for this too: https://docs.superfluid.finance/superfluid/developers/networks

The interface is less painful than host.callAgreement() haha. Can call createFlow() directly.

## Follow-up

**Three ways to call CFA functions without SDK:**

**1. Direct CFA call (DOESN'T WORK):**
```javascript
// ❌ This gives "unauthorized host" error
const cfa = new ethers.Contract(CFA_ADDRESS, CFA_ABI, signer);
await cfa.createFlow(...);
```

**2. Via Host contract (works but complex):**
```javascript
// ✓ Works but requires encoding
const host = new ethers.Contract(HOST_ADDRESS, ISuperfluid.abi, signer);
const txData = cfaInterface.encodeFunctionData("createFlow", [token, receiver, flowRate, "0x"]);
await host.callAgreement(CFA_ADDRESS, txData, "0x");
```

**3. Via CFAv1Forwarder (RECOMMENDED - works and simple):**
```javascript
// ✓ Best option - direct function calls
const forwarder = new ethers.Contract(FORWARDER_ADDRESS, CFAv1Forwarder.abi, signer);
await forwarder.createFlow(token, sender, receiver, flowRate, "0x");
```

Get all contract addresses from: https://github.com/superfluid-finance/metadata/blob/master/networks.json
