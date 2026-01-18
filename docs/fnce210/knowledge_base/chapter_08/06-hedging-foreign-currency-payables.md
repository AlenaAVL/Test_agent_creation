# Hedging Foreign Currency Payables

## Overview

The previous sections focused on hedging foreign currency **receivables**. This section demonstrates how to hedge foreign currency **payables** using the same three hedging techniques: forward contracts, money market instruments, and currency options.

**Key Difference**: When hedging payables, the firm's objective is to **minimize the dollar cost** of meeting the foreign currency obligation, rather than maximizing dollar proceeds.

---

## The Boeing Example: Payables Setup

### Transaction Details

Boeing imported a **Rolls-Royce jet engine** for **GBP 5 million** payable in **one year**.

### Market Conditions

| Parameter | Value |
|-----------|-------|
| U.S. interest rate | 6.00% per annum |
| U.K. interest rate | 6.50% per annum |
| Spot exchange rate (S) | $1.80/GBP |
| Forward exchange rate (F) | $1.75/GBP (1-year maturity) |

### The Problem

Given exchange rate fluctuations, Boeing is concerned about the **future dollar cost** of this purchase. Facing an account payable, Boeing will try to **minimize the dollar cost** of paying off the payable.

---

## Method 1: Forward Market Hedge for Payables

### The Approach

To hedge using a forward contract, Boeing needs to **buy** GBP 5 million forward.

### Calculation

```
Dollar Cost = Forward Rate x Foreign Currency Payable
            = $1.75/GBP x GBP 5,000,000
            = $8,750,000
```

### Process

1. **Today**: Agree to buy GBP 5,000,000 forward at $1.75/GBP
2. **At Maturity**:
   - Pay $8,750,000 to counterparty
   - Receive GBP 5,000,000
   - Use GBP 5,000,000 to pay Rolls-Royce

### Result

Boeing is **assured** of having GBP 5,000,000 in exchange for a fixed dollar amount of **$8,750,000**, regardless of the spot exchange rate in one year.

**Guaranteed dollar cost with forward hedge: $8,750,000**

---

## Method 2: Money Market Hedge for Payables

### The Approach

For an account payable denominated in a foreign currency, the money market hedge requires:
1. **Borrow** in domestic currency (dollars)
2. **Buy** foreign currency spot
3. **Invest** at the foreign currency interest rate

### Step 1: Compute Present Value of Payable

First, compute the present value of the foreign currency payable:

```
PV of Payable = GBP 5,000,000 / (1 + U.K. Interest Rate)
              = GBP 5,000,000 / 1.065
              = GBP 4,694,836
```

If Boeing invests GBP 4,694,836 at 6.5% for one year, it will have exactly GBP 5,000,000 at maturity to pay Rolls-Royce.

### Step 2: Buy Pounds Spot

Convert dollars to pounds at the spot rate to acquire the amount needed for investment:

```
Dollar Amount = GBP 4,694,836 x $1.80/GBP
              = $8,450,705
```

### Step 3: Calculate Future Value of Dollar Cost

The future value of this dollar outlay (the dollar cost of the hedge):

```
Dollar Cost at Maturity = $8,450,705 x (1 + U.S. Interest Rate)
                        = $8,450,705 x 1.06
                        = $8,957,747
```

### Result

**Guaranteed dollar cost with money market hedge: $8,957,747**

---

## Method 3: Options Market Hedge for Payables

### The Approach

To hedge a foreign currency **payable**, Boeing needs to buy **call options** on the foreign currency (not put options).

**Why call options?** Boeing needs to **acquire** pounds to pay Rolls-Royce. A call option gives the right to **buy** the foreign currency.

### Option Contract Details

| Parameter | Value |
|-----------|-------|
| Contract type | Call option on GBP |
| Underlying amount | GBP 5,000,000 |
| Exercise (strike) price | $1.80/GBP |
| Option premium | $0.018 per pound |

