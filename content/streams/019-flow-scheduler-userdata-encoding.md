---
id: "1065376513182142545"
title: "FlowScheduler userData parameter - passing 0x from smart contract"
date: 2023-01-18
category: streams
tags: [FlowScheduler, userData, encoding, executeDeleteFlow, Tenderly]
asker: 0xVaibhav
answered_by: 0xVaibhav
is_team_answer: false
resolved: true
---

## Question

My FlowScheduler executeDeleteFlow transaction is failing. Although I am sending "0x" while creating the schedule as well as while executing a scheduled stream.

Tenderly link: https://dashboard.tenderly.co/tx/mumbai/0xef365995feb0c3f19eef2bff23e9db297662d6357c0ffe8c2ad5994d8dffb1c9

Transaction: https://mumbai.polygonscan.com/tx/0xef365995feb0c3f19eef2bff23e9db297662d6357c0ffe8c2ad5994d8dffb1c9

## Answer

**Self-answered by: 0xVaibhav**

Nevermind turns out when you pass "0x" as userData from the smart contract it'll give the value `0x3078` and not `0x`.

## Follow-up

This is an encoding issue where string "0x" gets encoded as `0x3078` (the hex representation of the ASCII characters "0x") instead of being treated as empty bytes. The solution is to properly encode empty bytes when calling from a smart contract.
