---
id: "1146926702312816702"
title: "Converting flow rate from subgraph to monthly amount"
date: 2023-09-01
category: subgraph
tags: [flow-rate, calculation, monthly, conversion, wei, subgraph]
asker: ___skadoosh___
answered_by: 0xfran, Deleted User
is_team_answer: false
resolved: true
---

## Question

I am getting currentFlowRate in a big number from superfluids subgraph like below:
```json
{
  "currentFlowRate": "1902587519025",
  "token": {
    "symbol": "fUSDCx"
  },
  "sender": {
    "id": "0x6528fa8c77a99d0ca68178e982aefa44b664f19f"
  },
  "receiver": {
    "id": "0xd19eaf5e9946c487f15de00d4f2d8c4b3a9fb8bb"
  }
}
```

How can I convert it into an easily understandable monthly pay?

## Answer

**Answered by: Fran | Superfluid**

No utility functions, but you can simply do: `Number("1902587519025")/1e18*(365/12)*24*3600`

**Answered by: Deleted User**

```typescript
// Calculates flow per second based on tokens/month
export const calculateFlowPerSecond = (flowRate: string) => {
  // Convert the user-provided monthly flow rate (in Ether) to Wei.
  const monthlyAmountInWei = ethers.utils.parseEther(flowRate);

  // Calculate the per-second flow rate based on the monthly amount.
  const perSecondFlowRate = monthlyAmountInWei.div(2592000); // 30 days in seconds

  return perSecondFlowRate.toString();
}
```

## Follow-up

**Flow rate conversion formulas:**

**Flow rate is always in wei/second:**
- Stored as `int96` on-chain
- Represents tokens per second in wei
- Example: `1902587519025` = ~1.9 tokens/second in wei

**Convert flow rate to monthly amount:**

**JavaScript/TypeScript:**
```typescript
// Flow rate from subgraph (wei/second)
const flowRatePerSecond = "1902587519025";

// Method 1: Using BigNumber
import { ethers } from "ethers";

const monthlyAmount = ethers.BigNumber
  .from(flowRatePerSecond)
  .mul(30 * 24 * 60 * 60)  // 30 days in seconds
  .toString();

const monthlyAmountFormatted = ethers.utils.formatEther(monthlyAmount);
console.log(`${monthlyAmountFormatted} tokens/month`);

// Method 2: Using Number (for small amounts)
const monthlyAmountNum = Number(flowRatePerSecond) / 1e18 * (30 * 24 * 60 * 60);
console.log(`${monthlyAmountNum.toFixed(2)} tokens/month`);

// Method 3: Precise calculation
const secondsPerMonth = 30 * 24 * 60 * 60; // 2,592,000
const monthlyWei = ethers.BigNumber.from(flowRatePerSecond).mul(secondsPerMonth);
const monthly = ethers.utils.formatEther(monthlyWei);
```

**Convert monthly amount to flow rate:**

```typescript
// User inputs monthly amount (e.g., "100" tokens/month)
const monthlyAmount = "100";

// Convert to flow rate (wei/second)
const monthlyAmountInWei = ethers.utils.parseEther(monthlyAmount);
const secondsPerMonth = 30 * 24 * 60 * 60; // 2,592,000 seconds
const flowRatePerSecond = monthlyAmountInWei.div(secondsPerMonth);

console.log(`Flow rate: ${flowRatePerSecond.toString()} wei/second`);
```

**Time period conversions:**

```typescript
const flowRate = "1902587519025"; // wei/second

// Per second (already in this unit)
const perSecond = ethers.utils.formatEther(flowRate);

// Per minute
const perMinute = ethers.utils.formatEther(
  ethers.BigNumber.from(flowRate).mul(60)
);

// Per hour
const perHour = ethers.utils.formatEther(
  ethers.BigNumber.from(flowRate).mul(60 * 60)
);

// Per day
const perDay = ethers.utils.formatEther(
  ethers.BigNumber.from(flowRate).mul(24 * 60 * 60)
);

// Per week
const perWeek = ethers.utils.formatEther(
  ethers.BigNumber.from(flowRate).mul(7 * 24 * 60 * 60)
);

// Per month (30 days)
const perMonth = ethers.utils.formatEther(
  ethers.BigNumber.from(flowRate).mul(30 * 24 * 60 * 60)
);

// Per year (365 days)
const perYear = ethers.utils.formatEther(
  ethers.BigNumber.from(flowRate).mul(365 * 24 * 60 * 60)
);
```

