---
id: "1067322261444493352"
title: "CFA frontend example error - fixed in SDK v0.5"
date: 2023-01-24
category: sdk
tags: [SDK, frontend, Next.js, version, error, docs]
asker: AayushCodes
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

I was running the CFA frontend example given here: https://docs.superfluid.finance/superfluid/developers/constant-flow-agreement-cfa/money-streaming-1

I deployed the code locally as well as in the sandbox and an issue seems to pop up. However, the flow is still being created. I am using Next.js.

The same error comes up on the Superfluid docs as well.

Received the error both in local environment and the docs.

## Answer

**Answered by: Sam F**

Hey @AayushCodes - we're currently troubleshooting this, but almost all docs examples have been redeployed with v0.5 of the SDK. You should no longer be receiving this issue (still finishing new deployments for ACL front end examples and batch call front end examples though).

We have also removed all examples that do not use metamask as a provider on the front end.

**Update:** Was able to get this fixed with all versioning up to date. All front end examples should be ready for you to try or use in your own apps.

## Follow-up

The issue was a versioning problem with the SDK examples. After upgrading all examples to SDK v0.5, the error was resolved. The questioner confirmed it works now.
