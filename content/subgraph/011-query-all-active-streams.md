---
id: "1062784912589062256"
title: "Query all stream data on-chain for all accounts"
date: 2023-01-11
category: subgraph
tags: [subgraph, streams, query, GraphQL, pagination]
asker: waynebruce
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

Is it possible to query stream data (rate, token, receiver etc) on-chain, for all streams? Something like getting a streamLength, iterating through each index to get a stream ID, and then querying the stream ID for info?

## Answer

**Answered by: Sam F**

You mean like, amongst all accounts with streams open on a given chain?

Something like this could get you there, but you'll need to paginate the responses:

```graphql
query MyQuery {
  streams(where: {currentFlowRate_gt: "0"}) {
    currentFlowRate
    sender {
      id
    }
    receiver {
      id
    }
  }
}
```

I workshopped this here: https://console.superfluid.finance/subgraph
