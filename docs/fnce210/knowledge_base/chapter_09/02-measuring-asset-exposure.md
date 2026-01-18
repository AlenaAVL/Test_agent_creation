# Measuring Asset Exposure

## Overview

This section presents a rigorous framework for measuring asset exposure using regression analysis. Understanding how to quantify exposure is essential before implementing hedging strategies.

## The Regression Framework

### Basic Model

For a U.S. firm that owns an asset in Britain, the exposure can be measured by regressing the dollar value (P) of the British asset on the dollar/pound exchange rate (S).

**Equation 9.1:**
$$P = a + b \times S + e$$

Where:
- **P** = Dollar value of the foreign asset (P = S × P*)
- **S** = Exchange rate ($/£)
- **P*** = Local currency (pound) price of the asset
- **a** = Regression constant (intercept)
- **b** = Exposure coefficient
- **e** = Random error term with E(e) = 0

### Key Insight: Exposure is the Regression Coefficient

The regression coefficient **b** measures the **sensitivity** of the dollar value of the asset (P) to the exchange rate (S).

**Interpretation:**
- If **b = 0**: The dollar value of the asset is independent of exchange rate movements → **No exposure**
- If **b > 0**: The dollar value increases when the exchange rate increases → **Positive exposure**
- If **b < 0**: The dollar value decreases when the exchange rate increases → **Negative exposure**

### Statistical Definition of the Exposure Coefficient

The exposure coefficient is defined as:

$$b = \frac{Cov(P, S)}{Var(S)}$$

Where:
- **Cov(P, S)** = Covariance between the dollar value of the asset and the exchange rate
- **Var(S)** = Variance of the exchange rate

**Technical Note:** By construction, the covariance between the random error (residual) term and the exchange rate is zero: Cov(S, e) = 0.

## Numerical Examples: Three Cases

### Setup

Consider a U.S. firm that has an asset in Britain whose local currency price is random. Assume:
- Three possible states of the world
- Each state is equally likely to occur (probability = 1/3)
- The future local currency price and exchange rate depend on the realized state

### Exhibit 9.3: Measurement of Currency Exposure

| State | Probability | P* (£) | S ($/£) | P = S × P* ($) | Parameters |
|-------|-------------|--------|---------|----------------|------------|
| **A. Case 1** |||||
| 1 | 1/3 | £980 | $1.40 | $1,372 | Cov(P,S) = 34/3 |
| 2 | 1/3 | £1,000 | $1.50 | $1,500 | Var(S) = 0.02/3 |
| 3 | 1/3 | £1,070 | $1.60 | $1,712 | **b = £1,700** |
| Mean | | | $1.50 | $1,528 | |
| **B. Case 2** |||||
| 1 | 1/3 | £1,000 | $1.40 | $1,400 | Cov(P,S) = 0 |
| 2 | 1/3 | £933 | $1.50 | $1,400 | Var(S) = 0.02/3 |
| 3 | 1/3 | £875 | $1.60 | $1,400 | **b = 0** |
| Mean | | | $1.50 | $1,400 | |
| **C. Case 3** |||||
| 1 | 1/3 | £1,000 | $1.40 | $1,400 | Cov(P,S) = 20/3 |
| 2 | 1/3 | £1,000 | $1.50 | $1,500 | Var(S) = 0.02/3 |
| 3 | 1/3 | £1,000 | $1.60 | $1,600 | **b = £1,000** |
| Mean | | | $1.50 | $1,500 | |

---

## Case 1: Positive Correlation (High Exposure)

### Description
- Local currency price (P*) and exchange rate (S) are **positively correlated**
- When pound depreciates (S falls), local price also falls
- When pound appreciates (S rises), local price also rises

### Detailed Computations (Exhibit 9.4)

**Step 1: Computation of Means**

$$\bar{P} = \sum_i q_i P_i = \frac{1}{3}(1,372 + 1,500 + 1,712) = 1,528$$

$$\bar{S} = \sum_i q_i S_i = \frac{1}{3}(1.40 + 1.50 + 1.60) = 1.50$$

**Step 2: Computation of Variance and Covariance**

$$Var(S) = \sum_i q_i(S_i - \bar{S})^2$$

$$= \frac{1}{3}[(1.40 - 1.50)^2 + (1.50 - 1.50)^2 + (1.60 - 1.50)^2]$$

$$= \frac{1}{3}[0.01 + 0 + 0.01] = \frac{0.02}{3}$$

$$Cov(P, S) = \sum_i q_i(P_i - \bar{P})(S_i - \bar{S})$$

$$= \frac{1}{3}[(1,372 - 1,528)(1.40 - 1.50) + (1,500 - 1,528)(1.50 - 1.50) + (1,712 - 1,528)(1.60 - 1.50)]$$

$$= \frac{1}{3}[(-156)(-0.10) + (-28)(0) + (184)(0.10)]$$

$$= \frac{1}{3}[15.6 + 0 + 18.4] = \frac{34}{3}$$

**Step 3: Computation of the Exposure Coefficient**

