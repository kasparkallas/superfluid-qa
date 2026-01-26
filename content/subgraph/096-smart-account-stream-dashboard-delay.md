---
id: "1123346907104813116"
title: "Stream changes from smart account delayed 13 minutes on dashboard"
date: 2023-06-27
category: subgraph
tags: [smart-account, dashboard, delay, subgraph, indexing, reorg]
asker: namngrg
answered_by: Fran | Superfluid
is_team_answer: true
resolved: true
---

## Question

Hey team, the changes done in the stream in this txn: https://mumbai.polygonscan.com/tx/0x627e37fffe2fa43a14d59b9f67624f833e08ec11c7d5a8fb40a7ebb9641864a3

is not being reflected on the dashboard.

The txn went through successfully and stopped stream to this address 0x1c...af5F but it's still going on.

Oh wait it just got reflected now, after like 13 mins. What can be the reason? 🤔

Context: This is a smart account address: 0x4995Ba0d7e5D4751077FC0d1496Ac63a19EA2F7C

## Answer

**Answered by: Fran | Superfluid**

Probably the subgraph, or possibly a reorg on the blockchain itself.

## Follow-up

**Dashboard delays - causes and solutions:**

**Common causes for 10+ minute delays:**

1. **Subgraph indexing lag:**
   - The Graph hosted service can be slow
   - Mumbai testnet often has slower indexing
   - Multiple blocks might need confirmation

2. **Blockchain reorgs:**
   - Testnet chains are more prone to reorgs
   - Subgraph waits for block finality
   - Can cause significant delays

3. **Smart accounts:**
   - May emit events differently than EOAs
   - Event parsing might be slightly delayed
   - No inherent issue, just indexing timing

**Solutions for real-time data:**

**Option 1: Query on-chain directly**
```javascript
const flow = await cfaV1Forwarder.getFlowInfo(token, sender, receiver);
```

**Option 2: Use paid subgraph endpoints**
- Satsuma provides faster indexing
- Better infrastructure than free hosted service

**Option 3: Implement optimistic updates**
- Update UI immediately after tx
- Poll subgraph for confirmation
- Reconcile differences if tx reverts

**For production apps:**
- Don't rely solely on subgraph for real-time updates
- Combine on-chain queries + subgraph data
- Use websocket events if available

13-minute delay on testnet is not uncommon - production mainnets are typically faster.
