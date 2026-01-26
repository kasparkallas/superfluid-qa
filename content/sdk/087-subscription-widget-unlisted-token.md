---
id: "1118237600025690252"
title: "Subscription widget with unlisted SuperToken - needs token list"
date: 2023-06-13
category: sdk
tags: [subscription-widget, checkout, token-list, unlisted-token, validation]
asker: markcarey
answered_by: Kaspar | Superfluid
is_team_answer: true
resolved: true
---

## Question

Not sure if this is the place to provide feedback on the subscriptions widget, but I tried using an (unlisted) SuperToken on Goerli and while there were no errors in the JS console, the "token" dropdown was just empty, with no means to choose a token.

Example (note IPFS hash for JSON in the URL): https://checkout.superfluid.finance/QmQASSDLa2YaUXW...

## Answer

**Answered by: Vijay**

Thanks @markcarey, it is! I've been meaning to reach out separately to get some feedback from you. Will share with the team.

**Answered by: Kaspar | Superfluid**

In short, the token needs to be in the Token List passed to the widget. Thanks for the feedback! We can add some additional validation here for better DevX.

## Follow-up

**Using unlisted SuperTokens with subscription widget:**

The widget requires tokens to be in the **Token List** configuration. For unlisted/custom tokens:

**Solution 1: Add to token list in config**
```javascript
{
  tokenList: [
    {
      address: "0xYourCustomToken",
      symbol: "CUSTOM",
      name: "Custom Token",
      // ... other token metadata
    }
  ]
}
```

**Solution 2: Wait for validation improvements**
- Team acknowledged the need for better error messages
- Future versions will provide clearer feedback when token is missing

**Current limitation:**
- Empty dropdown with no error = token not in list
- Silent failure is not ideal for DevX

The checkout widget is primarily designed for listed tokens. For custom tokens, you must explicitly provide the token metadata in the configuration.
