---
id: "1084840395030143098"
title: "How to distinguish CFA vs IDA in callAgreement transactions"
date: 2023-03-13
category: smart-contracts
tags: [callAgreement, CFA, IDA, host, events, console]
asker: navilla.eth
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

Hey @Sam F how can I tell the difference between CFA and IDA? They are all called `callAgreement()` so it's a bit confusing. I just want to see what is the average cost, on Polygon will be fine, of using your guys IDA.

Context: The IDAv1 and CFAv1 are logic contracts - under the hood, you're calling the Superfluid 'host' contract. All of the callAgreement() ops are interactions with the IDA and CFA.

## Answer

**Answered by: Fran | Superfluid**

The easiest way is to go to our console (http://console.superfluid.finance), finding a distribution, and checking for the txHash.

**Answered by: Sam F**

Check this account and its associated events: https://console.superfluid.finance/goerli/accounts/0xDCB45e4f6762C3D7C61a00e96Fb94ADb7Cf27721

- Search for **FlowUpdated** to see CFA events
- Search for **IndexUpdated** events to see IDA events

For Ricochet, yes [transactions do more than just IDA]. But in the example link included above, that address is only using our SDK to create/update/delete streams and perform IDA operations (it used to be our unlocked 'docs' address that was used for all of our front end SDK examples).

## Follow-up

To distinguish between CFA and IDA operations in callAgreement transactions, look at the emitted events:
- **FlowUpdated** events = CFA operations (streams)
- **IndexUpdated** events = IDA operations (distributions)

Use the Superfluid console to view these events for any account.
