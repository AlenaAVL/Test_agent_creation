# FNCE210 Week 4: Currency Derivatives
## Consolidated Update Package (FINAL)

---

## Document Purpose

This consolidated document provides all updated content for Week 4 of FNCE210, covering Chapter 7: Futures and Options on Foreign Exchange. All content has been updated to reflect 2024-2025 market conditions and verified against academic sources.

---

## Executive Summary

### Key Updates Made

| Category | Old Content (2015-2018) | New Content (2025) |
|----------|------------------------|-------------------|
| **Interest Rate Environment** | Negative rates discussion | Positive rates globally (except historical context) |
| **Benchmark Rates** | LIBOR references | SOFR (USD), ESTR (EUR), SONIA (GBP) |
| **Market Data** | Pre-2020 volumes | 2024-2025 CME record volumes |
| **Case Studies** | Negative rates article (2016) | Interest rate normalization cycle |
| **Volatility Context** | Normal vol (~8%) | Post-August 2024 elevated vol (~10-12%) |
| **Corporate Hedging** | Generic examples | 2025 trends, options surge |

### Files in This Package

1. **00-week4-deck-updates.md** - Slide-by-slide update instructions
2. **01-case-from-negative-rates-to-normalization.md** - Replaces negative rates article
3. **02-fx-derivatives-market-2025.md** - Current market data and trends
4. **03-sources-verification.md** - Academic citation verification
5. **04-FINAL-week4-consolidated.md** - This consolidated document

---

## Part 1: Core Technical Content (Unchanged Formulas)

### Forward Pricing (Interest Rate Parity)

```
F = S × (1 + i_domestic)/(1 + i_foreign)

Approximation: (F - S)/S ≈ i_domestic - i_foreign
```

**Current Application (December 2025):**
```
USD/JPY Example:
- Spot: ¥150/$
- US SOFR: 4.35%
- Japan rate: 0.60%
- 6-month forward: 150 × (1.003)/(1.02175) = ¥147.24/$

The yen is at a 3.68% annualized forward PREMIUM
```

### Option Payoff Formulas

```
Call at expiration: C_T = Max[S_T - E, 0]
Put at expiration: P_T = Max[E - S_T, 0]

Call profit: Max[S_T - E, 0] - Premium
Put profit: Max[E - S_T, 0] - Premium
```

### Put-Call Parity (Currency Options)

```
C - P = Se^(-r_f×T) - Ee^(-r_$×T)

Where:
C = Call premium
P = Put premium
S = Spot rate
E = Exercise price
r_f = Foreign interest rate
r_$ = Domestic interest rate
T = Time to expiration (years)
```

### Binomial Option Pricing Model

```
Step 1: Calculate future spot prices
S_u = S × u
S_d = S × d

Step 2: Calculate option payoffs
C_u = Max[S_u - E, 0]
C_d = Max[S_d - E, 0]

Step 3: Risk-neutral probability
q = [(1 + i_$)/(1 + i_f) - d] / (u - d)

Step 4: Option value today
C_0 = [q × C_u + (1-q) × C_d] / (1 + i_$)
```

**2025 Example:**
```
Given: S = $1.05/EUR, u = 1.08, d = 0.94, E = $1.05
       i_$ = 4.25%, i_EUR = 2.10% (quarterly: 1.06%, 0.525%)

S_u = 1.05 × 1.08 = $1.134
S_d = 1.05 × 0.94 = $0.987

C_u = Max[1.134 - 1.05, 0] = $0.084
C_d = Max[0.987 - 1.05, 0] = $0.00

q = [(1.0106/1.00525) - 0.94] / (1.08 - 0.94)
q = [1.00532 - 0.94] / 0.14 = 0.467

C_0 = [0.467 × 0.084 + 0.533 × 0] / 1.0106
C_0 = 0.0392 / 1.0106 = $0.0388 per EUR
```

### Black-Scholes-Merton (Garman-Kohlhagen)

```
Call: C = Se^(-r_f×T) × N(d₁) - Ee^(-r_$×T) × N(d₂)
Put:  P = Ee^(-r_$×T) × N(-d₂) - Se^(-r_f×T) × N(-d₁)

d₁ = [ln(S/E) + (r_$ - r_f + σ²/2)×T] / (σ√T)
d₂ = d₁ - σ√T
```

**2025 Parameters:**
```
For USD/EUR option:
- r_$ (SOFR): 4.35%
- r_f (ESTR): 2.10%
- σ: 8-10%

For USD/JPY option:
- r_$ (SOFR): 4.35%
- r_f: 0.60%
- σ: 10-14% (elevated post-August 2024)
```

---

## Part 2: Updated Market Context

### Interest Rate Environment

**The End of Negative Rates:**

