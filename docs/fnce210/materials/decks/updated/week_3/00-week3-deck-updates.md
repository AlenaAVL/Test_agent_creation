# Week 3 Deck Updates: FX Markets and Parity Conditions
## FNCE210 International Financial Management

---

## Overview

**Week 3 Topics:** Part 2 - Chapters 5-7
- Chapter 5: The Market for Foreign Exchange
- Chapter 6: International Parity Relationships
- Chapter 7: Futures and Options on Foreign Exchange

**Current Deck:** Deck 2a/2b - IF Fundamentals (From 2015-2018)

**Critical Update Required:** The existing supplementary material on the LIBOR Scandal is obsolete. LIBOR was permanently discontinued on September 30, 2024, and must be replaced with SOFR transition content.

---

## Key Updates Required

### 1. LIBOR to SOFR Transition (CRITICAL)

**Status:** LIBOR ENDED SEPTEMBER 30, 2024

The existing "Understanding the Libor Scandal" supplementary material (2016) is critically outdated and must be replaced entirely.

| LIBOR | SOFR |
|-------|------|
| Based on bank estimates | Based on actual transactions |
| ~$1B daily underlying transactions | ~$1 trillion daily repo transactions |
| Susceptible to manipulation | Transaction-based, manipulation-resistant |
| Published until June 30, 2023 (most) | Now the standard benchmark |
| Final settings: Sept 30, 2024 | Administered by NY Fed |

