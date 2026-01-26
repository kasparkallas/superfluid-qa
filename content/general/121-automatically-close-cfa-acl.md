---
id: "1153026013782085642"
title: "Automatically close CFA streams - use ACL with automation"
date: 2023-09-17
category: general
tags: [ACL, automation, close-stream, Gelato, Chainlink, permissions]
asker: megabyte0x
answered_by: vijay.eth
is_team_answer: false
resolved: true
---

## Question

gm here
I am new to superfluid and wanna know if it's possible to automatically close the CFA streaming apart from being out of balance?

Is it available for base also?

## Answer

**Answered by: Vijay**

Yep! Look up ACL in the documentation.

Yes it's on every network.

Just remember you have to set up your own gelato task or similar to execute the close transaction.

Can work with Chainlink also.

## Follow-up

**Automatically closing streams with ACL:**

**Access Control List (ACL) allows:**
- Granting permissions to operators
- Operators can manage flows on your behalf
- Perfect for automated stream closures

**Step 1: Grant ACL permissions**

```typescript
import { Framework } from "@superfluid-finance/sdk-core";

const sf = await Framework.create({ chainId: 8453, provider }); // Base
const daix = await sf.loadSuperToken("DAIx");

// Grant permissions to automation contract/EOA
const aclOp = daix.updateFlowOperatorPermissions({
  flowOperator: automationAddress, // Gelato, Chainlink, or your contract
  permissions: 7, // Full permissions (create, update, delete)
  flowRateAllowance: "0" // No rate limit
});

await aclOp.exec(signer);
```

**Permission levels:**
```typescript
// Permissions are bitwise flags
const AUTHORIZE_FLOW_OPERATOR_CREATE = 1;  // Can create flows
const AUTHORIZE_FLOW_OPERATOR_UPDATE = 2;  // Can update flows
const AUTHORIZE_FLOW_OPERATOR_DELETE = 4;  // Can delete flows

// Combined permissions
const FULL_CONTROL = 7; // 1 + 2 + 4 (all permissions)
const DELETE_ONLY = 4;  // Only delete permission
```

**Step 2: Set up automation with Gelato**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import {
    IConstantFlowAgreementV1
} from "@superfluid-finance/ethereum-contracts/contracts/interfaces/agreements/IConstantFlowAgreementV1.sol";
import { ISuperToken } from "@superfluid-finance/ethereum-contracts/contracts/interfaces/superfluid/ISuperToken.sol";

contract StreamCloser {
    IConstantFlowAgreementV1 public cfa;

    struct ScheduledClose {
        address sender;
        address receiver;
        ISuperToken token;
        uint256 closeTime;
    }

    mapping(bytes32 => ScheduledClose) public scheduledCloses;

    // User schedules a stream closure
    function scheduleClose(
        address receiver,
        ISuperToken token,
        uint256 closeTime
    ) external {
        bytes32 scheduleId = keccak256(
            abi.encode(msg.sender, receiver, token, closeTime)
        );

        scheduledCloses[scheduleId] = ScheduledClose({
            sender: msg.sender,
            receiver: receiver,
            token: token,
            closeTime: closeTime
        });
    }

    // Gelato calls this to check if stream should close
    function checker(bytes32 scheduleId)
        external
        view
        returns (bool canExec, bytes memory execPayload)
    {
        ScheduledClose memory schedule = scheduledCloses[scheduleId];

        if (block.timestamp >= schedule.closeTime) {
            canExec = true;
            execPayload = abi.encodeWithSelector(
                this.executeClose.selector,
                scheduleId
            );
        } else {
            canExec = false;
        }
    }

    // Execute the stream closure (called by Gelato)
    function executeClose(bytes32 scheduleId) external {
        ScheduledClose memory schedule = scheduledCloses[scheduleId];

        require(block.timestamp >= schedule.closeTime, "Too early");

        // Delete flow using ACL permissions
        cfa.deleteFlowByOperator(
            schedule.token,
            schedule.sender,
            schedule.receiver,
            new bytes(0)
        );

        delete scheduledCloses[scheduleId];
    }
}
```

**Create Gelato task:**

```typescript
import { GelatoOpsSDK } from "@gelatonetwork/ops-sdk";

const gelatoOps = new GelatoOpsSDK(8453, signer); // Base

