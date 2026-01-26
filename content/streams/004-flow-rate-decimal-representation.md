---
id: "1062076137834041395"
title: "Flow rate decimal representation in wei"
date: 2023-01-09
category: streams
tags: [flowRate, wei, decimals, calculation]
asker: tarunkg
answered_by: Godspower Eze
is_team_answer: false
resolved: true
---

## Question

Can the flow rate be in decimal? Like say 0.01? What if I want to send 0.01 MATIC per second? How can I achieve that?

## Answer

**Answered by: Godspower Eze**

If you're doing this from the user interface you don't have to bother about this.

But the flow rate is denominated in wei where `1 matic/ether = 10^18 wei`, so if you wanted to represent 0.01 MATIC it would be `10^16 wei`.

This is the same for any other super token.

## Follow-up

**Questioner:** 10^16 wei is 0.01 ether. You mean 1 matic = 1 ether?

**Answer:** Yeah...and for any other super token. Not in worth though.

**Questioner:** So 1 USDCx = 1 DAIx = 1 MATICx etc right?

**Answer:** Yeah. Not in value but in the way the flow rate is represented.

**Sam F:** Solid answer - nice work ser.
