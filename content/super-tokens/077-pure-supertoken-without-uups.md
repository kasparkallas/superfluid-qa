---
id: "1105793974779785246"
title: "Creating pure SuperToken without UUPS proxy"
date: 2023-05-10
category: super-tokens
tags: [PureSuperToken, UUPS, proxy, custom-supertokens, initialization]
asker: nero.sensei
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

https://github.com/superfluid-finance/protocol-monorepo/blob/dev/packages/ethereum-contracts/contracts/tokens/PureSuperToken.sol

This is an example of a pure super token, does it necessarily have to be a proxy? Can I use it without having UUPS?

Where can I find the most basic of a pure super token, fully stripped down with only ERC20 and super token functionalities?

If I were to use this specific contract without the UUPS would that work, also what is the factory address that has to be passed in the initialize statement?

Also I wanted to know if there is any specific reason you are using UUPS here, is there any specific benefit, other than just to upgrade the contract later down the line?

## Answer

**Answered by: Sam F**

No it does not [need to be a proxy].

This repo has several examples: https://github.com/superfluid-finance/custom-supertokens/blob/main/contracts/PureSuperToken.sol

I will say though that most of our examples will include the UUPS proxy.

It *should* yes [work without UUPS] - but you'd need to re-write the SuperTokenBase: https://github.com/superfluid-finance/custom-supertokens/blob/main/contracts/base/SuperTokenBase.sol

The supertoken initialization though is a necessary step:
```solidity
ISuperTokenFactory(factory).initializeCustomSuperToken(address(this));
ISuperToken(address(this)).initialize(IERC20(address(0)), 18, name, symbol);
```

Let me triple check on this, but I believe that the answer is no [there's no specific reason for UUPS other than upgradeability] based on my current understanding.

## Follow-up

**Pure SuperTokens and UUPS:**
- SuperTokens do **not require** UUPS proxy pattern
- Can create non-upgradeable pure SuperTokens
- Most examples use UUPS for upgradeability, but it's optional

**To create without UUPS:**
1. Use custom-supertokens repo as starting point
2. May need to modify SuperTokenBase.sol
3. Still must call initialization functions properly
4. Factory initialization is still required

**Factory parameter:**
- The SuperTokenFactory address for your network
- Found in network deployments: https://github.com/superfluid-finance/metadata

The UUPS pattern is used primarily for upgradeability convenience, not a technical requirement.