**Source:** [Federal Reserve Bank of New York - SOFR Transition](https://www.newyorkfed.org/arrc/sofr-transition)

### 2. FX Market Size Update

**2022 Data (Outdated):** $7.5 trillion daily turnover

**2025 Data (Current):** $9.6 trillion daily turnover (28% increase)

**Source:** BIS Triennial Central Bank Survey 2025

| Currency Pair | Share of Turnover |
|---------------|-------------------|
| EUR/USD | 23% |
| USD/JPY | 14% |
| GBP/USD | 10% |
| USD/CNY | 7% (growing) |

### 3. Carry Trade Case Study: August 2024 JPY Unwind

**The largest carry trade unwind in decades:**

| Date | Event |
|------|-------|
| July 10, 2024 | BOJ currency market intervention begins |
| July 31, 2024 | BOJ raises rates from 0.1% to 0.25% |
| August 2, 2024 | US jobs report weaker than expected |
| August 5, 2024 | TOPIX falls 12% in single day (worst since 1987) |
| August 5, 2024 | VIX spikes to COVID-era levels |

**Estimated carry trade size:** $250 billion to $4 trillion (various estimates)
**Unwinding by mid-August:** 65-75% of global carry positions (JP Morgan estimate)

**Sources:**
- [BIS Bulletin No. 90](https://www.bis.org/publ/bisbull90.pdf)
- [Wellington: Yen Carry Trade Unwind](https://www.wellington.com/en-us/institutional/insights/the-yen-carry-trade-unwind)

### 4. Interest Rate Parity with Current Rates

**Current Interest Rate Differential (December 2025):**

| Central Bank | Policy Rate | Change |
|--------------|-------------|--------|
| Federal Reserve | 4.25-4.50% | Holding |
| Bank of Japan | 0.75% | Raised (highest since 1995) |
| **Differential** | **~3.5%+** | Supports carry trade |

**IRP Formula Application:**
```
F/S = (1 + i_$)/(1 + i_¥)
F/S = (1.0425)/(1.0075) = 1.0347

Forward premium on ¥ ≈ 3.47%
```

**Source:** [Trading Economics - Japan Interest Rate](https://tradingeconomics.com/japan/interest-rate)

### 5. PPP and Big Mac Index Update (January 2025)

| Country | Big Mac Price (USD) | Implied vs USD |
|---------|---------------------|----------------|
| Switzerland | $7.99 | 38% overvalued |
| United States | $5.79 | Benchmark |
| China | $3.55 | 39% undervalued |
| Taiwan | $2.38 | 59% undervalued |

**Key Insight:** Asian currencies (JPY, CNY) appear undervalued by Big Mac Index, consistent with carry trade dynamics.

**Source:** [Statista - Big Mac Index 2025](https://www.statista.com/statistics/274326/big-mac-index-global-prices-for-a-big-mac/)

### 6. RMB Internationalization Progress

| Metric | 2023 | 2025 |
|--------|------|------|
| SWIFT Payment Share | 2.0% | 3.5-4.1% |
| Trade Finance Share | 4.8% | 6.0% |
| SWIFT Ranking | 5th | 4th-6th (varies monthly) |

**CIPS (Cross-Border Interbank Payment System):**
- 2024 volume: RMB 175 trillion (43% YoY growth)
- 1,629 users across 119 countries
- 168 direct participants, 1,461 indirect

**Source:** [SWIFT RMB Tracker](https://www.swift.com/products/renminbi-tracker/document-centre)

---

## Slide-by-Slide Update Instructions

### Section A: FX Market Structure (Chapter 5)

#### Slide: "Global FX Market Size"

**REMOVE:**
- Any reference to $6.6T or $7.5T daily turnover

**ADD:**
```
FX Market Daily Turnover
- April 2022: $7.5 trillion
- April 2025: $9.6 trillion (+28%)
Source: BIS Triennial Survey
```

#### Slide: "Major Currency Pairs"

**UPDATE rankings to reflect 2025 data:**
```
1. EUR/USD: 23% of turnover
2. USD/JPY: 14%
3. GBP/USD: 10%
4. USD/CNY: 7% (up from 4% in 2019)
5. USD/CAD: 5%
```

**ADD note:** "Chinese yuan now 4th most traded currency, reflecting growing RMB internationalization"

#### Slide: "FX Market Participants"

**ADD:**
```
Emerging Participant: Algorithmic Trading
- 70%+ of FX volume now electronic
- AI-driven strategies growing rapidly
- High-frequency trading in major pairs
```

#### Slide: "Forward Contracts"

**CRITICAL UPDATE - Interest Rate Reference:**

**REMOVE:**
- All references to LIBOR
- "LIBOR + spread" language

**REPLACE WITH:**
```
Benchmark Interest Rates
- USD: SOFR (Secured Overnight Financing Rate)
- EUR: €STR (Euro Short-Term Rate)
- GBP: SONIA (Sterling Overnight Index Average)
- CHF: SARON

Note: LIBOR permanently discontinued September 30, 2024
```

### Section B: Interest Rate Parity (Chapter 6)

#### Slide: "Interest Rate Parity (IRP)"

**KEEP:** Core formula unchanged
```
F/S = (1 + i_domestic)/(1 + i_foreign)
```

**ADD current example:**
```
Example: USD/JPY (December 2025)
- US rate (i_$): 4.25%
- Japan rate (i_¥): 0.75%
- Spot (S): ¥150/$

Forward rate: F = 150 × (1.0425)/(1.0075) = 155.2 ¥/$
Forward premium on yen: (155.2-150)/150 × (12/12) = 3.47%
```

#### Slide: "Covered Interest Arbitrage"

**ADD contemporary context:**
```
Why CIP Deviations Persist (2020s)
- Bank balance sheet constraints (Basel III/IV)
- Quarter-end reporting pressures
- Dollar funding stress during crises
- "Cross-currency basis" traded separately
```

**Source:** BIS Working Papers on CIP deviations

#### Slide: "Carry Trade"

**ADD August 2024 Case Study:**
```
JPY Carry Trade Unwind (August 2024)

Setup (Pre-Crisis):
- Borrow in JPY at ~0.1%
- Invest in USD at ~5.3%
- Profit from 5%+ interest differential
- Estimated size: $250B-$4T

Trigger:
- July 31: BOJ surprise rate hike to 0.25%
- Aug 2: Weak US jobs data
- Carry trades forced to unwind

Impact:
- Aug 5: TOPIX -12% (worst day since 1987)
- Aug 5: VIX spike to COVID levels
- JPY appreciated 6%+ in days
- Estimated 65-75% of positions unwound

Lesson: Carry trades profitable until they're not.
Currency appreciation can wipe out years of interest gains.
```

### Section C: Purchasing Power Parity (Chapter 6)

#### Slide: "Absolute PPP"

**KEEP:** Core formula
```
S = P_domestic / P_foreign
```

**UPDATE Big Mac example:**
```
Big Mac PPP (January 2025)

US Price: $5.79
China Price: ¥26.90 ≈ $3.55

Implied PPP rate: 26.90/5.79 = 4.65 CNY/$
Actual rate: ~7.30 CNY/$

Yuan undervaluation: (7.30-4.65)/7.30 = 36%
```

#### Slide: "Relative PPP"

**ADD contemporary example:**
```
Turkey Case Study (2021-2025)

Inflation (2024): 75% peak, ~35% current
US Inflation: ~3%

Relative PPP predicts: e ≈ π_Turkey - π_US ≈ 32%

Actual TRY depreciation: ~35-40% annually
PPP prediction: Reasonably accurate for high-inflation cases
```

#### Slide: "Big Mac Index"

**UPDATE with 2025 data:**
```
Most Overvalued (vs USD):
1. Switzerland: +38%
2. Norway: +25%
3. Euro area: +10%

Most Undervalued:
1. Taiwan: -59%
2. Indonesia: -56%
3. India: -55%
4. China: -39%
5. Japan: -35%

Note: GDP-adjusted version also available
```

### Section D: Fisher Effect (Chapter 6)

#### Slide: "Fisher Effect"

**KEEP:** Core concept
```
i = ρ + E(π)

Where:
i = Nominal interest rate
ρ = Real interest rate
E(π) = Expected inflation
```

**ADD contemporary context:**
```
Post-COVID Fisher Effect

2021-2024 Challenge:
- Central banks kept rates low while inflation surged
- Real rates deeply negative
- Fisher relationship temporarily broken

2024-2025 Normalization:
- Fed funds: 4.25-4.50%
- US inflation: ~2.5-3%
- Real rate: ~1.5-2% (positive again)

Japan Exception:
- BOJ rate: 0.75%
- Japan inflation: ~2-3%
- Real rate: Near zero to slightly negative
```

### Section E: FX Forecasting (Chapter 6)

#### Slide: "Forecasting Approaches"

**UPDATE with current research:**
```
Forecasting Approaches (2025 Assessment)

1. Technical Analysis
   - Short-term patterns, momentum
   - Used by ~30-40% of FX traders
   - AI/ML models increasingly dominant

2. Fundamental Analysis
   - PPP, IRP, balance of payments
   - Better for long horizons (1+ year)
   - Emerging: Real-time data analytics

3. Market-Based (Forward Rates)
   - Unbiased predictor hypothesis
   - Research: Forward rate is biased predictor
   - "Forward premium puzzle" persists

4. AI/Machine Learning (NEW)
   - Deep learning for pattern recognition
   - Alternative data: Satellite, sentiment
   - Growing but not consistently better
```

### Section F: Currency Derivatives (Chapter 7)

#### Slide: "Futures vs Forwards"

**KEEP:** Core comparison table

**ADD:**
```
Recent Development: CME FX Futures

2024-2025 Trends:
- Record volumes in JPY futures (carry trade hedging)
- Growing EUR/USD options activity
- New micro-sized contracts for retail

Exchange Margin vs OTC Credit:
- Post-2022 volatility increased exchange preference
- Basel III makes OTC forwards capital-intensive
```

#### Slide: "Currency Options"

**UPDATE pricing benchmark:**

**REMOVE:**
- Any LIBOR references in pricing formulas

**REPLACE:**
```
Black-Scholes for Currency Options

C = Se^(-r_f*T) × N(d₁) - Ke^(-r_d*T) × N(d₂)

Where r_d and r_f are now SOFR-based (for USD)

Example parameters (2025):
- r_$ (SOFR): 4.25%
- r_¥ (TONAR): 0.50%
- Volatility: 10-15% (elevated post-August 2024)
```

#### Slide: "Option Strategies"

**ADD current context:**
```
Popular Strategies in Current Environment

1. Risk Reversals (JPY)
   - Buy USD call / Sell USD put
   - Protects against yen appreciation
   - Popular among Japanese exporters

2. Zero-Cost Collars
   - Common for EM currency hedging
   - No upfront premium
   - Limited upside, protected downside

3. Volatility Trading
   - Post-August 2024, FX vol elevated
   - Straddles on BOJ meeting dates
```

---

## Supplementary Material Replacements

### REMOVE: "Understanding the Libor Scandal" (2016)

This material is critically outdated. LIBOR has been discontinued.

### ADD: New Supplementary Materials

1. **"LIBOR to SOFR: The Benchmark Transition"** (New Case Study)
   - Why LIBOR failed (manipulation scandal)
   - SOFR characteristics and advantages
   - Transition timeline and impact
   - Implications for FX derivatives

2. **"The August 2024 Carry Trade Unwind"** (New Case Study)
   - Mechanics of the JPY carry trade
   - What triggered the unwind
   - Market impact and contagion
   - Lessons for risk management

3. **"FX Market Structure 2025"** (Updated Data Sheet)
   - BIS survey data
   - Electronic trading growth
   - RMB internationalization

---

## Discussion Questions to Add

### For Carry Trade Section:
1. The JPY carry trade unwound violently in August 2024. What fundamental factor violated the assumption that made the trade profitable?

2. Using IRP, explain why the forward rate for USD/JPY showed a premium on the yen even when the yen was depreciating against the dollar in 2023-2024.

### For PPP Section:
3. The Big Mac Index shows the Chinese yuan is 39% undervalued. If PPP holds in the long run, what would need to happen for the yuan to reach its "fair value"?

4. Turkey experienced 75% inflation in 2024 while the US had 3%. Calculate the expected depreciation of the Turkish lira according to relative PPP. How did this compare to actual depreciation?

### For SOFR Transition:
5. Why did regulators require the transition from LIBOR to SOFR? What characteristics of SOFR make it more manipulation-resistant?

6. A legacy FX forward contract referenced 3-month LIBOR. After LIBOR's discontinuation, how would this contract be modified?

---

## Assessment Updates

### Multiple Choice Updates:

**REMOVE any questions asking about:**
- Current LIBOR rates
- LIBOR as the benchmark for FX forward pricing

**ADD questions about:**
- SOFR as the current USD benchmark
- Carry trade mechanics and risks
- Current FX market size (~$9.6T daily)

### Calculation Problem Updates:

**Update any IRP problems to use:**
- SOFR rates (or specified "risk-free rate")
- Current realistic rate differentials (e.g., 4% vs 0.5%)

**Example updated problem:**
```
Given:
- Spot rate: $0.0067/¥ (or ¥149/$)
- US SOFR: 4.25%
- Japan overnight rate: 0.50%
- Time: 180 days

Calculate:
a) 180-day forward rate
b) Forward premium/discount on yen
c) If 180-day forward is quoted at ¥148/$, is there an arbitrage opportunity?
```

---

## Technical Verification

All formulas verified against Eun & Resnick, Chapter 5-7:

| Formula | Status | Source |
|---------|--------|--------|
| IRP: F/S = (1+i_d)/(1+i_f) | Verified | Ch6, Eq. 6.1 |
| PPP: S = P_d/P_f | Verified | Ch6, Eq. 6.7 |
| Fisher: i = ρ + E(π) | Verified | Ch6, Eq. 6.14 |
| BSM Call | Verified | Ch7, Eq. 7.8 |
| Put-Call Parity | Verified | Ch7, Eq. 7.4 |

---

## Data Currency Notice

| Data Point | As Of Date | Update Frequency |
|------------|------------|------------------|
| FX market turnover | April 2025 (BIS) | Triennial |
| Fed funds rate | December 2025 | Monitor FOMC meetings |
| BOJ policy rate | December 2025 | Monitor BOJ meetings |
| Big Mac Index | January 2025 | Semi-annual |
| SWIFT RMB share | Monthly | Monthly tracker |

---

**Document Version:** 1.0
**Created:** January 2026
**Prepared for:** FNCE210 Week 3 Deck Updates