**Reusable utility functions:**

```typescript
import { ethers, BigNumber } from "ethers";

export class FlowRateCalculator {
  private static readonly SECONDS_PER_MONTH = 30 * 24 * 60 * 60;
  private static readonly SECONDS_PER_YEAR = 365 * 24 * 60 * 60;

  /**
   * Convert flow rate (wei/second) to monthly amount
   */
  static toMonthly(flowRatePerSecond: string): string {
    const monthlyWei = BigNumber.from(flowRatePerSecond)
      .mul(this.SECONDS_PER_MONTH);
    return ethers.utils.formatEther(monthlyWei);
  }

  /**
   * Convert monthly amount to flow rate (wei/second)
   */
  static fromMonthly(monthlyAmount: string): string {
    const monthlyWei = ethers.utils.parseEther(monthlyAmount);
    return monthlyWei.div(this.SECONDS_PER_MONTH).toString();
  }

  /**
   * Convert flow rate to yearly amount
   */
  static toYearly(flowRatePerSecond: string): string {
    const yearlyWei = BigNumber.from(flowRatePerSecond)
      .mul(this.SECONDS_PER_YEAR);
    return ethers.utils.formatEther(yearlyWei);
  }

  /**
   * Format flow rate for display
   */
  static formatFlowRate(
    flowRatePerSecond: string,
    period: 'second' | 'minute' | 'hour' | 'day' | 'month' | 'year' = 'month'
  ): string {
    const multipliers = {
      second: 1,
      minute: 60,
      hour: 60 * 60,
      day: 24 * 60 * 60,
      month: 30 * 24 * 60 * 60,
      year: 365 * 24 * 60 * 60
    };

    const amountWei = BigNumber.from(flowRatePerSecond)
      .mul(multipliers[period]);
    return ethers.utils.formatEther(amountWei);
  }
}

// Usage
const flowRate = "1902587519025";
console.log(`Monthly: ${FlowRateCalculator.toMonthly(flowRate)}`);
console.log(`Yearly: ${FlowRateCalculator.toYearly(flowRate)}`);

const monthly = "100";
console.log(`Flow rate: ${FlowRateCalculator.fromMonthly(monthly)}`);
```

**React hook for flow rate display:**

```typescript
import { useMemo } from 'react';
import { ethers } from 'ethers';

export function useFlowRateDisplay(
  flowRatePerSecond: string,
  period: 'month' | 'year' = 'month'
) {
  return useMemo(() => {
    const secondsPerPeriod = period === 'month'
      ? 30 * 24 * 60 * 60
      : 365 * 24 * 60 * 60;

    const amountWei = ethers.BigNumber.from(flowRatePerSecond)
      .mul(secondsPerPeriod);

    const formatted = ethers.utils.formatEther(amountWei);

    return {
      raw: formatted,
      display: `${parseFloat(formatted).toFixed(2)} per ${period}`
    };
  }, [flowRatePerSecond, period]);
}

// Usage in component
function StreamDisplay({ flowRate }: { flowRate: string }) {
  const monthly = useFlowRateDisplay(flowRate, 'month');

  return <div>{monthly.display}</div>;
}
```

**Important notes:**

1. **Precision**: Always use BigNumber for calculations to avoid precision loss
2. **Seconds per month**: Use 30 days (2,592,000 seconds) for consistency
3. **Seconds per year**: Use 365 days (31,536,000 seconds)
4. **Wei**: Flow rates are always in wei, need formatEther to display
5. **Negative rates**: Flow rates can be negative for inbound streams displayed as outbound

These utilities make flow rate conversion straightforward across your application!