$$b = \frac{Cov(P, S)}{Var(S)} = \frac{34/3}{0.02/3} = \frac{34}{0.02} = 1,700$$

### Interpretation

- **Exposure coefficient b = £1,700**
- This pound amount represents the sensitivity of the future dollar value of the British asset to random changes in exchange rate
- The U.S. firm faces a **substantial exposure** to currency risk
- The magnitude of exposure is expressed in **British pounds**

---

## Case 2: Perfect Negative Correlation (No Exposure)

### Description
- Local currency value is **perfectly negatively correlated** with the exchange rate
- The effect of exchange rate changes is **exactly offset** by movements in local currency price
- Dollar price of the asset is **totally insensitive** to exchange rate changes

### Computations
- When S = $1.40/£, P* = £1,000, so P = $1,400
- When S = $1.50/£, P* = £933, so P = $1,400
- When S = $1.60/£, P* = £875, so P = $1,400

**Result:** P = $1,400 regardless of the exchange rate

### Analysis
- **Cov(P, S) = 0** (no relationship between P and S)
- **b = 0** (zero exposure)

### Key Insight

> **The British asset is effectively denominated in terms of the dollar.**

Although this case may seem unrealistic, it demonstrates an important principle:

**Uncertain exchange rates or exchange risk does NOT necessarily constitute exchange exposure.**

Despite the fact that the future exchange rate is uncertain, the U.S. firm has **nothing at risk** in this case. Since there is no exposure, **no hedging is necessary**.

---

## Case 3: Fixed Local Currency Price (Transaction Exposure)

### Description
- Local currency price is **fixed** at £1,000
- This represents a **contractual cash flow** denominated in pounds
- This is a special case of economic exposure: **Transaction Exposure**

### Computations
- When S = $1.40/£, P = $1,400
- When S = $1.50/£, P = $1,500
- When S = $1.60/£, P = $1,600

### Analysis

$$Cov(P, S) = \frac{1}{3}[(1,400-1,500)(1.40-1.50) + (1,500-1,500)(1.50-1.50) + (1,600-1,500)(1.60-1.50)]$$

$$= \frac{1}{3}[10 + 0 + 10] = \frac{20}{3}$$

$$b = \frac{20/3}{0.02/3} = 1,000$$

### Key Insight

**Exposure coefficient b = £1,000**, which is exactly equal to the contractual cash flow fixed in pounds.

> **For transaction exposure, the exposure coefficient equals the magnitude of the contractual cash flow in foreign currency.**

Measurement of transaction exposure is thus very simple - it equals the foreign currency amount at risk.

---

## Comparison of Three Cases

| Feature | Case 1 | Case 2 | Case 3 |
|---------|--------|--------|--------|
| Local price (P*) | Variable, positively correlated with S | Variable, negatively correlated with S | Fixed at £1,000 |
| Dollar value (P) | Variable: $1,372-$1,712 | Constant: $1,400 | Variable: $1,400-$1,600 |
| Cov(P, S) | 34/3 | 0 | 20/3 |
| Exposure (b) | **£1,700** | **£0** | **£1,000** |
| Type of exposure | High operating exposure | No exposure (natural hedge) | Transaction exposure |
| Hedging needed? | Yes | No | Yes |

---

## Hedging Asset Exposure

### The Hedging Principle

Once the magnitude of exposure is known, the firm can hedge the exposure by **selling the exposure forward**.

### Variance Decomposition

Based on regression Equation 9.1, we can decompose the variability of the dollar value of the asset, Var(P), into two components:

**Equation 9.2:**
$$Var(P) = b^2 \times Var(S) + Var(e)$$

| Component | Description |
|-----------|-------------|
| **b²Var(S)** | Variability related to exchange rate changes (hedgeable) |
| **Var(e)** | Residual variability independent of exchange rates (not hedgeable) |

### Forward Hedge Mechanics

When the firm sells **b** pounds forward, the dollar proceeds received are:

$$\text{Proceeds from forward contract} = b \times (F - S)$$

Where:
- **F** = Forward exchange rate
- **S** = Spot rate realized on the maturity date

For each pound sold forward, the firm receives a dollar amount equal to (F - S).

---

## Exhibit 9.5: Consequences of Hedging Currency Exposure

### Part A: Case 1 (b = £1,700)

Assume: Forward exchange rate F = $1.50/£ (equal to expected future spot rate)

| Future Quantities | State 1 | State 2 | State 3 | Variance |
|-------------------|---------|---------|---------|----------|
| Local currency asset price (P*) | £980 | £1,000 | £1,070 | |
| Exchange rate (S) | $1.40 | $1.50 | $1.60 | |
| Dollar value (P = SP*) | $1,372 | $1,500 | $1,712 | **19,659** |
| Proceeds from forward contract | $170 | $0 | -$170 | |
| Dollar value of hedged position (HP) | $1,542 | $1,500 | $1,542 | **392** |

**Calculations for Forward Proceeds:**

