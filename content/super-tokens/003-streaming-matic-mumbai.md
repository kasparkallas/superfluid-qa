---
id: "1060822083636052018"
title: "How to stream MATIC on Mumbai testnet"
date: 2023-01-06
category: super-tokens
tags: [MATIC, MATICx, Mumbai, testnet, super-token]
asker: tarunkg
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

How can I stream MATIC tokens on Mumbai testnet using Superfluid? Is the super token for MATIC on Mumbai testnet MATICx or fMATICx?

## Answer

**Answered by: Sam F**

It should be MATICx.

**Vijay** clarified: The "f" prefix is for "fake ERC20 tokens" that have been deployed to be infinitely mintable. MATIC is the native asset of the Mumbai testnet and doesn't fall into that category.

**Godspower Eze** shared a helpful resource:
https://console.superfluid.finance/matic/supertokens

If you're looking to do this via SDK, you can follow this example, but swap out "MATICx" for "DAIx" in `sf.loadSuperToken`:
https://docs.superfluid.finance/superfluid/developers/constant-flow-agreement-cfa/cfa-operations#example-usage

Otherwise, you can do this via Solidity, but it will require another step or two.

## Follow-up

The questioner confirmed they were just confused about whether "f" was for testnets. Issue resolved.