### Option Premium Cost

```
Total Premium = GBP 5,000,000 x $0.018/GBP
              = $90,000
```

### Option Cost at Maturity (Time Value Adjusted)

```
Option Cost at Maturity = $90,000 x (1 + U.S. Interest Rate)
                        = $90,000 x 1.06
                        = $95,400
```

### Scenario 1: Pound Appreciates (S_T > $1.80/GBP)

If the pound appreciates above the strike price, Boeing will **exercise** the call option.

**Dollar Cost**:
```
Cost of Pounds = GBP 5,000,000 x $1.80/GBP = $9,000,000
Plus Option Cost = $95,400
Total Dollar Cost = $9,095,400
```

### Scenario 2: Pound Depreciates (S_T < $1.80/GBP)

If the pound depreciates below the strike price, Boeing will **let the option expire** and buy pounds in the spot market.

**Dollar Cost** (example: S_T = $1.70/GBP):
```
Cost of Pounds = GBP 5,000,000 x $1.70/GBP = $8,500,000
Plus Option Cost = $95,400
Total Dollar Cost = $8,595,400
```

### Result

Boeing is assured of paying **at most $9,095,400** (= $9,000,000 + $95,400) to secure GBP 5,000,000, or less if the pound depreciates.

**Maximum dollar cost with options hedge: $9,095,400**

---

## Exhibit 8.9: Summary of Hedging Strategies for Payables

| Strategy | Transactions | Outcomes |
|----------|--------------|----------|
| **Forward market hedge** | 1. Agree today to buy GBP 5,000,000 forward in one year | Assured of paying **$8,750,000** in one year; future spot rate irrelevant |
| | 2. In one year, pay $8,750,000 and receive GBP 5,000,000 from counterparty | |
| | 3. Deliver pounds to Rolls-Royce | |
| **Money market hedge** | 1. Borrow $8,450,705 and use to buy GBP 4,694,836 now | Assured of paying **$8,957,747** in one year; future spot rate irrelevant |
| | 2. Invest pounds at British interest rate | |
| | 3. In one year, collect GBP 5,000,000 and deliver to Rolls-Royce | |
| | 4. Pay off dollar loan with $8,957,747 | |
| **Options market hedge** | 1. Buy a call option on GBP 5,000,000 for $90,000 | Assured of paying **at most $9,095,400** or less if pound depreciates |
| | 2. In one year, decide whether to exercise based on spot rate | Boeing controls downside while retaining upside potential |

---

## Exhibit 8.10: Graphical Comparison for Payables

```
Dollar costs ($)
     |
$9,095,400 ============================================== Options hedge
$8,957,747 ----------------------------------------------- Money market hedge
$8,750,000 ----------------------------------------------- Forward hedge
     |                           \
     |                            \
     |                             \
$95,400    |                        \ Options (if not exercising)
     |     |                         \
     0-----+--------------------------+-----> S_T
           S_T* = $1.731         E = $1.80
```

### Key Observations

1. **Forward hedge** produces the lowest guaranteed cost ($8,750,000)
2. **Money market hedge** produces a higher guaranteed cost ($8,957,747)
3. **Options hedge** caps the maximum cost at $9,095,400 but allows lower costs if the pound depreciates

---

## Comparison of Hedging Strategies for Payables

### Forward vs. Money Market Hedge

The dollar cost using **money market hedge ($8,957,747) exceeds** the cost using **forward hedge ($8,750,000)**.

**Recommendation**: For payables, the **forward hedge is preferable** to the money market hedge in this example.

**Why?** Boeing wants to **minimize** the dollar cost, and the forward hedge provides a lower guaranteed cost.

### Forward vs. Options Hedge

| Future Spot Rate | Better Hedge |
|------------------|--------------|
| S_T < $1.731/GBP | Options hedge (lower dollar cost) |
| S_T > $1.731/GBP | Forward hedge (lower dollar cost) |
| S_T = $1.731/GBP | Indifferent |

