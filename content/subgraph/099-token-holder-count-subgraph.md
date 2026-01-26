---
id: "1125808169017417852"
title: "Subgraph token holder count - recursive query or wait for new entity"
date: 2023-07-04
category: subgraph
tags: [subgraph, token-holders, count, recursive-query, pagination]
asker: seliqui
answered_by: Vijay
is_team_answer: false
resolved: true
---

## Question

Does the Superfluid Subgraph offer the option to request the amount of total token holders?

All I need is the number - not a list of holders (since that would be limited to 100 per request anyways...)

If so - which query would return it? I figured it might be part of the `tokenStatistics()` - but weren't able to find it.

I need to call this via an API to show it on a Website. Etherscan (and its clones on other chains) provide this info only on their paid API plan - for 500$/month each 😅

I thought of [recursive querying] as a fallback too, but I think this doesn't scale well 🤔. Even with the currently fairly low amount of 1300 holders it requests quite a lot of unnecessary data already (at least that's what I'm guessing).

Is there a public link to check the status of that task?

## Answer

**Answered by: Vijay**

No, there's no property for this currently, but you should be able to see this on Etherscan.

We'll add it to the subgraph 🙂

We've added the subgraph entity request to the backlog!

https://github.com/superfluid-finance/protocol-monorepo/issues/1487

**Answered by: Kaspar | Superfluid**

You could also recursively query all the relevant entries and count the number of results in the end:

```graphql
query FindCurrentTokenHolders($lastID: String) {
  accountTokenSnapshots(
    first: 1000,
    where: {id_gt: $lastID, token: "0x...", balanceUntilUpdatedAt_gt: "0"}
  ) {
    id
  }
}
```

https://thegraph.com/docs/en/querying/graphql-api/#pagination

## Follow-up

**Token holder count solutions:**

**Temporary workaround - recursive pagination:**
```javascript
async function getTotalHolders(tokenAddress) {
  let allHolders = [];
  let lastID = "";

  while (true) {
    const query = `
      query {
        accountTokenSnapshots(
          first: 1000,
          where: {
            id_gt: "${lastID}",
            token: "${tokenAddress}",
            balanceUntilUpdatedAt_gt: "0"
          }
        ) {
          id
        }
      }
    `;

    const response = await fetchSubgraph(query);
    const snapshots = response.data.accountTokenSnapshots;

    if (snapshots.length === 0) break;

    allHolders.push(...snapshots);
    lastID = snapshots[snapshots.length - 1].id;
  }

  return allHolders.length;
}
```

**Future solution:**
- Feature request tracked: https://github.com/superfluid-finance/protocol-monorepo/issues/1487
- Will add `totalHolders` property to `tokenStatistics` entity
- No recursive queries needed

**Current limitations:**
- Recursive approach doesn't scale well for large holder counts
- Multiple requests required
- Network overhead

The team has committed to adding this to the subgraph!
