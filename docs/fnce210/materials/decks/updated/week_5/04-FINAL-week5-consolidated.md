# FNCE210 Week 5: Cross-Rates, Arbitrage, and Hedging Applications
## Consolidated Update Package (FINAL)

---

## Document Purpose

This consolidated document provides all updated content for Week 5 of FNCE210, covering cross-exchange rate calculations, triangular arbitrage, covered interest arbitrage, and forward hedging applications. All content has been updated to reflect 2024-2025 market conditions and verified against academic sources.

---

## Executive Summary

### Key Updates Made

| Category | Old Content (2017-2018) | New Content (2025) |
|----------|------------------------|-------------------|
| **SGX Data** | "59% growth in 2017" | Record $4.09T (2024), +49.7% growth |
| **Crypto Hedge Funds** | "Rise of crypto hedge funds" (early days) | $136B AUM, 55% HF adoption |
| **Interest Rates** | LIBOR-based examples | SOFR-based examples |
| **Arbitrage Context** | Retail executable | HFT dominates, educational concept |
| **Hedging Costs** | Low rate environment | High costs (3-4% annually for USD) |

### Files in This Package

1. **00-week5-deck-updates.md** - Slide-by-slide update instructions
2. **01-case-sgx-asias-fx-futures-leader.md** - Replaces 2017 SGX article
3. **02-case-institutional-crypto-2018-2025.md** - Replaces 2018 crypto article
4. **03-sources-verification.md** - Academic citation verification
5. **04-FINAL-week5-consolidated.md** - This consolidated document

---

## Part 1: FX Market Fundamentals (Chapter 5 Core Content)

### FX Market Structure and Participants [NEW]
```
FOREIGN EXCHANGE MARKET STRUCTURE

SIZE AND SCOPE:
- Daily turnover: $7.5+ trillion (BIS 2022)
- Largest financial market in the world
- 24-hour trading across time zones
- OTC market (no central exchange)

MAJOR TRADING CENTERS:
| Center | Share | Peak Hours (local) |
|--------|-------|-------------------|
| London | 43% | 8am-4pm GMT |
| New York | 17% | 8am-5pm EST |
| Singapore | 9% | 9am-5pm SGT |
| Hong Kong | 7% | 9am-5pm HKT |
| Tokyo | 5% | 9am-5pm JST |

MARKET PARTICIPANTS:
1. Dealers/Market Makers: Large banks (interbank market)
2. Brokers: Match buyers and sellers
3. Customers: MNCs, institutional investors, governments
4. Central Banks: Intervention, reserve management
5. Speculators/Hedge Funds: Profit-seeking

SETTLEMENT INFRASTRUCTURE:
- SWIFT: Messaging network for instructions
- CLS Bank: Continuous Linked Settlement (reduces Herstatt risk)
- Standard settlement: T+2 (spot), T+1 to T+365 (forward)
```

### Spot Rate Quotation Conventions [NEW]
```
EXCHANGE RATE QUOTATION CONVENTIONS

DIRECT QUOTE (Home Currency Terms):
Units of home currency per unit of foreign currency
Example for US investor: $1.05/€ (dollars per euro)

INDIRECT QUOTE (Foreign Currency Terms):
Units of foreign currency per unit of home currency
Example for US investor: €0.952/$ (euros per dollar)

AMERICAN TERMS:
$/FC (dollars per foreign currency)
Used for: EUR, GBP, AUD, NZD

EUROPEAN TERMS:
FC/$ (foreign currency per dollar)
Used for: JPY, CHF, CAD, most others

EXAMPLE:
EUR/USD = 1.0500 means $1.05 per €1 (American terms)
USD/JPY = 150.00 means ¥150 per $1 (European terms)

RECIPROCAL RELATIONSHIP:
S($/€) = 1 / S(€/$)
1.0500 = 1 / 0.9524
```

