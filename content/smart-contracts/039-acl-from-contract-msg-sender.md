---
id: "1076081724238352424"
title: "ACL permissions from contract - msg.sender is the contract"
date: 2023-02-17
category: smart-contracts
tags: [ACL, permissions, msg.sender, setMaxFlowPermissions, SDK]
asker: vatsav.eth
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

Instead of using the Superfluid SDK for ACL, I can also use this code in Solidity right if I am not wrong? But when I call this function it is giving an error of gas estimation, and when I try to call it by manually setting the gasLimit the transaction is failing.

Also, it is giving an error "unauthorized host" when I try to call the function directly on CFAv1 from Etherscan. Am I missing something?

## Answer

**Answered by: Vijay**

Please double check the documentation - `approveFlowOperator` is not the correct name for the function you're trying to call: https://docs.superfluid.finance/superfluid/developers/constant-flow-agreement-cfa/cfa-access-control-list-acl#updateflowoperatorpermissions

**Answered by: Sam F**

If you're trying to give ACL permissions to a contract from an EOA, you can't use this method.

When you call your `approveFlowOperator` function, the smart contract, not your EOA, is the msg.sender on your call to `setMaxFlowPermissions`. Further explanation of this case is in the docs, but this is a general aspect of web3 development to keep in mind: https://docs.superfluid.finance/superfluid/developers/solidity-examples/interacting-with-superfluid-smart-contracts

**For the unauthorized host error:**

Under the hood, you're actually calling the Superfluid 'host' contract when you create a flow. Calling CFAv1 directly will revert. More on this here: https://docs.superfluid.finance/superfluid/developers/solidity-examples/interacting-with-superfluid-smart-contracts

If you do want to call functions directly with Etherscan, use the CFAv1Forwarder instead (you can find this here: https://docs.superfluid.finance/superfluid/developers/networks).

## Follow-up

ACL permissions must be granted by the EOA, not from within a contract. Additionally, CFAv1 cannot be called directly - use CFAv1Forwarder for direct Etherscan interactions.
