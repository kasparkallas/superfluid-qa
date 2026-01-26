---
id: "1099069177295286272"
title: "Testing protocol on mainnet fork with Hardhat"
date: 2023-04-21
category: testing
tags: [mainnet-fork, Hardhat, testing, super-app]
asker: paakaran_
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

How do I test the protocol and run scripts using Hardhat when I run a mainnet fork?

## Answer

**Answered by: Sam F**

Check out this guide: https://docs.superfluid.finance/superfluid/developers/testing-guide/in-depth/super-app-testing-on-mainnet-forks (don't worry too much about whether you're building a 'super app' or not)

And this examples repo for sample setups with tests: https://github.com/superfluid-finance/super-examples/tree/main/projects

## Follow-up

To test Superfluid on mainnet forks:
1. Follow the mainnet fork testing guide in the docs
2. Check example projects in super-examples repo for test setup patterns
3. The super app testing guide applies to regular Superfluid usage too, not just super apps

Hardhat makes it easy to fork mainnet and test against real deployed contracts.
