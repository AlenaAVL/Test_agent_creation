# Week 3 Final Consolidated Update Document
## FNCE210 International Financial Management
### FX Markets, Parity Conditions, and Derivatives

---

## Document Purpose

This consolidated document provides all updated content for Week 3 slide development. It integrates:
- Slide-by-slide update instructions
- Current data and statistics
- Contemporary case studies
- Discussion questions and assessment updates

**Week 3 Covers:** Part 2 (Chapters 5-7)
- Chapter 5: The Market for Foreign Exchange
- Chapter 6: International Parity Relationships
- Chapter 7: Futures and Options on Foreign Exchange

---

# SECTION 1: CRITICAL UPDATES

## 1.1 LIBOR Discontinuation (CRITICAL)

**LIBOR IS HISTORICAL. ALL REFERENCES MUST BE UPDATED.**

| Old Reference | New Reference |
|---------------|---------------|
| LIBOR | SOFR (for USD) |
| "LIBOR + spread" | "SOFR + spread" |
| LIBOR-based pricing | RFR-based pricing |
| LIBOR scandal article | SOFR transition case study |

**Key Dates:**
- June 30, 2023: Most LIBOR settings ceased
- September 30, 2024: Final synthetic USD LIBOR ended
- Current: SOFR is the standard benchmark

## 1.2 FX Market Size Update

**Update all references to market size:**

| Metric | Old (2022) | New (2025) |
|--------|------------|------------|
| Daily turnover | $7.5 trillion | $9.6 trillion |
| Growth | - | +28% |
| Top pair | EUR/USD (22%) | EUR/USD (23%) |
| CNY rank | 5th | 4th |

## 1.3 Interest Rate Environment

**Current rates for examples (December 2025):**

| Central Bank | Rate | Change |
|--------------|------|--------|
| Federal Reserve | 4.25-4.50% | - |
| Bank of Japan | 0.75% | Highest since 1995 |
| ECB | 3.00% | Cutting cycle |
| Bank of England | 4.50% | - |

---

# SECTION 2: CHAPTER 5 - FX MARKET STRUCTURE

## 2.1 Updated Market Overview

### Slide Content: "Global FX Market"

```
The Foreign Exchange Market (2025)

SCALE:
- Daily turnover: $9.6 trillion (April 2025)
- Largest financial market in the world
- 28% increase from 2022

STRUCTURE:
- Decentralized (OTC) market
- 24-hour trading across time zones
- Electronic trading: 70%+ of volume

PARTICIPANTS:
- Commercial banks (market makers)
- Institutional investors
- Corporations (hedging)
- Central banks
- Retail traders (growing)
- Algorithmic/HFT traders (growing)
```

### Slide Content: "Major Currency Pairs"

```
Currency Pair Rankings (2025)

By Share of Turnover:
1. EUR/USD    23%   (stable)
2. USD/JPY    14%   (carry trade interest)
3. GBP/USD    10%   (stable)
4. USD/CNY     7%   (up from 4% in 2019)
5. USD/CAD     5%   (stable)

Key Trends:
- Chinese yuan rising in importance
- RMB now 4th most traded currency
- Emerging market currencies growing share
```

## 2.2 Forward Contract Updates

### Slide Content: "Forward Rate Determination"

**REMOVE all LIBOR references. Use this:**

```
Forward Rate Pricing

Theoretical Foundation: Interest Rate Parity
F/S = (1 + i_d)/(1 + i_f)

Benchmark Rates (Post-LIBOR):
- USD: SOFR (Secured Overnight Financing Rate)
- EUR: €STR (Euro Short-Term Rate)
- GBP: SONIA (Sterling Overnight Index Average)
- JPY: TONAR (Tokyo Overnight Average Rate)
- CHF: SARON (Swiss Average Rate Overnight)

Key Change:
LIBOR permanently discontinued September 30, 2024
All new contracts use risk-free rates (RFRs)
```

## 2.3 Cross-Rate Calculations (Unchanged)

```
Cross-Rate Formula

S(A/B) = S(A/C) × S(C/B)

Example:
EUR/GBP = EUR/USD × USD/GBP
EUR/GBP = 1.08 × (1/1.26) = 0.857

Triangular Arbitrage:
If cross-rates inconsistent, arbitrage profit available
```

---

# SECTION 3: CHAPTER 6 - PARITY CONDITIONS

## 3.1 Interest Rate Parity (IRP)

### Slide Content: "Interest Rate Parity"

```
Interest Rate Parity (IRP)

FORMULA:
F/S = (1 + i_$)/(1 + i_foreign)

Or approximately:
(F - S)/S ≈ i_$ - i_f

INTERPRETATION:
- Forward premium = Interest rate differential
- High-rate currency trades at forward discount
- Low-rate currency trades at forward premium

ENFORCEMENT:
Covered interest arbitrage eliminates deviations
```

