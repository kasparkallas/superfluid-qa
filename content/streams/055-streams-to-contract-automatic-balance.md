---
id: "1086530536467611739"
title: "Streams to contract automatically update balance - no claim needed"
date: 2023-03-18
category: streams
tags: [contract-receiver, balance, automatic, realTimeBalanceOf]
asker: billyjitsu
answered_by: billyjitsu
is_team_answer: false
resolved: true
---

## Question

Question, I'm streaming tokens from one contract to another contract. I can see the stream on the dashboard. How would the 2nd contract claim those tokens? I'm missing a piece of the logistics in this one. Do I need to write a claim function in Solidity?

Idea is stream to one contract then that contract has IDA to distribute.

## Answer

**Self-resolved by: billyjitsu**

(Based on context from earlier messages about how SuperToken balances work)

When tokens are streamed to a contract, the balance automatically updates every second without requiring any claim function. The contract can check its balance using `balanceOf()` or `realtimeBalanceOf()`, and that balance will reflect all incoming streams.

For the use case of streaming to a contract that then uses IDA to distribute, the contract doesn't need a special claim function - it can distribute directly from its automatically updating balance.

## Follow-up

Streams to contracts work the same as streams to EOAs - the balance updates automatically every second without requiring explicit claim transactions. The receiving contract can use its SuperToken balance directly for subsequent operations like IDA distributions.
