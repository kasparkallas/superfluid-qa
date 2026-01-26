---
id: "1096357066723045437"
title: "getFlow returns int96 but is always zero or positive - one-way flow"
date: 2023-04-14
category: smart-contracts
tags: [getFlow, int96, flowRate, CFA, one-way]
asker: niftymaestro
answered_by: Fran | Superfluid
is_team_answer: true
resolved: true
---

## Question

I'm using code `(, int96 flow_in, , ) = cfa.getFlow(token_address, user, address(this));` in a contract.

What is `cfa.getFlow` returning here – is it only flow from user into contract, or is it (flow from user into contract) - (flow from contract to user)?

Ideally I want to measure only the flow from user to contract. I am confused as to why it is int96 rather than uint96?

Thanks! So cfa.getFlow is always zero or positive, even though it returns int96? And it only represents one way flow from 1st address to 2nd address in parameters?

## Answer

**Answered by: Fran | Superfluid**

Hey! It's int to be consistent with the netFlow (the sum of all incoming and outgoing streams) which can be negative!

Yes exactly! [cfa.getFlow is always zero or positive and only represents one-way flow]

## Follow-up

`getFlow(token, sender, receiver)` returns:
- **Always zero or positive** (never negative)
- **One-way flow** from sender to receiver only
- Returns **int96** for consistency with `netFlow` (which can be negative when outgoing > incoming)

If you want to check both directions, you need two separate `getFlow` calls.
