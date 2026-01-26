---
id: "1062697366827831307"
title: "Why buffer uses different uint types - gas optimization"
date: 2023-01-11
category: liquidation
tags: [buffer, deposit, gas-optimization, storage-packing, int96, uint64]
asker: docker01
answered_by: Fran | Superfluid
is_team_answer: true
resolved: true
---

## Question

Following up on the buffer rounding issue: Any reason for not using a standard uint throughout? Are there plans to fix this in the future?

(Context: This is about why buffer amounts are slightly different from expected values due to different integer types being used)

## Answer

**Answered by: Fran | Superfluid**

Gas optimization! When you use `getFlow()` you receive timestamp, flowrate, deposit, depositAllowance.

These four variables are packed into a single 256bit storage slot:
- 32 bits + 96 bits + 64 bits + 64 bits = 256 bits

This storage packing significantly reduces gas costs when reading flow data.
