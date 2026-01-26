---
id: "1076375154868883557"
title: "How to increase SuperToken balance from ERC20 wrapper"
date: 2023-02-18
category: super-tokens
tags: [ERC20Wrapper, mint, upgrade, fDAI, fDAIx, Mumbai]
asker: vishal5208
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

I have created superToken from my custom ERC20 token. But it has 0 balance. Underlying token address is 0x7c04fAcB6dFa76DccADd04A2d41841cbeD517cC0, and superToken address is 0xbe7be15a2e3fe70c50412654bda6c22648984ee0. I have created superToken on Mumbai TestNet. I want to increase superToken balance. Please help me.

## Answer

**Answered by: Sam F**

If you deployed an ERC20Wrapper token and have a balance of the ERC20 token, you can call `upgrade()` on the ERC20 wrapper token to get these super tokens. More examples here: https://docs.superfluid.finance/superfluid/developers/super-tokens

**Additional context (for fDAI/fDAIx):**

The second faucet is not working? (i.e. the one in our docs?)

If that's not working, go to fDAI on Mumbai Polygonscan: https://mumbai.polygonscan.com/address/0x15F0Ca26781C3852f8166eD2ebce5D18265cceb7

And call `mint()`, then `approve()` and give the fDAIx contract permission to spend your fDAI.

From there, you can wrap all of that fDAI by calling `upgrade()` on the fDAIx contract. fDAIx is here: https://mumbai.polygonscan.com/address/0x5D8B4C2554aeB7e86F387B4d6c00Ac33499Ed01f

## Follow-up

To get SuperTokens from an ERC20 wrapper: 1) Have underlying ERC20 tokens, 2) Approve the SuperToken contract to spend them, 3) Call `upgrade()` on the SuperToken contract.
