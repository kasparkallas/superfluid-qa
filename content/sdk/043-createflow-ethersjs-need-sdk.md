---
id: "1076663601437347970"
title: "createFlow not available on contract - must use SDK"
date: 2023-02-19
category: sdk
tags: [createFlow, ethers.js, SDK, SuperToken, contract-call]
asker: unabrijed
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

```javascript
const superfluid = new ethers.Contract(
  "0x021477F63cc930065777c62e17311d7aB07510E1",
  abi,
  signer
);
const res = await superfluid.createStream('0xF83BFfa33a6881CB6E23AB256c7F8D8b1c0db52D', 1);
res.wait();
console.log(res);
```

This is the available for deploy contract goerliDAIx. On calling the function to create stream I get an error. Please guide.

## Answer

**Answered by: Sam F**

Hey - so on the Solidity contract itself, there is no 'createFlow.' If you want to call `createFlow` or any of the money streaming or instant distribution functions on tokens, you actually need to initialize the token using our SDK Core instead of a plain ethers contract.

For example - if you have the SDK set up in an ethers.js project, you can initialize any token by address or symbol like this:

```javascript
const daix = await sf.loadSuperToken("0x021477F63cc930065777c62e17311d7aB07510E1");
```

From there, you can create a flow operation:

```javascript
const createFlowOperation = daix.createFlow({
  receiver: "0xF83BFfa33a6881CB6E23AB256c7F8D8b1c0db52D",
  flowRate: "1"
});
```

And execute it:

```javascript
await createFlowOperation.exec(signer);
```

More info: https://docs.superfluid.finance/superfluid/developers/constant-flow-agreement-cfa/money-streaming-1

## Follow-up

SuperTokens don't have `createFlow` directly on the contract. You must use the Superfluid SDK to create flows, which provides the proper interface for interacting with the protocol.
