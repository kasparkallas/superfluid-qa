---
id: "1105106261734858752"
title: "Stream Scheduler checker() function with Gelato Ops"
date: 2023-05-08
category: streams
tags: [FlowScheduler, Gelato, checker, automation, resolver]
asker: zinderud
answered_by: donoso_eth
is_team_answer: false
resolved: true
---

## Question

Hello; Stream Scheduler depends on Gelato Network? I'm curious about the checker() notation in the SimpleACLCloseResolver.sol contract which writes "the checker() function is called by gelato ops periodically."

The same is for Vesting Scheduler. I guess we will have to trigger this function ourselves (Alchemy etc.)

Should we do the Checker() method using `automate.createTask()` over the Gelato SDK? Or can we create it in such a way that it interacts with the contract over the Gelato?

## Answer

**Answered by: Sunny Jaycer**

Yeah, from the way I understand it, the checker function delivers the ABI encoded payload for the appropriate function call. If checker() returns something executable, then Gelato will execute that payload. Use Gelato for this! Am I right here @donoso_eth?

**Answered by: donoso_eth**

Yes, correct 👍

You only need the checker() if the inputs are dynamically and you need the checker() to evaluate whether the conditions for execution are met or not. In Sam's example, the `startTask` and `endTask` are only time bound, so no need for a checker.

**Answered by: Sam F**

I'd also recommend looking at the two Gelato examples here for ref: https://github.com/superfluid-finance/super-examples/tree/main/projects (if you want to use Gelato)

Or if you don't want to use the checker method, you could do what we did here and create a task using some of the newer syntax that works with Gelato Automate. See the createVestingTask function + instructions for setting the whole system up in the README: https://github.com/superfluid-finance/super-examples/tree/main/projects/tradeable-cashflow-sol

## Follow-up

**When to use checker():**
- Use when execution conditions are **dynamic** (need to evaluate state)
- Returns ABI-encoded function call if conditions are met
- Gelato periodically calls checker() and executes if it returns valid calldata

**When NOT to use checker():**
- Time-based only tasks (use Gelato time triggers)
- Simple scheduled operations

**Two approaches with Gelato:**
1. **Resolver pattern**: Implement checker() function
2. **Automate pattern**: Use createTask() with time-based triggers (no checker needed)

See the examples in super-examples repo for both patterns.
