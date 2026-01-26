---
id: "1076541983805423826"
title: "SuperApp registration key expires after 90 days"
date: 2023-02-18
category: super-apps
tags: [registration, key, expiration, polygon, governance]
asker: mikeg1126
answered_by: Didi | Superfluid
is_team_answer: true
resolved: true
---

## Question

Is there an expiration on the registration key I have for Polygon deploys? I'm having some trouble getting deploys to my Polygon fork to work, it errors on `host.registerAppWithKey` and I'm logging the key is correct. I reread the issue on GitHub and it said the key works for 6 months, but 2/15 was the three month mark and since then I haven't been able to run sims.

## Answer

**Answered by: Didi | Superfluid**

Hi Mike, the 6 months were a misinformation, the default is actually 3 months (more precisely: 90 days) - the key was indeed expired.

New gov action pending, see https://github.com/superfluid-finance/protocol-monorepo/issues/1269#issuecomment-1436089887

**mikeg1126 responded:** Thanks! Good to know, thank you for the keys to start the 🚀

## Follow-up

SuperApp registration keys expire after 90 days (not 6 months as previously stated). When keys expire, a new governance action is needed to issue fresh keys.
