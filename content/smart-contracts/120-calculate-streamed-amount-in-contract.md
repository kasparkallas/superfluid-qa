---
id: "1149316058260459591"
title: "Calculate total streamed amount in smart contract - flowRate * time elapsed"
date: 2023-09-07
category: smart-contracts
tags: [streaming, calculation, flowRate, deposit, buffer, on-chain]
asker: salmandev
answered_by: 0xfran, vijay.eth
is_team_answer: false
resolved: true
---

## Question

Hey everyone, I've been working on a smart contract, and I'm trying to figure out how to get the total amount streamed to a specific address within the contract. I was looking at this function:

```solidity
function getFlowInfo(ISuperToken token, address sender, address receiver) internal view
    returns(uint256 lastUpdated, int96 flowRate, uint256 deposit, uint256 owedDeposit)
```

But, I need that within the contract.

## Answer

**Answered by: Fran | Superfluid**

No! Deposit is just a buffer, a small amount of tokens that is locked up on each stream when it's opened.

In order to calculate how much has been streamed to your contract, you'll need to:
```solidity
uint256 amountStreamed = uint256(uint96(flowrate)) * (block.timestamp - lastUpdate)
```

This basically calculates how much time has passed since the `lastUpdate` and then multiplies it with the flowrate to get the amount streamed.

**Answered by: Vijay**

fwiw if this seems a bit onerous @Salman you can easily query it with our subgraphs, look for balanceUntilUpdatedAt under accountTokenSnapshot https://docs.superfluid.finance/superfluid/developers/subgraph

## Follow-up

**Calculating streamed amount on-chain:**

**Key concept:**
- `deposit`: Buffer locked when flow starts (NOT streamed amount)
- Streamed amount = flowRate × time elapsed

**Complete implementation:**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import {
    ISuperToken
} from "@superfluid-finance/ethereum-contracts/contracts/interfaces/superfluid/ISuperToken.sol";
import {
    IConstantFlowAgreementV1
} from "@superfluid-finance/ethereum-contracts/contracts/interfaces/agreements/IConstantFlowAgreementV1.sol";

contract StreamTracker {
    ISuperToken public token;
    IConstantFlowAgreementV1 public cfa;

    /**
     * Get total amount streamed from sender to receiver
     */
    function getStreamedAmount(
        address sender,
        address receiver
    ) public view returns (uint256) {
        // Get flow info
        (
            uint256 timestamp,
            int96 flowRate,
            uint256 deposit,
            uint256 owedDeposit
        ) = cfa.getFlow(token, sender, receiver);

        // If no active flow, return 0
        if (flowRate == 0) {
            return 0;
        }

        // Calculate time elapsed since last update
        uint256 timeElapsed = block.timestamp - timestamp;

        // Calculate streamed amount
        // Cast int96 to uint96 then to uint256 for calculation
        uint256 amountStreamed = uint256(uint96(flowRate)) * timeElapsed;

        return amountStreamed;
    }

    /**
     * Get total amount streamed TO this contract from sender
     */
    function getStreamedToContract(
        address sender
    ) public view returns (uint256) {
        return getStreamedAmount(sender, address(this));
    }

    /**
     * Get total amount that WILL BE streamed over a duration
     */
    function getProjectedAmount(
        address sender,
        address receiver,
        uint256 duration // in seconds
    ) public view returns (uint256) {
        (,int96 flowRate,,) = cfa.getFlow(token, sender, receiver);

        if (flowRate == 0) {
            return 0;
        }

        return uint256(uint96(flowRate)) * duration;
    }
}
```

**Understanding the components:**

**1. Flow info components:**
```solidity
(
    uint256 timestamp,    // Last time flow was updated
    int96 flowRate,       // Tokens per second (in wei)
    uint256 deposit,      // Buffer (NOT streamed amount!)
    uint256 owedDeposit   // Owed buffer amount
) = cfa.getFlow(token, sender, receiver);
```

**2. Deposit vs streamed amount:**
```solidity
// ❌ WRONG - deposit is NOT the streamed amount
uint256 streamed = deposit;

// ✓ CORRECT - calculate from flow rate and time
uint256 streamed = uint256(uint96(flowRate)) * (block.timestamp - timestamp);
```

**Common use cases:**

**Use case 1: Track streaming payments in SuperApp**

```solidity
import { SuperAppBaseFlow } from "@superfluid-finance/ethereum-contracts/contracts/apps/SuperAppBaseFlow.sol";

