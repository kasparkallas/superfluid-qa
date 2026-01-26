---
id: "1062892144936890368"
title: "Deploying Superfluid on Polygon zkEVM testnet - ERC1820 issue"
date: 2023-01-12
category: networks
tags: [Polygon-zkEVM, deployment, ERC1820, Hardhat, Remix]
asker: aeroxander
answered_by: Fran | Superfluid
is_team_answer: true
resolved: false
---

## Question

I am trying to deploy Superfluid on Polygon zkEVM testnet.

I'm getting an invalid chain error when deploying the ERC1820. First it says not enough gas, so I bridged to the zkEVM, and then it says invalid chain, but it detected that I had enough gas on the zkEVM chain so not sure what's going wrong.

I'm using:
```javascript
const { deployTestFramework } = require("@superfluid-finance/ethereum-contracts/dev-scripts/deploy-test-framework");
```

Later discovered: You can't use Hardhat yet for the Polygon zkEVM, it should work once it's supported though as it's EVM equivalent unlike zkSync. Remix should work so I can try it hard mode unless you discourage that.

## Answer

**Answered by: Fran | Superfluid**

ERC1820 deployment is very specific and needs a weird kind of deployment. Not sure if zkSync supports the deployment method. Read a bit about it here:
https://dev.to/erhant/a-quick-look-at-erc777-erc1820-513j

**Sam F** asked: If they don't support Hardhat, how are people developing contracts there? Have they built a lightweight dev environment/framework of their own?

**Follow-up from aeroxander:** You have to use Remix for now, just asked both Hardhat and Polygon when there will be support.

## Follow-up

The questioner confirmed they would ask the Polygon zkEVM team about Hardhat support. The issue appears to be related to ERC1820's special deployment requirements which may not be compatible with zkEVM yet.
