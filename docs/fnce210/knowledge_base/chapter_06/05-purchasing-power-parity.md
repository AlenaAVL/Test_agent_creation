# Purchasing Power Parity (PPP)

## Definition

**Purchasing Power Parity (PPP)** states that the exchange rate between currencies of two countries should be equal to the ratio of the countries' price levels.

When the **Law of One Price** is applied internationally to a **standard consumption basket**, we obtain PPP.

## Historical Background

### Origins

| Period | Development |
|--------|-------------|
| **16th Century** | Basic idea originated with scholars at the **University of Salamanca** (oldest university in Spain) |
| **Context** | Following conquest of the Americas, Spain experienced gold influx → domestic inflation → depreciation of Spanish escudo |
| **19th Century** | Espoused by classical economists like **David Ricardo** |
| **1920s** | **Gustav Cassel** (Swedish economist) formulated PPP in modern form and popularized it |

### Historical Context for Popularization

In the 1920s, many countries experienced **hyperinflation**:
- Germany
- Hungary
- Soviet Union

As purchasing power of these currencies sharply declined, they also **depreciated sharply** against stable currencies (like USD). PPP became popular against this backdrop.

---

## Absolute Version of PPP

### Formal Statement (Equation 6.13)

$$\boxed{S = \frac{P_\$}{P_£}}$$

Where:
- $S$ = Exchange rate (dollar price of one pound, $/£)
- $P_\$$ = Dollar price of the standard consumption basket in the United States
- $P_£$ = Pound price of the same basket in the United Kingdom

### Interpretation

The exchange rate should equal the **ratio of price levels** between two countries.

### Example Calculation

**Given:**
- Standard basket costs $225 in the United States
- Same basket costs £150 in the United Kingdom

**PPP-implied exchange rate:**
$$S = \frac{\$225}{£150} = \$1.50/£$$

**If U.S. price is higher ($300):**
$$S = \frac{\$300}{£150} = \$2.00/£$$

Higher U.S. prices → Dollar should be worth less (higher S)

### Alternative Expression

Rewriting Equation 6.13:
$$P_\$ = S \times P_£$$

**Interpretation:** The dollar price of the basket in the U.S. ($P_\$$) must equal the dollar price of the basket in the U.K. ($S \times P_£$).

> **PPP requires that the price of the standard consumption basket be the same across countries when measured in a common currency.**

### Connection to Law of One Price

PPP is the **manifestation of the Law of One Price** applied to the standard consumption basket.

---

## Relative Version of PPP

### Motivation

