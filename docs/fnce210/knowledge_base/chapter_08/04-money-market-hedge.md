# Money Market Hedge

## Overview

Transaction exposure can be hedged by **lending and borrowing** in the domestic and foreign money markets. This technique creates a synthetic forward position by matching assets and liabilities in the same currency.

---

## The Basic Principle

### For Foreign Currency Receivables

**General Rule**: The firm may **borrow** in the foreign currency to hedge its foreign currency receivables, thereby matching its assets (receivables) and liabilities (loan payable) in the same currency.

### For Foreign Currency Payables

**General Rule**: The firm may **lend** in the foreign currency to hedge its foreign currency payables, thereby matching its assets (investment) and liabilities (payables) in the same currency.

---

## The Boeing Example: Setup

### Transaction Details

Boeing Corporation has a receivable of **GBP 10 million** payable in **one year** from British Airways.

### Market Conditions

| Parameter | Value |
|-----------|-------|
| U.S. interest rate | 6.10% per annum |
| U.K. interest rate | 9.00% per annum |
| Spot exchange rate (S) | $1.50/GBP |
| Forward exchange rate (F) | $1.46/GBP (1-year maturity) |

---

## Step-by-Step Money Market Hedge Process

### Step 1: Determine the Amount to Borrow

The **first important step** is to determine the amount of pounds to borrow.

**Key Principle**: The maturity value of the borrowing should **exactly equal** the pound receivable.

**Calculation**:
```
Amount to Borrow = Foreign Currency Receivable / (1 + Foreign Interest Rate)
                 = GBP 10,000,000 / (1.09)
                 = GBP 9,174,312
```

When Boeing borrows GBP 9,174,312, it must repay GBP 10,000,000 in one year (principal + interest), which exactly matches its pound receivable.

### Step 2: Convert Borrowed Pounds to Dollars

Convert the borrowed pounds into dollars at the current spot exchange rate.

**Calculation**:
```
Dollar Amount = Borrowed Pounds x Spot Rate
              = GBP 9,174,312 x $1.50/GBP
              = $13,761,468
```

### Step 3: Invest Dollars in the United States

Invest the dollar proceeds at the U.S. interest rate.

**Investment**: $13,761,468 at 6.10% per annum

### Step 4: Collect Pound Receivable and Repay Loan

After one year:
- **Collect** GBP 10,000,000 from British Airways
- **Use** the GBP 10,000,000 to repay the pound loan (which has grown to exactly GBP 10,000,000)

### Step 5: Receive Dollar Investment Maturity Value

**Calculation**:
```
Maturity Value = Dollar Investment x (1 + U.S. Interest Rate)
               = $13,761,468 x (1.061)
               = $14,600,918
```

**Result**: Boeing receives **$14,600,918** - the guaranteed dollar proceeds from the British sale.

---

## Exhibit 8.5: Cash Flow Analysis of Money Market Hedge

| Transaction | Current Cash Flow | Cash Flow at Maturity |
|-------------|-------------------|----------------------|
| 1. Borrow pounds | +GBP 9,174,312 | -GBP 10,000,000 |
| 2. Buy dollars spot with pounds | +$13,761,468 / -GBP 9,174,312 | - |
| 3. Invest in the United States | -$13,761,468 | +$14,600,918 |
| 4. Collect pound receivable | - | +GBP 10,000,000 |
| **Net cash flow** | **0** | **$14,600,918** |

### Key Observations from Cash Flow Analysis

1. **Self-financing**: Net cash flow at present is **zero**
   - Apart from possible transaction costs, the money market hedge is fully self-financing
   - No initial capital outlay required

2. **Perfect offset**: The GBP 10 million receivable is **exactly offset** by the GBP 10 million payable (loan repayment)

3. **Guaranteed outcome**: Net cash flow at maturity is **$14,600,918**

---

## Comparison with Forward Hedge

| Metric | Forward Hedge | Money Market Hedge |
|--------|---------------|-------------------|
| Guaranteed dollar proceeds | $14,600,000 | $14,600,918 |
| Difference | - | +$918 |

### Why Are They Nearly Identical?

The maturity value of the dollar investment from the money market hedge is **nearly identical** to the dollar proceeds from forward hedging.

**This is no coincidence!**

This result occurs because the **Interest Rate Parity (IRP) condition is approximately holding** in our example.

---

## The Interest Rate Parity Connection

### IRP Formula

```
F/S = (1 + i_domestic) / (1 + i_foreign)
```

> **Cross-Reference**: Interest Rate Parity (IRP) was derived in **Chapter 6** (Equation 6.1). IRP ensures that forward premiums/discounts exactly offset interest rate differentials, eliminating covered interest arbitrage opportunities.

### Application to Boeing Example

```
$1.46/$1.50 = (1.061)/(1.09)
0.9733 ≈ 0.9733 ✓
```

The forward rate and interest rates are consistent with IRP, which is why the two hedging methods produce nearly identical results.

### When Results Differ

