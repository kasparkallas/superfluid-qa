---
id: "1110296458126708898"
title: "Starting two streams when receiving a stream - super app pattern"
date: 2023-05-22
category: super-apps
tags: [SuperApp, callbacks, CFA, stream-in-stream-out, GDA]
asker: _cardof
answered_by: _cardof
is_team_answer: false
resolved: false
---

## Question

Hi, we want to develop a contract which starts two streams to 2 different wallets when a stream is received. Could you give us an approach to this? Can we make it with CFA or must wait to GDA?

## Answer

**Not yet answered in the visible messages**

## Expected Solution

This is a classic **Super App** use case. You would:

1. **Create a Super App contract** that implements the appropriate callbacks
2. **In the `afterAgreementCreated` callback** (when stream is received):
   - Check the incoming flow rate
   - Create two outgoing streams to the two wallets
   - Split the incoming flow rate between them

Example pattern:
```solidity
function afterAgreementCreated(
    ISuperToken superToken,
    address agreementClass,
    bytes32 agreementId,
    bytes calldata agreementData,
    bytes calldata cbdata,
    bytes calldata ctx
) external returns (bytes memory newCtx) {
    // Get incoming flow rate
    (address sender, address receiver) = abi.decode(agreementData, (address, address));
    (, int96 flowRate,,) = cfa.getFlow(superToken, sender, address(this));

    // Create two outgoing streams
    int96 splitRate = flowRate / 2; // or any split ratio
    newCtx = cfaV1Lib.createFlowWithCtx(ctx, receiver1, superToken, splitRate);
    newCtx = cfaV1Lib.createFlowWithCtx(newCtx, receiver2, superToken, splitRate);

    return newCtx;
}
```

This can be done with **CFA today** - no need to wait for GDA.

Resources:
- Super App tutorial: https://docs.superfluid.finance/superfluid/developers/super-apps
- Example: https://github.com/superfluid-finance/super-examples (look for "redirect" examples)
