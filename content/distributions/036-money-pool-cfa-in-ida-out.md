---
id: "1073908822164389899"
title: "Fill money pool with streams and distribute equally"
date: 2023-02-11
category: distributions
tags: [IDA, CFA, money-pool, distribute, stream-in]
asker: namngrg
answered_by: Fran | Superfluid
is_team_answer: true
resolved: true
---

## Question

Is it possible to fill a money pool with incoming x number of streams and equally divide to y number of streams at the same time using Superfluid?

## Answer

**Answered by: Fran | Superfluid**

It depends on exactly what you mean, but yes.

An address (be it an EOA or Contract) can have any number of open streams at a time.

The tricky part is the "equally divide" part. If every time your contract receives a new stream, it has to update all the outgoing ones, then you have a problem!

For this, using a stream in (CFA) and distribute out (IDA) system is probably a better idea.

**Sam F** added: I'll DM you some resources on this.

## Follow-up

The recommended pattern is "stream in, distribute out" - use CFA (Constant Flow Agreement) for incoming streams to the pool, and IDA (Instant Distribution Agreement) for distributing funds to multiple recipients. This avoids the need to update all outgoing streams every time a new incoming stream is added.
