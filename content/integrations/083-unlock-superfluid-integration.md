---
id: "1115572135147098162"
title: "Unlock Protocol integration with Superfluid streams"
date: 2023-06-06
category: integrations
tags: [Unlock, NFT, subscription, redirect-contract, key-NFT]
asker: marv9158
answered_by: Fran | Superfluid
is_team_answer: true
resolved: true
---

## Question

Hi. I was wondering if there are any updates on integration between SF and Unlock. Thanks!

I actually don't have anything particular in mind right now. I am just exploring the design space of combining payments with NFTs and thought the integration between SF and Unlock is interesting. I was wondering if there is any documentation for the integration because I am not able to find any.

Would the `key` NFT be tradable with the config you mentioned?

## Answer

**Answered by: Victoria**

That's an interesting one! We did an integration with Unlock last year but not sure how many got to use it.

**Answered by: Fran | Superfluid**

Hey Marv! What are you trying to achieve with such an integration? Our subscriptions checkout can be coupled with many different functionalities so might have what you need.

I see! There are no docs AFAIK, but essentially this was the configuration:

1. Admin would deploy an Unlock `lock` contract, as well as a Superfluid `redirect` contract
2. Subscribers would stream money to the `redirect` contract, which would call a function on the `lock` to issue a `key` NFT to the subscriber
3. If the subscriber closed the stream, the `redirect` contract would call a function on `lock` to revoke the `key` NFT

To be honest, there are simpler ways of achieving this that don't require the use of Unlock or so many contracts being deployed. For example, a hackathon project by @rashtrakoff allowed for the creation of specific NFTs for each subscriber through the deployment of a much simpler contract!

Hey @marv no, I don't think so [no plans for docs]. It's been a while now and hasn't seen much adoption. Right now we're more focused on our own subscription checkout, have you seen it? http://checkout-builder.superfluid.finance

**Answered by: Vijay**

Example project: https://github.com/rashtrakoff/Upward

**Answered by: markcarey**

Here is an example similar to Fran's description: https://github.com/markcarey/backer -- Backer issues Unlock NFTs based on incoming streams, and expires them when stream stops, as well as sending return streams of a different token. Hope this helps.

## Follow-up

**Unlock + Superfluid integration pattern:**
- **Lock contract** (Unlock): Manages NFT keys
- **Redirect contract** (Superfluid Super App): Receives streams, triggers key issuance/revocation
- **Flow**: Stream starts → Key NFT minted → Stream stops → Key NFT burned

**Simpler alternatives:**
- Use Superfluid's subscription checkout widget
- Custom Super App that mints NFTs directly (no Unlock needed)
- See examples: Upward by rashtrakoff, Backer by markcarey

The integration hasn't seen wide adoption. The team now focuses on the native subscription checkout solution.
