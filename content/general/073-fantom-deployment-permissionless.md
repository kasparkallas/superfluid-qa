---
id: "1096835022016741486"
title: "Superfluid permissionless deployment to new chains like Fantom"
date: 2023-04-15
category: general
tags: [deployment, Fantom, permissionless, governance, new-chains]
asker: enjoyweaver
answered_by: Vijay
is_team_answer: false
resolved: true
---

## Question

Is it possible to deploy a supertoken on Fantom with a CFA stream?

Can you elaborate on the permissionless more? Does this mean if I'm building a project on Fantom that I could deploy my own Superfluid instance in order to interact with my supertoken that is gonna be deployed on Fantom, or just the individual supertoken on Fantom except it can't stream?

That all makes sense, thank you. So you don't have any plans of deploying to Fantom as of now right? What would convince y'all to add Fantom?

That's unfortunate, I'm on 5 different projects building on Fantom and I'm trying to integrate Superfluid on all of them.

## Answer

**Answered by: Vijay**

Superfluid protocol isn't currently available on Fantom, and though it's permissionless to deploy, we usually ask people to make a case to the community at large how we can get Superfluid adoption there 🙏

The whole Superfluid protocol can be permissionlessly deployed. Super tokens can't be used in isolation as they rely on the core protocol contracts.

However it's recommended to delegate governance to the core Superfluid team who can help with critical configuration setting and permissions as well as aligning all network implementations in case of upgrades.

None at the moment [no plans for Fantom], usually we'd look for signs of longer-term developer interest (for using Superfluid on that network) and also long term use cases with some commitments to integrate or build on Superfluid from projects already deployed on that network.

Well that's the first time anyone's genuinely asked us to deploy there, so we can start looking into it! Please tell us more about the projects you're trying to integrate?

## Follow-up

**Superfluid deployment is permissionless:**
- Anyone can deploy the full protocol to new chains
- SuperTokens require the core protocol contracts
- Recommended to delegate governance to Superfluid team for:
  - Critical configuration settings
  - Permission management
  - Coordinated upgrades across networks

**For new chain deployments, the team looks for:**
1. Multiple developers/projects showing interest
2. Long-term use case commitments
3. Projects already deployed on that chain planning to integrate

The protocol being permissionless means you CAN deploy it yourself, but coordinating with the team ensures proper maintenance and alignment with the ecosystem.
