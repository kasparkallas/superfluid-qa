---
id: "1145847069983125504"
title: "SuperAppBaseFlow callback structure - simplified callbacks with previousFlowRate"
date: 2023-08-29
category: super-apps
tags: [SuperAppBaseFlow, callbacks, previousFlowRate, SuperApp, abstraction]
asker: Deleted User
answered_by: 0xfran
is_team_answer: false
resolved: true
---

## Question

Using SuperAppBaseFlow in my contract. Looking at documentation it seems like there's only onFlowCreated, onFlowUpdated and onFlowDeleted. So it's not beforeAgreementCreated/afterAgreementCreated anymore? Simple onFlowCreated, updated, deleted?

## Answer

**Answered by: Fran | Superfluid**

SuperAppBaseFlow is an abstraction on top of SuperAppBase, which reduces the callback number and cleans up the parameters.

The before callbacks have been "folded into" the after callbacks. Effectively these two parameters allow you to get the state of a stream before it was updated/deleted:
```solidity
int96 previousFlowRate,
uint256 lastUpdated,
```

## Follow-up

**SuperAppBaseFlow vs SuperAppBase:**

**Old pattern (SuperAppBase):**

```solidity
import { SuperAppBase } from "@superfluid-finance/ethereum-contracts/contracts/apps/SuperAppBase.sol";

contract MySuperApp is SuperAppBase {
    // 6 callbacks total (before + after)

    function beforeAgreementCreated(
        ISuperToken superToken,
        address agreementClass,
        bytes32 agreementId,
        bytes calldata agreementData,
        bytes calldata ctx
    ) external view virtual returns (bytes memory) {
        // Read-only checks
    }

    function afterAgreementCreated(
        ISuperToken superToken,
        address agreementClass,
        bytes32 agreementId,
        bytes calldata agreementData,
        bytes calldata cbdata,
        bytes calldata ctx
    ) external virtual returns (bytes memory) {
        // State changes
    }

    // + beforeAgreementUpdated, afterAgreementUpdated
    // + beforeAgreementTerminated, afterAgreementTerminated
}
```

**New pattern (SuperAppBaseFlow) - recommended:**

```solidity
import { SuperAppBaseFlow } from "@superfluid-finance/ethereum-contracts/contracts/apps/SuperAppBaseFlow.sol";

contract MySuperApp is SuperAppBaseFlow {
    // Only 3 callbacks (before/after combined)

    function onFlowCreated(
        ISuperToken superToken,
        address sender,
        bytes calldata ctx
    ) internal virtual returns (bytes memory newCtx) {
        // Handle flow creation
        // Can do reads AND state changes
        return ctx;
    }

    function onFlowUpdated(
        ISuperToken superToken,
        address sender,
        int96 previousFlowRate,  // State before update!
        uint256 lastUpdated,     // When it was last updated
        bytes calldata ctx
    ) internal virtual returns (bytes memory newCtx) {
        // previousFlowRate: flow rate before this update
        // Can compare with current rate
        return ctx;
    }

    function onFlowDeleted(
        ISuperToken superToken,
        address sender,
        address receiver,
        int96 previousFlowRate,  // Flow rate before deletion
        uint256 lastUpdated,
        bytes calldata ctx
    ) internal virtual returns (bytes memory newCtx) {
        // previousFlowRate: the rate that was deleted
        return ctx;
    }
}
```

**Getting flow rate in callbacks:**

```solidity
function onFlowCreated(
    ISuperToken superToken,
    address sender,
    bytes calldata ctx
) internal override returns (bytes memory newCtx) {
    // Get current flow rate (after creation)
    int96 currentFlowRate = superToken.getFlowRate(sender, address(this));

    // No previousFlowRate parameter in onFlowCreated
    // (there was no flow before creation)

    return ctx;
}

function onFlowUpdated(
    ISuperToken superToken,
    address sender,
    int96 previousFlowRate,  // Built-in parameter
    uint256 lastUpdated,
    bytes calldata ctx
) internal override returns (bytes memory newCtx) {
    // Get current flow rate (after update)
    int96 currentFlowRate = superToken.getFlowRate(sender, address(this));

    // Compare with previous rate
    if (currentFlowRate > previousFlowRate) {
        // Flow increased
    } else {
        // Flow decreased
    }

    return ctx;
}

function onFlowDeleted(
    ISuperToken superToken,
    address sender,
    address receiver,
    int96 previousFlowRate,  // Rate before deletion
    uint256 lastUpdated,
    bytes calldata ctx
) internal override returns (bytes memory newCtx) {
    // Current flow rate would be 0
    // Use previousFlowRate to know what the rate was

    uint256 totalStreamed = uint256(uint96(previousFlowRate)) *
                           (block.timestamp - lastUpdated);

    return ctx;
}
```

**Important: Don't change callback signatures**

**❌ Wrong - changed parameters:**
```solidity
function onFlowCreated(
    ISuperToken superToken,
    bytes calldata ctx  // Missing address sender!
) internal override returns (bytes memory newCtx) {
    // This won't be called - function selector doesn't match
}
```

**✓ Correct - comment out unused parameters:**
```solidity
function onFlowCreated(
    ISuperToken superToken,
    address /* sender */,  // Commented out to avoid compiler warnings
    bytes calldata ctx
) internal override returns (bytes memory newCtx) {
    // This works - function selector matches
}
```

**Using SuperTokenV1Library for cleaner code:**

```solidity
import { SuperTokenV1Library } from "@superfluid-finance/ethereum-contracts/contracts/apps/SuperTokenV1Library.sol";

using SuperTokenV1Library for ISuperToken;

function onFlowCreated(
    ISuperToken superToken,
    address sender,
    bytes calldata ctx
) internal override returns (bytes memory newCtx) {
    // Cleaner syntax
    int96 flowRate = superToken.getFlowRate(sender, address(this));

    // Instead of:
    // int96 flowRate = _cfa.getFlow(superToken, sender, address(this));

    return ctx;
}
```

**Benefits of SuperAppBaseFlow:**

1. **Simpler**: 3 callbacks instead of 6
2. **Cleaner parameters**: No agreementClass, agreementId boilerplate
3. **Still powerful**: previousFlowRate gives you "before" state
4. **Type-safe**: Direct ISuperToken, address parameters
5. **Recommended**: New standard for flow-based SuperApps

**When to use each:**

- **SuperAppBaseFlow**: For CFA-only SuperApps (most use cases)
- **SuperAppBase**: If you need IDA callbacks or full control

SuperAppBaseFlow is the modern, cleaner approach for flow-based SuperApps!