contract StreamingPayroll is SuperAppBaseFlow {
    mapping(address => uint256) public employeeStartTime;

    function onFlowCreated(
        ISuperToken superToken,
        address sender,
        bytes calldata ctx
    ) internal override returns (bytes memory newCtx) {
        // Record when streaming started
        employeeStartTime[sender] = block.timestamp;
        return ctx;
    }

    function getEmployeePaid(address employee) public view returns (uint256) {
        if (employeeStartTime[employee] == 0) {
            return 0;
        }

        int96 flowRate = _token.getFlowRate(employee, address(this));

        if (flowRate == 0) {
            return 0;
        }

        uint256 timeEmployed = block.timestamp - employeeStartTime[employee];
        return uint256(uint96(flowRate)) * timeEmployed;
    }
}
```

**Use case 2: Vesting with cliff**

```solidity
contract VestingContract {
    struct Vest {
        uint256 startTime;
        uint256 cliffDuration;
        uint256 totalAmount;
    }

    mapping(address => Vest) public vests;

    function getVestedAmount(address beneficiary) public view returns (uint256) {
        Vest memory vest = vests[beneficiary];

        // Check if cliff has passed
        if (block.timestamp < vest.startTime + vest.cliffDuration) {
            return 0;
        }

        // Get current flow info
        (uint256 lastUpdated, int96 flowRate,,) = cfa.getFlow(
            token,
            address(this),
            beneficiary
        );

        if (flowRate == 0) {
            return 0;
        }

        // Calculate vested amount
        uint256 streamedSinceLastUpdate = uint256(uint96(flowRate)) *
                                          (block.timestamp - lastUpdated);

        // Cap at total amount
        if (streamedSinceLastUpdate > vest.totalAmount) {
            return vest.totalAmount;
        }

        return streamedSinceLastUpdate;
    }
}
```

**Use case 3: Pay-per-second service**

```solidity
contract StreamingService {
    uint256 public constant PRICE_PER_SECOND = 1e15; // 0.001 tokens/second

    function getServiceTime(address user) public view returns (uint256) {
        int96 flowRate = _token.getFlowRate(user, address(this));

        if (flowRate == 0) {
            return 0;
        }

        // Calculate how much service time they've paid for
        uint256 paidAmount = uint256(uint96(flowRate)) *
                            (block.timestamp - getFlowStartTime(user));

        uint256 serviceSeconds = paidAmount / PRICE_PER_SECOND;

        return serviceSeconds;
    }

    function hasActiveSubscription(address user) public view returns (bool) {
        int96 flowRate = _token.getFlowRate(user, address(this));
        return flowRate >= int96(uint96(PRICE_PER_SECOND));
    }
}
```

**Using SuperTokenV1Library for cleaner code:**

```solidity
import {
    SuperTokenV1Library
} from "@superfluid-finance/ethereum-contracts/contracts/apps/SuperTokenV1Library.sol";

using SuperTokenV1Library for ISuperToken;

function getStreamedAmount(address sender) public view returns (uint256) {
    // Get flow rate using library
    int96 flowRate = _token.getFlowRate(sender, address(this));

    if (flowRate == 0) {
        return 0;
    }

    // Get last updated time
    (uint256 timestamp,,,) = _token.getFlowInfo(sender, address(this));

    // Calculate streamed amount
    uint256 timeElapsed = block.timestamp - timestamp;
    return uint256(uint96(flowRate)) * timeElapsed;
}
```

**Off-chain alternative (subgraph):**

```graphql
query GetStreamedAmount($sender: String!, $receiver: String!) {
  accountTokenSnapshot(
    id: "${receiver}-${tokenAddress}"
  ) {
    balanceUntilUpdatedAt
    updatedAtTimestamp
  }

  stream(
    id: "${sender}-${receiver}-${tokenAddress}"
  ) {
    currentFlowRate
    updatedAtTimestamp
  }
}
```

**Important notes:**

1. **Type casting**: `int96` → `uint96` → `uint256` for positive flow rates
2. **Precision**: All calculations in wei
3. **Active streams**: Check `flowRate > 0` before calculating
4. **Timestamp**: `timestamp` is when flow was last updated, not created

The formula `flowRate × (now - lastUpdate)` is the core calculation for streamed amounts!