| Central Bank | 2016 Rate | Dec 2025 Rate | Change |
|--------------|-----------|---------------|--------|
| Federal Reserve | 0.50% | 4.25-4.50% | +375bp |
| ECB | -0.40% | 2.00% | +240bp |
| Bank of Japan | -0.10% | 0.75% | +85bp |
| Swiss National Bank | -0.75% | 0.50% | +125bp |
| Bank of England | 0.25% | 3.75% | +350bp |

**2025: Year of Easing**
- 9 of 10 major currency central banks cut rates
- 850 basis points in cuts across 32 reductions
- Biggest easing cycle since 2009
- Japan: The exception (still hiking)

### CME FX Derivatives Market

**Volume Statistics (2024-2025):**

| Product | 2024 ADV | 2025 ADV | Change |
|---------|----------|----------|--------|
| FX Futures | 1,000,000 | 980,000 | -2% |
| FX Options | 45,000 | **53,000** | **+19%** |
| FX Link | 32,000 | - | Record |

**Key Trend:** Options volume exploded due to August 2024 volatility

### Implied Volatility Levels

| Currency Pair | Pre-Aug 2024 | Aug 2024 Peak | Dec 2025 |
|---------------|--------------|---------------|----------|
| EUR/USD | 7% | 10% | 8.5% |
| USD/JPY | 9% | **16%** | 11.5% |
| GBP/USD | 8% | 12% | 9.5% |
| AUD/USD | 9% | 13% | 10.5% |

**USD/JPY volatility remains elevated above historical average**

### August 2024 Carry Trade Unwind

**Timeline:**
| Date | Event | Impact |
|------|-------|--------|
| July 31 | BOJ hikes to 0.25% | Surprise, JPY strengthens |
| Aug 2 | US jobs: 114K (exp 175K) | Fed cut expectations |
| Aug 5 | TOPIX -12%, VIX to 65 | Full panic |
| Aug 6-7 | BOJ signals pause | Partial recovery |

**Impact on Options Market:**
- Implied volatility spiked 50%+
- Risk reversals showed strong JPY call demand
- Corporate hedging shifted toward options
- BNP Paribas: 2x options volume vs prior year

---

## Part 3: CME Contract Specifications (Current)

### Standard FX Futures

| Currency | Contract Size | Tick Size | Tick Value |
|----------|--------------|-----------|------------|
| EUR | EUR 125,000 | $0.00005 | $6.25 |
| JPY | JPY 12,500,000 | $0.0000005 | $6.25 |
| GBP | GBP 62,500 | $0.0001 | $6.25 |
| CHF | CHF 125,000 | $0.0001 | $12.50 |
| AUD | AUD 100,000 | $0.0001 | $10.00 |
| CAD | CAD 100,000 | $0.00005 | $5.00 |

### Micro FX Futures (Retail)

| Currency | Contract Size | Tick Value |
|----------|--------------|------------|
| Micro EUR | EUR 12,500 | $0.625 |
| Micro GBP | GBP 6,250 | $0.625 |
| Micro JPY | JPY 1,250,000 | $0.625 |

### Futures vs Forwards Comparison

| Feature | Futures | Forwards |
|---------|---------|----------|
| Venue | CME Exchange | OTC (Banks) |
| Standardization | Yes | Customizable |
| Counterparty | Clearinghouse | Bank |
| Settlement | Daily MTM | At maturity |
| Margin | Initial + maintenance | Credit line |
| Actual delivery | ~1% | ~90% |
| Liquidity | High (majors) | Depends on bank |
| Capital treatment | Lower (Basel III) | Higher |

---

## Part 4: Option Terminology and Greeks

### Basic Terminology

| Term | Definition |
|------|------------|
| **Call** | Right to BUY currency at strike price |
| **Put** | Right to SELL currency at strike price |
| **Strike (E)** | Exercise price |
| **Premium** | Price paid for option |
| **American** | Exercise any time before expiration |
| **European** | Exercise only at expiration |
| **ITM** | In-the-money (has intrinsic value) |
| **ATM** | At-the-money (S ≈ E) |
| **OTM** | Out-of-the-money (no intrinsic value) |

### Option Value Components

```
Option Premium = Intrinsic Value + Time Value

Intrinsic Value (Call) = Max[S - E, 0]
Intrinsic Value (Put) = Max[E - S, 0]

Time Value = Premium - Intrinsic Value
```

### Option Greeks

| Greek | Symbol | Measures | Call Sign |
|-------|--------|----------|-----------|
| **Delta** | Δ | Price sensitivity (∂C/∂S) | + |
| **Gamma** | Γ | Delta stability (∂²C/∂S²) | + |
| **Theta** | Θ | Time decay (∂C/∂t) | - |
| **Vega** | ν | Volatility sensitivity (∂C/∂σ) | + |
| **Rho** | ρ | Interest rate sensitivity (∂C/∂r) | + |

