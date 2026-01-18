# Forward Market Hedge

## Overview

The **forward market hedge** is perhaps the most direct and popular way of hedging transaction exposure. This section explains the mechanics, calculations, and decision framework for using forward contracts to hedge foreign currency receivables.

---

## The Basic Principle

### Hedging Foreign Currency Receivables

**General Rule**: The firm may **sell** its foreign currency receivables forward to eliminate exchange risk exposure.

### Hedging Foreign Currency Payables

**General Rule**: The firm may **buy** its foreign currency payables forward to eliminate exchange risk exposure.

---

## The Boeing Example: Setup

### Transaction Details

Boeing Corporation exported a landing gear of a Boeing 737 aircraft to British Airways and billed **GBP 10 million** payable in **one year**.

### Market Conditions

| Parameter | Value |
|-----------|-------|
| U.S. interest rate | 6.10% per annum |
| U.K. interest rate | 9.00% per annum |
| Spot exchange rate (S) | $1.50/GBP |
| Forward exchange rate (F) | $1.46/GBP (1-year maturity) |

### The Problem

When Boeing receives GBP 10 million in one year, it must convert the pounds into dollars at the spot exchange rate prevailing at that time. Since the future spot rate is unknown, the dollar proceeds are uncertain unless Boeing hedges.

---

## Forward Hedge Mechanics

### Step-by-Step Process

1. **Today**: Boeing sells GBP 10 million forward for delivery in one year, in exchange for U.S. dollars

2. **On Maturity Date**:
   - Boeing delivers GBP 10 million to the bank (counterparty)
   - Boeing receives $14,600,000 in return

### Calculation of Forward Proceeds

```
Forward Proceeds = Forward Rate x Foreign Currency Amount
                 = $1.46/GBP x GBP 10,000,000
                 = $14,600,000
```

### How the Hedge Works

- **Pound Receivable**: GBP 10,000,000 (from British Airways)
- **Pound Payable**: GBP 10,000,000 (to fulfill forward contract)
- **Net Pound Exposure**: GBP 0 (receivable exactly offset by payable)

Boeing uses the GBP 10 million received from British Airways to fulfill the forward contract.

---

## Exhibit 8.2: Forward Hedge vs. Unhedged Position

### Graphical Representation

```
Proceeds ($)
     |
     |                              Unhedged
     |                             position
     |                            /
     |                          /
     |                        /
$14,600,000 ================|===============  Forward
     |                      /|                hedge
     |                    /  |
     |                  /    |
     |                /      |
     |              /        |
     |            /          |
     |          /            |
     0---------+--------------+-------------> S_T
               F = $1.46
```

### Key Observations

1. **Forward hedge line**: Horizontal at $14,600,000 (constant regardless of spot rate)

2. **Unhedged position line**: Upward sloping (proceeds increase with higher spot rate)

3. **Intersection point**: At S_T = F = $1.46/GBP, both strategies yield the same proceeds

4. **Below forward rate**: Forward hedge yields higher proceeds than unhedged position

5. **Above forward rate**: Unhedged position yields higher proceeds (but at the cost of uncertainty)

---

## Gains and Losses from Forward Hedging

### The Gain/Loss Formula

The gain (or loss) from forward hedging is calculated as:

```
Gain = (F - S_T) x Foreign Currency Amount                    (Equation 8.1)
```

Where:
- F = Forward exchange rate
- S_T = Spot exchange rate on maturity date
- Foreign Currency Amount = GBP 10 million in this example

### Exhibit 8.3/8.4: Gains/Losses from Forward Hedge

| Spot Exchange Rate on Maturity Date (S_T) | Unhedged Position | Forward Hedge | Gains/Losses from Hedge |
|------------------------------------------|-------------------|---------------|-------------------------|
| $1.30 | $13,000,000 | $14,600,000 | +$1,600,000 |
| $1.40 | $14,000,000 | $14,600,000 | +$600,000 |
| $1.46 (= F) | $14,600,000 | $14,600,000 | $0 |
| $1.50 | $15,000,000 | $14,600,000 | -$400,000 |
| $1.60 | $16,000,000 | $14,600,000 | -$1,400,000 |

### Graphical Illustration of Gains/Losses

```
Gains/Losses ($)
     |
$14,600,000   Maximum theoretical gain
     |        (if pound becomes worthless)
     |
     |  Gains
     |        \
     0---------+-----------------------> S_T
     |         F = $1.46
     |              \
     |  Losses       \
     |                \
     |                 \ (No limit to potential losses)
```

### Key Observations

1. **Gain is positive**: When F > S_T (forward rate exceeds realized spot rate)
2. **Loss occurs**: When F < S_T (forward rate is less than realized spot rate)
3. **Maximum gain**: Theoretically $14.6 million (if pound becomes worthless) - unlikely
4. **Potential losses**: No upper limit (if pound appreciates significantly)

---

## Ex Post vs. Ex Ante Analysis

### Important Distinction

The gain/loss analysis above is **ex post** (after the fact). No one knows for sure what the future spot rate will be beforehand. The firm must decide whether to hedge **ex ante** (before the fact).

---

