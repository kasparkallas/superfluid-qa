---
id: "1085767249278808095"
title: "How to approve IDA subscription on receiver end"
date: 2023-03-16
category: distributions
tags: [IDA, approveSubscription, claim, receiver, frontend]
asker: billyjitsu
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

Is there a front end example of:

```javascript
const approveSubscriptionOperation = await daix.approveSubscription({
  indexId: "0",
  publisher: spreader.address
});
```

Everything is making sense except how a user can approve the subscription on their own. It seems to go to the daix token but the token doesn't have the function. So where can a user go to approve a subscription?

## Answer

**Answered by: Sam F**

Distributions are actually both claimed/approved on the receiver end, not the publisher end.

Two functions allow for this: `claim()` and `approveSubscription()`

**If you want to claim distributions on a case by case basis**, then you'll want to use `claim()` which will claim all outstanding distributed tokens.

**If you want to claim all existing distributions AND auto-claim all future distributions**, then you'll want to use `approveSubscription()`. This will immediately transfer all currently distributed tokens to the receiver, and will also automatically transfer all future distributions to the receiver as they occur (without the receiver needing to call claim again).

## Follow-up

For IDA subscriptions:
- Use `claim()` to manually claim outstanding distributions one time
- Use `approveSubscription()` to claim all current distributions AND auto-approve future ones

Both functions are called by the receiver, not the publisher.
