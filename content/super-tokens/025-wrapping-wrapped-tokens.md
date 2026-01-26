---
id: "1069120560438726767"
title: "Can you wrap an already wrapped ERC-20 token"
date: 2023-01-29
category: super-tokens
tags: [wrapping, WETH, super-token, upgrade, downgrade]
asker: King Lawson
answered_by: rashtrakoff
is_team_answer: false
resolved: true
---

## Question

Potentially stupid question but I'm going to ask anyway cause I'm really not sure. Is it possible to wrap an already wrapped ERC-20 token?

## Answer

**Answered by: rashtrakoff**

Like wrapping WETH? That's actually a good question. I believe when you unwrap this new wrapped WETH (wWETH), you will get WETH which you will have to again unwrap to get ETH.

## Follow-up

Yes, you can wrap an already wrapped token (e.g., wrapping WETH to create a super token). When unwrapping, you would get back the wrapped token (WETH), which you'd then need to unwrap again to get the native token (ETH).
