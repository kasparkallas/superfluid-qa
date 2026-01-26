---
id: "1063731952320000060"
title: "Superfluid console not showing MATICx balance on Mumbai"
date: 2023-01-14
category: general
tags: [console, Mumbai, MATICx, balance, node-delay]
asker: Meikei30
answered_by: Vijay
is_team_answer: false
resolved: true
---

## Question

I have a smart contract with the address 0x1fDFe86985C8Ae10f2467C2d18fb0F5B05d4c406. If I check it from PolygonScan, there are 0.03 MATICx inside the contract. But when I check it from the Superfluid console, there is no MATICx there. Any idea why this happens?

The value tends to show up for a few seconds whenever I try to reload the page.

## Answer

**Answered by: Vijay**

No need to DM, let's try to help troubleshoot in the open!

It appears our Mumbai node for our apps is running a bit behind so the UIs are out of sync. In this case PolygonScan Mumbai is correct.

## Follow-up

This was a temporary issue with the Superfluid team's Mumbai node being delayed, causing the console UI to be out of sync with the actual on-chain state.
