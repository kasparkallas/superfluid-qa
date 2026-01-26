---
id: "1062372016377839718"
title: "MATICx downgrade transaction failing"
date: 2023-01-10
category: super-tokens
tags: [MATICx, downgrade, MATIC, CALL_EXCEPTION, ISETHCustom]
asker: Meikei30
answered_by: Sam F
is_team_answer: false
resolved: false
---

## Question

I am having trouble downgrading MATICx to MATIC. I have the function below in my smart contract and I pass in "0x96B82B65ACF7072eFEb00502F45757F254c2a0D4" to the `i_tokenAddress` in my deployment script.

```solidity
function downgradeMATICx(uint256 wad) external {
    i_tokenAddress.downgrade(wad);
}
```

When I try to run the function in my downgrade script, I receive the error below:

```
reason: 'transaction failed',
code: 'CALL_EXCEPTION',
transactionHash: '0xe3669525a4a165cd86a1a478ed88c521b105ff159c9d818f6ffbe55f11e09283'
```

Updated contract code:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.9;

import {ISuperfluid} from "@superfluid-finance/ethereum-contracts/contracts/interfaces/superfluid/ISuperfluid.sol";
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

I am able to run the `upgradeMATIC()` function with the MATICx token showing up in my smart contract. And now I want the user to be able to downgrade their MATICx with the `downgradeMATICx()` function. This is the function which I have a problem with.

## Answer

**Answered by: Sam F**

2 Questions:

1. What is the type of `i_tokenAddress`? (Keep in mind that the MATICx is using a different interface than what you're used to with a standard ISuperToken).

2. What is the intended behavior? Calling this function inside of a smart contract will attempt to downgrade the MATICx currently sitting in the contract, but it won't downgrade the MATIC of the caller of `downgradeMATICx`.

## Follow-up

The questioner explained they're learning how to create Superfluid flows and started by allowing users to upgrade their MATIC to MATICx. They updated the code to use `ISETHCustom` interface and `downgradeToETH` method. Conversation moved to a thread - resolution not shown in main channel.