## Decision Framework: Three Scenarios

To help the firm decide whether to hedge, consider three alternative scenarios based on the firm's **expected future spot exchange rate** (S̄_T):

### Scenario 1: S̄_T ≈ F (Expected spot rate equals forward rate)

**Condition**: Firm expects future spot rate to be approximately equal to the forward rate.

**Analysis**:
- Expected gains or losses from hedging are approximately zero
- Forward hedging eliminates exchange exposure

**Recommendation**: **Hedge** as long as the firm is risk-averse
- The firm can eliminate foreign exchange exposure **without sacrificing any expected dollar proceeds**
- This scenario is valid when the forward exchange rate is an **unbiased predictor** of the future spot rate

### Scenario 2: S̄_T < F (Expected spot rate less than forward rate)

**Condition**: Firm expects the foreign currency to depreciate more than the forward rate suggests.

**Analysis**:
- The firm expects a **positive gain** from forward hedging
- Hedging both eliminates risk AND increases expected proceeds

**Recommendation**: **Strongly hedge**
- The firm expects to increase dollar proceeds while eliminating exchange exposure
- Note: This scenario implies the firm's management **disagrees with the market's consensus forecast** as reflected in the forward rate

### Scenario 3: S̄_T > F (Expected spot rate greater than forward rate)

**Condition**: Firm expects the foreign currency to appreciate more than the forward rate suggests.

**Analysis**:
- Forward hedging eliminates exposure but at the cost of **reduced expected dollar proceeds**
- The firm must trade off certainty against expected value

**Recommendation**: **Hedge decision depends on risk aversion**
- Despite lower expected proceeds, the firm may still hedge
- The more **risk-averse** the firm is, the more likely it is to hedge
- The reduction in expected dollar proceeds can be viewed as an "**insurance premium**" paid for avoiding exchange risk

---

## Summary: Forward Hedge Characteristics

### Key Features

| Characteristic | Description |
|----------------|-------------|
| **Guaranteed proceeds** | $14,600,000 regardless of exchange rate movements |
| **Upfront cost** | None (zero upfront cost) |
| **Upside potential** | Eliminated (cannot benefit from pound appreciation) |
| **Downside protection** | Complete (protected from pound depreciation) |
| **Flexibility** | None (obligated to deliver at forward rate) |

### Boeing Example Summary

When Boeing uses a forward hedge:
- Dollar proceeds become **guaranteed at $14,600,000**
- Future spot exchange rate becomes **irrelevant** to Boeing
- Exchange rate uncertainty is **completely eliminated**
- There is **no upfront cost** to enter the forward contract

---

## Forward Contracts vs. Futures Contracts

While futures contracts can also be used for hedging, **forward contracts are more suitable** for hedging purposes for two reasons:

### 1. Standardization Issue

| Forward Contracts | Futures Contracts |
|-------------------|-------------------|
| Tailor-made to firm's specific needs | Standardized (contract size, delivery date) |
| Exact match to exposure | Only approximate hedge possible |

### 2. Marking-to-Market Issue

| Forward Contracts | Futures Contracts |
|-------------------|-------------------|
| Single settlement at maturity | Daily marking-to-market |
| No interim cash flows | Interim cash flows must be managed |
| Cash flow certainty | Must invest gains/cover losses at uncertain rates |

**Result**: With futures, exact hedging is more difficult due to:
- Contract standardization
- Interim cash flow uncertainty

---

## Practical Considerations

### When Forward Hedging is Most Appropriate

1. **Certain exposures**: When the amount and timing of the foreign currency cash flow are known with certainty

2. **Risk-averse firms**: When eliminating uncertainty is more important than preserving upside potential

3. **Budget certainty needed**: When the firm needs to lock in specific dollar amounts for planning purposes

4. **No strong currency view**: When the firm has no particular view on future exchange rate movements

### Limitations of Forward Hedging

1. **Opportunity cost**: Cannot benefit from favorable exchange rate movements

2. **Commitment**: Must deliver even if circumstances change (exposure disappears)

3. **Counterparty risk**: Depends on the creditworthiness of the forward contract counterparty

4. **Availability**: May not be available for all currency pairs or maturities

---

## Key Formulas Summary

### Forward Hedge Proceeds (Receivables)

```
Dollar Proceeds = Forward Rate x Foreign Currency Receivable
```

### Forward Hedge Cost (Payables)

```
Dollar Cost = Forward Rate x Foreign Currency Payable
```

### Gain/Loss from Forward Hedge

```
Gain = (F - S_T) x Foreign Currency Amount
```

Where:
- F = Forward exchange rate
- S_T = Realized spot exchange rate at maturity

---

## Key Takeaways

1. **Forward hedge completely eliminates exchange rate uncertainty** but at the cost of giving up any upside potential

2. **No upfront cost** is required to enter a forward contract

3. **The hedging decision** should consider the firm's expected spot rate relative to the forward rate and the firm's risk tolerance

4. **Forward contracts are superior to futures** for hedging specific exposures due to customization and lack of interim cash flows

5. **If the forward rate is an unbiased predictor** of the future spot rate, forward hedging is costless in expected value terms
