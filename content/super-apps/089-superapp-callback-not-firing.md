---
id: "1119269911068426270"
title: "SuperApp afterAgreementTerminated callback not firing"
date: 2023-06-16
category: super-apps
tags: [SuperApp, callbacks, afterAgreementTerminated, beforeAgreementTerminated, NOOP]
asker: imthatcarlos
answered_by: imthatcarlos
is_team_answer: false
resolved: false
---

## Question

I have a question around CFA superapps, one of my tests is failing and it looks like my superapp contract does not receive the `afterAgreementTerminated()` callback, when it receives a first one. Here's the scenario:

```
user 1 opens stream with contract
user 2 opens stream with contract
user 1 closed stream with contract => i get the callback
user 2 closes stream with contract => i do NOT get the callback
```

Could it be something happening in `beforeAgreementTerminated` that causes the `after` to not happen? I have the config word `BEFORE_AGREEMENT_TERMINATED_NOOP`.

## Answer

**Not directly answered in visible messages**

## Expected Solution

When `afterAgreementTerminated` callback doesn't fire, check:

**1. Configuration bits:**
```solidity
// Make sure you have the correct config
uint256 configWord = SuperAppDefinitions.APP_LEVEL_FINAL |
    SuperAppDefinitions.BEFORE_AGREEMENT_TERMINATED_NOOP |
    SuperAppDefinitions.AFTER_AGREEMENT_TERMINATED_NOOP; // Remove this if you want callback
```

**2. Callback implementation:**
```solidity
function afterAgreementTerminated(
    ISuperToken superToken,
    address agreementClass,
    bytes32 agreementId,
    bytes calldata agreementData,
    bytes calldata cbdata,
    bytes calldata ctx
) external override returns (bytes memory newCtx) {
    // Your logic here
    return ctx;
}
```

**3. Common issues:**
- **NOOP flag**: If you set `AFTER_AGREEMENT_TERMINATED_NOOP`, callback won't fire
- **Revert in before callback**: If before reverts, after won't execute
- **Jail state**: If app is jailed, callbacks stop working
- **Gas issues**: Out of gas in callback execution

**Debugging steps:**
1. Check app registration and config word
2. Verify app is not jailed (`isAppJailed`)
3. Add events in callback to confirm if it's being called
4. Check transaction traces for revert reasons

The NOOP flag specifically tells the protocol to skip that callback, so remove it if you need the callback to execute.
