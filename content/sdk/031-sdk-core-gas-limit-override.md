---
id: "1070466882492178572"
title: "SDK-core sets gas multiplier - cannot override"
date: 2023-02-02
category: sdk
tags: [SDK-core, gas, gas-price, metamask, CFAv1Forwarder]
asker: omnifient
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

I noticed that when I call a function from the SDK-core, MetaMask shows a "site" suggested gas, instead of the default "market" suggested gas.

This seems to imply that the SDK-core is setting a gas limit/price? Is there a way to override this?

## Answer

**Answered by: Sam F**

Yeah in the operation class we add a small multiplier of 1.2x to the default gas price. You can see this here: https://github.com/superfluid-finance/protocol-monorepo/blob/dev/packages/sdk-core/src/Operation.ts#L45

There's no way to override this manually, but perhaps we should consider this. You can, however, always use ethers and the underlying contract though if you want. Simple calls can be made with the CFA forwarder directly.

Just get the CFAv1Forwarder contract here: https://docs.superfluid.finance/superfluid/developers/networks

## Follow-up

The SDK applies a 1.2x gas multiplier that cannot be overridden. As a workaround, users can interact directly with the CFAv1Forwarder contract using ethers if they need custom gas settings.