Even if absolute price levels differ (absolute PPP doesn't hold), the **rate of change** in exchange rates may still track inflation differentials.

### Formal Statement (Equation 6.14)

$$\boxed{e = \frac{\pi_\$ - \pi_£}{1 + \pi_£} \approx \pi_\$ - \pi_£}$$

Where:
- $e$ = Rate of change in the exchange rate
- $\pi_\$$ = Inflation rate in the United States
- $\pi_£$ = Inflation rate in the United Kingdom

### Derivation

Starting from absolute PPP at two points in time:

**Time 0:** $S_0 = P_{\$,0}/P_{£,0}$

**Time 1:** $S_1 = P_{\$,1}/P_{£,1}$

The rate of change in exchange rate:
$$1 + e = \frac{S_1}{S_0} = \frac{P_{\$,1}/P_{£,1}}{P_{\$,0}/P_{£,0}} = \frac{P_{\$,1}/P_{\$,0}}{P_{£,1}/P_{£,0}} = \frac{1 + \pi_\$}{1 + \pi_£}$$

Solving for $e$:
$$e = \frac{(1 + \pi_\$) - (1 + \pi_£)}{1 + \pi_£} = \frac{\pi_\$ - \pi_£}{1 + \pi_£}$$

For small inflation rates, this approximates to:
$$e \approx \pi_\$ - \pi_£$$

### Example

**Given:**
- U.S. inflation: 6% per year
- U.K. inflation: 4% per year

**Relative PPP prediction:**
$$e \approx 6\% - 4\% = 2\%$$

The pound should **appreciate** against the dollar by about 2% per year.

### Key Insight

> Even if absolute PPP does not hold, relative PPP may hold.

---

## General Versions of PPP

Using $P^*$ and $\pi^*$ to denote foreign price and foreign inflation rate:

### General Absolute PPP

$$S = \frac{P_\$}{P^*}$$

### General Relative PPP

$$e = \frac{\pi_\$ - \pi^*}{1 + \pi^*} \approx \pi_\$ - \pi^*$$

---

## The Big Mac Index

### Overview

As a **lighthearted guide** to the "correct" level of exchange rates, *The Economist* magazine compiles local prices of Big Macs worldwide and computes the **"Big Mac PPP"**.

**Website:** www.economist.com/content/big-mac-index

### Why the Big Mac?

The Big Mac is ideal for PPP analysis because:
- **Standardized product**: 7 ingredients, produced identically
- **Available globally**: 36,000+ restaurants in 100+ countries
- **Includes tradables and nontradables**: Labor, rent, ingredients
- **Easy to compare**: Single, clearly-defined product

### Calculating Big Mac PPP

$$\text{Big Mac PPP} = \frac{\text{Local Big Mac Price (local currency)}}{\text{U.S. Big Mac Price (dollars)}}$$

### Example: China (January 2019)

| Variable | Value |
|----------|-------|
| U.S. Big Mac price | $5.58 |
| China Big Mac price | 20.9 yuan |
| Big Mac PPP | 20.9/5.58 = **3.75 yuan/$** |
| Actual exchange rate | **6.85 yuan/$** |

**Conclusion:** Yuan is **undervalued** against dollar

$$\text{Undervaluation} = \frac{6.85 - 3.75}{6.85} \times 100\% = 45\%$$

### Example: Switzerland (January 2019)

| Variable | Value |
|----------|-------|
| U.S. Big Mac price | $5.58 |
| Swiss Big Mac price | SFr 6.50 |
| Big Mac PPP | 6.50/5.58 = **1.16 SFr/$** |
| Actual exchange rate | **0.98 SFr/$** |

**Conclusion:** Swiss franc is **overvalued** against dollar

$$\text{Overvaluation} = \frac{0.98 - 1.16}{0.98} \times 100\% = -18\% \text{ (i.e., 18% overvalued)}$$

### The Hamburger Standard Table (January 2019)

| Country | Local Price | Price in USD | Implied PPP | Actual Rate | Under(-)/Over(+) |
|---------|-------------|--------------|-------------|-------------|------------------|
| United States | $5.58 | $5.58 | 1.00 | 1.00 | 0% |
| Argentina | Peso 75 | $2.00 | 13.44 | 37.46 | -64% |
| Australia | A$ 6.1 | $4.35 | 1.09 | 1.40 | -22% |
| Brazil | Real 16.9 | $4.55 | 3.03 | 3.72 | -19% |
| Britain | £3.19 | $4.07 | 0.57 | 0.78 | -27% |
| Canada | C$ 6.77 | $5.08 | 1.21 | 1.33 | -9% |
| China | Yuan 20.9 | $3.05 | 3.75 | 6.85 | -45% |
| Euro area | €4.05 | $4.64 | 0.73 | 0.87 | -17% |
| India | Rupee 178 | $2.55 | 31.90 | 69.69 | -54% |
| Japan | ¥390 | $3.60 | 69.89 | 108.44 | -36% |
| Mexico | Peso 49 | $2.54 | 8.78 | 19.31 | -55% |
| Russia | Ruble 110.17 | $1.65 | 19.74 | 66.69 | -70% |
| South Africa | Rand 31 | $2.24 | 5.56 | 13.87 | -60% |
| South Korea | Won 4,500 | $4.02 | 806.45 | 1118.60 | -28% |
| Switzerland | SFr 6.50 | $6.62 | 1.16 | 0.98 | +19% |
| Turkey | Lira 10.75 | $2.00 | 1.93 | 5.38 | -64% |

### Interpretation of Big Mac Index

| Condition | Meaning | Implication |
|-----------|---------|-------------|
| Under (-) | Currency undervalued | May appreciate in long run |
| Over (+) | Currency overvalued | May depreciate in long run |

### Limitations of Big Mac Index

1. **Non-tradable components**: Local labor, rent not arbitrageable
2. **Tax differences**: VAT varies by country
3. **Market positioning**: McDonald's may price differently based on local strategy
4. **Product variations**: Some ingredients may differ
5. **Not a perfect basket**: Single product vs. broad consumption basket

### Long-Term Predictive Power

From *The Economist*:
> "An analysis of data going back to 1986 shows that currencies deemed undervalued by the Big Mac index tend to strengthen, on average, in the subsequent ten years (and vice versa)."

---

## PPP as Equilibrium Exchange Rate

### Using PPP as Benchmark

PPP provides a way of defining the **equilibrium exchange rate**:

1. **Currency valuation**: Is currency over/undervalued?
2. **Long-term forecasting**: Where should exchange rate move?
3. **International comparisons**: Comparing GDP across countries

### Example Applications

| Application | How PPP is Used |
|-------------|-----------------|
| Currency valuation | Compare actual rate to PPP rate |
| Investment decisions | Identify potentially mispriced currencies |
| MNC planning | Forecast long-term exchange rate trends |
| Economic analysis | Convert GDP to common currency for comparison |

---

## Comparison: Absolute vs. Relative PPP

| Feature | Absolute PPP | Relative PPP |
|---------|--------------|--------------|
| **Focus** | Price levels | Price changes (inflation) |
| **Formula** | $S = P_\$/P^*$ | $e \approx \pi_\$ - \pi^*$ |
| **Requirements** | Identical baskets, no trade barriers | Consistent inflation measurement |
| **Empirical support** | Weak | Moderate (better long-term) |
| **Practical use** | Currency valuation | Exchange rate forecasting |

---

## Why PPP May Not Hold

### Barriers to International Commodity Arbitrage

1. **Transportation costs**: Shipping goods is expensive
2. **Tariffs and quotas**: Trade barriers increase costs
3. **Non-tradable goods**: Services cannot be shipped
4. **Product differentiation**: Goods not perfectly identical
5. **Sticky prices**: Prices adjust slowly

### Detailed Discussion in Next Section

The empirical evidence on PPP and reasons for deviations are covered in detail in the next section on [PPP Evidence and Real Exchange Rates](06-ppp-evidence-and-real-exchange-rates.md).

---

## Summary

| Concept | Key Point |
|---------|-----------|
| **Absolute PPP** | Exchange rate = ratio of price levels |
| **Relative PPP** | Exchange rate change ≈ inflation differential |
| **Foundation** | Law of One Price applied to consumption basket |
| **Big Mac Index** | Practical PPP application using hamburger prices |
| **Use case** | Benchmark for currency valuation |
| **Empirical validity** | Mixed - better in long run |

---

## Key Formulas

| Formula | Description |
|---------|-------------|
| $S = P_\$/P^*$ | Absolute PPP |
| $e \approx \pi_\$ - \pi^*$ | Relative PPP (approximation) |
| $e = (\pi_\$ - \pi^*)/(1 + \pi^*)$ | Relative PPP (exact) |

---

## Review Questions

1. State the absolute and relative versions of PPP.
2. Explain the historical context that led to PPP becoming popular in the 1920s.
3. Calculate the PPP-implied exchange rate if a basket costs $500 in the U.S. and €400 in Europe.
4. If U.S. inflation is 3% and Japanese inflation is 1%, what exchange rate change does relative PPP predict?
5. Using the Big Mac Index data, determine whether the British pound is over or undervalued.
6. Why might the Big Mac Index give different results than PPP based on a broad consumption basket?

---

*Previous: [Currency Carry Trade and IRP Deviations](04-currency-carry-trade-and-irp-deviations.md)*

*Next: [PPP Evidence and Real Exchange Rates](06-ppp-evidence-and-real-exchange-rates.md)*