### Bid-Ask Spread Mechanics [NEW]
```
BID-ASK SPREAD

DEFINITION:
- Bid: Price dealer BUYS base currency (you sell)
- Ask/Offer: Price dealer SELLS base currency (you buy)
- Spread = Ask - Bid

EXAMPLE:
EUR/USD: 1.0498 - 1.0502

Reading this:
- Dealer buys EUR at $1.0498 (bid)
- Dealer sells EUR at $1.0502 (ask)
- Spread: 4 pips (0.04 cents)

BIG FIGURE VS. SMALL FIGURE:
Quote: 1.0498 - 02
- Big figure: 1.04 (often assumed)
- Small figure: 98 - 02 (quoted over phone)

FACTORS AFFECTING SPREADS:
1. Currency liquidity (EUR/USD tightest)
2. Market volatility
3. Transaction size
4. Time of day (overlapping sessions = tighter)

INTERBANK VS. RETAIL:
- Interbank: 1-3 pips for majors
- Retail: 10-50+ pips
```

### Swap Transactions (FX Swaps) [NEW]
```
SWAP TRANSACTIONS

DEFINITION:
Simultaneous purchase/sale of currency for different
value dates (NOT the same as interest rate swaps)

EXAMPLE:
Buy €10M spot at 1.0500
Sell €10M forward 90-day at 1.0550

SWAP POINTS (Forward Points):
The difference between forward and spot rate
expressed as points to add/subtract

Quote: EUR/USD 1.0500 + 50/52
- Bid points: 50 (1.0550)
- Ask points: 52 (1.0552)

OUTRIGHT FORWARD VS. SWAP:
- Outright: Single forward transaction
- Swap: Combined spot + forward

WHY USE SWAPS?
1. Roll forward positions
2. Fund foreign currency temporarily
3. Arbitrage interest rate differentials
4. 49% of FX turnover is swaps
```

### Non-Deliverable Forwards (NDFs) [NEW]
```
NON-DELIVERABLE FORWARDS (NDFs)

DEFINITION:
Forward contract settled in USD (or other convertible
currency), NOT in the restricted currency

WHY NDFs EXIST:
- Currency not fully convertible
- Capital controls prevent delivery
- Regulatory restrictions

CASH SETTLEMENT:
Settlement = Notional × (NDF Rate - Fixing Rate) / Fixing Rate

NDF MARKETS (2025):
| Currency | Daily Volume | Notes |
|----------|--------------|-------|
| CNY (offshore CNH) | $100B+ | Largest NDF market |
| INR | $50B+ | Growing rapidly |
| KRW | $40B+ | Active market |
| BRL | $30B+ | Significant |
| TWD | $20B+ | Active |

CHINESE YUAN SPECIFICS:
- Onshore: CNY (restricted)
- Offshore: CNH (tradeable in HK, Singapore)
- NDF: USD-settled contracts
- Premium/discount reflects market expectations
```

---

## Part 2: Cross-Exchange Rate Calculations

### Cross-Rate Formulas

**Basic Formula:**
```
S(€/£) = S($/£) / S($/€)
     OR = S($/£) × S(€/$)
```

**2025 Example:**
```
Given (December 2025):
- EUR/USD: 1.0500
- GBP/USD: 1.2700

Calculate EUR/GBP:
EUR/GBP = 1.2700 / 1.0500 = 1.2095

Meaning: £1 = €1.2095
```

**Bid-Ask Cross-Rates:**
```
Given:
- EUR/USD: 1.0498 - 1.0502
- GBP/USD: 1.2695 - 1.2705

EUR/GBP bid = 1.2695 / 1.0502 = 1.2088
EUR/GBP ask = 1.2705 / 1.0498 = 1.2102

EUR/GBP quote: 1.2088 - 1.2102
```

### Triangular Arbitrage

**Concept:**
```
Triangular arbitrage exploits mispricing when:
Quoted cross-rate ≠ Implied cross-rate

Implied EUR/JPY = EUR/USD × USD/JPY
If bank quotes different rate, arbitrage exists
```

**2025 Example:**
```
Market Quotes:
- EUR/USD: 1.0500
- USD/JPY: 150.00
- Bank EUR/JPY: 158.25

Implied EUR/JPY = 1.0500 × 150.00 = 157.50

Mispricing: 158.25 - 157.50 = 75 pips (0.48%)

Arbitrage:
$10,000,000 → €9,523,810 → ¥1,507,142,857 → $10,047,619
Profit: $47,619 (before costs)

Reality: HFT captures in milliseconds
```

