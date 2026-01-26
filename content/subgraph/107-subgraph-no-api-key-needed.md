---
id: "1131443836577665076"
title: "No API key needed for Superfluid subgraph queries"
date: 2023-07-20
category: subgraph
tags: [subgraph, API-key, authentication, GraphQL]
asker: sauravrao637
answered_by: vijay.eth
is_team_answer: false
resolved: true
---

## Question

Do I need any api key to listen to superfluid's flow events on graphql?

## Answer

**Answered by: Vijay**

Nope!

## Follow-up

**Superfluid Subgraph access:**

**No authentication required:**
- ✓ Free to use
- ✓ No API key needed
- ✓ No rate limits for reasonable usage
- ✓ Public GraphQL endpoints

**Accessing the subgraph:**

```javascript
import { ApolloClient, InMemoryCache, gql } from '@apollo/client';

// Polygon mainnet example
const client = new ApolloClient({
  uri: 'https://subgraph-endpoints.superfluid.dev/polygon-mainnet',
  cache: new InMemoryCache()
});

// Query flows - no API key needed
const FLOWS_QUERY = gql`
  query GetFlows($receiver: String!) {
    streams(
      where: { receiver: $receiver, currentFlowRate_gt: "0" }
      first: 100
    ) {
      id
      sender
      receiver
      currentFlowRate
      token {
        symbol
      }
    }
  }
`;

const { data } = await client.query({
  query: FLOWS_QUERY,
  variables: { receiver: '0x...' }
});
```

**Subgraph endpoints (all free):**

Find all endpoints at:
https://docs.superfluid.finance/superfluid/developers/subgraph

**Common networks:**
- Polygon: `polygon-mainnet`
- Ethereum: `eth-mainnet`
- Optimism: `optimism-mainnet`
- Arbitrum: `arbitrum-one`
- Avalanche: `avalanche-c`
- BSC: `bsc-mainnet`
- Gnosis: `xdai-mainnet`
- Celo: `celo-mainnet`

**Listening to flow events:**

Use subscriptions (WebSocket):
```javascript
import { ApolloClient, InMemoryCache, split, HttpLink } from '@apollo/client';
import { GraphQLWsLink } from '@apollo/client/link/subscriptions';
import { createClient } from 'graphql-ws';
import { getMainDefinition } from '@apollo/client/utilities';

const httpLink = new HttpLink({
  uri: 'https://subgraph-endpoints.superfluid.dev/polygon-mainnet'
});

const wsLink = new GraphQLWsLink(createClient({
  url: 'wss://subgraph-endpoints.superfluid.dev/polygon-mainnet'
}));

// No API key needed for either HTTP or WebSocket
```

The Superfluid subgraph is completely free and open to use!