If IRP is **not holding**:
- The dollar proceeds from money market hedging will **differ** from forward hedging
- One hedging method will **dominate** the other
- Arbitrage opportunities may exist

In a **competitive and efficient** world financial market, deviations from IRP are not likely to persist.

---

## Summary: Money Market Hedge Process

### For Foreign Currency Receivables

```
Borrow FC → Convert to DC at Spot → Invest DC → Use FC Receivable to Repay Loan
```

Where:
- FC = Foreign Currency
- DC = Domestic Currency

### Step Summary Table

| Step | Action | Currency Flow |
|------|--------|---------------|
| 1 | Borrow in foreign currency | +FC |
| 2 | Convert at spot rate | -FC, +DC |
| 3 | Invest in domestic currency | -DC |
| 4 | Collect receivable | +FC |
| 5 | Repay foreign loan | -FC |
| 6 | Receive investment maturity | +DC |

---

## Key Formulas

### Amount to Borrow (Foreign Currency Receivable)

```
Borrow Amount = FC Receivable / (1 + i_foreign)
```

### Dollar Proceeds from Money Market Hedge

```
Dollar Proceeds = [FC Receivable / (1 + i_foreign)] x Spot Rate x (1 + i_domestic)
```

Or equivalently:

```
Dollar Proceeds = FC Receivable x Spot Rate x [(1 + i_domestic) / (1 + i_foreign)]
```

### Relationship to Forward Rate (under IRP)

If IRP holds:
```
Dollar Proceeds = FC Receivable x Forward Rate
```

---

## Practical Example: Complete Calculation

### Given Information
- Foreign currency receivable: GBP 10,000,000
- Spot rate: $1.50/GBP
- U.S. interest rate: 6.10% p.a.
- U.K. interest rate: 9.00% p.a.

### Step-by-Step Calculation

**Step 1: Amount to Borrow**
```
= GBP 10,000,000 / 1.09
= GBP 9,174,311.93
```

**Step 2: Convert to Dollars**
```
= GBP 9,174,311.93 x $1.50/GBP
= $13,761,467.89
```

**Step 3: Invest Dollars**
```
Investment Amount = $13,761,467.89
```

**Step 4-5: At Maturity**
- Receive GBP 10,000,000 from British Airways
- Repay GBP 10,000,000 loan (GBP 9,174,311.93 x 1.09 = GBP 10,000,000)

**Step 6: Receive Investment Maturity Value**
```
= $13,761,467.89 x 1.061
= $14,600,917.45

Rounded: $14,600,918
```

---

## Advantages and Disadvantages

### Advantages of Money Market Hedge

1. **Immediate cash**: Provides cash today (can be invested or used)
2. **Self-financing**: No net initial outlay required
3. **Flexibility**: Can adjust the investment strategy for the dollar proceeds
4. **No forward market needed**: Can be used when forward markets are thin or unavailable

### Disadvantages of Money Market Hedge

1. **Transaction complexity**: Requires multiple transactions (borrow, convert, invest)
2. **Interest rate uncertainty**: If rates change during execution, results may vary
3. **Credit requirements**: Must have ability to borrow in foreign currency
4. **Transaction costs**: Multiple transactions may incur multiple costs

---

## Money Market Hedge vs. Forward Hedge: When to Choose

### Choose Money Market Hedge When:

1. Forward market is thin or unavailable for the currency/maturity
2. Interest rates offer advantageous pricing vs. forward rates
3. Firm needs immediate dollar liquidity
4. IRP deviations create arbitrage opportunity

### Choose Forward Hedge When:

1. Simplicity is valued (single transaction)
2. Forward market is liquid and efficient
3. No need for immediate cash
4. Minimal transaction cost difference

---

## Alternative Presentation: Present Value Approach

Another way to understand the money market hedge is through present values:

### At Time Zero

```
PV of Receivable = FC Receivable / (1 + i_foreign)
                 = GBP 10,000,000 / 1.09
                 = GBP 9,174,312
```

### Convert to Dollars at Spot

```
Dollar PV = GBP 9,174,312 x $1.50/GBP
          = $13,761,468
```

### Future Value at Maturity

```
Dollar FV = $13,761,468 x 1.061
          = $14,600,918
```

This approach shows that the money market hedge is equivalent to:
1. Taking the present value of the foreign currency receivable
2. Converting it to domestic currency today
3. Growing it at the domestic interest rate

---

## Key Takeaways

1. **Money market hedge** achieves the same result as forward hedging when Interest Rate Parity holds

2. **The hedge is self-financing** - no initial capital outlay is required

3. **The key calculation** is determining how much to borrow: divide the receivable by (1 + foreign interest rate)

4. **Both methods eliminate exchange rate uncertainty** and produce a known dollar outcome

5. **Small differences** between methods may arise due to:
   - Transaction costs
   - Bid-ask spreads on spot rates
   - Borrowing vs. lending rate differentials
   - Minor IRP deviations

6. **In efficient markets**, forward and money market hedges should be equivalent, allowing firms to choose based on convenience and transaction costs
