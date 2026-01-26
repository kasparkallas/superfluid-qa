---
id: "1061992946607603792"
title: "Managing Superfluid flows through Gnosis Safe frontend"
date: 2023-01-09
category: sdk
tags: [Gnosis-Safe, frontend, transaction, calldata, CFAv1Library]
asker: just-another-human
answered_by: Sunny Jaycer
is_team_answer: false
resolved: false
---

## Question

What's the preferred way of creating/managing flows through a frontend application that uses Gnosis Safe? (i.e., an application where users manage their Safes)

Should I make the calls directly on the SuperTokens as mentioned in the docs at https://docs.superfluid.finance/superfluid/developers/constant-flow-agreement-cfa/cfav1-library, or is some other way more optimal?

When calling from a Safe, you are not executing the transaction, only proposing it, which means that the transaction itself gets stored until it has enough confirmations before being executed.

Not sure if I'm missing something but I think I'll have to construct the transaction myself to contain all the calldata in the default format, or are you saying I can do this with the SDK?

## Answer

**Answered by: Sunny Jaycer**

Hey! You're going to want to make use of our SDK.

https://docs.superfluid.finance/superfluid/developers/constant-flow-agreement-cfa/cfa-operations
https://docs.superfluid.finance/superfluid/developers/constant-flow-agreement-cfa/money-streaming-1

## Follow-up

The questioner clarified that with Gnosis Safe, transactions are only proposed (not executed), which requires constructing the transaction with all calldata. They questioned whether the SDK can handle this use case. (Thread appears to continue elsewhere - final resolution not shown)