**Post-August 2024 Focus:**
- Vega became paramount (volatility spike)
- Theta accelerates near expiration
- Delta hedging more frequent

---

## Part 5: Hedging Strategies (Updated)

### Corporate Hedging with Forwards

**Example: US Importer**
```
Scenario: Owes EUR 5 million in 6 months
Risk: EUR appreciates → Higher USD cost

Forward Hedge:
- Current spot: $1.0500/EUR
- 6-month forward: $1.0617/EUR (IRP)
- Lock in cost: EUR 5M × $1.0617 = $5,308,500

Outcome: Guaranteed cost regardless of spot rate at maturity
```

### Corporate Hedging with Options

**Example: US Exporter**
```
Scenario: Will receive EUR 5 million in 6 months
Risk: EUR depreciates → Lower USD revenue

Put Option Hedge:
- Buy EUR put, strike $1.0500
- Premium: $0.020/EUR
- Total premium: EUR 5M × $0.020 = $100,000

Outcomes:
If EUR/USD = $1.0800: Let expire, sell at spot → $5.4M - $100K = $5.3M
If EUR/USD = $0.9800: Exercise put → $5.25M - $100K = $5.15M

Floor: $5.15 million (strike × notional - premium)
Upside: Unlimited participation
```

### Forward vs Options Decision

| Factor | Favors Forward | Favors Options |
|--------|---------------|----------------|
| View on direction | Confident | Uncertain |
| Premium budget | Limited | Available |
| Volatility | Low | High |
| Upside desire | Not needed | Want participation |
| Accounting | Simpler | More complex |

### 2025 Corporate Hedging Trends

**Shifts in Practice:**
1. **Options usage growing** (+12% YoY in surveys)
2. **Natural hedging preferred** where possible
3. **Dynamic hedging** gaining popularity
4. **Some major firms don't hedge** (Amazon, Meta, Tesla)

**Reasons for Options Preference (2025):**
- Elevated volatility post-August 2024
- Tariff uncertainty
- Desire for flexibility
- Asymmetric risk profiles

---

## Part 6: Discussion Questions

### Futures and Forwards

1. **Basel III Impact:** Why might Basel III capital requirements encourage corporations to shift from OTC forwards to exchange-traded futures? What are the tradeoffs?

2. **Daily Settlement:** How does the daily mark-to-market feature of futures contracts affect the actual cash flows compared to a forward contract with the same initial price?

### Options Pricing

3. **Volatility Spike:** The August 2024 carry trade unwind caused USD/JPY implied volatility to spike from 10% to 16%.
   a) How would this affect the price of an ATM USD/JPY call option?
   b) What happens to the time value vs intrinsic value breakdown?

4. **Put-Call Parity:** Given the following data, verify put-call parity holds:
   - Spot EUR/USD: $1.0500
   - Strike: $1.0500
   - 90-day EUR call premium: $0.025
   - 90-day EUR put premium: $0.022
   - US SOFR: 4.35%
   - ESTR: 2.10%

### Binomial Model

5. **Interest Rate Sensitivity:** Using the binomial model, demonstrate how the value of a EUR call option changes when:
   a) US interest rate increases by 50bp
   b) EUR interest rate increases by 50bp
   Explain why the effects differ.

### Hedging Strategy

6. **Strategic Choice:** A US multinational expects to receive JPY 500 million in 6 months. Given that:
   - Current implied volatility is 11.5% (elevated)
   - Interest rate differential is 3.75%
   - The company has limited FX expertise

   Should they use a forward hedge or put option hedge? What factors should influence this decision?

---

## Part 7: Practice Problems

### Problem 1: Forward Rate Calculation

**Given:**
- Spot USD/CHF: 0.8800
- 6-month US SOFR: 4.30%
- 6-month Swiss rate: 0.50%

**Calculate:**
a) The 6-month forward rate
b) The annualized forward premium/discount on CHF
c) If a bank quotes 0.8650, is there an arbitrage opportunity?

**Solution:**
a) F = 0.8800 × (1 + 0.0025)/(1 + 0.0215) = 0.8800 × 0.9814 = 0.8636 CHF/$
b) Forward discount on CHF = (0.8636 - 0.8800)/0.8800 × 2 × 100 = -3.73%
c) If quoted at 0.8650 > 0.8636 (IRP): CHF is overpriced forward
   Arbitrage: Borrow USD → Buy CHF spot → Invest CHF → Sell CHF forward

### Problem 2: Binomial Option Pricing

