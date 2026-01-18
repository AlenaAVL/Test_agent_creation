# From Negative Rates to Normalization: The 2020-2025 Interest Rate Cycle
## FNCE210 Week 4 Supplementary Material

---

## Overview

For nearly a decade, major central banks experimented with negative interest rates as an unconventional monetary policy tool. By 2025, that era has definitively ended. This case study traces the journey from negative rates through the inflation shock to the current rate environment, and explores the implications for currency derivatives pricing and hedging strategies.

---

## Part 1: The Negative Rate Era (2014-2021)

### Why Central Banks Went Negative

**Theoretical Rationale:**
- Stimulate lending by penalizing banks for holding reserves
- Encourage spending over saving
- Weaken currency to boost exports
- Combat deflationary pressures

**Timeline of Negative Rate Adoption:**

| Central Bank | First Negative Rate | Lowest Rate | Duration |
|--------------|---------------------|-------------|----------|
| ECB | June 2014 | -0.50% (Sep 2019) | 10 years |
| SNB (Switzerland) | December 2014 | -0.75% | 8+ years |
| BOJ | January 2016 | -0.10% | 8 years |
| Riksbank (Sweden) | February 2015 | -0.50% | 5 years |
| Danmarks Nationalbank | July 2012 | -0.75% | 12+ years |

### Impact on Financial Markets

**Bond Markets:**
- $18 trillion in negative-yielding debt at peak (August 2019)
- Investors paying governments to hold their money
- German 10-year Bund yields fell to -0.85%

**Banking Sector Challenges:**
- Net interest margins compressed
- Profitability pressure on European banks
- "Tiering" systems to shield some reserves

**Currency Markets:**
- Negative rates intended to weaken EUR, CHF, JPY
- Mixed results: CHF strengthened despite negative rates
- Forward points reflected negative rate differentials

### Implications for Derivatives Pricing

**Forward Rate Calculation with Negative Rates:**
```
If r_foreign < 0 (negative), then:
F = S × (1 + i_domestic)/(1 + i_foreign)

With i_foreign negative:
(1 + i_foreign) < 1
Therefore: F < S × (1 + i_domestic)

The negative rate currency trades at FORWARD PREMIUM
```

**Option Pricing Anomalies:**
- Black-Scholes model designed for positive rates
- Modifications required for negative rate environments
- Some models substituted shifted lognormal distributions
- Put-call parity still holds, but interpretation changes

---

## Part 2: The Great Inflation Shock (2021-2023)

### The Inflation Surge

**Causes:**
1. COVID-19 supply chain disruptions
2. Massive fiscal stimulus (US: $5T+, Europe: $2T+)
3. Energy price spike (Russia-Ukraine conflict)
4. Labor market tightness post-pandemic

**Inflation Readings (Peak Levels):**

| Country | Peak Inflation | Date |
|---------|---------------|------|
| United States | 9.1% | June 2022 |
| Eurozone | 10.6% | October 2022 |
| United Kingdom | 11.1% | October 2022 |
| Japan | 4.3% | January 2023 |
| Switzerland | 3.5% | August 2022 |

### The Hiking Cycle

**Federal Reserve:**
- March 2022: First hike (0.25%)
- July 2023: Peak rate (5.25-5.50%)
- Total hiking: 525 basis points in 16 months
- Fastest tightening cycle since 1980s

**European Central Bank:**
- July 2022: First hike (end of negative rates)
- September 2023: Peak rate (4.0%)
- Total hiking: 450 basis points

**Bank of Japan:**
- March 2024: First hike in 17 years (exit negative rates)
- July 2024: 0.25% (surprise, triggered carry trade unwind)
- December 2025: 0.75% (highest since 1995)
- Only major central bank STILL hiking in 2025

### Impact on Currency Markets

**Rate Divergence Effects:**
```
USD/JPY Movement (2022-2024):
January 2022: 115 ¥/$
October 2022: 151 ¥/$ (Fed hiking, BOJ holding)
July 2024: 161 ¥/$ (Multi-decade high)
August 2024: 142 ¥/$ (BOJ hike shock)
December 2025: ~150 ¥/$
```

**EUR/USD Parity Break:**
- September 2022: EUR/USD fell below 1.00 for first time since 2002
- Driven by energy crisis + rate differential
- Recovery to 1.05-1.10 range in 2023-2024

---

## Part 3: The Easing Cycle Begins (2024-2025)

### The Global Rate Cut Wave

**2025: The Year of Easing**
- Nine of ten major currency central banks cut rates
- 850 basis points in cuts across 32 reductions
- Biggest easing since 2009 financial crisis

**Rate Cuts by Central Bank (2024-2025):**

