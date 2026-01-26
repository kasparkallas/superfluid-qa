---
id: "1065211795444355103"
title: "Query index created by EOA and its subscribers"
date: 2023-01-18
category: subgraph
tags: [subgraph, IDA, index, subscribers, GraphQL]
asker: Sarvagna
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

Hello, which subgraph query to run in order to get index created by specific EOA and who all are the subscribers for that same index?

## Answer

**Answered by: Sam F**

Try something like:

```graphql
query MyQuery {
  indexes(where: {publisher_: {id: "MYADDRESS"}}) {
    publisher {
      id
    }
    subscriptions {
      subscriber {
        id
      }
    }
  }
}
```

We also have a visual interface you can play with here: https://console.superfluid.finance/subgraph
