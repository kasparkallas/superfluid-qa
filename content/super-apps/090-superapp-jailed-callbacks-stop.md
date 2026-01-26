---
id: "1120327294150516736"
title: "SuperApp jailed - callbacks stop firing"
date: 2023-06-19
category: super-apps
tags: [SuperApp, jailed, callbacks, critical-error, receiver-account]
asker: imthatcarlos
answered_by: Fran | Superfluid
is_team_answer: true
resolved: true
---

## Question

(Context: SuperApp callbacks not firing after first stream closure)

## Answer

**Answered by: Fran | Superfluid**

@Carlos FWIW I suspect your app is getting jailed after the first stream closure. Once an app is jailed, subsequent callbacks won't be triggered.

**imthatcarlos responded:** Yep that's what I figured out, not because of revert but because of the critical no receiver account error. I gave my superapp some spare change to handle the opening/closing of streams in all cases and it worked. Thanks 🙏

## Follow-up

**SuperApp jailing causes callbacks to stop:**

When a SuperApp is jailed, all future callbacks are blocked. Common causes:

**Critical Errors that jail apps:**
- **No receiver account**: SuperApp has insufficient balance to handle operations
- **Reverts in callbacks**: Unhandled errors in callback logic
- **Gas issues**: Running out of gas during callback execution

**Solution:**
- **Fund the SuperApp**: Ensure it has sufficient SuperToken balance to handle stream operations
- **Handle edge cases**: Gracefully handle scenarios where balance might be low
- **Monitor jail status**: Check `isAppJailed()` regularly

**Prevention:**
```solidity
// Ensure SuperApp always has minimum balance
require(
    superToken.balanceOf(address(this)) >= MIN_BALANCE,
    "SuperApp needs funding"
);
```

**Recovery:**
- Once jailed, the app stays jailed
- Must deploy a new SuperApp contract
- No way to "unjail" an existing app

Keep your SuperApp funded to avoid jailing!
