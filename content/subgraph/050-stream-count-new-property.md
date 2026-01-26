---
id: "1085191685509750825"
title: "Get total count of active streams - new subgraph property"
date: 2023-03-14
category: subgraph
tags: [subgraph, stream-count, AccountTokenSnapshot, totalNumberOfActiveStreams]
asker: seliqui
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

"streams" at the subgraph doesn't offer a "count" option, right?

I basically just need the total amount of active streams - and the current result maxes out at 100 results. If possible I would like to avoid iterating in 100-steps just to count the results (which are going to be all the same anyways, since I don't need the recipient, flowrate, etc.).

## Answer

**Answered by: Sam F**

@seliqui | Fraction good timing! We are about to ship an update to the subgraph which offers up stream counts as new properties on `AccountTokenSnapshot`. These should prob be live later today or tomorrow.

Yep all V1 endpoints.

**seliqui confirmed:** Can already see it!

```graphql
query ($id: ID!) {
  tokenStatistic(id: "0x2bf2ba13735160624a0feae98f6ac8f70885ea61") {
    totalNumberOfActiveStreams
  }
}
```

Returns the correct number 🥳

## Follow-up

The subgraph now has `totalNumberOfActiveStreams` property available on `tokenStatistic` entities, allowing you to get stream counts without pagination. This was shipped to all V1 endpoints.
