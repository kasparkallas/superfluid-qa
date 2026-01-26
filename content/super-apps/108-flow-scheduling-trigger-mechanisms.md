---
id: "1133362947792588841"
title: "Flow scheduling - trigger mechanisms with Gelato or custom keepers"
date: 2023-07-25
category: super-apps
tags: [FlowScheduler, automation, Gelato, keeper, off-chain, scheduling]
asker: benlive_
answered_by: vijay.eth, Sunny Jaycer
is_team_answer: false
resolved: true
---

## Question

Hello, I'm exploring Superfluid's streaming functionality, specifically the scheduling of streams. I understand that smart contracts are used to manage these streams, but I would like to know how these scheduled streams are triggered. Is an off-chain keeper service, sentinel, or some other mechanism used to interact with these contracts at the scheduled time?

## Answer

**Answered by: Vijay**

Yes, you can use any system for triggering the scheduler contracts, we have examples relating to use of Gelato. On testnets we operate generalised keepers for the canonical contract deployments.

**Answered by: Sunny Jaycer**

You've probably already come across the documentation, but learn more about our automations here:

https://docs.superfluid.finance/superfluid/developers/automations

## Follow-up

**Flow scheduling architecture:**

**1. FlowScheduler contract (on-chain):**
- Stores scheduled flow parameters
- Executes flows when triggered
- Permissionless execution (anyone can trigger)

**2. Keeper/trigger service (off-chain):**
- Monitors scheduled times
- Calls the scheduler contract at the right moment
- Multiple options available

**Keeper options:**

**Option 1: Gelato Network (recommended)**
```javascript
import { GelatoOpsSDK } from "@gelatonetwork/ops-sdk";

// Create automated task
const gelatoOps = new GelatoOpsSDK(chainId, signer);

await gelatoOps.createTask({
  execAddress: flowSchedulerAddress,
  execSelector: "0x...", // executeCreateFlow selector
  execData: "0x...", // encoded params
  interval: 86400, // 1 day in seconds
  startTime: Math.floor(Date.now() / 1000) + 3600 // start in 1 hour
});
```

**Option 2: Custom keeper service**
```javascript
// Simple cron-based keeper
import cron from 'node-cron';

// Check every minute for scheduled flows
cron.schedule('* * * * *', async () => {
  const scheduledFlows = await getScheduledFlows(); // query subgraph

  for (const flow of scheduledFlows) {
    if (flow.scheduledTime <= Date.now()) {
      // Trigger the flow
      await flowScheduler.executeCreateFlow(
        flow.superToken,
        flow.sender,
        flow.receiver,
        flow.flowRate,
        flow.userData
      );
    }
  }
});
```

**Option 3: Chainlink Keepers**
```solidity
// Chainlink-compatible upkeep
contract FlowSchedulerUpkeep is AutomationCompatibleInterface {
    IFlowScheduler public flowScheduler;

    function checkUpkeep(bytes calldata checkData)
        external
        view
        returns (bool upkeepNeeded, bytes memory performData)
    {
        // Check if any flows are ready to execute
        upkeepNeeded = flowScheduler.hasScheduledFlows();
        performData = checkData;
    }

    function performUpkeep(bytes calldata performData) external {
        flowScheduler.executeScheduledFlows();
    }
}
```

**Testnet vs Mainnet:**

**Testnets:**
- Superfluid operates generalized keepers
- Automatic execution for canonical contracts
- No setup needed for testing

**Mainnets:**
- Need to set up your own keeper
- Use Gelato for production
- Or build custom keeper service

**Best practices:**

1. **Use Gelato for production:**
   - Battle-tested
   - Reliable execution
   - Pay-per-execution model

2. **Permissionless execution:**
   - Anyone can trigger scheduled flows
   - Multiple keepers can coexist
   - First successful execution wins

3. **Monitor execution:**
   - Set up alerts for failed triggers
   - Monitor Gelato task status
   - Have fallback trigger mechanism

**Documentation:**
- Automations: https://docs.superfluid.finance/superfluid/developers/automations
- FlowScheduler: https://docs.superfluid.finance/superfluid/developers/super-apps/user-data/flow-scheduler
- Gelato: https://docs.gelato.network/

The FlowScheduler contract is permissionless - you can use any off-chain system to trigger scheduled flows!
