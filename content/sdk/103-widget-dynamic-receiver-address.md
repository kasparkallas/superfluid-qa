---
id: "1129078698042204293"
title: "Widget dynamic receiver address in paymentOptions"
date: 2023-07-13
category: sdk
tags: [widget, receiver, dynamic, paymentOptions, paymentDetails]
asker: pannkakor
answered_by: Kaspar | Superfluid
is_team_answer: true
resolved: true
---

## Question

Hi, if I want to have a dynamic receiver what's the best way of passing that address using the widget?

I have hardcoded an address in `paymentOptions` but want to pass it along dynamically.

```jsx
<SuperfluidWidget
  productDetails={productDetails}
  paymentDetails={paymentOptions}
  tokenList={superTokenList}
  type="dialog"
  walletManager={walletManager}
>
  {/* ... */}
</SuperfluidWidget>
```

## Answer

**Answered by: Kaspar | Superfluid**

Started a thread. [Provided answer in thread]

## Expected Solution

**Dynamic receiver in widget:**

```javascript
// Define paymentOptions as a function or state
const [receiver, setReceiver] = useState("0x...");

const paymentOptions = {
  receiverAddress: receiver, // Dynamic value
  chainId: 137,
  superToken: {
    address: "0x..."
  },
  flowRate: {
    amountEther: "100",
    period: "month"
  }
};

// Update receiver dynamically
const handleReceiverChange = (newAddress) => {
  setReceiver(newAddress);
};

// Widget updates with new receiver
<SuperfluidWidget
  productDetails={productDetails}
  paymentDetails={paymentOptions}
  tokenList={superTokenList}
  type="dialog"
  walletManager={walletManager}
/>
```

**Key points:**
- `paymentDetails` prop accepts dynamic objects
- Use React state to manage receiver address
- Widget re-renders when state changes
- No special configuration needed

**Example with user selection:**
```javascript
const RECEIVERS = {
  charity: "0xCharity...",
  developer: "0xDeveloper...",
  dao: "0xDAO..."
};

const [selectedReceiver, setSelectedReceiver] = useState("charity");

const paymentOptions = {
  receiverAddress: RECEIVERS[selectedReceiver],
  // ... other options
};
```

The widget accepts regular JavaScript objects, so any dynamic value works.
