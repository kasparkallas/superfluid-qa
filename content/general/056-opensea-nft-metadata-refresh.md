---
id: "1089928396135485511"
title: "Stream NFT metadata updates when flow rate changes"
date: 2023-03-27
category: general
tags: [NFT, metadata, OpenSea, stream, refresh]
asker: markcarey
answered_by: markcarey
is_team_answer: false
resolved: true
---

## Question

Quick question: when I start receiving a stream, a new "Superfluid Stream - streaming X COIN per month" NFT is minted. When the stream stops, the NFT gets burned. But when the stream gets *updated* -- say to Y COIN per month -- the NFT seems to stay the same as "X per month" ... at least that is what I am seeing on Goerli. I would expect the NFT to automatically update as well. Am I missing something?

## Answer

**Self-answered by: markcarey**

Never mind, I just had to "refresh metadata" on OpenSea. I love that about OpenSea. 😐

## Follow-up

Stream NFT metadata does update when the flow rate changes, but OpenSea caches the metadata. Users need to manually click "refresh metadata" on OpenSea to see the updated flow rate reflected in the NFT.