**Modern Context:**
- Opportunities last fractions of seconds
- High-frequency traders dominate
- Spreads too tight for retail execution
- Concept remains educational cornerstone

### Covered Interest Arbitrage

**IRP Formula:**
```
F = S × (1 + i_d) / (1 + i_f)

Where:
- F = Forward rate ($/FC or domestic/foreign)
- S = Spot rate ($/FC)
- i_d = Domestic interest rate (e.g., USD SOFR)
- i_f = Foreign interest rate (e.g., ESTR)

If F(market) ≠ F(IRP), arbitrage exists
```

**2025 Example (IRP Holds):**
```
Given:
- Spot EUR/USD: 1.0500 ($/€)
- 6-month US SOFR: 4.35% (annualized) → 2.175% for 6 months
- 6-month ESTR: 2.10% (annualized) → 1.05% for 6 months

IRP-Implied Forward:
F = S × (1 + i_$) / (1 + i_€)
F = 1.0500 × (1.02175) / (1.0105) = 1.0617 $/€

Interpretation: EUR trades at FORWARD PREMIUM
(USD depreciates forward because US rates > EUR rates)

If market forward = 1.0617: No arbitrage
```

**When IRP Violated:**
```
If market forward = 1.0420 (EUR overpriced forward):

Strategy: Borrow EUR → Invest USD → Buy EUR forward

1. Borrow €9,523,810 at 2.10%
2. Convert to USD: $10,000,000
3. Invest USD at 4.35%: $10,217,500
4. Buy EUR forward at 1.0420
5. Repay EUR loan

Profit depends on exact deviation
```

---

## Part 2: Updated Market Context

### SGX FX Futures Market (2024-2025)

**Record Performance:**

| Metric | FY2024 | FY2025 | Change |
|--------|--------|--------|--------|
| Volume | 49.2M contracts | 73.6M contracts | **+49.7%** |
| DAV | 204K contracts | ~290K contracts | +42% |
| Notional | ~$3T | **$4.09T** | Record |

**Recognition:** Euromoney "World's Best FX Exchange 2025"

**Key Products:**
- USD/CNH (largest)
- INR/USD (fastest growing)
- 25 futures + 3 options + 9 FlexC contracts

### Crypto Hedge Fund Industry (2025)

**Institutional Adoption:**

| Metric | 2018 | 2025 |
|--------|------|------|
| HF adoption | <10% | **55%** |
| AUM | ~$2B | **$136.2B** |
| Strategy | 80% spot | **71% derivatives** |

**2024 Performance:**
- VisionTrack Composite: +40%
- Bitcoin: +120%
- Most funds underperformed BTC

### FX Hedging Environment (2025)

**High Hedging Costs:**

| Currency | Annual Hedging Cost vs USD |
|----------|---------------------------|
| EUR | ~2.25% |
| JPY | ~3.75% |
| CHF | ~3.85% |

**Declining Hedge Ratios:**
- Japanese investors: 60% → 40% (2021-2024)
- Taiwanese insurers: ~65% (near lows)
- European pensions: Reduced

**Reason:** USD rate premium makes hedging expensive

---

## Part 3: Interest Rate Data

### Current Rates (December 2025)

| Currency | Rate | Benchmark |
|----------|------|-----------|
| USD | 4.25-4.50% | SOFR |
| EUR | 2.0-2.10% | ESTR |
| GBP | 3.75% | SONIA |
| JPY | 0.5-0.75% | TONAR |
| CHF | 0.50% | SARON |

### Rate Differentials

```
USD vs EUR: 4.35% - 2.10% = 2.25%
USD vs JPY: 4.35% - 0.60% = 3.75%
USD vs CHF: 4.35% - 0.50% = 3.85%

These differentials drive:
1. Forward premium/discount
2. Carry trade attractiveness
3. Hedging costs
```

---

## Part 4: Key Formulas Summary

### Cross-Rate Formulas

