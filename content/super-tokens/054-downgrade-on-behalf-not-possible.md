---
id: "1085856498590175262"
title: "Contract cannot downgrade on user's behalf"
date: 2023-03-16
category: super-tokens
tags: [downgrade, operator, meta-transaction, onlyHost, upgrade]
asker: docker01
answered_by: Fran | Superfluid
is_team_answer: true
resolved: true
---

## Question

Hey I want a contract to downgrade supertoken on users behalf, here is what I worked out so far but calling `helpDowngrade` seems to be failing:

I have a `customCt` with address `ctAddr`

In ethers:
```javascript
await ctUSDCx.authorizeOperator(ctAddr)
await customCt.helpDowngrade(ctUSDCx.address, userAddr)
```

Code for `helpDowngrade`:
```solidity
function helpDowngrade(address token, address user) external {
  ISuperToken(token).operationDowngrade(user, amount);
}
```

Error: `VM Exception while processing transaction: reverted with an unrecognized custom error (return data: 0xaa53d9e40000000000000000000000000000000000000000000000000000000000001518)`

Is it actually possible to let a contract upgrade/downgrade on another address behalf?

## Answer

**Answered by: Sam F**

Good question. These are actually little used functions that are meant for usage inside of super apps (either inside of super app callbacks or via a batch call created by callAppAction). The `onlyHost` modifier means that they can only be called by the host contract. Note that callAppAction is a function on the host contract (Superfluid.sol).

**Answered by: Fran | Superfluid**

Unfortunately you can't call downgrade on behalf of a user. Only they can downgrade. The only way you could do this, at the moment, is by using a meta-transaction, where the user signs a message and then you submit that to the chain on their behalf.

**docker01 suggested:** This would be a nice feature though especially in combination with batch txn of AA, as it smooths the user experience especially for new users. So for example, a new user only needs to have USDC and can expect to end with USDC after interacting with the DApp:
1. User buys USDC
2. User clicks start flow (approve → upgrade → grantFlowPermissions)
3. ... DApp interactions
4. User clicks stop flow (downgrade)

**Fran responded:** Hey @doc these are great suggestions, thank you so much. I've brought this up internally. Maybe we can rethink the downgrade (and upgrade) functionalities to re-use the ERC20 Approve, or maybe the ERC777 Operator.

BTW: No unfortunately [you can't deposit buffer on user behalf]. You could of course transfer them the buffer amount, and try and pull it back after the user closes their stream, however in the meantime they may have edited their allowance.

## Follow-up

Contracts cannot downgrade SuperTokens on a user's behalf without the user's direct action. The only workaround is using meta-transactions where the user signs a message that the contract submits. This has been raised as a feature request for future improvements, potentially using ERC20 approve or ERC777 operator patterns.
