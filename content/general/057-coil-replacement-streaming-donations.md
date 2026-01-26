---
id: "1089941519911354438"
title: "Replace Coil streaming payments with Superfluid"
date: 2023-03-27
category: general
tags: [Coil, Interledger, donations, streaming, media]
asker: malynax
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

I'm looking at ways to replace the recently defunct Coil streaming payments system (using Interledger) on our media website comments https://github.com/openDemocracy-org/gfw-comment-incentives

Superfluid seems a viable alternative.

The flow would be:
1) Reader with cryptowallet visits site
2) They are asked to donate crypto in the most frictionless way
3) They accept and funds then stream to a pool managed by the media organisation
4) The media organisation streams out to individual comment authors based on the popularity of their comments over time

## Answer

**Answered by: Sam F**

Hey - this is extremely achievable and it would only require a few lines of our SDK to get the core functionality set up.

There might be some nuances though in how you'd want to display the stream itself & with the UX workflow which we can help. Would it make sense for us to discuss on a short call this week?

Sounds good - let me know if there's a day this week or early next that works for you!

On the docs, I'd check out:
a) This page with front end examples: https://docs.superfluid.finance/superfluid/developers/constant-flow-agreement-cfa/money-streaming-1

b) I know you aren't *explicitly* looking to enable subscriptions, but this guide to integrating subscriptions might be helpful: [link in thread]

## Follow-up

Superfluid can effectively replace Coil/Interledger for streaming payments to content creators. The use case of pooling donations and distributing based on engagement is achievable with a few lines of SDK code.
