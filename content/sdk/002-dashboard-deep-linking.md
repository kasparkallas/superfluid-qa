---
id: "1060171171565424670"
title: "Dashboard deep linking for donations"
date: 2023-01-04
category: sdk
tags: [dashboard, deep-linking, donations, UI, integration]
asker: MidnightLightning
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

Is there a method to "deep link" to the Superfluid dashboard, directly to a view to start a stream to a specific address? The idea is for any project to have a "click here to support us" button that when clicked auto-populates the project's wallet address into the create stream form.

Or simple UI widgets for displaying an address's current incoming streams, and a "Click here to donate" button that generates a transaction to sign directly? These would allow creating a donation page with information like "our goal is X/month, and currently pledged is Y/month".

The key additional thing that would be great to have is an easy/public way to query what the incoming flow-rate is for a given address. The goal is to have a contribution page that could say "our goal is to receive $X/month, and currently we're at $Y/month" that self-updates as additional streams get created.

## Answer

**Answered by: Sam F**

Yes, this is possible! The guide here will get you pretty close to what you're looking for. There's an example of a pre-filled 'start stream' link: https://docs.superfluid.finance/superfluid/resources/integration-guides/constructing-links-to-the-superfluid-dashboard#how-do-i-create-a-prefilled-superfluid-dashboard-send-stream-link

For querying incoming flow-rate, you could combine an animation with simple SDK Core calls (look for `getFlow`).

**Example components:**

This component has an example of a flowing balance:
https://github.com/superfluid-finance/protocol-monorepo/blob/dev/packages/sdk-redux-examples/sdk-redux-react-typecript/src/FlowingBalance.tsx

Another example:
https://github.com/saflamini/superfluidDashboard/blob/main/src/DisplayBalance.js

**Sunny Jaycer** also shared a project from the Wave Pool that accomplishes similar functionality for GitHub sponsoring:
https://twitter.com/zhyd007/status/1588094921507946496

## Follow-up

MidnightLightning confirmed they will use this to augment https://mooncat.community/contribute to make it easier for visitors to make donations.
