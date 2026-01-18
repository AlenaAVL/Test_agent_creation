# The Hedging Decision in a High-Rate Environment (2025)
## FNCE210 Week 6 Supplementary Material

---

## Overview

The 2022-2025 interest rate hiking cycle fundamentally changed the FX hedging landscape. With US rates at 4.25-4.50% while Europe, Japan, and Switzerland remain at 0.5-2.1%, hedging costs have risen dramatically for non-USD investors. This case study examines how rate differentials affect hedging decisions, why hedge ratios are declining globally, and how corporate treasuries are adapting their strategies.

---

## Part 1: The Cost of Hedging in 2025

### Interest Rate Differentials Create Hedging Costs

**Central Bank Rates (December 2025):**

| Currency | Central Bank | Rate | vs. USD |
|----------|--------------|------|---------|
| USD | Federal Reserve (SOFR) | 4.25-4.50% | - |
| EUR | ECB (ESTR) | 2.00-2.10% | -2.25% |
| GBP | Bank of England (SONIA) | 3.75% | -0.60% |
| JPY | Bank of Japan | 0.50-0.75% | -3.75% |
| CHF | Swiss National Bank (SARON) | 0.50% | -3.85% |

### How Rate Differentials Become Hedging Costs

**Interest Rate Parity (IRP) Formula:**
```
F/S = (1 + i_domestic) / (1 + i_foreign)

Where:
- F = Forward rate
- S = Spot rate
- i_domestic = Home country interest rate
- i_foreign = Foreign country interest rate
```

**Example: Japanese Investor Hedging USD Assets**

```
Scenario: Japanese pension fund holds $100 million US equities
          Wants to hedge USD/JPY exposure for 1 year

Market Data:
- Spot USD/JPY: 150.00
- Japan rate: 0.60%
- US rate: 4.35%

IRP-Implied Forward:
F = 150.00 × (1.0060) / (1.0435) = 144.61

Forward Points: 144.61 - 150.00 = -539 pips

Hedging Mechanics:
- Sell $100M forward at 144.61
- Lock in ¥14.461 billion

Hedging "Cost":
- If USD unchanged at 150, would have ¥15.0 billion
- Locked in ¥14.461 billion
- "Cost" = (150 - 144.61) / 150 = 3.59% (annualized ~3.6%)
```

### Asymmetric Hedging Economics

**Critical Insight:** Hedging cost depends on direction of capital flow.

| Investor Base | Investment Direction | Hedging Impact |
|---------------|---------------------|----------------|
| Japanese → US | Buy USD, hedge back to JPY | **COST** (~3.75% annually) |
| US → Japan | Buy JPY, hedge back to USD | **GAIN** (~3.75% annually) |
| European → US | Buy USD, hedge back to EUR | **COST** (~2.25% annually) |
| US → Europe | Buy EUR, hedge back to USD | **GAIN** (~2.25% annually) |

---

## Part 2: The Declining Hedge Ratio Phenomenon

### Global Hedge Ratio Trends

**BIS Bulletin 105 Findings:**

| Investor Group | 2021 Hedge Ratio | 2024 Hedge Ratio | Change |
|----------------|------------------|------------------|--------|
| Japanese institutional | 60% | 40% | -20pp |
| Taiwanese insurers | ~75% | ~65% | -10pp |
| European pensions | ~70% | ~55% | -15pp |

### Why Are Hedge Ratios Declining?

**1. Direct Cost Calculation:**

Japanese investor example:
- USD exposure: $10 billion
- Hedge cost: ~3.75% annually
- Direct cost: ~$375 million per year

At this cost, hedging only makes sense if expected USD depreciation exceeds 3.75%.

**2. Opportunity Cost During USD Appreciation:**

2021-2024 Period:
- USD appreciated significantly against JPY, EUR
- Hedged portfolios missed currency gains
- Unhedged portfolios outperformed

**3. Changed Risk-Return Calculation:**

```
Expected Return (Hedged) = Asset Return - Hedging Cost
Expected Return (Unhedged) = Asset Return + Expected FX Gain/Loss

If E(FX) > -Hedging Cost: Don't hedge
If E(FX) < -Hedging Cost: Hedge
```

### The Japanese Institutional Investor Case

**Detailed Analysis:**

```
Japanese Life Insurance Company
- US Treasury holdings: $50 billion
- Historical hedge ratio: 60%
- Annual hedging cost at 3.75%: $1.125 billion

Decision Framework:
1. If USD expected to appreciate >3.75%: Don't hedge
2. If USD expected to depreciate <3.75%: Hedge
3. If uncertain: Partial hedge

2024 Decision:
- Reduced hedge ratio from 60% to 40%
- Saved ~$375 million in hedging costs
- Accepted more currency volatility
```