- State 1: $1,700 × ($1.50 - $1.40) = $1,700 × $0.10 = **$170**
- State 2: $1,700 × ($1.50 - $1.50) = $1,700 × $0.00 = **$0**
- State 3: $1,700 × ($1.50 - $1.60) = $1,700 × (-$0.10) = **-$170**

**Hedged Position:**

- State 1: $1,372 + $170 = **$1,542**
- State 2: $1,500 + $0 = **$1,500**
- State 3: $1,712 - $170 = **$1,542**

### Variance Analysis for Case 1

| Position | Variance |
|----------|----------|
| Unhedged position Var(P) | 19,659 ($)² |
| Hedged position Var(HP) | 392 ($)² |
| **Reduction in variance** | **98%** |

**Key Result:** Much of the uncertainty regarding the future dollar value is associated with exchange rate uncertainty. Once hedged, most variability is eliminated.

**Residual Variability:**
$$Var(e) = 392 \text{ ($)²}$$

This residual variability is independent of exchange rate changes and **cannot be hedged** with forward contracts.

---

### Part B: Case 3 (b = £1,000)

| Future Quantities | State 1 | State 2 | State 3 | Variance |
|-------------------|---------|---------|---------|----------|
| Local currency asset price (P*) | £1,000 | £1,000 | £1,000 | |
| Exchange rate (S) | $1.40 | $1.50 | $1.60 | |
| Dollar value (P = SP*) | $1,400 | $1,500 | $1,600 | **6,667** |
| Proceeds from forward contract | $100 | $0 | -$100 | |
| Dollar value of hedged position (HP) | $1,500 | $1,500 | $1,500 | **0** |

**Calculations for Forward Proceeds:**

- State 1: $1,000 × ($1.50 - $1.40) = $1,000 × $0.10 = **$100**
- State 2: $1,000 × ($1.50 - $1.50) = $1,000 × $0.00 = **$0**
- State 3: $1,000 × ($1.50 - $1.60) = $1,000 × (-$0.10) = **-$100**

**Hedged Position:**

- State 1: $1,400 + $100 = **$1,500**
- State 2: $1,500 + $0 = **$1,500**
- State 3: $1,600 - $100 = **$1,500**

### Complete Hedging in Case 3

| Position | Variance |
|----------|----------|
| Unhedged position Var(P) | 6,667 ($)² |
| Hedged position Var(HP) | **0** ($)² |
| **Reduction in variance** | **100%** |

**Key Result:** When the local currency price is fixed (transaction exposure), **complete hedging is possible** - there is no residual variability.

> **The asset is effectively redenominated in terms of the dollar.**

The future dollar value becomes nonrandom at $1,500 across all states.

---

## Summary: Hedging Effectiveness

| Case | Exposure (b) | Unhedged Var | Hedged Var | Var(e) | Complete Hedge? |
|------|--------------|--------------|------------|--------|-----------------|
| Case 1 | £1,700 | 19,659 | 392 | 392 | No |
| Case 2 | £0 | 0 | 0 | 0 | N/A (no exposure) |
| Case 3 | £1,000 | 6,667 | 0 | 0 | **Yes** |

### Key Insights

1. **Case 1 (Operating Exposure):** Hedging significantly reduces but does not eliminate variance because local currency price is random

2. **Case 2 (No Exposure):** No hedging needed; natural hedge exists

3. **Case 3 (Transaction Exposure):** Perfect hedge is possible because only exchange rate uncertainty affects dollar value

---

## Practical Application: Steps to Hedge Asset Exposure

### Step 1: Estimate the Exposure Coefficient

Collect historical data on:
- Dollar value of the asset (P)
- Exchange rate (S)

Run regression: P = a + bS + e

The coefficient **b** is your exposure.

### Step 2: Determine Hedge Amount

Sell **b** units of foreign currency forward.

### Step 3: Select Hedge Instrument

Options include:
- Forward contracts
- Futures contracts
- Currency options

### Step 4: Monitor and Adjust

- Exposure may change over time
- Reestimate periodically
- Adjust hedge position accordingly

---

## Key Formulas Summary

| Formula | Description |
|---------|-------------|
| P = a + bS + e | Exposure regression model |
| b = Cov(P,S) / Var(S) | Exposure coefficient |
| Var(P) = b²Var(S) + Var(e) | Variance decomposition |
| Proceeds = b(F - S) | Forward contract proceeds |
| HP = P + b(F - S) | Hedged position value |

---

## Practice Problem

**Given:**
- Three equally likely states
- P* = {€800, €1,000, €1,200}
- S = {$1.10/€, $1.20/€, $1.30/€}

**Calculate:**
1. Dollar values P for each state
2. Mean values of P and S
3. Var(S) and Cov(P,S)
4. Exposure coefficient b
5. Variance of unhedged and hedged positions (assume F = $1.20/€)

**Solution approach:**
1. P₁ = $880, P₂ = $1,200, P₃ = $1,560
2. P̄ = $1,213.33, S̄ = $1.20
3. Var(S) = 0.02/3, Cov(P,S) = 68/3
4. b = €3,400
5. Apply hedging formulas as shown in Exhibit 9.5
