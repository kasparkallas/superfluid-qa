---
id: "1146347686409273426"
title: "FlowScheduler automation precision - small discrepancy expected"
date: 2023-08-30
category: super-apps
tags: [FlowScheduler, automation, Gelato, precision, timing, VestingScheduler]
asker: benlive_
answered_by: Kaspar | Superfluid, 0xfran
is_team_answer: true
resolved: true
---

## Question

Hi everyone,
I've been trying out the stream scheduler feature (FlowScheduler contract) on the Superfluid dashboard. I've noticed something interesting: the start and end times are super precise, down to the exact second. For instance, a stream began at 01:00:21 PM and ended at 01:10:21 PM, making it a perfect 10-minute session. Checking the transactions, they were confirmed at the exact scheduled times.

How can it be this precise? I'm curious about the underlying mechanism that makes this work so accurately.

## Answer

**Answered by: Fran | Superfluid**

Pretty sure you just got lucky with the test! 😆
Some inaccuracy is expected!

**Answered by: Kaspar | Superfluid**

Yes, our automation just got lucky. 🙂 A small discrepancy is expected.

**Follow-up question:**

What if the Flow Scheduler delays the stream deletion for 10 seconds? The receiver will basically get more tokens?

**Answered by: Kaspar | Superfluid**

Yes, that's the trade-off.

Our Vesting Scheduler solves it by deleting the flow earlier and doing an ERC-20 transfer for the accuracy.

## Follow-up

**FlowScheduler timing and precision:**

**Expected behavior:**

FlowScheduler uses off-chain automation (Gelato) to trigger scheduled operations. Due to block times and network congestion, some timing discrepancy is normal.

**Typical precision:**
- **Best case**: Within 1-2 blocks (~2-30 seconds)
- **Normal case**: Within 1-2 minutes
- **Congested network**: Could be longer

**Trade-off with FlowScheduler:**

```solidity
// Example: Schedule 10-minute stream
uint256 startTime = block.timestamp;
uint256 endTime = startTime + 600; // +10 minutes

// Create flow schedule
flowScheduler.createFlowSchedule(
    superToken,
    receiver,
    endTime,
    "0x"
);
```

**What happens:**
1. Gelato monitors for `endTime` to pass
2. When `block.timestamp >= endTime`, triggers deletion
3. **If delayed 10 seconds**: Receiver gets 10 extra seconds of streaming

**Receiver benefit from delays:**
```
Scheduled amount: 10 minutes * flowRate
Actual amount:   10 minutes 10 seconds * flowRate
Extra received:  10 seconds * flowRate
```

**VestingScheduler solution (precise):**

```solidity
contract VestingScheduler {
    function executeEndVesting(bytes32 id) external {
        Schedule memory schedule = schedules[id];

        // Calculate exact vested amount
        uint256 exactVestedAmount = schedule.totalAmount;

        // Get currently streamed amount
        uint256 streamedAmount = _getStreamedAmount(schedule);

        // Delete flow
        _deleteFlow(schedule.sender, schedule.receiver, schedule.superToken);

        // Transfer remainder for precision
        if (exactVestedAmount > streamedAmount) {
            uint256 remainder = exactVestedAmount - streamedAmount;
            schedule.superToken.transfer(schedule.receiver, remainder);
        }
    }
}
```

**Benefits:**
- Receiver gets EXACT vested amount
- No benefit from automation delays
- Used for serious vesting (employee compensation, etc.)

**Early deletion strategy:**

VestingScheduler deletes flows ~2 days early for long vests:

```solidity
// For a 1-year vesting
uint256 vestingDuration = 365 days;
uint256 earlyDeleteTime = 2 days;

// Schedule deletion 2 days early
uint256 deletionTime = endTime - earlyDeleteTime;

// Then transfer the 2-day remainder
uint256 remainder = flowRate * earlyDeleteTime;
superToken.transfer(receiver, remainder);
```

**Why 2 days early:**
- Reduces automation timing risk
- Ensures vesting completes before endDate
- Transfers exact remainder for precision

**Comparison:**

**FlowScheduler (approximate):**
```
Pros:
- Simple
- Pure streaming
- No ERC-20 transfer needed

Cons:
- Timing imprecision
- Receiver benefits from delays
- Not suitable for precise vesting
```

**VestingScheduler (precise):**
```
Pros:
- Exact amounts
- No receiver benefit from delays
- Professional vesting solution

Cons:
- More complex
- Requires ERC-20 transfer
- Small gas overhead
```

**When to use each:**

**Use FlowScheduler when:**
- Approximate timing is acceptable
- Small amounts
- Casual subscriptions/payments
- Timing discrepancy is not critical

**Use VestingScheduler when:**
- Exact amounts required
- Employee compensation
- Legal vesting agreements
- Precision matters

**Example discrepancy impact:**

```typescript
// Flow rate: 1000 tokens/month = ~0.000385 tokens/second
const flowRate = "385802469135";

// 10-second delay
const delay = 10; // seconds
const extraTokens = 0.000385 * 10; // ~0.00385 tokens

// For small amounts, discrepancy is negligible
// For large vesting, use VestingScheduler for precision
```

**Custom precision solution:**

```solidity
contract PreciseFlowScheduler {
    function scheduleFlowWithCompensation(
        ISuperToken token,
        address receiver,
        int96 flowRate,
        uint256 endTime,
        uint256 totalAmount
    ) external {
        // Create flow
        cfaV1.createFlow(receiver, token, flowRate);

        // Schedule end with compensation logic
        _scheduleEndWithCompensation(
            token,
            receiver,
            flowRate,
            endTime,
            totalAmount
        );
    }

    function executeEnd(bytes32 scheduleId) external {
        Schedule memory schedule = schedules[scheduleId];

        // Delete flow
        cfaV1.deleteFlow(schedule.sender, schedule.receiver, schedule.token);

        // Calculate and transfer compensation
        uint256 streamed = _calculateStreamed(schedule);
        if (schedule.totalAmount > streamed) {
            schedule.token.transfer(schedule.receiver, schedule.totalAmount - streamed);
        }
    }
}
```

For precise vesting, VestingScheduler's early-delete + transfer pattern is the production solution!