### Slide Content: "IRP Example (Current Rates)"

```
IRP Application: USD/JPY (December 2025)

Given:
- Spot rate: S = ¥150/$
- US rate (SOFR): i_$ = 4.25%
- Japan rate: i_¥ = 0.75%
- Term: 1 year

Calculate Forward Rate:
F = S × (1 + i_$)/(1 + i_¥)
F = 150 × (1.0425)/(1.0075)
F = 150 × 1.0347
F = ¥155.21/$

Forward Premium on Yen:
(155.21 - 150)/150 = 3.47%

INTERPRETATION:
Yen trades at 3.47% forward premium
(reflects interest rate differential)
```

## 3.2 Carry Trade Content

### Slide Content: "The Carry Trade"

```
Currency Carry Trade

DEFINITION:
Borrow in low-interest-rate currency
Invest in high-interest-rate currency/assets

MECHANICS:
1. Borrow ¥10 million at 0.75%
2. Convert to USD at ¥150/$  →  $66,667
3. Invest at 4.25% (1 year)  →  $69,500
4. Convert back to JPY to repay

PROFIT (if exchange rate unchanged):
$69,500 × 150 = ¥10,425,000
Less: ¥10,075,000 owed
Profit: ¥350,000 (3.5%)

RISK:
Currency appreciation in funding currency
(as occurred in August 2024)
```

### Slide Content: "Case Study: August 2024 Unwind"

```
JPY Carry Trade Crisis (August 2024)

SETUP (2022-2024):
- Fed raised rates to 5.25%
- BOJ kept rates at 0% to -0.1%
- Differential: 5%+ interest income
- Yen weakened ¥115 → ¥160/$
- Carry traders earned interest + currency gains

TRIGGER (July-August 2024):
- July 31: BOJ surprise rate hike to 0.25%
- August 2: Weak US jobs report
- Expectation: Fed cuts + BOJ hikes

UNWIND (August 5, 2024):
- TOPIX fell 12% (worst since 1987)
- VIX spiked to COVID-era levels
- JPY strengthened 6%+ in days
- Est. 65-75% of positions unwound

LESSON:
IRP's prediction (yen should strengthen)
was delayed but not denied
```

## 3.3 Purchasing Power Parity (PPP)

### Slide Content: "Absolute PPP"

```
Absolute Purchasing Power Parity

FORMULA:
S = P_domestic / P_foreign

INTERPRETATION:
Exchange rate equals ratio of price levels
Identical goods should cost the same globally

BIG MAC PPP EXAMPLE (January 2025):
US Big Mac: $5.79
China Big Mac: ¥26.90 (≈ $3.55)

Implied PPP Rate:
S = 26.90 / 5.79 = 4.65 CNY/$

Actual Rate: ~7.30 CNY/$

Yuan Undervaluation:
(7.30 - 4.65) / 7.30 = 36%
```

### Slide Content: "Big Mac Index 2025"

```
Big Mac Index (January 2025)

MOST OVERVALUED (vs USD):
Switzerland    +38%  ($7.99)
Norway         +25%
Euro area      +10%

MOST UNDERVALUED:
Taiwan         -59%  ($2.38)
Indonesia      -56%  ($2.54)
India          -55%  ($2.62)
China          -39%  ($3.55)
Japan          -35%

INTERPRETATION:
Asian currencies appear significantly undervalued
Consistent with carry trade dynamics (pre-August 2024)

LIMITATION:
Tradability, local costs, taxes affect prices
GDP-adjusted version also available
```

### Slide Content: "Relative PPP"

```
Relative Purchasing Power Parity

FORMULA:
e ≈ π_domestic - π_foreign

Where e = expected exchange rate change

INTERPRETATION:
Currency of high-inflation country depreciates
Rate of depreciation ≈ inflation differential

EXAMPLE: Turkey (2024)
Turkey inflation: 75% (peak)
US inflation: 3%
Expected TRY depreciation: 72%
Actual: ~35-40% depreciation

Relative PPP works better for high-inflation cases
```

## 3.4 Fisher Effects

### Slide Content: "Fisher Effect"

```
The Fisher Effect

DOMESTIC FISHER:
i = ρ + E(π)

Where:
i = Nominal interest rate
ρ = Real interest rate
E(π) = Expected inflation

EXAMPLE (2025):
US nominal rate: 4.25%
US expected inflation: 2.5%
US real rate: 1.75%

INTERNATIONAL FISHER EFFECT:
E(e) = i_$ - i_f

Expected currency change equals interest differential
(same prediction as IRP for expected spot rate)
```

---

