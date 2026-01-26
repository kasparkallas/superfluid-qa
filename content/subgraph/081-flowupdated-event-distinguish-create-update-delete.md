---
id: "1113708146398085120"
title: "FlowUpdated event - distinguish create vs update vs delete"
date: 2023-06-01
category: subgraph
tags: [FlowUpdated, event, Dune, subgraph, type-field, stream-lifecycle]
asker: __hmmm__
answered_by: __hmmm__
is_team_answer: false
resolved: false
---

## Question

Hey Superfluid team! I'm new to the project and need some help with the `FlowUpdated` events in Dune. I'm trying to distinguish stream creation, update and deletion, and it looks like the `type` field is available in the subgraph, but not in Dune or the Solidity event itself. So how should I get that info?

And in addition, is it possible to query things like the length of a specific stream and how many times it is updated?

## Answer

**Not directly answered in visible messages, moved to thread**

## Expected Solution

To distinguish between create, update, and delete in `FlowUpdated` events without a `type` field:

**Check the flow rate values:**
- **Create**: `oldFlowRate = 0` and `newFlowRate > 0`
- **Update**: `oldFlowRate > 0` and `newFlowRate > 0`
- **Delete**: `oldFlowRate > 0` and `newFlowRate = 0`

**For stream length and update count:**
- Use subgraph queries to track `Stream` entity
- Query `updatedAtTimestamp` and `createdAtTimestamp` to calculate duration
- Track historical `FlowUpdatedEvent` entities for update count

The `type` field in the subgraph is derived from analyzing the oldFlowRate and newFlowRate values - the same logic can be applied when working with raw events.
