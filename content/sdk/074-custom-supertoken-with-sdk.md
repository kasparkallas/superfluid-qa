---
id: "1100796652522057778"
title: "Using SDK with custom super tokens via loadSuperToken"
date: 2023-04-26
category: sdk
tags: [custom-super-token, loadSuperToken, SDK, address]
asker: ankitkumar1191
answered_by: Sunny Jaycer
is_team_answer: false
resolved: true
---

## Question

Can I use a Superfluid SDK for custom super token streaming?

## Answer

**Answered by: Sunny Jaycer**

Yep, you can use `loadSuperToken` and pass in the custom super token address: https://refs.superfluid.finance/sdk-redux@0.4.0/classes/_sdkCore.Framework.html#loadSuperToken

## Follow-up

The SDK supports custom super tokens. Instead of loading by symbol (e.g., "DAIx"), load by address:

```javascript
const customToken = await sf.loadSuperToken("0xYourCustomTokenAddress");
```

Once loaded, all SDK methods work the same as with standard super tokens.
