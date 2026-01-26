---
id: "1146795749854691440"
title: "Superfluid uses custom automation service - not Gelato for testnets"
date: 2023-08-31
category: super-apps
tags: [automation, Gelato, FlowScheduler, testnet, mainnet, backend-service]
asker: benlive_
answered_by: vijay.eth, 0xdavinchee
is_team_answer: false
resolved: true
---

## Question

Hello, I have a question about gelato task creation. When I submit the scheduled stream using the Superfluid dashboard and open transaction, there is no emitted event for creating a task for gelato. How is Superfluid handling the gelato task creation for FlowScheduler contract?

Yeah, I totally understand this part. My question is more about task creation transaction. As I looked into superfluid's schedule creation transaction, I couldn't find any calls to the gelato network, in which task needs to be created/registered, else gelato won't know about the schedule. When does superfluid register/create that task in gelato? It seems odd because there are no events in the transaction to suggest gelato task creation occurred.

## Answer

**Answered by: Vincent | Superfluid**

Normally with gelato, you write a resolver contract which mainly includes two things:
1. The arbitrary calldata to be executed (open a flow)
2. The condition when this arbitrary calldata can be executed (can only execute if time > x)

Gelato then has infrastructure which checks this condition periodically and when it is true, it will execute the arbitrary calldata.

I am not sure if you need to create a separate task. You just need to link your resolver to gelato in the UI. And I'm not sure if we're using gelato for the flow scheduler.

**Answered by: Vijay**

No, we use a custom backend service for the automations.

**Follow-up:** And what about mainnet?

**Answered by: Vijay**

We operate the same service there for our in-app features today (e.g. vesting from the Superfluid dashboard) but generally advise people to use an automation service like gelato. We intend to migrate to a user-paid gelato setup in the future.

## Follow-up

**Superfluid automation infrastructure:**

**Testnets:**
- Superfluid runs custom backend service
- Monitors FlowScheduler contracts
- Executes scheduled operations automatically
- Free for testing

**Mainnets:**

**1. Superfluid Dashboard features (vesting, etc.):**
- Custom Superfluid backend service
- Handles automations for dashboard users
- Future: Migrating to user-paid Gelato

**2. Your own contracts:**
- Set up your own automation
- Recommended: Use Gelato
- Alternative: Custom backend service

**Setting up Gelato for your FlowScheduler:**

**Step 1: Create resolver contract**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import "@gelatonetwork/automate/contracts/AutomateTaskCreator.sol";

contract FlowSchedulerResolver is AutomateTaskCreator {
    IFlowScheduler public flowScheduler;

    constructor(
        address payable _automate,
        address _flowScheduler
    ) AutomateTaskCreator(_automate, address(this)) {
        flowScheduler = IFlowScheduler(_flowScheduler);
    }

    // Gelato calls this to check if execution should happen
    function checker(bytes32 scheduleId)
        external
        view
        returns (bool canExec, bytes memory execPayload)
    {
        // Check if schedule is ready to execute
        (,, uint256 startDate, uint256 endDate) = flowScheduler.getSchedule(scheduleId);

        if (block.timestamp >= endDate) {
            canExec = true;
            execPayload = abi.encodeWithSelector(
                flowScheduler.deleteFlowSchedule.selector,
                scheduleId
            );
        } else {
            canExec = false;
        }
    }
}
```

**Step 2: Create Gelato task (UI or SDK)**

Using Gelato SDK:
```typescript
import { GelatoOpsSDK } from "@gelatonetwork/ops-sdk";

const gelatoOps = new GelatoOpsSDK(chainId, signer);

// Create task
const { taskId } = await gelatoOps.createTask({
  execAddress: resolverAddress,
  execSelector: "deleteFlowSchedule(bytes32)",
  resolverAddress: resolverAddress,
  resolverData: "0x", // Empty for now
  useTreasury: false,
  name: "Flow Schedule Automation"
});

console.log(`Gelato task created: ${taskId}`);
```

**Alternative: Custom backend service**

```typescript
// Node.js backend service
import { ethers } from "ethers";
import cron from "node-cron";

const provider = new ethers.providers.JsonRpcProvider(RPC_URL);
const wallet = new ethers.Wallet(PRIVATE_KEY, provider);

const flowScheduler = new ethers.Contract(
  FLOW_SCHEDULER_ADDRESS,
  FLOW_SCHEDULER_ABI,
  wallet
);

// Check every minute for schedules to execute
cron.schedule('* * * * *', async () => {
  try {
    // Query subgraph for active schedules
    const schedules = await getActiveSchedules();

    for (const schedule of schedules) {
      const now = Math.floor(Date.now() / 1000);

      // Check if end date has passed
      if (now >= schedule.endDate) {
        console.log(`Executing schedule ${schedule.id}`);

        const tx = await flowScheduler.deleteFlowSchedule(
          schedule.superToken,
          schedule.sender,
          schedule.receiver
        );

        await tx.wait();
        console.log(`Schedule ${schedule.id} executed`);
      }
    }
  } catch (error) {
    console.error('Automation error:', error);
  }
});
```

**Query active schedules from subgraph:**

```typescript
import { ApolloClient, InMemoryCache, gql } from '@apollo/client';

const client = new ApolloClient({
  uri: 'https://subgraph-endpoints.superfluid.dev/polygon-mainnet',
  cache: new InMemoryCache()
});

async function getActiveSchedules() {
  const SCHEDULES_QUERY = gql`
    query GetActiveSchedules {
      flowSchedules(
        where: { executed: false }
        orderBy: endDate
        orderDirection: asc
      ) {
        id
        superToken
        sender
        receiver
        startDate
        endDate
      }
    }
  `;

  const { data } = await client.query({
    query: SCHEDULES_QUERY
  });

  return data.flowSchedules;
}
```

**Comparison:**

**Gelato:**
```
Pros:
- Fully managed
- Battle-tested
- Pay per execution
- No infrastructure needed

Cons:
- Costs per execution
- Dependency on external service
```

**Custom backend:**
```
Pros:
- Full control
- No per-execution costs
- Can customize logic

Cons:
- Need to host
- Manage uptime
- Handle errors
```

**Superfluid's custom service:**
- Handles dashboard features
- Monitors scheduled streams
- Executes automatically on testnets
- Plans to migrate to user-paid Gelato

**For your projects:**

**Testnets:**
- Use Superfluid's free automation
- No setup needed
- Just create schedules

**Mainnets:**
- Set up Gelato (recommended)
- Or build custom backend
- Superfluid doesn't run free automation on mainnets

The custom backend service approach gives you flexibility, while Gelato provides reliability without infrastructure overhead!
