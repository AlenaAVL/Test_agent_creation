# Estimating the Future Expected Exchange Rate

## Introduction

To implement the APV framework for international capital budgeting, the financial manager must estimate future expected exchange rates ($\bar{S}_t$) for each year of the project's life. This section covers methodologies for forecasting these rates, with emphasis on the Purchasing Power Parity (PPP) approach.

---

## The PPP-Based Forecasting Method

### The Formula

One quick and simple way to estimate future expected spot rates is to rely on **Purchasing Power Parity (PPP)**:

$$\bar{S}_t = S_0 \frac{(1+\bar{\pi}_d)^t}{(1+\bar{\pi}_f)^t} \tag{18.8}$$

**Where:**
- $\bar{S}_t$ = Expected spot exchange rate for year $t$ (domestic currency per unit of foreign currency)
- $S_0$ = Current spot exchange rate
- $\bar{\pi}_d$ = Expected long-run annual inflation rate in the domestic (home) country of the MNC
- $\bar{\pi}_f$ = Expected long-run annual inflation rate in the foreign country

### Interpretation

- If domestic inflation > foreign inflation: The domestic currency depreciates ($\bar{S}_t$ increases over time)
- If domestic inflation < foreign inflation: The domestic currency appreciates ($\bar{S}_t$ decreases over time)
- If inflation rates are equal: Exchange rate remains constant

### Example Calculation

**Given:**
- Current spot rate: $S_0 = \$1.32/\text{\euro}1.00$
- U.S. inflation: $\bar{\pi}_d = 3\%$
- Eurozone inflation: $\bar{\pi}_f = 2.1\%$

**Calculate expected rates for years 1-5:**

| Year (t) | Formula | Expected Rate $\bar{S}_t$ |
|----------|---------|---------------------------|
| 1 | $1.32 \times (1.03)/(1.021)$ | $1.3316 |
| 2 | $1.32 \times (1.03)^2/(1.021)^2$ | $1.3434 |
| 3 | $1.32 \times (1.03)^3/(1.021)^3$ | $1.3552 |
| 4 | $1.32 \times (1.03)^4/(1.021)^4$ | $1.3672 |
| 5 | $1.32 \times (1.03)^5/(1.021)^5$ | $1.3792 |

The dollar is expected to depreciate against the euro because U.S. inflation (3%) exceeds Eurozone inflation (2.1%).

---

## Rationale for Using PPP

### Theoretical Foundation

PPP is based on the **law of one price**: identical goods should sell for the same price in different countries when expressed in a common currency. Over time, exchange rates should adjust to equalize purchasing power across countries.

### Advantages of PPP

| Advantage | Description |
|-----------|-------------|
| **Simplicity** | Easy to calculate and understand |
| **Conceptually satisfying** | Based on economic fundamentals |
| **Long-run validity** | Evidence supports PPP over extended periods |
| **No systematic bias** | If no bias expected, reasonable for forecasting |

### Limitations of PPP

| Limitation | Description |
|------------|-------------|
| **Short-run deviations** | PPP does not hold precisely in reality, especially short-term |
| **Transaction costs** | Tariffs, transport costs create deviations |
| **Non-tradable goods** | Services don't arbitrage internationally |
| **Capital flows** | Short-term rates affected by capital movements |

---

## When PPP Works Best

PPP tends to be a reasonable forecasting tool when:

1. **Long time horizons** are involved (capital budgeting typically spans years)
2. There is **no systematic bias** that would cause over- or under-estimation
3. The analyst seeks a **neutral baseline** forecast
4. **High inflation differentials** exist (PPP tends to hold better)

> **Key Insight**: Unless the financial manager suspects a systematic long-run bias in using PPP, it should prove to be an acceptable tool for exchange rate forecasting in capital budgeting.

---

## Alternative Forecasting Methods

### 1. Forward Rates / IRP Forecast

Use long-dated forward prices to estimate future expected spot rates.

**Formula based on Interest Rate Parity:**
$$F_t = S_0 \times \frac{(1+i_d)^t}{(1+i_f)^t}$$

**Advantages:**
- Market-based forecast
- Reflects current interest rate expectations
- Directly tradable

**Limitations:**
- Forward markets may not exist for all currencies
- Long-dated forwards may be illiquid
- Forward rates may include risk premiums

### 2. Econometric Models

Sophisticated statistical models using multiple economic variables.

**Variables often included:**
- Inflation differentials
- Interest rate differentials
- Current account balances
- GDP growth rates
- Money supply growth

### 3. Technical Analysis

Chart-based forecasting using historical price patterns.

**Generally not recommended** for long-term capital budgeting due to:
- Short-term focus
- Lack of economic foundation
- Questionable reliability over multi-year horizons

### 4. Professional Forecasts

Use forecasts from banks, economic consulting firms, or international organizations.

### Comparison of Methods

| Method | Best For | Time Horizon |
|--------|----------|--------------|
| PPP | Long-term projects | Years |
| Forward/IRP | Medium-term | Months to few years |
| Econometric | Medium-term | Quarters to years |
| Technical | Short-term | Days to weeks |

