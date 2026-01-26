---
id: "1090999957714112602"
title: "How to use new Superfluid subgraph endpoints"
date: 2023-03-30
category: subgraph
tags: [subgraph, endpoints, sdk-core, metadata, Optimism]
asker: 0xsero
answered_by: 0xdavinchee
is_team_answer: true
resolved: true
---

## Question

At the moment we're using legacy SF subgraph to get data:

Example:
```javascript
const superfluidSubgraphApi = createApi({
    keepUnusedDataFor: 60,
    reducerPath: 'superfluidSubgraph',
    baseQuery: fetchBaseQuery({
      baseUrl: 'https://api.thegraph.com/subgraphs/name/superfluid-finance'
    }),
    endpoints: (builder) => ({
        query...
    })
});
```

But this doesn't work for Optimism.

**Question:** How do we update to use the new SF subgraph, is it a package we install or is there an HTTP endpoint I can hit with the queries?

## Answer

**Answered by: Vincent | Superfluid (0xdavinchee)**

You can use the SDK Core to execute queries, but if you want more fine grained control over the queries you are executing you can check out our metadata repo: https://github.com/superfluid-finance/metadata for the endpoints and use your own method of crafting the queries and posting them to the endpoint.

## Follow-up

For the new Superfluid subgraph:
- **SDK Core**: Use built-in query methods (simplest approach)
- **Direct queries**: Get endpoints from the metadata repo and craft your own GraphQL queries

The metadata repo contains all network-specific subgraph endpoints including Optimism.
