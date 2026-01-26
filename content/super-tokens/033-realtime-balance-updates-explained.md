---
id: "1072578565171859570"
title: "How do balances update in real-time without transactions"
date: 2023-02-07
category: super-tokens
tags: [balance, real-time, block-timestamp, read-function, Super-Token]
asker: namngrg
answered_by: Vijay
is_team_answer: false
resolved: true
---

## Question

I am not able to get how the funds are getting transferred in real time when I am not signing the transaction.

How are you able to change the value of the balances in Solidity without doing transaction?

## Answer

**Answered by: Vijay**

Normal ERC20 tokens are dumb in that the balance can only update on a transfer event. With Super Tokens, the balance is a lot smarter, so it can be dynamic!

When you create a stream, the balances of each person in the transaction change every block depending on the flow rate you set, when you read it, no need for transfer events. Check out our documentation for more about Super Tokens!

Balances are a read function that also invoke the block timestamp.

**Sam F** offered to explain further if needed.

## Follow-up

Super Tokens calculate balances dynamically using a read function that factors in the current block timestamp and active flow rates. No actual transfer transactions occur between blocks - the balance is simply computed on-demand based on time elapsed and flow rate.
