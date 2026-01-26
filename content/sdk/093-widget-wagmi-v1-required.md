---
id: "1122677378410365018"
title: "Widget requires wagmi v1 - bigint serialization issues with v0"
date: 2023-06-26
category: sdk
tags: [widget, wagmi, version, bigint, serialization, migration]
asker: imthatcarlos
answered_by: Kaspar | Superfluid
is_team_answer: true
resolved: true
---

## Question

Hello - I get this error when using the widget and clicking continue on step 2 (wrap). I'm assuming it's related to my version of wagmi (0.12.1) and the serialization of bigint (https://wagmi.sh/core/faq#bigint-serialization). Is there a way to fix this so we don't have to migrate to wagmi 1.0.0?

[Later] Hey @Kaspar | Superfluid that hack worked but I got another error on creating the stream. Hard to tell if it's related to gas limit or an actual revert. Notice my payment details object, nothing out of the ordinary there.

## Answer

**Answered by: Kaspar | Superfluid**

@Carlos Hi!

In general, the **wagmi v1 is a hard requirement** of the widget. Unfortunately it's hard to tell what issues could arise from the version incompatibility.

For the time being, to get past the error, it might help to change the serialization logic of the BigInt prototype to support `toJson` but I expect other issues after that.

Use at your own risk - we won't be able to provide support if you're not on wagmi v1.

**Answered by: Vijay**

It looks like something is messed up in the serialising since "maticmum" is not a supported network name. I think it will be harder to debug all the way to getting it to work than it would be to upgrade to wagmi v1.

**imthatcarlos:** Ah I was worried this was the case. Alright, I'll consider this upgrade later today. [Then] Going to give this a shot. Really trying to avoid this v1 migration 😅

## Follow-up

**Widget + wagmi version compatibility:**

**Hard requirement:**
- Widget **requires wagmi v1.x**
- wagmi v0.x is **not supported**
- Attempting to use v0 causes multiple issues:
  - BigInt serialization errors
  - Network name serialization issues
  - Unpredictable behavior

**Why it's required:**
- Widget built on wagmi v1 APIs
- Breaking changes between v0 and v1
- Internal dependencies on v1 features

**Migration path:**
```json
{
  "dependencies": {
    "wagmi": "^1.0.0",
    "@superfluid-finance/widget": "latest"
  }
}
```

**Attempted workarounds:**
- BigInt.prototype.toJSON hacks (unreliable)
- Custom serialization (causes other issues)
- **Not recommended** - will encounter more problems

**Bottom line:**
- Don't try to use widget with wagmi v0
- Upgrade to wagmi v1 for proper support
- The team cannot provide support for v0 configurations

Wagmi v1 migration is necessary for widget usage.
