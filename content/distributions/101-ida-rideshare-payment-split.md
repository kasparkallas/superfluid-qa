---
id: "1128225103117815859"
title: "IDA for ride sharing payment - probably overkill"
date: 2023-07-11
category: distributions
tags: [IDA, use-case, ride-sharing, escrow, payment-split]
asker: mitch7747
answered_by: Sunny Jaycer
is_team_answer: false
resolved: true
---

## Question

Looking to implement Superfluid IDA as an improvement to my current project payment system. The project is a ride sharing dapp similar to Uber. To sum up how the current process works:

Passenger requests a ride, having the associated funds sent to a smart contract escrow. When passenger confirms drop off the funds are then released into the driver wallet. Simple enough, but I would like to make the fund distribution a bit more complex.

Ideally I would like to have 80% of funds in escrow go to the driver, 10% to a contract, and 10% to the passenger (as a rebate). Does IDA make sense for this? Or am I making this more complex than necessary?

## Answer

**Answered by: Sunny Jaycer**

Hey Mitch, welcome! Here's some info on the IDA: https://docs.superfluid.finance/superfluid/protocol-overview/in-depth-overview/super-agreements/instant-distribution-agreement-ida

Basically, it's good when you want to split out tokens to a bunch of receivers on the basis of proportions. It could be used here, but it seems excessively complex as you're only doing a single distribution at drop-off confirmation.

## Follow-up

**IDA vs simple transfers for ride sharing:**

**Your use case:**
- One-time distribution at ride completion
- Fixed percentages (80/10/10 split)
- 3 recipients

**Simple solution (recommended):**
```solidity
function completeRide(uint256 rideId) external {
    uint256 totalAmount = rides[rideId].escrowAmount;
    address driver = rides[rideId].driver;
    address passenger = rides[rideId].passenger;

    // Direct transfers - simpler than IDA
    token.transfer(driver, totalAmount * 80 / 100);
    token.transfer(contractAddress, totalAmount * 10 / 100);
    token.transfer(passenger, totalAmount * 10 / 100);
}
```

**When IDA makes sense:**
- **Multiple rides** distributing to same recipients
- **Variable recipient count** (e.g., pool of drivers)
- **Ongoing distributions** rather than one-time
- **Gas optimization** for many recipients

**For your case:**
- IDA is overkill
- Simple transfers are cheaper and simpler
- Save IDA for when you have dozens/hundreds of recipients

**Alternative IDA use case in ride sharing:**
- Driver earnings pool distributed among active drivers
- Loyalty rewards distributed to frequent riders
- Platform fees distributed to stakeholders

Stick with simple transfers for single-ride, fixed-split payments.
