---
id: "1067842642412576959"
title: "MATICx upgrade accepts MATIC but downgrade returns WMATIC"
date: 2023-01-25
category: super-tokens
tags: [MATICx, WMATIC, upgrade, downgrade, wrapper-contract]
asker: omnifient
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

Question about the behavior of the wrapper supertoken contracts (more specifically the MATICx one https://polygonscan.com/address/0x3aD736904E9e65189c3000c7DD2c8AC8bB7cD4e3#writeContract):

- `upgrade`/`upgradeByETH` takes the native MATIC token as input
- but `downgrade` returns WMATIC (while `downgradeToETH` returns the native MATIC)

Why doesn't upgrade accept WMATIC? Is there a way to use WMATIC as input to MATICx (apart from having to deploy an alternative wrapper supertoken)?

## Answer

**Answered by: Sam F**

Hey @omnifient - this is an idiosyncrasy in the deployed MATICx contract. IMO I have always found it strange that this is the behavior as well.

If you want to deploy your own MATICx to enable this behavior, go for it! But the functionality is what it is as of today with the deployed contract.

## Follow-up

The questioner decided to deploy their own wrapper to support upgrading from WMATIC.
