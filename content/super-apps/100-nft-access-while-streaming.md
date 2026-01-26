---
id: "1127694665454473237"
title: "Grant NFT access while streaming - burn when flow stops"
date: 2023-07-09
category: super-apps
tags: [SuperApp, NFT, access-control, callbacks, stream-gating]
asker: genericfancyname
answered_by: Fran | Superfluid
is_team_answer: true
resolved: true
---

## Question

Hi, want to implement a feature where I grant user access (using an NFT) as long as a stream is running, and I want to burn the access NFT as soon as the super token flow is 0. Can someone suggest me an approach towards implementing this?

## Answer

**Answered by: Fran | Superfluid**

Check this out! https://devfolio.co/projects/upward-84d4

**genericfancyname:** Will look into this thanks!

## Follow-up

**NFT access gating with streams - SuperApp pattern:**

**Approach: Create a SuperApp that manages NFT lifecycle**

```solidity
contract StreamGatedNFT is SuperAppBase {
    mapping(address => uint256) public userTokenId;
    uint256 private tokenIdCounter;

    function afterAgreementCreated(
        ISuperToken superToken,
        address agreementClass,
        bytes32 agreementId,
        bytes calldata agreementData,
        bytes calldata cbdata,
        bytes calldata ctx
    ) external override returns (bytes memory newCtx) {
        (address sender,) = abi.decode(agreementData, (address, address));

        // Mint NFT to user when stream starts
        uint256 tokenId = ++tokenIdCounter;
        _mint(sender, tokenId);
        userTokenId[sender] = tokenId;

        return ctx;
    }

    function afterAgreementTerminated(
        ISuperToken superToken,
        address agreementClass,
        bytes32 agreementId,
        bytes calldata agreementData,
        bytes calldata cbdata,
        bytes calldata ctx
    ) external override returns (bytes memory newCtx) {
        (address sender,) = abi.decode(agreementData, (address, address));

        // Burn NFT when stream stops
        uint256 tokenId = userTokenId[sender];
        _burn(tokenId);
        delete userTokenId[sender];

        return ctx;
    }
}
```

**Key points:**
- SuperApp receives callbacks when streams start/stop
- Mint NFT in `afterAgreementCreated`
- Burn NFT in `afterAgreementTerminated`
- NFT represents active subscription status

**Reference implementation:**
- Upward project: https://devfolio.co/projects/upward-84d4
- Backer project: https://github.com/markcarey/backer

This pattern enables subscription-based access control tied to active streams.
