---
id: "1122872372651888640"
title: "Token added to list but not showing in hosted widget - needs version bump"
date: 2023-06-26
category: sdk
tags: [widget, token-list, deployment, version, hosted]
asker: markcarey
answered_by: Vijay
is_team_answer: false
resolved: true
---

## Question

@Kaspar | Superfluid This token was added to the token list last week, but it doesn't seem to be showing up in the hosted widget yet? Perhaps it needs to be redeployed/updated to start using the updated TokenList? 😉

https://github.com/superfluid-finance/assets/issues/174

Just following up on this. Apologies for being persistent, but the June Wave Pool timer is ticking down and I have almost run out of time.... ⏲️ 🌊 🏄‍♂️ 😀

Just checked, but still not seeing it. I see it on the app/dashboard, but not the widget...

## Answer

**Answered by: Vijay**

Thanks for all these! Looking into them.

Re: tokenlist, I think we might not address this in the short term since the point in the tokenlist is to ensure there's a quality bar for stuff we're hosting → we want to avoid use of malicious tokens etc using our URL.

Forking it isn't the only option though - getting listed is supposed to be painless! Just file an issue in our assets repo and we can add you quite easily: https://github.com/superfluid-finance/assets

The form in our docs also works but for devs, better to use GH directly where we can respond to you!

Should be there now!

Ah you're right we need to bump the version in the widget too.

If you're building yourself you can just increment the tokenlist version.

## Follow-up

**Token list updates and hosted widget timing:**

**The process:**
1. Token added to assets repo ✓
2. Token shows in dashboard ✓ (automatic)
3. Widget needs manual version bump (delayed)

**Why the delay:**
- Dashboard pulls latest tokenlist automatically
- **Hosted widget** uses pinned tokenlist version
- Requires manual deployment to update

**Workarounds:**

**Option 1: Self-host widget**
```json
{
  "dependencies": {
    "@superfluid-finance/tokenlist": "^latest"
  }
}
```
Increment version in your package.json

**Option 2: Wait for team deployment**
- Usually happens within days
- Can request priority for time-sensitive needs

**Option 3: Specify custom tokenList**
```javascript
// In widget config
{
  tokenList: yourCustomTokenListArray
}
```

**To get token listed:**
1. File issue: https://github.com/superfluid-finance/assets/issues
2. Provide token details
3. Team reviews and adds (usually quick)
4. Dashboard updates automatically
5. Widget updates on next deployment

For Wave Pool or hackathon deadlines, mention urgency in the GitHub issue!
