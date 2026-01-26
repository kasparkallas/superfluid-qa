---
id: "1062586040667361301"
title: "Why buffer deposit is slightly more than expected hours"
date: 2023-01-11
category: liquidation
tags: [buffer, deposit, rounding, flowRate, int96]
asker: docker01
answered_by: Fran | Superfluid
is_team_answer: true
resolved: true
---

## Question

I noticed when a flow starts, the buffer/deposit is always slightly more than 4hrs on mainnets, 1hr on testnets.

Example: if the flow rate is `10000000000000 wei/s`, then the buffer amount for Mumbai is `36000003558211584 wei` instead of a clean `36000000000000000 wei` (which is 1hr of the flow rate on Mumbai).

Why is this?

## Answer

**Answered by: Fran | Superfluid**

Not 100% sure, but I think it's a rounding problem. The flowrate is int96, while the buffer is in uint64 (going off memory, could be int64). As a result, the first 32 bits are rounded up. This can result in slightly different numbers, and also in an implicit "minimum deposit" for anything where 4 hours would be less than 32 bits rounded up.
