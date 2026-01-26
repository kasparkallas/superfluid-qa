---
id: "1069173441971884103"
title: "SDK-Redux questions: userData filtering and useRealtimeBalanceQuery"
date: 2023-01-29
category: sdk
tags: [sdk-redux, userData, subgraph, useRealtimeBalanceQuery, filtering]
asker: docker01
answered_by: Sam F
is_team_answer: false
resolved: false
---

## Question

I am trying out `sdk-redux` and have a few questions:

1. Is it possible to filter SF subgraph for flows by `userData`? I am thinking of distinguishing user generated flows independently and user generated flows via my app. I am thinking of adding a "tag" to the flows every time a user creates a flow via my app. This tag will be set via the `userData` param. So something like `userData="uniqueTag"`. I would then read the subgraph and only take flows related to my app, distinguished using the tag. Is this possible? I have checked `Stream_Filter` type of `sdk-redux` and have not found any filter related to `userData`.

2. I am having issue with `useRealtimeBalanceQuery`:
```javascript
const realtimeBalanceQuery = rpcApi.useRealtimeBalanceQuery({
  chainId: chainId,
  tokenAddress: tokenAddress,
  accountAddress: accountAddress,
});
```
Error: `TypeError: _redux_store__WEBPACK_IMPORTED_MODULE_1__.rpcApi.useRealtimeBalanceQuery is not a function`

Package versions:
```
"@superfluid-finance/sdk-core": "^0.6.1",
"@superfluid-finance/sdk-redux": "^0.3.0",
```

3. Is there a `sdk-redux` docs I can read?

4. What are the "up-to-date" hooks I should use:
   - a) I want to get realtime balance of an address (snapshot vs updates on the fly as flows increase/decrease)
   - b) get a list of active streams relating to an address

## Answer

**Answered by: Sam F**

Good questions here.

1) No it is not, but I think that there might be another way of handling this (likely using a super app + your own event in the afterAgreementCreated callback, but I can explain this further). Why do you want this data? I.e. how will it be used in your application?

2) Will check on this for you - do you also have graphql installed?

3) The sdk redux is still relatively early in its lifecycle, and we've really only used it in our own tooling, etc so far. @Kaspar | Superfluid will be delighted to hear you're building with it, and we plan to ship official docs for it soon.

**Follow-up answers:**

- Reference docs are now available: https://refs.superfluid.finance/sdk-redux@0.4.0/
- Try using sdk-redux version 0.4.0 instead of 0.3.0
- For flowing balances: check out AccountTokenBalance and FlowingBalance in the developer console repo: https://github.com/superfluid-finance/superfluid-console/blob/10fafb8b9cf54f196295ebb85c195bb08fb89c2c/src/components/AccountTokenBalance.tsx
- Note that the flowing balance is really just an animation + periodic `useRealTimeBalanceQuery` calls
- For listing streams: check AccountStreams component: https://github.com/superfluid-finance/superfluid-console/blob/master/src/components/AccountStreams.tsx

## Follow-up

**docker01** reported: After upgrading to sdk-redux 0.4.0, still getting the same error about `useRealtimeBalanceQuery` not existing. Using `useAccountTokenSnapshotsQuery` instead as a workaround, but not sure if it's sufficient to replace `useRealtimeBalanceQuery`.

The issue remains partially unresolved regarding the userData filtering (not supported in subgraph) and the `useRealtimeBalanceQuery` hook.