---

## The PPP Assumption and Project Evaluation

### Key Result: Perspective Equivalence

When PPP holds and all foreign cash flows can be legally repatriated, **it does not matter** whether capital budgeting analysis is done from:
- The parent firm's perspective, or
- The foreign subsidiary's perspective

This is because both exchange rate forecasts and discount rate conversions incorporate the **same differential in expected inflation rates**.

---

## Example 18.2: The PPP Assumption in Foreign Capital Expenditure Analysis

### Setup

| Parameter | Value |
|-----------|-------|
| Foreign subsidiary capital expenditure | FC 30 |
| Expected cash flow (local currency) | FC 80 |
| Economic life | 1 year |
| Foreign inflation | 4% per annum |
| U.S. inflation | 2% per annum |
| U.S. MNC cost of capital | 7.88% |
| Current spot rate | FC 2.00/$1.00 |

### Step 1: Calculate Foreign Subsidiary's Cost of Capital

Using the **Fisher equation**:
$$1 + K_f = \frac{(1 + K_d)(1 + \pi_f)}{(1 + \pi_d)}$$

$$1 + K_f = \frac{(1.0788)(1.04)}{(1.02)} = 1.10$$

Therefore, $K_f = 10\%$

### Step 2: Calculate NPV in Foreign Currency

$$NPV_{FC} = \frac{FC\ 80}{1.10} - FC\ 30 = FC\ 72.73 - FC\ 30 = FC\ 42.73$$

### Step 3: Forecast Exchange Rate Using PPP

$$S_1(FC/\$) = S_0 \times \frac{(1 + \pi_f)}{(1 + \pi_d)} = 2.00 \times \frac{1.04}{1.02} = 2.0392$$

### Step 4: Calculate NPV in U.S. Dollars

$$NPV_{\$} = \frac{FC\ 80 / 2.0392}{1.0788} - \frac{FC\ 30}{2.00}$$

$$NPV_{\$} = \frac{\$39.23}{1.0788} - \$15.00 = \$36.37 - \$15.00 = \$21.37$$

### Step 5: Verify Law of One Price

$$\frac{NPV_{FC}}{S_0(FC/\$)} = NPV_{\$}$$

$$\frac{FC\ 42.73}{2.00} = \$21.37\ \checkmark$$

The two perspectives give **identical results** when converted at the current spot rate.

---

## What Happens When PPP Fails?

### Scenario: Real Currency Depreciation

Suppose instead of the PPP-predicted rate of FC 2.0392/$1.00, the actual exchange rate turns out to be **FC 5.00/$1.00** (foreign currency depreciates in real terms versus the dollar).

**Recalculated NPV:**
$$NPV_{\$} = \frac{FC\ 80 / 5.00}{1.0788} - \frac{FC\ 30}{2.00}$$

$$NPV_{\$} = \frac{\$16.00}{1.0788} - \$15.00 = \$14.83 - \$15.00 = -\$0.17$$

**Result**: The project becomes **unprofitable** from the parent's perspective due to the unexpected currency depreciation.

### Key Insight

Exchange rate movements can **dramatically change** project profitability. This underscores the importance of:
- **Sensitivity analysis** on exchange rate assumptions
- **Hedging strategies** for significant currency exposures
- Understanding **economic exposure** (see Chapters 8-10)

---

## Practical Implementation Tips

### 1. Use Consistent Inflation Forecasts

Ensure inflation assumptions are:
- From reliable sources
- Consistent across the entire project life
- Updated as new information becomes available

### 2. Consider a Range of Scenarios

Rather than relying on a single point forecast:
- Calculate APV under different inflation/exchange rate scenarios
- Identify breakeven exchange rate levels
- Assess project sensitivity to currency movements

### 3. Compare PPP Forecasts to Market Rates

If forward rates are available:
- Compare PPP forecasts to market-implied rates
- Significant deviations may warrant investigation
- Consider using market rates as an alternative

### 4. Document Assumptions Clearly

For audit and review purposes:
- State inflation rate sources
- Show exchange rate calculation methodology
- Explain any deviations from standard PPP forecasting

---

## Summary

| Method | Formula | When to Use |
|--------|---------|-------------|
| **PPP** | $\bar{S}_t = S_0 (1+\bar{\pi}_d)^t/(1+\bar{\pi}_f)^t$ | Long-term forecasting, no systematic bias expected |
| **Forward/IRP** | $F_t = S_0 (1+i_d)^t/(1+i_f)^t$ | When forward markets exist, medium-term |

**Key Principle**: When PPP holds, analysis from parent and subsidiary perspectives yields equivalent results.

---

## Cross-References

- **Chapter 6**: International Parity Relationships - detailed PPP coverage
- **Previous Section**: [03-parent-firm-perspective.md](03-parent-firm-perspective.md) - Lessard's APV model
- **Next Section**: [05-centralia-case-study.md](05-centralia-case-study.md) - Complete case application
- **Chapters 8-10**: Foreign Exchange Exposure Management

---

*Key Equation for Reference:*
- PPP Exchange Rate Forecast: Equation 18.8