---

## Part 3: Strategic Responses to High Hedging Costs

### Strategy 1: Selective Hedging

**Approach:** Hedge only when currency view is unfavorable.

```
Decision Matrix:

| Currency View | Volatility | Action |
|---------------|------------|--------|
| Bearish | High | Full hedge |
| Bearish | Low | Partial hedge |
| Neutral | High | Partial hedge |
| Neutral | Low | No hedge |
| Bullish | Any | No hedge |

Implementation:
- Use FX forecasting models
- Combine fundamental and technical analysis
- Regular review (monthly/quarterly)
```

**Risk:** Speculation disguised as risk management.

### Strategy 2: Layered Hedging Programs

**Approach:** Spread hedging over time to average costs.

```
Rolling Hedge Example:
Month 1: Hedge 25% of Q2 exposure
Month 2: Hedge 50% of Q2 exposure
Month 3: Hedge 75% of Q2 exposure
Month 4: Hedge 100% of Q2 exposure

Benefits:
- Averages forward rates over time
- Reduces timing risk
- Smooths hedging costs
```

### Strategy 3: Zero-Cost Collar Structures

**Approach:** Eliminate premium by selling optionality.

```
Zero-Cost Collar (EUR Receivable):
- Buy EUR put at E₁ = $1.02 (floor)
- Sell EUR call at E₂ = $1.08 (cap)
- Net premium: $0

Outcomes:
| EUR/USD | Action | Effective Rate |
|---------|--------|----------------|
| <$1.02 | Exercise put | $1.02 |
| $1.02-$1.08 | Both expire | Spot |
| >$1.08 | Call assigned | $1.08 |

Trade-off:
- No upfront cost
- Known range of outcomes
- Give up upside beyond cap
```

**2025 Trend:** BNP Paribas doubled collar volume with corporates in H1 2025.

### Strategy 4: Currency Overlay Programs

**Approach:** Separate currency management from asset management.

```
Traditional Approach:
Asset Manager → Manages assets AND currency

Currency Overlay:
Asset Manager → Manages assets only
Currency Manager → Manages currency exposure separately

Benefits:
- Specialized expertise
- Better execution
- Performance attribution clarity
```

### Strategy 5: Natural Hedging Enhancement

**Approach:** Match revenues and costs in same currency.

```
Implementation Options:
1. Shift production to revenue markets
   - Toyota: 50%+ Americas vehicles made in Americas

2. Source from revenue currency countries
   - Buy materials in USD if revenues in USD

3. Finance in revenue currency
   - USD debt for USD revenue streams

4. Invoice in home currency
   - Shifts risk to counterparty
```

---

## Part 4: Current Corporate Hedging Landscape

### Global Hedging Adoption (2025)

**MillTechFX Corporate Hedging Monitor:**

| Region | Hedging Adoption | Hedge Ratio |
|--------|-----------------|-------------|
| Europe | 86% | 49% |
| North America | 78% | 49% |
| UK | 81% | 45% |
| Global Average | 81% | 48% |

**Key Finding:** 76% of UK/US corporates faced losses from unhedged risk in 2024.

### Hedging Instrument Preferences

**Forward Contracts:**
- Most common instrument
- Zero upfront cost
- Complete certainty
- No upside preservation

**FX Options:**
- Growing popularity (BNP doubled volume)
- Premium cost
- Preserves upside
- Flexibility for contingent exposures

**Collars:**
- Increasing use in 2025
- Zero or low cost
- Range of outcomes
- Suitable for cost-conscious treasuries

### Best Practices for 2025

**1. Proactive Risk Management:**
- Don't just react to exposures
- Forecast and plan ahead
- Regular strategy review

**2. Sophisticated Cost-Benefit Analysis:**
- Consider hedging cost explicitly
- Model different scenarios
- Include opportunity cost

**3. Flexible Instruments:**
- Match instrument to exposure certainty
- Options for contingent exposures
- Forwards for certain cash flows

**4. Rolling Programs:**
- Avoid concentrated timing risk
- Smooth hedging costs
- Maintain continuous coverage

---

## Part 5: Quantitative Framework

### Break-Even Analysis for Hedging Decision

**Formula:**
```
Hedge if: E(S_T) - S × (1 + i_d)/(1 + i_f) < -Risk Premium

Where:
- E(S_T) = Expected future spot rate
- S = Current spot rate
- i_d = Domestic interest rate
- i_f = Foreign interest rate
- Risk Premium = Value of reducing volatility
```

