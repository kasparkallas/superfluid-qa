---
id: "1076336480957497405"
title: "Calling SuperToken proxy with ethers.js vs wagmi"
date: 2023-02-18
category: sdk
tags: [ethers.js, wagmi, proxy, SuperToken, ABI]
asker: gabrielaxy.eth
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

Hey devs, I'm stuck on this issue when I am trying to call SuperDAI proxy smart contract in ethers.js. I have not worked with Proxy contracts much.

The fDAIX_CONTRACT_ADDRESS is the address of the proxy contract. The fDAIX_ABI is the ABI of the implementation contract. I also tried using ABI of the proxy contract. Please help me out.

## Answer

**Answered by: Sam F**

Hey - the easiest way to call fDAIx is actually to use our SDK (I'd have to look further into your code to figure out what may have gone wrong in your case).

I.e. - initialize the SDK as seen here: https://docs.superfluid.finance/superfluid/developers/super-tokens/super-token-operations

Then get fDAIx by loading: `const fDAIx = await sf.loadSuperToken("fDAIx");`

From there you can call all of the functions on the token.

**gabrielaxy.eth responded:** Hey @Sam F! Thanks for replying! I think there is a problem with ethers.js packages in working with Proxy contracts. Worked without an issue with wagmi!

## Follow-up

The recommended approach is to use the Superfluid SDK rather than directly calling SuperToken contracts with ethers.js. However, wagmi also works well with proxy contracts if you prefer not to use the SDK.
