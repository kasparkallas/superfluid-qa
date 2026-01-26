---
id: "1117705122902970498"
title: "Custom SuperToken initialization and factory address"
date: 2023-06-12
category: super-tokens
tags: [custom-super-token, initialize, factory, deployment, once-only]
asker: salmandev
answered_by: Sunny Jaycer
is_team_answer: false
resolved: true
---

## Question

Hey guys, if we were to deploy custom super token, based on this contract https://github.com/superfluid-finance/custom-supertokens/blob/main/contracts/MintableSuperToken.sol

I'm assuming that the only way we specify token name and symbol is in the initialize function only after deploying, is it? Also, what is the factory address here? And it seems like anyone can call this initialize method, right?

Thanks for the clarification. I mean to say if a contract is already initialized, the initialize function shouldn't be called by any other user again right?

## Answer

**Answered by: Sunny Jaycer**

Hey @Salman, that's right. You just define with initialize post-deployment.

The factory address depends on the network - you can find them all here: https://docs.superfluid.finance/superfluid/developers/networks

Super Token deployment is open to anyone.

Correct! [Initialize can only be called once]

**Answered by: markcarey**

In case it helps, here is an example from a recent project of mine: https://github.com/markcarey/axelart/blob/main/contracts/Streamer.sol#L28

```solidity
token = INativeSuperToken(address(new NativeSuperTokenProxy()));
_superTokenFactory = ISuperTokenFactory(_stf);
_superTokenFactory.initializeCustomSuperToken(address(token));
token.initialize(name, symbol, initialSupply);
```

## Follow-up

**Custom SuperToken deployment process:**

1. **Deploy** the token contract
2. **Initialize** with factory:
   ```solidity
   ISuperTokenFactory(factory).initializeCustomSuperToken(address(this));
   ISuperToken(address(this)).initialize(IERC20(underlyingToken), 18, "MyToken", "MTK");
   ```
3. **Initialize can only be called ONCE** - protected by initializer modifier

**Factory addresses:**
- Network-specific, found at: https://docs.superfluid.finance/superfluid/developers/networks
- Required for initialization

**Security:**
- While technically "anyone" can call initialize on an uninitialized contract
- In practice, you call it immediately after deployment in the same transaction
- Once initialized, the function cannot be called again (initializer modifier)

**Best practice:** Deploy and initialize in a single transaction or deployment script.
