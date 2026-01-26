---
id: "1100739587757838367"
title: "Downgrading with active stream requires subtracting buffer amount"
date: 2023-04-26
category: super-tokens
tags: [downgrade, active-stream, buffer, deposit, balance]
asker: maadhavsharma
answered_by: maadhavsharma
is_team_answer: false
resolved: true
---

## Question

When downgrading tokens, i.e. converting USDCx to USDC, I am getting an error when I put the exact balance of the super token, but when I subtract 1 * (10 ** 18) and then send it to the downgrade function, it works.

Why is this happening? A point to note is that **the stream is live**, does that cause any issues or what could be the cause for this issue?

## Answer

**Implicit answer from the question:**

When an outgoing stream is active, a portion of the balance is locked as a buffer/deposit. This buffer ensures the stream can continue flowing and protects against liquidation.

Therefore, you cannot downgrade the full balance because:
1. The visible balance includes the buffer amount
2. The buffer must remain locked while the stream is active
3. You can only downgrade the available balance minus the buffer

## Follow-up

When downgrading SuperTokens **with an active outgoing stream**:
- Cannot downgrade full balance
- Must account for the **buffer/deposit** that's locked
- The locked amount is approximately 4 hours of streaming on mainnet, 1 hour on testnets
- Calculate available balance: `realBalance - bufferAmount`

To downgrade all available tokens:
1. Close all outgoing streams first, OR
2. Calculate and subtract the buffer amount from your downgrade call

The buffer is returned when the stream is closed.
