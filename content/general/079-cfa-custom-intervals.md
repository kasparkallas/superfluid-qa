---
id: "1109653524805066813"
title: "CFA with custom intervals (every 2 sec, 5 min, etc) - requires automation"
date: 2023-05-21
category: general
tags: [CFA, intervals, automation, Gelato, new-agreement]
asker: docker01
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

Hey has anyone thought about if it's possible to have CFA that flows on custom intervals? So like flow every 2 seconds, 5 minutes... etc. Is this possible?

## Answer

**Answered by: Sam F**

To do this at the 'agreement' level this would require a new agreement and a significant amount of research.

On a more practical level though, this would be possible with an automation and could be built relatively simply. What would be the use case here?

**docker01 responded:** By automation you mean like Gelato? Possible but a bit costly.

No real use case yet just a shower thought 😂

## Follow-up

**CFA flows continuously per-second** by design. To achieve interval-based transfers:

**Option 1: New Agreement (not practical)**
- Would require protocol-level changes
- Significant research and development needed

**Option 2: Automation layer (practical)**
- Use Gelato, Chainlink Automation, or similar
- Create/delete flows at intervals
- Or use single transfers scheduled at intervals
- More costly due to gas per operation

**Why CFA doesn't support intervals natively:**
- CFA is optimized for continuous streaming
- Interval-based transfers are fundamentally different use case
- Better handled with scheduled transfers or instant distributions

For interval-based payments, consider:
- Scheduled single transfers (via automation)
- IDA distributions triggered at intervals
- Custom automation with createFlow/deleteFlow cycles