| Central Bank | Peak Rate | Dec 2025 Rate | Total Cuts |
|--------------|-----------|---------------|------------|
| Federal Reserve | 5.50% | 4.25-4.50% | -100bp |
| ECB | 4.0% | 2.0% | -200bp |
| Bank of England | 5.25% | 3.75% | -150bp |
| Swiss National Bank | 1.75% | 0.5% | -125bp |
| Bank of Canada | 5.0% | 3.25% | -175bp |
| Reserve Bank of Australia | 4.35% | 3.85% | -50bp |
| **Bank of Japan** | **0.0%** | **0.75%** | **+75bp** |

### Japan: The Exception

**Why BOJ is Hiking:**
- Inflation finally above 2% target (after decades of trying)
- Yen weakness importing inflation
- Real wage growth turning positive
- Normalization of monetary policy

**BOJ Timeline:**
| Date | Action | Rate After |
|------|--------|------------|
| March 2024 | Exit negative rates | 0.0-0.1% |
| July 2024 | Surprise hike | 0.25% |
| October 2024 | Further hike | 0.5% |
| January 2025 | Continued normalization | 0.75% |

### Current Rate Landscape (December 2025)

```
Interest Rate Hierarchy (Policy Rates):

Fed (US):        ████████████████████████ 4.25-4.50%
BOE (UK):        ███████████████████      3.75%
RBA (Australia): ███████████████████      3.85%
BOC (Canada):    ████████████████         3.25%
ECB (Europe):    ██████████               2.0%
BOJ (Japan):     ███                      0.75%
SNB (Swiss):     ██                       0.5%
```

---

## Part 4: Implications for Derivatives Pricing

### Forward Rate Calculations

**Current Environment Example (USD/JPY):**
```
Given (December 2025):
- Spot USD/JPY: 150.00
- 6-month US SOFR: 4.35% (annual)
- 6-month Japan rate: 0.60% (annual)

Semi-annual rates:
i_$ = 2.175%
i_JPY = 0.30%

Forward rate:
F = 150.00 × (1.0030)/(1.02175)
F = 150.00 × 0.9816
F = 147.24 ¥/$

The yen is at a FORWARD PREMIUM of:
[(147.24 - 150)/150] × 2 × 100 = -3.68% annualized
```

**Contrast with 2016 (Negative Rate Era):**
```
In 2016:
- US rate: ~0.5%
- Japan rate: -0.1%

Forward premium was much smaller (~0.6%)
because rate differential was only 60bp, not 375bp
```

### Option Pricing Changes

**Volatility Environment:**

| Period | USD/JPY Implied Vol | Driver |
|--------|---------------------|--------|
| 2019-2021 | 6-8% | Low vol era |
| 2022 | 10-12% | Fed hiking |
| Aug 2024 | 15%+ | Carry unwind |
| Dec 2025 | 10-12% | Elevated baseline |

**BSM Input Changes:**
```
2016 BSM Inputs (USD/JPY Call):
- r_$ = 0.5%
- r_f = -0.1%
- σ = 8%

2025 BSM Inputs (USD/JPY Call):
- r_$ = 4.35%
- r_f = 0.60%
- σ = 11%

Higher rates → Lower present value of strike
Higher vol → Higher option premium
Net effect: Options significantly more expensive than 2016
```

### Corporate Hedging Implications

**Higher Hedging Costs:**
- Forward hedging cost reflects rate differential
- US companies hedging EUR receivables: ~2% annualized cost
- US companies hedging JPY receivables: ~3.5% annualized cost

**Strategic Responses:**
1. **Shorten hedging horizons** - 3-month vs 12-month
2. **Use options instead of forwards** - Retain upside
3. **Natural hedging** - Match currency exposures operationally
4. **Accept some FX risk** - Cost-benefit analysis

**Notable Trend:**
Some major tech companies (Amazon, Meta, Tesla) reportedly do NOT hedge FX exposure, accepting volatility for lower costs.

---

## Part 5: Forward Premium Puzzle and Carry Trades

### The Puzzle

**Theory (UIP):**
```
E(ΔS) = i_$ - i_f

High-interest currency should depreciate
to offset interest advantage
```

**Reality (Pre-August 2024):**
- High-yield currencies often appreciated
- Carry trades profitable for extended periods
- JPY weakened despite "should" strengthen

### The August 2024 Correction

**What Happened:**
- BOJ surprised with 25bp hike (July 31)
- US jobs report weak (August 2)
- Carry trade unwind accelerated
- JPY appreciated 12% in days

**The Lesson:**
```
Carry Trade Returns:
- "Take the stairs up" (steady interest income)
- "Elevator down" (sudden currency reversal)

Risk profile: High Sharpe ratio until sudden crash
```

### Current Carry Trade Environment (December 2025)

**Rate Differentials:**
| Funding | Investment | Spread | Risk Assessment |
|---------|------------|--------|-----------------|
| JPY (0.75%) | USD (4.35%) | 3.6% | Moderate (BOJ still hiking) |
| CHF (0.5%) | USD (4.35%) | 3.85% | Lower (SNB done cutting) |
| EUR (2.0%) | MXN (10.5%) | 8.5% | High (EM volatility) |

