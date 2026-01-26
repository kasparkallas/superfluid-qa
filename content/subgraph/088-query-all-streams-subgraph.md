---
id: "1118477381926146049"
title: "Query all streams with details - use subgraph"
date: 2023-06-14
category: subgraph
tags: [subgraph, query, streams, flowRate, receiver, SDK]
asker: genericfancyname
answered_by: Vijay
is_team_answer: false
resolved: true
---

## Question

Hey is there a get function to get all streams initiated with their details in the SDK? I don't see one in the documentation.

Basically want something like `[{flowRate: 1, receiverAddress: 123}, {flowRate: 1, receiverAddress: 234}...]`

Yea I meant query.

## Answer

**Answered by: Vijay**

Yep check here https://docs.superfluid.finance/superfluid/developers/batch-calls/batch-calls

Or do you mean query?

Would you prefer to not use the subgraph? It's incredibly easy there.

## Follow-up

**To query all streams with details, use the Subgraph:**

```graphql
query GetAccountStreams {
  streams(where: { sender: "0xYourAddress", currentFlowRate_gt: "0" }) {
    currentFlowRate
    receiver {
      id
    }
    sender {
      id
    }
    token {
      symbol
    }
    streamedUntilUpdatedAt
    updatedAtTimestamp
  }
}
```

**Subgraph is the recommended approach for:**
- Querying multiple streams
- Getting historical data
- Filtering and sorting
- Paginating results

**SDK is better for:**
- Single stream queries (`getFlow`)
- Creating/updating/deleting streams
- Real-time on-chain data

For the use case of listing all streams with details, **subgraph is the right tool** - it's designed exactly for this type of query.

Subgraph endpoint: https://docs.superfluid.finance/superfluid/developers/subgraph
