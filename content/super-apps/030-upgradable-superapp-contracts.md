---
id: "1070385185339744367"
title: "Creating upgradable SuperApp contracts"
date: 2023-02-01
category: super-apps
tags: [upgradable, proxy, UUPS, SuperApp, registration, manifest]
asker: geoty
answered_by: axe1395
is_team_answer: false
resolved: true
---

## Question

I'm working on a SuperApp contract that I want to be completely upgradable. Specifically I want to have user stream funds into the permanent address, that will never change. And I want for anyone with admin role to be able to completely upgrade contract later. Would this non-superfluid walkthrough be good to follow for this? https://dev.to/jamiescript/creating-upgradable-solidity-contract-with-hardhat-1134

Or is there a better example better for Superfluid?

## Answer

**Answered by: Sam F**

I would reference the UUPS proxy pattern from OpenZeppelin: https://docs.openzeppelin.com/contracts/4.x/api/proxy

I think Hardhat should have a lib to help you use this as well: https://docs.openzeppelin.com/upgrades-plugins/1.x/api-hardhat-upgrades

**Answered by: axe1395**

Adding proxy contracts can be tricky. Some notes about it:

- Upgrading a SuperApp is possible, and the process of registering is the same as a non-upgradable one.
- Upgrading a SuperApp will **not save** your app from being jailed.
- After the registration of SuperApp you can't update the manifest data (what callbacks superapp will receive).
- Don't follow a tutorial without really understanding the pattern. Proxies are tricky and you need to understand limitations and pitfalls.

You can use our testnets to test everything (deployments, upgrades, etc).

## Follow-up

The UUPS proxy pattern from OpenZeppelin is recommended for upgradable SuperApps. Important to note that upgrading won't save a jailed app, and callback manifests cannot be changed after registration.
