---
id: "1098222306230272020"
title: "Flow rate calculation - dashboard uses 365/12 days for month"
date: 2023-04-19
category: sdk
tags: [flowRate, calculation, month, dashboard, per-second]
asker: maadhavsharma
answered_by: Fran | Superfluid
is_team_answer: true
resolved: true
---

## Question

So I currently starting a stream of 10 fUSDCx, in order to calculate the flowrate is the below formula accurate?

```javascript
Math.floor(ethers.utils.parseUnits("10", 18) / (86400 * 30))
```

Cause in my SF dashboard I see that a stream did start but for `10.14` fUSDCx per month.

Is this something intentional or is there something wrong with my calculation?

So since the sender anyway only has 10 USDCx, only 10 would be sent right? The extra 0.14 is only being shown due to different formula at the client side?

## Answer

**Answered by: Fran | Superfluid**

I believe the dashboard is now using a different formula for "months", which is **(365/12, or 30.41 days)**.

Your calculation isn't however wrong, and the only number that matters is what is transferred per second!

Yeah you definitely won't be able to send more than the user has in their wallet!

**Answered by: Vijay**

Superfluid streams flow by the second and they are perpetual until cancelled (or liquidated), so they'll always stop no matter what when the user runs out of funds. Any "by the month" number is just indicative.

## Follow-up

**Understanding "per month" displays:**
- Your calculation using 30 days: `amount / (86400 * 30)` ✓ Valid
- Dashboard calculation using 30.41 days: `amount / (86400 * 365/12)` ✓ Also valid

Both are correct - they just use different definitions of "month":
- **30 days**: Simpler, consistent
- **30.41 days (365/12)**: More accurate average month

The actual flow rate (per second) is what matters on-chain. The "per month" display is just for human readability. Streams will always stop when balance reaches zero, regardless of how we label the rate.