**Given:**
- Spot EUR/USD: $1.0500
- u = 1.06, d = 0.95
- Strike: $1.0500
- Quarterly i_$ = 1.06%, i_EUR = 0.525%

**Calculate the EUR call option value.**

**Solution:**
```
Step 1: S_u = 1.05 × 1.06 = $1.113
        S_d = 1.05 × 0.95 = $0.9975

Step 2: C_u = Max[1.113 - 1.05, 0] = $0.063
        C_d = Max[0.9975 - 1.05, 0] = $0.00

Step 3: q = [(1.0106/1.00525) - 0.95] / (1.06 - 0.95)
        q = [1.00532 - 0.95] / 0.11 = 0.503

Step 4: C_0 = [0.503 × 0.063 + 0.497 × 0] / 1.0106
        C_0 = 0.0317 / 1.0106 = $0.0314 per EUR
```

### Problem 3: Options Hedging

**Given:**
- US company will receive EUR 2 million in 90 days
- Spot EUR/USD: $1.0500
- 90-day forward: $1.0570
- EUR put (E = $1.05): Premium = $0.018/EUR

**Calculate:**
a) USD received if unhedged and spot falls to $1.0200
b) USD received with forward hedge
c) USD received with put option hedge if spot falls to $1.0200
d) Break-even spot rate where forward hedge outperforms put hedge

**Solution:**
a) Unhedged at $1.02: EUR 2M × $1.02 = $2,040,000
b) Forward: EUR 2M × $1.057 = $2,114,000
c) Put hedge at $1.02: Exercise put at $1.05
   Revenue = EUR 2M × $1.05 - Premium = $2,100,000 - $36,000 = $2,064,000
d) Break-even: Forward value = Put floor + upside
   $2,114,000 = (EUR 2M × S) - $36,000
   S = $2,150,000 / 2,000,000 = $1.075
   If spot > $1.075, put hedge better; if spot < $1.075, forward better

---

## Part 8: Key Terms Glossary

| Term | Definition |
|------|------------|
| **Binomial Model** | Option pricing using discrete up/down price movements |
| **Black-Scholes-Merton** | Continuous-time option pricing model |
| **Call Option** | Right to buy currency at strike price |
| **Clearinghouse** | Central counterparty guaranteeing futures trades |
| **Delta** | Option price sensitivity to underlying price |
| **Forward Contract** | OTC agreement to exchange currencies at future date |
| **Futures Contract** | Standardized exchange-traded forward |
| **Garman-Kohlhagen** | BSM adaptation for currency options |
| **Hedging** | Reducing FX exposure using derivatives |
| **Implied Volatility** | Market's expectation of future volatility |
| **Intrinsic Value** | Option value if exercised immediately |
| **Mark-to-Market** | Daily settlement of futures gains/losses |
| **Put Option** | Right to sell currency at strike price |
| **Risk-Neutral Valuation** | Pricing using probability-adjusted payoffs |
| **SOFR** | Secured Overnight Financing Rate (USD benchmark) |
| **Strike Price** | Exercise price of an option |
| **Time Value** | Option premium above intrinsic value |
| **Vega** | Option price sensitivity to volatility |

---

## Quick Reference Card

### Current Market Data (December 2025)

**Interest Rates:**
```
Fed funds:     4.25-4.50%
ECB deposit:   2.00%
BOJ policy:    0.75%
BOE Bank Rate: 3.75%
```

**Implied Volatility (3M ATM):**
```
EUR/USD: 8.5%
USD/JPY: 11.5%
GBP/USD: 9.5%
```

**CME Contract Sizes:**
```
EUR: EUR 125,000
JPY: JPY 12,500,000
GBP: GBP 62,500
```

### Key Formulas

```
Forward (IRP):    F = S × (1 + i_$)/(1 + i_f)
Call payoff:      C_T = Max[S_T - E, 0]
Put payoff:       P_T = Max[E - S_T, 0]
Put-call parity:  C - P = Se^(-r_f×T) - Ee^(-r_$×T)
Risk-neutral q:   q = [(1+i_$)/(1+i_f) - d]/(u-d)
Binomial value:   C_0 = [q×C_u + (1-q)×C_d]/(1+i_$)
```

---

## Document Metadata

**Package Contents:**
- 00-week4-deck-updates.md (Slide instructions)
- 01-case-from-negative-rates-to-normalization.md (Case study)
- 02-fx-derivatives-market-2025.md (Market data)
- 03-sources-verification.md (Citations)
- 04-FINAL-week4-consolidated.md (This document)

**Academic Verification:**
- All formulas verified against Eun & Resnick, 9th Edition
- Market data from CME Group, BIS, central banks
- Cross-referenced across multiple sources

**Document Version:** 1.0
**Created:** January 2026
**Prepared for:** FNCE210 Week 4 Final Package