### Break-Even Analysis: Forward vs. Options

To find the break-even spot rate, set the dollar costs equal:

**Forward Cost = Options Cost (when not exercising)**

```
$8,750,000 = (GBP 5,000,000 x S_T) + $95,400
GBP 5,000,000 x S_T = $8,750,000 - $95,400
GBP 5,000,000 x S_T = $8,654,600
S_T* = $8,654,600 / GBP 5,000,000
S_T* = $1.731/GBP
```

### Interpretation of Break-Even Rate

- If the firm expects S_T < $1.731/GBP, **options hedge** is preferable
- If the firm expects S_T > $1.731/GBP, **forward hedge** is preferable

---

## Important Differences: Receivables vs. Payables Hedging

| Aspect | Receivables | Payables |
|--------|-------------|----------|
| **Objective** | Maximize dollar proceeds | Minimize dollar cost |
| **Forward hedge** | Sell FC forward | Buy FC forward |
| **Money market hedge** | Borrow FC, invest DC | Borrow DC, invest FC |
| **Options hedge** | Buy put options | Buy call options |
| **Better outcome** | Higher proceeds | Lower cost |

---

## Cash Flow Analysis: Money Market Hedge for Payables

| Transaction | Current Cash Flow | Cash Flow at Maturity |
|-------------|-------------------|----------------------|
| 1. Borrow dollars | +$8,450,705 | -$8,957,747 |
| 2. Buy pounds spot | -$8,450,705 / +GBP 4,694,836 | - |
| 3. Invest in U.K. | -GBP 4,694,836 | +GBP 5,000,000 |
| 4. Pay Rolls-Royce | - | -GBP 5,000,000 |
| **Net cash flow** | **0** | **-$8,957,747** |

---

## Key Formulas for Payables

### Forward Hedge Dollar Cost

```
Dollar Cost = Forward Rate x FC Payable
```

### Money Market Hedge Dollar Cost

```
Dollar Cost = [FC Payable / (1 + i_foreign)] x Spot Rate x (1 + i_domestic)
```

### Options Hedge Maximum Dollar Cost

```
Maximum Cost = (Strike Price x FC Payable) + (Premium x FC Payable x (1 + i_domestic))
```

### Break-Even Spot Rate (Options vs. Forward)

```
Forward Cost = (FC Payable x S_T*) + Option Cost at Maturity
S_T* = (Forward Cost - Option Cost at Maturity) / FC Payable
```

---

## Summary Comparison Table

| Hedging Method | Guaranteed Dollar Cost | Notes |
|----------------|----------------------|-------|
| Forward Hedge | $8,750,000 | Lowest guaranteed cost; no flexibility |
| Money Market Hedge | $8,957,747 | Higher than forward; self-financing |
| Options Hedge | At most $9,095,400 | Flexible; can benefit from depreciation |

---

## When to Use Each Method for Payables

### Use Forward Hedge When:
- Certainty is paramount
- No strong view on currency appreciation
- Want lowest guaranteed cost

### Use Money Market Hedge When:
- Forward market unavailable or costly
- Interest rate differential is favorable
- Need immediate pound liquidity

### Use Options Hedge When:
- Expect foreign currency to depreciate
- Want protection from appreciation
- Willing to pay premium for flexibility
- Exposure is contingent (may not materialize)

---

## Key Takeaways

1. **For payables, the objective is to minimize cost** rather than maximize proceeds

2. **Use call options** (not puts) to hedge payables because you need the right to buy the foreign currency

3. **Forward hedge typically provides the lowest guaranteed cost** when IRP holds approximately

4. **Options provide a ceiling** on cost while allowing benefit from favorable depreciation

5. **Break-even analysis** determines which method is preferable for expected exchange rate scenarios

6. **Add option cost** to dollar cost when calculating total cost (not subtract as with receivables)