**Sentiment:**
- Post-August 2024 caution
- Smaller position sizes
- More hedging of carry trades
- Focus on less crowded opportunities

---

## Part 6: Lessons for Students

### Key Takeaways

1. **Interest Rates Drive Forward Points**
   - Understand how rate differentials determine forward premium/discount
   - Current 3.5%+ USD/JPY differential = significant yen forward premium

2. **Negative Rates Were Anomaly, Not Normal**
   - 2014-2022 was exceptional period
   - Models and intuition should assume positive rates

3. **Volatility Matters for Options**
   - August 2024 showed how quickly vol can spike
   - Options more expensive but provide flexibility

4. **Central Bank Divergence Creates Opportunities AND Risks**
   - BOJ vs Fed divergence drove USD/JPY from 115 to 161
   - Convergence triggered violent correction

5. **The Forward Premium Puzzle Persists**
   - Carry trades can be profitable
   - But risk of sudden reversal is real

### Practice Problem

**Given (December 2025):**
- Spot EUR/USD: $1.0500
- 3-month US SOFR: 4.30%
- 3-month ESTR: 2.05%
- EUR call option (E = $1.05): Premium = $0.018
- Implied volatility: 9%

**Calculate:**
a) The 3-month forward rate
b) Is EUR at forward premium or discount?
c) If vol spikes to 12% (like August 2024), how would option premium change?

**Solution:**
a) F = 1.0500 × (1 + 0.02125/4)/(1 + 0.0430/4)
   F = 1.0500 × (1.00531)/(1.01075)
   F = 1.0500 × 0.9946 = $1.0443/EUR

b) EUR at forward DISCOUNT (cheaper to buy EUR forward than spot)
   Discount = (1.0443 - 1.0500)/1.0500 × 4 = -2.17% annualized

c) Vega effect: Option premium increases with volatility
   Roughly, a 3% vol increase → ~30-40% premium increase
   New premium ≈ $0.023-0.025

---

## Discussion Questions

1. **Negative Rate Exit:** Why did it take BOJ until 2024 to exit negative rates when the Fed started hiking in 2022? What were the economic conditions that finally allowed BOJ to normalize?

2. **Hedging Costs:** A US company hedging JPY receivables faces ~3.5% annual cost embedded in forward rates. Under what circumstances should they accept unhedged FX risk instead?

3. **Carry Trade Risk:** The August 2024 carry trade unwind showed how quickly crowded positions can reverse. How should risk managers incorporate tail risk into carry trade strategies?

4. **Central Bank Communication:** BOJ's July 2024 hike was described as a "surprise." How does central bank communication affect currency volatility, and should central banks be more predictable?

5. **Option vs Forward:** Given elevated volatility post-August 2024, when should a corporate treasurer prefer options over forwards for hedging? What factors should influence this decision?

---

## Key Terms

| Term | Definition |
|------|------------|
| **Negative Interest Rate Policy (NIRP)** | Central bank policy of setting rates below zero |
| **Policy Normalization** | Return to conventional positive interest rates |
| **Rate Divergence** | Different monetary policies across central banks |
| **Forward Premium/Discount** | Difference between forward and spot rates |
| **Carry Trade** | Borrowing in low-rate currency, investing in high-rate |
| **Implied Volatility** | Market's expectation of future price volatility |
| **SOFR** | Secured Overnight Financing Rate (US benchmark) |
| **ESTR** | Euro Short-Term Rate (Eurozone benchmark) |

---

## Sources

### Primary Sources

- Federal Reserve. FOMC Statements and Economic Projections. https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm
- European Central Bank. Monetary Policy Decisions. https://www.ecb.europa.eu/mopo/html/index.en.html
- Bank of Japan. Monetary Policy Announcements. https://www.boj.or.jp/en/mopo/index.htm

### News and Analysis

- CNBC. "Leading central banks wrap up 2025 with cuts across board, except for Japan." https://www.aa.com.tr/en/economy/leading-central-banks-wrap-up-2025-with-cuts-across-board-except-for-japan/3780892
- CNBC. "Here are four key takeaways from Europe's central banks' final rate decisions of 2025." https://www.cnbc.com/2025/12/18/takeaways-from-boe-ecb-norges-bank-riksbank-interest-rate-decisions.html
- Yahoo Finance. "Major central banks deliver biggest easing push in over a decade in 2025." https://finance.yahoo.com/news/major-central-banks-deliver-biggest-102350627.html

### Academic References

- Eun, C. S., & Resnick, B. G. (2021). *International Financial Management* (9th ed.). McGraw-Hill Education.

---

*This case study replaces the outdated "Why negative interest rates have arrived—and why they won't save the global economy" (The Economist, 2016).*

**Document Version:** 1.0
**Created:** January 2026
**Prepared for:** FNCE210 Week 4 Supplementary Materials
