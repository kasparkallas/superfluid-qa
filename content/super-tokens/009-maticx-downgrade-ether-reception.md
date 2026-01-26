---
id: "1062665828950093884"
title: "MATICx downgrade requires receive() fallback in contract"
date: 2023-01-11
category: super-tokens
tags: [MATICx, downgrade, receive, fallback, MATIC, smart-contracts]
asker: Meikei30
answered_by: Sunny Jaycer
is_team_answer: false
resolved: true
---

## Question

I am learning how to create a Superfluid flow. I started by allowing users to upgrade their MATIC to MATICx for later use.

I have a smart contract with `upgradeMATIC()` and `downgradeMATICx()` functions. The upgrade function works fine, but the downgrade function fails with:

```
reason: 'transaction failed',
code: 'CALL_EXCEPTION'
```

Updated contract:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.9;

import {ISuperToken} from "@superfluid-finance/ethereum-contracts/contracts/interfaces/superfluid/ISuperToken.sol";
import {ISETHCustom} from "@superfluid-finance/ethereum-contracts/contracts/interfaces/tokens/ISETH.sol";

contract SuperfluidStream {
    ISuperToken private immutable i_tokenAddress;

    constructor(ISuperToken tokenAddress) {
        i_tokenAddress = tokenAddress;
    }

    function upgradeMATIC() external payable {
        ISETHCustom(address(i_tokenAddress)).upgradeByETH{value: msg.value}();
    }

    function downgradeMATICx(uint256 wad) external {
        ISETHCustom(address(i_tokenAddress)).downgradeToETH(wad);
    }
}
```

The upgradeMATIC() function works and MATICx shows up in the smart contract. Now I want users to be able to downgrade their MATICx with the downgradeMATICx() function, but this is failing.

## Answer

**Answered by: Sunny Jaycer**

This should be a matter of not implementing an ether reception fallback!

Whenever you want a contract to successfully have ETH sent to it, you're going to want to implement this fallback:

```solidity
receive() external payable {
    // Custom or left blank
}
```

Here, when you call `downgradeMATICx` in the SuperfluidStream contract, the contract is receiving MATIC from the MATICx contract, but since there's no fallback (`receive()` function) defined, it reverts. By just adding that function into your code, the `downgradeMatic()` function works again.

## Follow-up

Meikei30 confirmed: "Love the explanation, thank you so much Sunny for the knowledge. The downgradeMatic() function is working good now."