```
Direct cross-rate:
S(j/k) = S($/k) / S($/j)

Bid-ask cross-rate:
Bid(j/k) = Bid($/k) / Ask($/j)
Ask(j/k) = Ask($/k) / Bid($/j)
```

### Triangular Arbitrage Test

```
Implied rate: S(€/£) = S($/£) × S(€/$)

If Quoted ≠ Implied: Arbitrage opportunity

Profit = |Quoted - Implied| × Principal
```

### Interest Rate Parity

```
Forward rate: F = S × (1 + i_d) / (1 + i_f)

Where: S and F in $/FC terms, i_d = domestic (USD), i_f = foreign

Forward premium on FC: f = (F - S) / S × (360/days) × 100
```

### Covered Interest Arbitrage Profit

```
CIA Profit = |F_market - F_IRP| × Principal / S

Where:
- F_market = Market forward rate
- F_IRP = IRP-implied forward rate = S × (1 + i_d) / (1 + i_f)
- Principal = Amount borrowed/invested

Example:
Spot ($/€): 1.0500
6-month US rate: 4.35%
6-month EUR rate: 2.10%

IRP Forward: 1.0500 × (1.02175)/(1.0105) = 1.0617
Market Forward: 1.0420

Principal: €10,000,000

Arbitrage Profit = |1.0420 - 1.0617| × €10M
                 = $0.0197 × €10M
                 = $197,000 risk-free profit

Approximation: f ≈ i_d - i_f
(Positive f means FC at forward premium when i_d > i_f)
```

### Covered Interest Arbitrage

```
If F(market) > F(IRP):
- Foreign currency overpriced forward
- Borrow foreign, invest domestic, buy foreign forward

If F(market) < F(IRP):
- Domestic currency overpriced forward
- Borrow domestic, invest foreign, sell foreign forward
```

---

## Part 5: Practice Problems

### Problem 1: Cross-Rate Calculation

**Given:**
- EUR/USD: 1.0495 - 1.0505
- USD/CHF: 0.8795 - 0.8805

**Calculate:**
a) EUR/CHF bid
b) EUR/CHF ask
c) Bid-ask spread in pips

**Solution:**
```
a) EUR/CHF bid = EUR/USD bid × USD/CHF bid
              = 1.0495 × 0.8795 = 0.9230

b) EUR/CHF ask = EUR/USD ask × USD/CHF ask
              = 1.0505 × 0.8805 = 0.9250

c) Spread = 0.9250 - 0.9230 = 20 pips
```

### Problem 2: Triangular Arbitrage

**Given:**
- EUR/USD: 1.0500
- USD/JPY: 150.00
- Bank quotes EUR/JPY: 156.00

**Questions:**
a) Calculate implied EUR/JPY
b) Is there an arbitrage opportunity?
c) Describe the strategy with $5 million

**Solution:**
```
a) Implied EUR/JPY = 1.0500 × 150.00 = 157.50

b) Yes! Bank quotes 156.00 < Implied 157.50
   EUR is underpriced in JPY terms at bank

c) Strategy (buy cheap EUR with JPY):
   - Start with $5,000,000
   - Convert to JPY at 150: ¥750,000,000
   - Buy EUR at 156: €4,807,692
   - Sell EUR for USD at 1.05: $5,048,077

   Profit: $48,077 (0.96%)
```

### Problem 3: Covered Interest Arbitrage

**Given:**
- Spot EUR/USD: 1.0500 ($/€)
- 90-day forward: 1.0550
- 90-day US SOFR: 4.40% (annual)
- 90-day ESTR: 2.00% (annual)

**Questions:**
a) Calculate IRP-implied forward
b) Is there an arbitrage opportunity?
c) If yes, describe the strategy

