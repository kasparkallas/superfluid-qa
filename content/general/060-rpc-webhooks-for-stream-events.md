---
id: "1092099574757335113"
title: "RPC provider webhooks for custom contract events"
date: 2023-04-02
category: general
tags: [webhooks, events, RPC, Alchemy, QuickNode, Moralis, Gelato]
asker: geoty
answered_by: donoso_eth
is_team_answer: false
resolved: true
---

## Question

Anyone can recommend a free/cheap RPC provider that currently supports webhooks on custom contract events (so I can do on SF flow start/end)? So far looked at:
- Alchemy (only in closed beta)
- QuickNode (only for Polygon Mainnet, not testnet)
- Moralis (too limited, 300 events on free plan)

Any others I'm missing?

## Answer

**Answered by: Fran | Superfluid**

I think you can use Web3 functions by Gelato for that. But @donoso_eth can confirm.

**Answered by: donoso_eth**

By now, the web3 functions are only triggered by 1 min intervals. Trigger by events is in our Roadmap as one of the priorities for Q2, I am pretty sure it will be soon released.

In the meantime, we have seen some users using the following workaround for this use case, schematically:

- Function reads from web3 functions storage the lastBlockRead
- Make a query to the contract for any new event since lastBlockRead
- If there are new Events, takes action, if not, does nothing
- Stores in web3 functions storage the newLastBlockRead

**geoty responded:** Thank you so much both! Will try that and glad to know I'm not the only one doing these workarounds.

## Follow-up

For monitoring Superfluid stream events:
- **Alchemy webhooks** - now available (update: moved out of closed beta)
- **Gelato Web3 Functions** - 1-minute interval polling with custom logic
- **Workaround pattern**: Poll for events since last block, store last processed block

Event-triggered Web3 functions were planned for Q2 release.
