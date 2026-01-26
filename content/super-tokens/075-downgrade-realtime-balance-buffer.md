---
id: "1100790767481540678"
title: "Downgrade with active stream - subtract buffer from realtimeBalanceOf"
date: 2023-04-26
category: super-tokens
tags: [downgrade, realtimeBalanceOf, buffer, active-stream, 3-minutes]
asker: maadhavsharma
answered_by: maadhavsharma
is_team_answer: false
resolved: true
---

## Question

(Continuation from previous discussion about downgrading with active streams)

So by default the SDK implementation doesn't subtract 3 minutes as it fetches the realtime balance. I manually subtracted 3 minutes in the `realtimeBalanceOf` function and the downgrade is working perfectly.

## Answer

**Self-answered by: maadhavsharma**

Here is what I did:

```javascript
const getUSDCxBalance = async (account) => {
    return await fUSDCx.realtimeBalanceOf({
      providerOrSigner: provider,
      account: account,
      timestamp: Math.floor(Date.now() / 1000) - 180 // subtract 3 minutes
    });
};
```

## Follow-up

When downgrading SuperTokens with an active outgoing stream:
- `realtimeBalanceOf` returns the current balance including funds that are locked as buffer
- **Solution**: Subtract a safety margin (e.g., 180 seconds = 3 minutes) from the timestamp when calculating balance
- This ensures you don't try to downgrade the locked buffer amount

**Better approach:**
```javascript
const timestamp = Math.floor(Date.now() / 1000) - 180; // 3 min safety margin
const balance = await token.realtimeBalanceOf({
  providerOrSigner: provider,
  account: account,
  timestamp: timestamp
});
```

This accounts for the buffer that must remain locked while streams are active.
