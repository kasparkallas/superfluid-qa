---
id: "1128668947928076378"
title: "Custom SuperToken minting in initialization - optional based on design"
date: 2023-07-12
category: super-tokens
tags: [custom-super-token, mint, initialization, BurnableSuperToken, supply]
asker: kiefyras
answered_by: Vijay
is_team_answer: false
resolved: true
---

## Question

I have a question about super tokens: https://github.com/superfluid-finance/custom-supertokens/blob/34b67c08e0c44d60e04d672573618798a0fa6480/contracts/BurnableSuperToken.sol#L12

Why do we need to mint in this initialization step? Can minting here be removed?

## Answer

**Answered by: Vijay**

This particular example doesn't have any other function to mint tokens so you definitely need to mint them up front. There are other examples with a minting function though!

## Follow-up

**Minting in SuperToken initialization:**

**Pattern 1: Mint initial supply (shown in example)**
```solidity
function initialize(
    string memory name,
    string memory symbol,
    uint256 initialSupply,
    address receiver
) external {
    ISuperTokenFactory(_factory).initializeCustomSuperToken(address(this));
    ISuperToken(address(this)).initialize(IERC20(address(0)), 18, name, symbol);

    // Mint initial supply to receiver
    ISuperToken(address(this)).selfMint(receiver, initialSupply, new bytes(0));
}
```

**Why mint here:**
- BurnableSuperToken has no public `mint()` function
- Initial supply is the only way to create tokens
- Fixed supply model

**Pattern 2: Mintable SuperToken (alternative)**
```solidity
contract MintableSuperToken is PureSuperTokenBase {
    function initialize(
        string memory name,
        string memory symbol
    ) external {
        // No initial mint
        ISuperTokenFactory(_factory).initializeCustomSuperToken(address(this));
        ISuperToken(address(this)).initialize(IERC20(address(0)), 18, name, symbol);
    }

    function mint(address account, uint256 amount) external onlyOwner {
        ISuperToken(address(this)).selfMint(account, amount, new bytes(0));
    }
}
```

**When to mint in initialize:**
- ✓ Fixed supply tokens
- ✓ No ongoing minting needed
- ✓ Simple token economics

**When to skip initial mint:**
- ✓ Mintable/burnable tokens
- ✓ Dynamic supply management
- ✓ Need ongoing mint function

Both approaches are valid - depends on your token economics design.
