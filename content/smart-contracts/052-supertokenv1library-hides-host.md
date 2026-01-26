---
id: "1085606313561694340"
title: "SuperTokenV1Library hides host - no need to declare"
date: 2023-03-15
category: smart-contracts
tags: [SuperTokenV1Library, host, deploy-script, Framework]
asker: billyjitsu
answered_by: Sunny Jaycer
is_team_answer: false
resolved: true
---

## Question

Hey all quick question. For the IDA example: https://github.com/superfluid-finance/super-examples/blob/main/projects/instant-distribution-intro/contracts/TokenSpreader.sol

In the constructor I don't see a host declaration but in the deploy script there is: https://github.com/superfluid-finance/super-examples/blob/main/projects/instant-distribution-intro/deploy/deploy.js

Where the host is passed in as a parameter.

Cool.. so follow the same example then yes? for deployment.

## Answer

**Answered by: Sunny Jaycer**

The SuperTokenV1Library hides the host inside the library so no need to declare the host in Solidity there (pretty great, right?)

That deploy script you're looking at is Javascript and passing in the host is required to initialize the framework. Just a bit of a dichotomy.

Yep! I also put a written tutorial in the readme of that example directory which may help.

## Follow-up

When using SuperTokenV1Library in Solidity contracts, you don't need to declare or pass the host contract - the library handles it internally. However, in JavaScript deployment scripts, you still need to pass the host when initializing the Framework.
