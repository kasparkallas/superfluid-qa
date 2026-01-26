---
id: "1084847838095216721"
title: "IDA distribution costs same gas regardless of recipient count"
date: 2023-03-13
category: distributions
tags: [IDA, gas, distribution, recipients, units]
asker: navilla.eth
answered_by: Fran | Superfluid
is_team_answer: true
resolved: true
---

## Question

How can IDA distributions cost the same gas for 10 accounts vs 100 accounts? Isn't an IDA similar to an airdrop, or in other words just a function for batch transferring? Then it would be impossible that an IDA to 10 accounts costs the same gas-wise as to 100 accounts. How do you eliminate the minimum cost of transferring tokens on whatever blockchain you are running your IDA on?

So then a transfer only occurs when the subscribers of the IDA go to withdraw their amount of tokens right?

## Answer

**Answered by: Fran | Superfluid**

Hehehe that's the magic of IDAs 🙂

Similar to how streams move money every second without making a transaction every second, IDA distributions can send money to any number of recipients, because there isn't an actual transfer to each recipient!

No ser, the money is immediately in your wallet 🙂

Please try using http://ricochet.exchange and experience it directly. Once you open a stream to one of their markets (for example USDCx => ETHx), you'll immediately receive "units" in an IDA. Then once that distribution happens... money will be in your wallet!

**Additional context:**

The distribution costs the same amount regardless of the number of recipients. That's the magic of it 🙂

FWIW, the cost of IDAs (and any other Superfluid related transaction) is highly dependent on the state of a user's balance. For example, if you already have a stream open, the next one will be cheaper gas-wise.

## Follow-up

IDA distributions use the same real-time accounting mechanism as streams. When a distribution occurs, the protocol updates internal accounting that allows each subscriber to calculate their balance dynamically. The tokens appear immediately in recipients' wallets without individual transfer transactions, making it gas-efficient regardless of recipient count.