// Create automated task
const { taskId } = await gelatoOps.createTask({
  execAddress: streamCloserAddress,
  execSelector: "executeClose(bytes32)",
  resolverAddress: streamCloserAddress,
  resolverData: abi.encode(["bytes32"], [scheduleId]),
  useTreasury: false,
  name: "Auto-close stream"
});
```

**Step 3: Alternative - Chainlink Automation**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import "@chainlink/contracts/src/v0.8/automation/AutomationCompatible.sol";

contract ChainlinkStreamCloser is AutomationCompatibleInterface {
    IConstantFlowAgreementV1 public cfa;

    mapping(bytes32 => ScheduledClose) public scheduledCloses;
    bytes32[] public activeSchedules;

    // Chainlink calls this to check upkeep
    function checkUpkeep(bytes calldata checkData)
        external
        view
        override
        returns (bool upkeepNeeded, bytes memory performData)
    {
        for (uint256 i = 0; i < activeSchedules.length; i++) {
            bytes32 scheduleId = activeSchedules[i];
            ScheduledClose memory schedule = scheduledCloses[scheduleId];

            if (block.timestamp >= schedule.closeTime) {
                upkeepNeeded = true;
                performData = abi.encode(scheduleId);
                return (upkeepNeeded, performData);
            }
        }

        upkeepNeeded = false;
    }

    // Chainlink calls this to perform upkeep
    function performUpkeep(bytes calldata performData) external override {
        bytes32 scheduleId = abi.decode(performData, (bytes32));
        ScheduledClose memory schedule = scheduledCloses[scheduleId];

        require(block.timestamp >= schedule.closeTime, "Too early");

        // Delete flow using ACL
        cfa.deleteFlowByOperator(
            schedule.token,
            schedule.sender,
            schedule.receiver,
            new bytes(0)
        );

        _removeSchedule(scheduleId);
    }
}
```

**Using ACL from SDK:**

```typescript
// User side: Grant permissions
const grantPermissionsOp = daix.updateFlowOperatorPermissions({
  flowOperator: automationAddress,
  permissions: 4, // Delete only
  flowRateAllowance: "0"
});

await grantPermissionsOp.exec(userSigner);

// Automation side: Delete flow on behalf of user
const deleteFlowOp = daix.deleteFlow({
  sender: userAddress, // User who granted permission
  receiver: receiverAddress,
  by: automationAddress // Operator deleting the flow
});

await deleteFlowOp.exec(automationSigner);
```

**Condition-based closures:**

```solidity
contract ConditionalStreamCloser {
    // Close stream if balance drops below threshold
    function checkBalanceCondition(
        address sender,
        ISuperToken token
    ) public view returns (bool shouldClose) {
        uint256 balance = token.balanceOf(sender);
        uint256 threshold = 1000 ether;

        return balance < threshold;
    }

    // Close stream if external condition met
    function checkOracleCondition(
        address priceOracle
    ) public view returns (bool shouldClose) {
        uint256 price = IPriceOracle(priceOracle).getPrice();
        return price < 100 ether;
    }

    function executeConditionalClose(
        address sender,
        address receiver,
        ISuperToken token
    ) external {
        require(
            checkBalanceCondition(sender, token) ||
            checkOracleCondition(oracleAddress),
            "Condition not met"
        );

        cfa.deleteFlowByOperator(token, sender, receiver, new bytes(0));
    }
}
```

**Network availability:**

ACL is available on ALL Superfluid-supported networks:
- Ethereum Mainnet
- Polygon
- Optimism
- Arbitrum
- Avalanche
- Base ✓
- BSC
- Gnosis Chain
- Celo

**Best practices:**

1. **Grant minimal permissions**: Use permission 4 (delete only) if only closing
2. **Set flow rate allowance**: Limit operator's ability to create high-rate flows
3. **Revoke when done**: Remove ACL permissions after automation completes
4. **Monitor operators**: Track which operators have permissions

**Revoking ACL:**

```typescript
const revokeOp = daix.updateFlowOperatorPermissions({
  flowOperator: automationAddress,
  permissions: 0, // No permissions
  flowRateAllowance: "0"
});

await revokeOp.exec(signer);
```

ACL + automation (Gelato/Chainlink) enables fully automated stream management across all chains!