### Example: Should European Investor Hedge USD?

```
Data (December 2025):
- Spot EUR/USD: 1.0500
- US SOFR: 4.35%
- EUR ESTR: 2.10%
- 1-Year Forward: 1.0275

Hedging Cost:
(1.0500 - 1.0275) / 1.0500 = 2.14% annually

Decision Framework:
- If expect USD to depreciate >2.14%: Hedge
- If expect USD to depreciate <2.14%: Don't hedge
- If uncertain: Consider partial hedge or options

Break-Even:
EUR/USD must fall below 1.0275 for hedge to add value
From 1.0500, that's a 2.14% depreciation
```

### Sensitivity Analysis Template

| USD Move | Unhedged Return Impact | Hedged Return | Better Choice |
|----------|------------------------|---------------|---------------|
| USD +5% | +5% | -2.14% (cost) | Unhedged |
| USD +2% | +2% | -2.14% (cost) | Unhedged |
| USD 0% | 0% | -2.14% (cost) | Unhedged |
| USD -2% | -2% | -2.14% (cost) | ~Indifferent |
| USD -5% | -5% | -2.14% (cost) | Hedged |
| USD -10% | -10% | -2.14% (cost) | Hedged |

---

## Discussion Questions

1. **Cost-Benefit Trade-off:** Japanese investors pay ~3.75% annually to hedge USD exposure. At what expected USD depreciation does hedging become worthwhile? What if the investor is extremely risk-averse?

2. **Declining Hedge Ratios:** Japanese institutional investors reduced hedge ratios from 60% to 40% during 2021-2024. Given that USD appreciated significantly during this period, was this the right decision? Why might they have done it anyway?

3. **Asymmetric Economics:** A US investor hedging EUR investments actually earns a positive return from hedging (~2.25% annually), while a European investor hedging USD pays ~2.25%. How should this asymmetry affect investment and hedging decisions?

4. **Collar Trade-offs:** Zero-cost collars eliminate premium but cap upside. When is this trade-off appropriate? When should a company pay the premium for an outright option instead?

5. **Natural vs. Financial Hedging:** Toyota manufactures in multiple countries to create natural hedges. What are the advantages of this approach versus financial hedging? What are the limitations?

6. **Forecasting and Hedging:** If hedge ratios should depend on currency forecasts, are companies effectively speculating rather than hedging? How can treasuries distinguish between prudent adjustment and speculation?

---

## Key Formulas Reference

### Forward Pricing (IRP)
```
F = S × (1 + i_d)/(1 + i_f)
```

### Hedging Cost Calculation
```
Annual Hedging Cost = (S - F)/S × (360/days) × 100%
Approximation: i_d - i_f
```

### Break-Even Currency Move
```
Break-Even = Forward Rate / Spot Rate - 1
           = [(1 + i_d)/(1 + i_f)] - 1
```

### Collar Payoff
```
Floor = Max(Spot, E_put) - Premium_net
Ceiling = Min(Spot, E_call) - Premium_net
If zero-cost: Premium_net = 0
```

---

## Sources

### Institutional Reports

- Bank for International Settlements. "BIS Bulletin No. 105: US dollar's slide in April 2025: The role of FX hedging." https://www.bis.org/publ/bisbull105.pdf

- MillTechFX. "Corporate Hedging Monitor Q4 2024." https://milltech.com/resources/currency-insight-and-education/the-milltechfx-corporate-hedging-monitor-q4-2024

### Industry Analysis

- AlixPartners. "Navigating FX Hedging in 2025: Strategies for a Turbulent Market." https://www.alixpartners.com/insights/102kxw9/navigating-fx-hedging-in-2025-strategies-for-a-turbulent-market/

- The Global Treasurer. "Proactive Hedging in an Era of Geopolitical & Monetary Instability." May 2025. https://www.theglobaltreasurer.com/2025/05/22/proactive-fx-hedging-strategies-instability/

- BNP Paribas. "FX Options: Managing Market Uncertainty in 2025." https://globalmarkets.cib.bnpparibas/fx-options-managing-market-uncertainty/

### Financial Data

- Chatham Financial. "FX Forward Rates and Hedging Costs." https://www.chathamfinancial.com/insights/fx-forward-rates-and-hedging-costs

- Federal Reserve Bank of New York. "Secured Overnight Financing Rate Data." https://www.newyorkfed.org/markets/reference-rates/sofr

---

*This case study supplements FNCE210 Week 6: Management of Transaction Exposure.*

**Document Version:** 1.0
**Created:** January 2026
**Prepared for:** FNCE210 Week 6 Supplementary Materials
