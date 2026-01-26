---
id: "1124363509531168858"
title: "Widget callback after successful payment - poll subgraph"
date: 2023-06-30
category: sdk
tags: [widget, callback, payment, subgraph, polling, inflows]
asker: avinash8295
answered_by: brunoeleodoro
is_team_answer: false
resolved: true
---

## Question

Is it possible to get a response after successful payment using widget?

I want to send a POST request based on stream status i.e. if stream started successfully then send a POST request.

I tried it but the query is executing before the widget was submitted.

## Answer

**Answered by: Vijay**

Not at the moment, but it will be added soon!

**Answered by: Sunny Jaycer**

Could you just do that with the subgraph? Basically query whether the stream is on using the subgraph and then send the POST request accordingly?

https://docs.superfluid.finance/superfluid/developers/subgraph

**Answered by: Bruno | Bounty Hunter**

I don't have a callback after the user started streaming the money, however you can do some logic to query the subgraph to see if the inflow object exists:

Here's the GraphQL query:

```graphql
query SuperfluidInflows($id: ID = "") {
  account(id: $id) {
    createdAtTimestamp
    createdAtBlockNumber
    isSuperApp
    updatedAtBlockNumber
    updatedAtTimestamp
    inflows {
      currentFlowRate
      token {
        id
        symbol
      }
    }
  }
}
```

## Follow-up

**Widget callback workaround - poll subgraph:**

Since the widget doesn't have a native callback (as of June 2023), use polling:

**Implementation pattern:**
```javascript
// After widget interaction, poll for stream
const checkStreamStarted = async (sender, receiver, token) => {
  const query = `
    query {
      streams(where: {
        sender: "${sender}",
        receiver: "${receiver}",
        token: "${token}",
        currentFlowRate_gt: "0"
      }) {
        id
        currentFlowRate
      }
    }
  `;

  const response = await fetch(SUBGRAPH_URL, {
    method: 'POST',
    body: JSON.stringify({ query })
  });

  const data = await response.json();
  return data.data.streams.length > 0;
};

// Poll every few seconds
const interval = setInterval(async () => {
  const streamExists = await checkStreamStarted(sender, receiver, token);
  if (streamExists) {
    clearInterval(interval);
    // Send your POST request here
    await sendPostRequest();
  }
}, 3000);
```

**Note:** Native callback support is planned for future widget versions.
