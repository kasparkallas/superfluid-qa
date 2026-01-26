---
id: "1065698678431547533"
title: "Finding listed/verified supertokens easier than console"
date: 2023-01-19
category: subgraph
tags: [console, supertokens, isListed, subgraph, token-query]
asker: omnifient
answered_by: Vijay
is_team_answer: false
resolved: true
---

## Question

Apart from the console, is there any other place where I can search for listed/verified supertokens?

I'm looking to add support for several tokens to my dApp, and would like to reuse existing supertokens, but finding them isn't that easy in the console. There's a lot of noise in the supertokens list - wouldn't mind having a better curated list of supertokens, or maybe just some additional info in the list like the underlying token.

Searching by the address works, but it's just a lot of repetitive work when I'm looking for tens of tokens.

## Answer

**Answered by: Vijay**

You want all that data just in the console table? The subgraph https://console.superfluid.finance/subgraph queries are pretty straightforward and also very scalable, the console is just a minimal UI on top of that.

Example query for listed tokens:

```graphql
query {
  tokens(where: {isListed: true}) {
    isListed
    name
    symbol
    id
    underlyingToken {
      name
      symbol
      underlyingAddress
    }
  }
}
```

**Sam F** added: You should be able to search by address or by symbol in the console and see them pop up. I can also help with supporting this on a custom front end of yours via subgraph queries if that's the direction you're trying to go.

## Follow-up

The subgraph query approach is the recommended solution for programmatically accessing curated lists of supertokens with their underlying token information.