# SECTION 4: CHAPTER 7 - DERIVATIVES

## 4.1 Currency Futures

### Slide Content: "Futures vs Forwards"

```
Currency Futures vs Forward Contracts

                    FUTURES           FORWARDS
Exchange:           CME/ICE           OTC (banks)
Standardization:    Yes               Customized
Margin:             Required          Credit line
Mark-to-Market:     Daily             Settlement at maturity
Counterparty Risk:  Clearinghouse     Bilateral
Liquidity:          High (majors)     Deep (interbank)

PRICING:
Both follow same IRP relationship
F = S × (1 + i_$)^T / (1 + i_f)^T

CME TRENDS (2024-2025):
- Record JPY futures volume (carry trade hedging)
- Micro contracts for retail
- Growing EUR/USD options
```

## 4.2 Currency Options

### Slide Content: "Currency Options Pricing"

**UPDATE to remove LIBOR:**

```
Black-Scholes for Currency Options
(Garman-Kohlhagen Model)

CALL OPTION:
C = S × e^(-r_f × T) × N(d₁) - K × e^(-r_d × T) × N(d₂)

Where:
d₁ = [ln(S/K) + (r_d - r_f + σ²/2)T] / (σ√T)
d₂ = d₁ - σ√T

CURRENT PARAMETERS (USD/JPY, 2025):
S = ¥150/$
r_$ (SOFR-based) = 4.25%
r_¥ (TONAR-based) = 0.75%
σ (implied volatility) = 12-15%
  (elevated post-August 2024)

KEY CHANGE:
All rate inputs now use SOFR/RFRs
(LIBOR discontinued September 2024)
```

### Slide Content: "Put-Call Parity"

```
Put-Call Parity for Currency Options

FORMULA:
C - P = S × e^(-r_f × T) - K × e^(-r_d × T)

INTERPRETATION:
Call - Put = Present value of forward position

ARBITRAGE ENFORCEMENT:
If violated, arbitrage between options and forward

PRACTICAL USE:
- Price puts from calls (or vice versa)
- Synthetic positions
- Identify mispricings
```

---

# SECTION 5: DISCUSSION QUESTIONS

## For Classroom Discussion

### IRP and Carry Trade

1. **IRP Violation?** The yen carry trade was profitable for 2+ years (2022-2024). Does this mean IRP was violated? Explain why or why not.

2. **August 2024 Unwind:** Using IRP, explain what should happen to a currency whose interest rate suddenly rises (as Japan's did in July 2024). How does this explain the carry trade unwind?

3. **Forward Premium Puzzle:** Research shows high-interest-rate currencies often appreciate in the short term (opposite of IRP prediction). How does the August 2024 episode relate to this puzzle?

### PPP Applications

4. **Yuan Valuation:** The Big Mac Index shows the yuan is 39% undervalued. If China allowed full capital mobility and a free float, what would you expect to happen to the exchange rate? What barriers prevent this adjustment?

5. **Inflation Differential:** Turkey's inflation exceeded the US by 70+ percentage points in 2024. Calculate the PPP-predicted depreciation. Compare to actual TRY performance. Why might they differ?

### SOFR Transition

6. **Benchmark Change:** Why did regulators require the transition from LIBOR to SOFR? What characteristics make SOFR more manipulation-resistant?

7. **Spread Adjustment:** A legacy swap referenced 3-month LIBOR. The ISDA fallback adds 26.161 bps to SOFR. Why is this adjustment necessary? Is it fair to both parties?

### Options Strategy

8. **Hedging Choice:** A Japanese exporter expects to receive $10 million in 6 months. Compare hedging with: (a) forward contract, (b) put option on USD. When would each be preferred?

9. **Volatility Impact:** Implied volatility on JPY options rose sharply in August 2024. How does this affect option prices? Who benefits and who is hurt?

---

# SECTION 6: ASSESSMENT UPDATES

## Multiple Choice Updates

### REMOVE questions about:
- Current LIBOR rates
- LIBOR as FX forward benchmark
- Outdated FX market size (<$7T)

### ADD questions about:

**Q1:** Which of the following is the current benchmark interest rate for USD-denominated contracts?
a) LIBOR
b) SOFR ✓
c) Prime Rate
d) Treasury Bill Rate

**Q2:** The daily turnover in global FX markets (2025) is approximately:
a) $5 trillion
b) $7 trillion
c) $10 trillion ✓
d) $15 trillion

**Q3:** In August 2024, the yen carry trade unwound violently because:
a) The Fed raised rates unexpectedly
b) The BOJ raised rates and signaled more hikes ✓
c) China devalued the yuan
d) Oil prices collapsed

**Q4:** According to IRP, if US rates are 4% and Japanese rates are 0.5%, the yen should trade at a forward:
a) Premium ✓
b) Discount
c) Neither
d) Cannot be determined

