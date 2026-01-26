---
id: "1074009559246573578"
title: "Check if stream exists between sender and receiver with boolean"
date: 2023-02-11
category: sdk
tags: [getFlow, SDK, boolean, stream-existence, flowRate]
asker: sumithprabhu
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

How can we check if a stream of particular amount exists between the sender and receiver with a boolean value as a return type using your SDK?

## Answer

**Answered by: Sam F**

Hey yeah this is pretty straightforward.

You can use this `getFlow()` function in the SDK: https://docs.superfluid.finance/superfluid/developers/constant-flow-agreement-cfa/cfa-operations/read-methods/getflow

And if you want it to return a boolean, you'll need to create a wrapper function around this which returns true if the flowRate returned is > 0, and false if it's = 0.

## Follow-up

Use the `getFlow()` method from the SDK which returns flow information including flowRate. Create a wrapper function that checks if `flowRate > 0` to get a boolean result indicating whether a stream exists.
