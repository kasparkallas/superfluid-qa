---
id: "1115588725313896500"
title: "Subgraph indexing latency - 20 second delay workaround"
date: 2023-06-06
category: subgraph
tags: [subgraph, indexing, latency, polling, on-chain-query, getFlowInfo]
asker: mike884568
answered_by: Kaspar | Superfluid
is_team_answer: true
resolved: true
---

## Question

Hey all, I'm using the following subgraph to get flowsOwned and flowsReceived. The problem being that it takes around 20 seconds for the graph to be updated from when a user opens a new stream so I can't update the UI for 20 seconds. Are there any workarounds for this? Can I query a contract directly?

Also could you point me to the polling mechanism in your repo so I can have a look at that?

## Answer

**Answered by: Sam F**

Our team might be able to provide more insight on the indexing speed of the subgraph, but we know that Matic itself has gotten slower in some respects as the chain has received more volume.

You can definitely query the chain though as an alternative if you're finding that the graph itself is the source of the latency. Check the `getFlowInfo` and `getFlow` methods.

**Answered by: Kaspar | Superfluid**

Hi!

In the Superfluid Dashboard, we're also using Subgraph to get the stream data after doing stream updates. We have a polling mechanism that polls Subgraph for the update after user does an operation in the UI.

Some considerations though:
* We also have a faster paid Subgraph from Satsuma for Polygon: https://github.com/superfluid-finance/metadata/blob/master/networks/list.cjs
* We've seen the free hosted service become slower and slower
* It's also an option to query directly from RPC as Sam mentioned

## Follow-up

**Solutions for subgraph latency:**

1. **Use faster paid endpoints**: Satsuma provides faster indexing for Polygon
2. **Implement polling**: Poll the subgraph after user operations
3. **Query on-chain directly**: Use `getFlow()` or `getFlowInfo()` via RPC for immediate data
4. **Hybrid approach**: Query on-chain for immediate feedback, then poll subgraph for confirmation

The Dashboard uses polling + paid endpoints for better UX. For critical real-time updates, querying contracts directly is most reliable.