## Calculation Problem Updates

### Update all problems to use:
- SOFR (not LIBOR) as USD benchmark
- Current realistic rate differentials
- Post-2024 exchange rate levels

**Sample Updated Problem:**

```
Problem: IRP Application

Given:
- Spot rate: S₀ = ¥148/$
- US 6-month SOFR: 4.20% (annualized)
- Japan 6-month rate: 0.60% (annualized)

Calculate:
a) 6-month forward rate using IRP
b) Forward premium/discount on yen (annualized)
c) If market quotes F = ¥146/$, describe arbitrage strategy

Solution:
a) F = 148 × (1 + 0.042/2)/(1 + 0.006/2)
   F = 148 × 1.021/1.003 = 150.66 ¥/$

b) Premium = (150.66 - 148)/148 × (12/6) = 3.6%
   Yen at forward premium (as expected: low-rate currency)

c) Market F = ¥146 vs Theory F = ¥150.66
   Yen overpriced in forward market

   Arbitrage:
   - Borrow USD, convert to yen spot
   - Invest yen at Japanese rate
   - Sell yen forward at ¥146/$
   - Profit from mispricing
```

---

# SECTION 7: SUPPLEMENTARY MATERIAL SUMMARY

## New Materials Created

| File | Content | Replaces |
|------|---------|----------|
| `01-case-libor-to-sofr-transition.md` | SOFR transition case study | LIBOR Scandal (2016) |
| `02-case-jpy-carry-trade-unwind-2024.md` | August 2024 carry trade crisis | N/A (new) |

## Existing Materials Status

| Material | Status | Notes |
|----------|--------|-------|
| Lesson 3 Mindmap | Update data | FX market size |
| Recap Quiz Week 3 | Keep | Questions still valid |
| LIBOR Scandal Article | **REPLACE** | Critically outdated |

---

# SECTION 8: VISUAL AIDS

## Recommended Diagrams

### 1. IRP Relationship
```
        Spot Rate (S)
             │
             │ IRP Links
             ▼
    ┌─────────────────┐
    │ F/S = (1+i_d)   │
    │      ────────   │
    │      (1+i_f)    │
    └─────────────────┘
             │
             ▼
        Forward Rate (F)
```

### 2. Parity Conditions Nexus
```
                    PPP
                     │
        ┌────────────┼────────────┐
        │            │            │
      IRP ◄──────────┼──────────► Fisher
        │            │            │
        └────────────┼────────────┘
                     │
            International
            Fisher Effect
```

### 3. Carry Trade Mechanics
```
BORROW              CONVERT            INVEST
  ¥     ─────────►   $    ─────────►   $ Assets
 0.75%             S = ¥150/$          4.25%
   │                                      │
   │           1 YEAR LATER               │
   │                                      │
REPAY   ◄─────────   $    ◄───────────  RECEIVE
¥ + int           ???/$ ← RISK!         $ + int

If ¥ appreciates: LOSS
If ¥ depreciates: GAIN
```

---

# SECTION 9: QUICK REFERENCE TABLES

## Current Exchange Rates (Use for Examples)

| Pair | Rate (Approx.) | Notes |
|------|----------------|-------|
| USD/JPY | ¥150/$ | Post-carry trade volatility |
| EUR/USD | $1.08/€ | Range-bound |
| GBP/USD | $1.26/£ | - |
| USD/CNY | ¥7.30/$ | Managed |

## Current Interest Rates

| Currency | Policy Rate | Benchmark |
|----------|-------------|-----------|
| USD | 4.25-4.50% | SOFR |
| JPY | 0.75% | TONAR |
| EUR | 3.00% | €STR |
| GBP | 4.50% | SONIA |
| CHF | 0.50% | SARON |

## Key Formulas Quick Reference

| Formula | Description |
|---------|-------------|
| F/S = (1+i_d)/(1+i_f) | Interest Rate Parity |
| S = P_d/P_f | Absolute PPP |
| e ≈ π_d - π_f | Relative PPP |
| i = ρ + E(π) | Fisher Effect |
| C - P = S×e^(-r_f×T) - K×e^(-r_d×T) | Put-Call Parity |

---

**Document Version:** 1.0
**Created:** January 2026
**Status:** FINAL - Ready for Slide Development

**Files in Week 3 Package:**
1. `00-week3-deck-updates.md` - Slide-by-slide instructions
2. `01-case-libor-to-sofr-transition.md` - SOFR case study
3. `02-case-jpy-carry-trade-unwind-2024.md` - Carry trade case study
4. `03-sources-verification.md` - Academic citations
5. `04-FINAL-week3-consolidated.md` - This document

