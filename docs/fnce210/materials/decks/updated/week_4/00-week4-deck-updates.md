# Week 4 Deck Updates: Currency Derivatives
## FNCE210 International Financial Management

---

## Overview

**Week 4 Topics:** Part 2 - Chapter 7
- Chapter 7: Futures and Options on Foreign Exchange (Currency Derivatives)

**Current Deck:** Deck 3 - Currency Derivatives (47 slides, 2015-2018)

**Critical Updates Required:**
1. Replace outdated "Negative Interest Rates" article (2016) - rates are now positive globally
2. Replace "Trump Corporate Tax" article (2017) with current context
3. Update market data and examples to reflect 2024-2025 reality
4. Add August 2024 volatility context for options pricing

---

## Key Updates Required

### 1. Interest Rate Environment (CRITICAL UPDATE)

**2016 Reality (OUTDATED):**
- Negative rates in Japan, Europe, Switzerland
- Concern about deflation
- "Zero lower bound" as key policy constraint

**2025 Reality (CURRENT):**
| Central Bank | Policy Rate (Dec 2025) | Change from 2022 |
|--------------|------------------------|------------------|
| Federal Reserve | 4.25-4.50% | -75bp from peak |
| ECB | 2.0% | -150bp from peak |
| Bank of Japan | 0.75% | +85bp (positive!) |
| Bank of England | 3.75% | -100bp from peak |
| Swiss National Bank | 0.5% | Positive again |

**Key Narrative Shift:**
- 2025 saw the biggest central bank easing cycle since 2008-2009
- 850 basis points in cuts across 32 reductions (9 of 10 major currencies)
- Japan is the EXCEPTION - hiking rates while others cut
- Real rates are positive again in most major economies