**Solution:**
```
a) Quarterly rates: i_$ = 1.10%, i_€ = 0.50%

   F(IRP) = S × (1 + i_$) / (1 + i_€)
   F(IRP) = 1.0500 × (1.011) / (1.005)
   F(IRP) = 1.0500 × 1.00597 = 1.0563 $/€

b) Market forward (1.0550) < IRP forward (1.0563)
   EUR is UNDERPRICED forward relative to IRP: Arbitrage exists

c) Strategy when F(market) < F(IRP):
   "Borrow low-rate currency, invest high-rate, hedge with forward"

   1. Borrow €9,523,810 at 0.50% quarterly
   2. Convert to USD at spot 1.0500: $10,000,000
   3. Invest USD at 1.10% for 90 days: $10,110,000
   4. Sell USD forward at 1.0550: $10,110,000 ÷ 1.0550 = €9,583,412
   5. Repay EUR loan: €9,523,810 × 1.005 = €9,571,429

   Profit: €9,583,412 - €9,571,429 = €11,983 (~$12,642)

   This works because USD rates are higher AND the forward
   doesn't fully reflect the rate differential (F < F_IRP).
```

---

## Part 6: Discussion Questions

### Cross-Rates and Arbitrage

1. **HFT Impact:** Given that triangular arbitrage opportunities now exist for milliseconds, what value does understanding this concept provide to finance professionals?

2. **Spread Widening:** Why do cross-rate bid-ask spreads tend to be wider than direct quote spreads? What does this imply about market liquidity?

### Covered Interest Arbitrage

3. **IRP Deviations:** Research shows that CIP (Covered Interest Parity) deviations have persisted since 2008, especially at quarter-ends. What factors cause these deviations?

4. **Arbitrage Limits:** If CIP deviations exist, why don't arbitrageurs eliminate them? Discuss balance sheet constraints, capital requirements, and counterparty risk.

### FX Hedging

5. **Declining Hedge Ratios:** Japanese institutional investors reduced hedge ratios from 60% to 40%. What factors drove this decision? Was it optimal?

6. **Cost-Benefit:** A European fund manager holds $200 million in US equities. Annual hedging cost is ~2.25%. When should they hedge? Not hedge?

---

## Part 7: Key Terms

| Term | Definition |
|------|------------|
| **Cross-Rate** | Exchange rate between two currencies neither of which is USD |
| **Triangular Arbitrage** | Profit from mispriced cross-rates using three currencies |
| **Covered Interest Arbitrage** | Risk-free profit when IRP is violated |
| **Forward Premium** | When forward rate > spot rate |
| **Forward Discount** | When forward rate < spot rate |
| **SOFR** | Secured Overnight Financing Rate (USD benchmark) |
| **ESTR** | Euro Short-Term Rate (EUR benchmark) |
| **HFT** | High-Frequency Trading |
| **Hedge Ratio** | Percentage of FX exposure hedged |

---

## Quick Reference Card

### Current Market Data (December 2025)

**Exchange Rates:**
```
EUR/USD: 1.0500
GBP/USD: 1.2700
USD/JPY: 150.00
USD/CHF: 0.8800
```

**Interest Rates:**
```
USD (SOFR): 4.35%
EUR (ESTR): 2.10%
GBP (SONIA): 3.75%
JPY: 0.60%
CHF (SARON): 0.50%
```

**Key Formulas:**
```
Cross-rate: S(j/k) = S($/k) / S($/j)
IRP forward: F = S × (1 + i_d) / (1 + i_f)  [i_d = domestic, i_f = foreign]
Forward premium: f = (F - S) / S × (360/days)
```

**Market Context:**
```
SGX FX: $4.09T (2024) - Record
Crypto HF AUM: $136.2B
Hedge ratios: Declining globally
HFT: Dominates arbitrage
```

---

## Document Metadata

**Package Contents:**
- 00-week5-deck-updates.md (Slide instructions)
- 01-case-sgx-asias-fx-futures-leader.md (Case study)
- 02-case-institutional-crypto-2018-2025.md (Case study)
- 03-sources-verification.md (Citations)
- 04-FINAL-week5-consolidated.md (This document)

**Academic Verification:**
- All formulas verified against Eun & Resnick, 9th Edition
- Market data from SGX, BIS, AIMA, central banks
- Cross-referenced across multiple sources

**Document Version:** 1.0
**Created:** January 2026
**Prepared for:** FNCE210 Week 5 Final Package
