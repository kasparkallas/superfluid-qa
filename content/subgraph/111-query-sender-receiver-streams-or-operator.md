---
id: "1135116218412568646"
title: "Query both sending and receiving streams - use OR operator in subgraph"
date: 2023-07-30
category: subgraph
tags: [subgraph, query, OR-operator, streams, sender, receiver]
asker: leostelon
answered_by: salmandev
is_team_answer: false
resolved: true
---

## Question

How can I retrieve both sending and receiving stream for an address using graphql?

This query throws error:
```graphql
query MyQuery {
  streams(
    where: {or: {sender: "0x4977f6e179901109b3075aedb9bfa08fd8d9ea8f", receiver: "0x4977F6e179901109B3075AeDb9BfA08fD8D9eA8F"}}
  ) {
    currentFlowRate
    token {
      symbol
      decimals
      name
      id
    }
    sender {
      id
    }
    receiver {
      id
    }
    createdAtTimestamp
  }
}
```

## Answer

**Answered by: salmandev**

If I understood correctly, you don't need two separate functions. Just using or operator within where query correctly would work. Here is an example:

```graphql
where: {
  or: [{ sender: account }, { receiver: account }]
}
```

You can find full example here: https://github.com/Salmandabbakuti/superfluid-devmode-dashboard/blob/1d8e3b890f1e4b1db1f6e1a5e8e2e7c8a9b0c1d2/src/queries.js

**Corrected query:**
```graphql
query MyQuery {
  streams(
    where: {
      or: [
        {sender: "0x4977f6e179901109b3075aedb9bfa08fd8d9ea8f"},
        {receiver: "0x4977F6e179901109B3075AeDb9BfA08fD8D9eA8F"}
      ]
    }
  ) {
    # ... fields
  }
}
```

## Follow-up

**Correct OR operator syntax in Superfluid subgraph:**

**Problem:** OR operator requires array syntax

**Wrong syntax:**
```graphql
# ❌ This fails - or expects array
where: {or: {sender: "0x...", receiver: "0x..."}}
```

**Correct syntax:**
```graphql
# ✓ This works - or takes array of conditions
where: {
  or: [
    {sender: "0x..."},
    {receiver: "0x..."}
  ]
}
```

**Complete query for user's flows:**

```graphql
query GetUserFlows($account: String!) {
  streams(
    where: {
      or: [
        { sender: $account },
        { receiver: $account }
      ]
      currentFlowRate_gt: "0"
    }
    orderBy: createdAtTimestamp
    orderDirection: desc
    first: 100
  ) {
    id
    sender {
      id
    }
    receiver {
      id
    }
    token {
      id
      symbol
      name
    }
    currentFlowRate
    streamedUntilUpdatedAt
    updatedAtTimestamp
    createdAtTimestamp
  }
}
```

**Using in JavaScript/TypeScript:**

```typescript
import { ApolloClient, InMemoryCache, gql } from '@apollo/client';

const client = new ApolloClient({
  uri: 'https://subgraph-endpoints.superfluid.dev/polygon-mainnet',
  cache: new InMemoryCache()
});

const GET_USER_FLOWS = gql`
  query GetUserFlows($account: String!) {
    streams(
      where: {
        or: [
          { sender: $account },
          { receiver: $account }
        ]
        currentFlowRate_gt: "0"
      }
    ) {
      id
      sender { id }
      receiver { id }
      token { symbol }
      currentFlowRate
    }
  }
`;

const { data } = await client.query({
  query: GET_USER_FLOWS,
  variables: {
    account: "0x4977f6e179901109b3075aedb9bfa08fd8d9ea8f".toLowerCase()
  }
});

// Separate into incoming and outgoing
const outgoingFlows = data.streams.filter(
  s => s.sender.id === account.toLowerCase()
);
const incomingFlows = data.streams.filter(
  s => s.receiver.id === account.toLowerCase()
);
```

**Multiple conditions with OR:**

```graphql
query ComplexQuery($account: String!, $token: String!) {
  streams(
    where: {
      and: [
        {
          or: [
            { sender: $account },
            { receiver: $account }
          ]
        },
        { token: $token },
        { currentFlowRate_gt: "0" }
      ]
    }
  ) {
    # fields
  }
}
```

**Common patterns:**

**Get all user activity:**
```graphql
or: [{ sender: $account }, { receiver: $account }]
```

**Get flows on specific chains:**
```graphql
or: [{ token: $token1 }, { token: $token2 }]
```

**Get flows above/below thresholds:**
```graphql
or: [
  { currentFlowRate_gt: $highThreshold },
  { currentFlowRate_lt: $lowThreshold }
]
```

**Reference implementation:**
https://github.com/Salmandabbakuti/superfluid-devmode-dashboard

The OR operator expects an array of condition objects, not a single object!