**Source:** [CNBC - Central Bank Rate Decisions 2025](https://www.cnbc.com/2025/12/18/takeaways-from-boe-ecb-norges-bank-riksbank-interest-rate-decisions.html)

### 2. CME Currency Futures Market Update

**2024-2025 Market Data:**

| Metric | 2024 | 2025 | Change |
|--------|------|------|--------|
| CME Overall ADV | 26.5M contracts | 28.1M contracts | +6% |
| FX Futures ADV | ~1.0M contracts | 980,000 contracts | Flat |
| FX Options ADV | 45,000 contracts | **53,000 contracts** | **+19%** |
| FX Link ADV | 32,000 contracts | - | Record |

**Key Trends:**
- FX options volume EXPLODED (+19%) in 2025 due to currency volatility
- Total FX futures flat despite overall exchange growth
- Latin America FX growth: +42% in 2025
- International ADV: 8.4M contracts (record)

**Source:** [CME Group - 2024 Record Volumes](https://www.cmegroup.com/media-room/press-releases/2025/1/03/cme_group_reportsrecordannualadvof265millioncontractsin2024drive.html)

### 3. FX Volatility: August 2024 Impact

**The Volatility Event:**
- August 5, 2024: TOPIX -12% (worst since 1987)
- USD/JPY: 153 → 144 in days (-6%)
- VIX briefly hit 65 (COVID high: 82)
- USD/JPY implied volatility surged above 15% (normal: 8-10%)

**Impact on Options Market:**
- Implied volatility term structure inverted
- Options demand surged for hedging
- BNP Paribas: 2x option strategies volume with European corporates (H1 2025 vs H1 2024)
- Risk reversals (JPY calls) saw record demand

**Corporate Response:**
- Corporations turned to FX options for tariff/volatility risk
- Dynamic hedging gained popularity vs. static strategies
- Some major firms (Amazon, Meta, Tesla) notably DON'T hedge FX

**Sources:**
- [BIS Bulletin No. 90 - Carry Trade Unwind](https://www.bis.org/publ/bisbull90.pdf)
- [BNP Paribas - FX Options Managing Uncertainty](https://globalmarkets.cib.bnpparibas/fx-options-managing-market-uncertainty/)

### 4. Regulatory Environment Update

**Basel III Endgame (2024-2025 Focus):**
- Proposed changes would substantially increase capital for client-cleared OTC derivatives
- CVA capital framework would apply to client-cleared OTC derivatives (not in EU)
- Industry concerns about undoing incentives for central clearing

**Central Counterparty Clearing:**
- Post-2008: G20 Pittsburgh Accord prioritized central clearing
- FX forwards/swaps generally exempt from mandatory clearing
- Major CCPs: LCH Clearnet, CME Clearing, ICE Clear

**Source:** [SIFMA - Basel III Endgame Impact](https://www.sifma.org/resources/news/blog/how-the-us-gsib-surcharge-and-basel-iii-endgame-proposals-impair-client-clearing-of-otc-derivatives/)

---

## Slide-by-Slide Update Instructions

### Section A: Currency Forwards (Slides 6-14)

#### Slide: "Currency Forward Contracts"

**KEEP:** Core definition and mechanics
```
A forward contract is a commitment by two parties to exchange
a specified amount of one currency for another at a fixed future date.
```

**UPDATE interest rate references:**

**REMOVE:**
- Any LIBOR references
- "LIBOR + spread" language

**REPLACE WITH:**
```
Interest Rate Benchmarks (2025):
- USD: SOFR (Secured Overnight Financing Rate)
- EUR: ESTR (Euro Short-Term Rate)
- GBP: SONIA (Sterling Overnight Index Average)
- CHF: SARON

Note: LIBOR permanently discontinued September 30, 2024
```

#### Slide: "Forward Rate Determination"

**KEEP:** IRP formula
```
F = S × (1 + i_domestic)/(1 + i_foreign)
```

**UPDATE example to current rates:**
```
Example: EUR/USD Forward (December 2025)

Given:
- Spot EUR/USD: $1.0500
- 6-month US SOFR: 4.35% annual (2.175% semi-annual)
- 6-month ESTR: 2.10% annual (1.05% semi-annual)

Forward calculation:
F = 1.0500 × (1.02175)/(1.0105)
F = 1.0500 × 1.0111
F = $1.0617/EUR

Forward premium on EUR = [(1.0617 - 1.0500)/1.0500] × 2 = 2.23% annualized
```

### Section B: Currency Futures (Slides 15-23)

#### Slide: "CME Currency Futures"

**UPDATE contract specifications:**
```
CME Currency Futures (2025)

| Currency | Contract Size | Tick Size | Tick Value |
|----------|--------------|-----------|------------|
| EUR | EUR 125,000 | $0.00005 | $6.25 |
| GBP | GBP 62,500 | $0.0001 | $6.25 |
| JPY | JPY 12,500,000 | $0.0000005 | $6.25 |
| CHF | CHF 125,000 | $0.0001 | $12.50 |
| AUD | AUD 100,000 | $0.0001 | $10.00 |
| CAD | CAD 100,000 | $0.00005 | $5.00 |

Micro Contracts (1/10th size) also available for retail
```

**ADD market volume context:**
```
CME FX Market (2024-2025):
- FX Futures ADV: ~1 million contracts daily
- FX Options ADV: 53,000 contracts (+19% YoY)
- Record volumes driven by August 2024 volatility
- FX Link (futures/spot arbitrage): 32,000 contracts daily (record)
```

#### Slide: "Futures vs Forwards"

**KEEP:** Comparison table

**ADD contemporary context:**
```
Why Exchange-Traded Futures Growing:

1. Basel III Capital Rules
   - OTC forwards require bank capital allocation
   - Exchange-traded = lower capital charge
   - Post-2022 volatility increased exchange preference

2. Counterparty Risk
   - Clearinghouse guarantee
   - Daily mark-to-market limits exposure
   - Important lesson from 2008 crisis

3. Transparency
   - Real-time pricing
   - Volume data publicly available
   - No information asymmetry
```

### Section C: Currency Options (Slides 24-35)

#### Slide: "Currency Options Basics"

**KEEP:** Core definitions
```
Call Option: Right (not obligation) to BUY currency at strike price
Put Option: Right (not obligation) to SELL currency at strike price
```

**ADD contemporary example:**
```
Hedging Example: US Importer (December 2025)

Scenario: US company owes EUR 10 million in 90 days
Risk: EUR appreciates → Higher USD cost

Option Strategy: Buy EUR call (USD put)
- Spot EUR/USD: $1.0500
- Strike: $1.0600 (OTM)
- Premium: $0.015/EUR (1.5 cents)
- Total premium cost: EUR 10M × $0.015 = $150,000

Outcomes:
If EUR/USD = 1.1000: Exercise, pay $1.06/EUR → Total: $10.75M
If EUR/USD = 1.0200: Let expire, buy spot → Total: $10.35M

Maximum cost capped at $10.75 million (plus premium)
```

#### Slide: "Option Pricing - Intrinsic and Time Value"

**KEEP:** Value decomposition
```
Option Premium = Intrinsic Value + Time Value

Intrinsic Value (Call) = Max[S - E, 0]
Intrinsic Value (Put) = Max[E - S, 0]
```

**ADD volatility context:**
```
Time Value Drivers (2025 Context):

1. Implied Volatility
   - Pre-August 2024: ~8-10% for major pairs
   - August 2024 spike: 15%+ for USD/JPY
   - December 2025: ~10-12% (elevated baseline)

2. Time to Expiration
   - Longer time = Higher time value
   - Time decay accelerates near expiration

3. Interest Rate Differential
   - USD/JPY: 4.25% vs 0.75% = 3.5% differential
   - Affects call/put relative pricing
```

#### Slide: "Option Greeks"

**UPDATE with current market relevance:**
```
Option Greeks (Sensitivity Measures)

| Greek | Measures | Current Market Relevance |
|-------|----------|-------------------------|
| Delta (Δ) | Price sensitivity | Key for hedging ratio |
| Gamma (Γ) | Delta stability | High near ATM |
| Theta (Θ) | Time decay | Accelerates near expiry |
| Vega (ν) | Volatility sensitivity | CRITICAL post-Aug 2024 |
| Rho (ρ) | Interest rate sensitivity | Important with rate divergence |

Post-August 2024 Focus:
- Vega risk became paramount
- Volatility smile steepened
- Risk reversals showed strong demand for JPY calls
```

### Section D: Binomial Option Pricing (Slides 36-42)

#### Slide: "Binomial Model Setup"

**KEEP:** Core model structure and formulas
```
Risk-Neutral Probability:
q = [(1 + i_$)/(1 + i_f) - d] / (u - d)

Option Value:
C_0 = [q × C_u + (1-q) × C_d] / (1 + i_$)
```

**UPDATE example with current rates:**
```
Binomial Example: EUR Call (2025 Rates)

Given:
- Spot S = $1.0500/EUR
- Up factor u = 1.08 (EUR strengthens 8%)
- Down factor d = 0.94 (EUR weakens 6%)
- Strike E = $1.0500 (ATM)
- i_$ = 4.25% (annual, ~1.06% quarterly)
- i_EUR = 2.10% (annual, ~0.525% quarterly)

Step 1: Future spot prices
S_u = 1.0500 × 1.08 = $1.134
S_d = 1.0500 × 0.94 = $0.987

Step 2: Option payoffs at expiration
C_u = Max[1.134 - 1.05, 0] = $0.084
C_d = Max[0.987 - 1.05, 0] = $0.00

Step 3: Risk-neutral probability
q = [(1.0106)/(1.00525) - 0.94] / (1.08 - 0.94)
q = [1.00532 - 0.94] / 0.14
q = 0.4666

Step 4: Option value today
C_0 = [0.4666 × 0.084 + 0.5334 × 0.00] / 1.0106
C_0 = 0.0392 / 1.0106
C_0 = $0.0388 per EUR
```

### Section E: Black-Scholes-Merton (Slides 43-47)

#### Slide: "BSM for Currency Options"

**KEEP:** Core formula (Garman-Kohlhagen)
```
C = S×e^(-r_f×T)×N(d₁) - E×e^(-r_$×T)×N(d₂)

d₁ = [ln(S/E) + (r_$ - r_f + σ²/2)×T] / (σ√T)
d₂ = d₁ - σ√T
```

**UPDATE parameters:**

**REMOVE:**
- Any LIBOR rate references

**REPLACE:**
```
BSM Parameters (December 2025):

For USD/EUR option:
- r_$ (SOFR): 4.35%
- r_f (ESTR): 2.10%
- σ (implied volatility): 8-10%

For USD/JPY option:
- r_$ (SOFR): 4.35%
- r_f (TONAR): 0.50%
- σ (implied volatility): 10-14% (elevated post-Aug 2024)

Note: Interest rates use SOFR (not LIBOR) for USD
```

---

## Supplementary Material Replacements

### REMOVE: "Negative Interest Rates" Article (2016)

This article is critically outdated. The era of negative rates has ended:
- BOJ exited negative rates in March 2024
- ECB rates are 2.0%+ positive
- SNB rates are positive
- Global rates at highest levels in decades before 2024-2025 cutting cycle

### REMOVE: "Trump Corporate Tax" Article (2017)

Outdated - tax policy has evolved significantly since 2017.

### ADD: New Supplementary Materials

1. **"From Negative Rates to Normalization: The 2020-2025 Interest Rate Cycle"**
   - Why rates went negative (2014-2020)
   - The inflation surge and hiking cycle (2022-2023)
   - The easing cycle begins (2024-2025)
   - Implications for currency derivatives pricing

2. **"FX Derivatives Market 2025: Data and Trends"**
   - CME volume data
   - OTC market statistics
   - Corporate hedging trends
   - August 2024 volatility impact

---

## Discussion Questions to Add

### For Futures Section:
1. CME FX options volume grew 19% in 2025 while futures volume was flat. What market conditions drove investors to prefer options over futures?

2. Why might Basel III capital requirements encourage corporations to shift from OTC forwards to exchange-traded futures?

### For Options Section:
3. The August 2024 carry trade unwind caused USD/JPY implied volatility to spike from 10% to 15%+. How would this affect the price of:
   a) An ATM USD/JPY call option?
   b) A delta-neutral options portfolio?

4. A US exporter expects to receive JPY 100 million in 90 days. Given that:
   - Implied volatility is elevated (12%)
   - Interest rate differential is 3.5%
   Should they use a forward hedge or an options hedge? What factors should influence this decision?

### For Binomial Model:
5. Using the binomial model, calculate how the value of a EUR call option changes when:
   a) The US interest rate increases by 50bp
   b) Implied volatility increases by 2%
   What does this tell you about option sensitivities?

---

## Assessment Updates

### Multiple Choice Updates:

**REMOVE any questions referencing:**
- LIBOR as the benchmark rate
- Negative interest rates as current reality
- Market data from before 2020

**ADD questions about:**
- SOFR as the USD benchmark rate
- Post-August 2024 volatility environment
- Current CME futures specifications
- Options hedging in high-volatility environment

### Calculation Problem Updates:

**Update any option pricing problems to use:**
- SOFR rates (or stated "risk-free rate")
- Current realistic volatility (8-12% for majors)
- Current realistic interest differentials

**Example Updated Problem:**
```
A US multinational needs to hedge EUR 5 million receivable in 6 months.
Current market conditions:
- Spot EUR/USD: $1.0500
- 6-month SOFR: 4.35%
- 6-month ESTR: 2.10%
- EUR call option (E = $1.05): Premium = $0.025/EUR
- EUR put option (E = $1.05): Premium = $0.020/EUR
- Implied volatility: 9.5%

a) Calculate the IRP-implied 6-month forward rate
b) Value the EUR put using put-call parity
c) If the company uses the put option hedge, what is the minimum USD revenue?
d) Under what spot rate scenario would the forward hedge outperform the put hedge?
```

---

## Technical Verification

All formulas verified against Eun & Resnick, Chapter 7:

| Formula | Status | Source |
|---------|--------|--------|
| Call payoff: C_T = Max[S_T - E, 0] | Verified | Ch7, Eq. 7.1 |
| Put payoff: P_T = Max[E - S_T, 0] | Verified | Ch7, Eq. 7.2 |
| Put-Call Parity: C - P = Se^(-r_f×T) - Ee^(-r_$×T) | Verified | Ch7, Eq. 7.4 |
| BSM Call: C = Se^(-r_f×T)N(d₁) - Ee^(-r_$×T)N(d₂) | Verified | Ch7, Eq. 7.8 |
| Risk-neutral prob: q = [(1+i_$)/(1+i_f) - d]/(u-d) | Verified | Ch7, Eq. 7.12 |

---

## Data Currency Notice

| Data Point | As Of Date | Update Frequency |
|------------|------------|------------------|
| CME volumes | Full year 2024/2025 | Annual reports |
| Central bank rates | December 2025 | Monitor 8x/year |
| Implied volatility | December 2025 | Monitor continuously |
| Basel III rules | 2024 proposals | Monitor regulatory updates |

---

**Document Version:** 1.0
**Created:** January 2026
**Prepared for:** FNCE210 Week 4 Deck Updates
