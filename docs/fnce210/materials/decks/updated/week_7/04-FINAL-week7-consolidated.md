# FNCE210 Week 7: Management of Economic (Operating) Exposure
## Consolidated Update Package (FINAL)

---

## Document Purpose

This consolidated document provides all updated content for Week 7 of FNCE210, covering the management of economic (operating) exposure through operational hedging strategies, production localization, and financial instruments. All content has been updated to reflect 2024-2025 market conditions and verified against academic sources.

---

## Executive Summary

### Key Updates Made

| Category | Old Content | New Content (2025) |
|----------|------------|-------------------|
| **Production examples** | Generic/dated | Toyota ($13.5B US), Apple (25% India), BMW (Spartanburg) |
| **Supply chain context** | Globalization focus | Reshoring/nearshoring (56% executives planning) |
| **Tariff environment** | Limited consideration | 25% auto tariff, USMCA, Section 232 |
| **Forex beta data** | Pre-2020 | Extended 2000-2024 sample |
| **Cost framework** | Simple FX analysis | Total Cost of Ownership (TCO) |
| **Case studies** | Merck only | Merck + Supply Chain Reshoring |

### Files in This Package

1. **00-week7-deck-updates.md** - Slide-by-slide update instructions
2. **01-case-supply-chain-reshoring-currency-exposure.md** - Reshoring as operational hedge
3. **02-case-merck-hedging-framework-2025.md** - Merck's five-step framework updated
4. **03-sources-verification.md** - Academic citation verification
5. **04-FINAL-week7-consolidated.md** - This consolidated document

---

## Part 1A: Currency Futures and Options (Chapter 7)

### Futures vs. Forward Contracts

**Key Distinctions:**

| Feature | Futures | Forward |
|---------|---------|---------|
| **Trading Location** | Organized exchange (CME) | OTC (bank dealers) |
| **Contract Size** | Standardized | Tailor-made |
| **Settlement** | Daily (marking-to-market) | At maturity only |
| **Delivery Date** | Standardized (quarterly cycle) | Customized |
| **Delivery Rate** | ~1% (most reversed) | ~90% (actual delivery) |
| **Counterparty Risk** | Clearinghouse guarantees | Bank credit risk |
| **Commission** | <$2 per contract | Bid-ask spread |

---

### CME Currency Futures Specifications

**Contract Sizes (USD-quoted):**

| Currency | Contract Size |
|----------|---------------|
| Euro FX | EUR 125,000 |
| Japanese yen | JPY 12,500,000 |
| British pound | GBP 62,500 |
| Swiss franc | CHF 125,000 |
| Canadian dollar | CAD 100,000 |
| Australian dollar | AUD 100,000 |
| Mexican peso | MXN 500,000 |
| Chinese renminbi | CNY 1,000,000 |

**Contract Value Example:**
```
Euro futures at $1.1395/EUR:
Contract Value = EUR 125,000 × $1.1395 = $142,438
```

**Expiration Cycle:**
- March, June, September, December (quarterly)
- Delivery: Third Wednesday of expiration month
- Last trading: Second business day before delivery
- Nearly 24-hour trading via GLOBEX

---

### Performance Bond (Margin) System

**Initial Performance Bond:**
- ~2% of contract value
- Cash or T-bills accepted
- "Good faith" deposit to ensure contract fulfillment

**Maintenance Performance Bond:**
- ~90% of initial performance bond
- If account falls below this level → margin call
- Must restore to initial level or position liquidated

**Example:**
```
Euro contract value: $142,438
Initial performance bond (2%): ~$2,849
Maintenance level (90%): ~$2,564

If losses drop account to $2,400:
→ Margin call to restore to $2,849
```

---

### Marking-to-Market (Daily Settlement)

**Core Mechanism:**
- Futures contracts settled DAILY at settlement price
- Gains/losses credited/debited to performance bond account
- Futures price CONVERGES to spot price at expiration

**Daily Settlement Formula:**
```
Daily P&L = (Settlement Price Change) × Contract Size

Long Position: Gains when price rises
Short Position: Gains when price falls
```

**Example (Long EUR futures):**
```
Day 1: Enter long @ $1.1395
Day 2: Settles @ $1.1450

Daily P&L = ($1.1450 - $1.1395) × EUR 125,000
          = $0.0055 × 125,000
          = +$687.50 (credited to account)
```

**Zero-Sum Game:** Long's gain = Short's loss

---

### Currency Options Fundamentals

**Option Definition:**
> A contract giving the owner the **right, but not the obligation**, to buy or sell currency at a specified price on/before a specified date.

**Two Types:**

| Type | Right | Used When Expecting |
|------|-------|---------------------|
| **Call** | Right to BUY currency | Currency APPRECIATION |
| **Put** | Right to SELL currency | Currency DEPRECIATION |

**Key Terminology:**

| Term | Definition |
|------|------------|
| **Exercise (Strike) Price** | Price at which option can be exercised |
| **Premium** | Cost to purchase the option |
| **Long (Buyer)** | Has the RIGHT; pays premium |
| **Short (Writer)** | Has the OBLIGATION; receives premium |

---

### American vs. European Options

| Feature | American | European |
|---------|----------|----------|
| **Exercise** | Any time up to expiration | Only at expiration |
| **Flexibility** | Greater | Less |
| **Value** | ≥ European (same terms) | Baseline |
| **Pricing** | More complex | Black-Scholes-Merton |

---

### Option Moneyness

| Status | Call Condition | Put Condition | Intrinsic Value |
|--------|----------------|---------------|-----------------|
| **In-the-Money (ITM)** | Spot > Strike | Spot < Strike | Positive |
| **At-the-Money (ATM)** | Spot ≈ Strike | Spot ≈ Strike | Zero |
| **Out-of-the-Money (OTM)** | Spot < Strike | Spot > Strike | Zero |

**Example (EUR call, Strike = $1.10):**
```
If Spot = $1.15: ITM (intrinsic value = $0.05)
If Spot = $1.10: ATM
If Spot = $1.05: OTM (no intrinsic value)
```

---

### The Four Basic Option Positions

| Position | Action | Risk Profile |
|----------|--------|--------------|
| **Long Call** | Buy call | Max loss = premium; Unlimited upside |
| **Short Call** | Sell call | Max gain = premium; Unlimited downside |
| **Long Put** | Buy put | Max loss = premium; Large upside |
| **Short Put** | Sell put | Max gain = premium; Large downside |

---

### European Option Pricing (Black-Scholes-Merton)

**European Call (Forward Form - Eq. 7.14):**
```
C_e = [F × N(d₁) - E × N(d₂)] × e^(-i_$ × T)
```

**European Put (Forward Form - Eq. 7.15):**
```
P_e = [E × N(-d₂) - F × N(-d₁)] × e^(-i_$ × T)
```

**Where:**
```
d₁ = [ln(F/E) + 0.5σ²T] / (σ√T)
d₂ = d₁ - σ√T

Variables:
- F = Forward price
- E = Exercise (strike) price
- i_$ = Domestic interest rate
- T = Time to expiration (years)
- σ = Volatility (annualized)
- N(d) = Cumulative standard normal distribution
```

**Five Inputs Required:**
1. Forward price (F)
2. Strike price (E)
3. Interest rate (i_$)
4. Time to maturity (T)
5. Volatility (σ) ← Key unknown

---

### Option Pricing Example

**Given:**
```
September EUR call, Strike = 112 cents
Forward price: 114.87 cents
Time: 179 days (T = 0.4904 years)
USD interest rate: 2.673%
Volatility: 6.18%
```

**Calculation:**
```
d₁ = [ln(114.87/112) + 0.5(0.0618)²(0.4904)] / [0.0618 × √0.4904]
   = [0.0253 + 0.00094] / 0.0433
   = 0.6063

d₂ = 0.6063 - 0.0433 = 0.5630

N(d₁) = N(0.6063) = 0.7278
N(d₂) = N(0.5630) = 0.7133

C_e = [114.87 × 0.7278 - 112 × 0.7133] × e^(-0.02673 × 0.4904)
    = [83.60 - 79.89] × 0.9870
    = 3.67 cents per EUR

Market price: 3.78 cents ✓ (close match)
```

---

### Put-Call Parity

**Relationship (Eq. 7.16):**
```
C_e - P_e = (F - E) × e^(-i_$ × T)
```

**Interpretation:**
- Links call and put prices with same strike/expiration
- Can synthesize one from the other
- Arbitrage ensures parity holds

---

### Options vs. Forwards: When to Use Each

| Situation | Preferred Instrument | Reason |
|-----------|---------------------|--------|
| Certain transaction | Forward/Futures | No premium cost |
| Uncertain transaction | Options | Flexibility |
| Want protection + upside | Options | Asymmetric payoff |
| Budget constraints | Forward | No upfront premium |
| High volatility expected | Options | Greater value |

---

## Part 1B: Core Technical Content - Economic Exposure

### Economic Exposure Definition

**Two Channels of Economic Exposure:**

| Channel | Definition | Example |
|---------|-----------|---------|
| **Asset Exposure** | Sensitivity of foreign currency-denominated assets/liabilities to exchange rate changes | FC-denominated debt, receivables |
| **Operating Exposure** | Sensitivity of future operating cash flows to exchange rate changes | Competitive position, sales volume |

**Key Distinction:**
- Transaction exposure: Contractual, known amounts
- Economic exposure: Future, uncertain cash flows
- Economic exposure is more comprehensive and harder to hedge

### Measuring Economic Exposure

**Regression Framework:**
```
P = a + b × S + e

Where:
- P = Dollar value of foreign asset/cash flow
- S = Exchange rate ($/FC)
- a = Constant term
- b = Exposure coefficient (sensitivity)
- e = Random error term
```

**Exposure Coefficient:**
```
b = Cov(P, S) / Var(S)

Interpretation:
- b > 0: Value increases when FC appreciates (long FC exposure)
- b = 0: No exposure (natural hedge)
- b < 0: Value decreases when FC appreciates (short FC exposure)
```

**Variance Decomposition:**
```
Var(P) = b² × Var(S) + Var(e)

Where:
- b² × Var(S) = Exchange rate-related variance
- Var(e) = Residual variance (firm-specific risk)
```

### Operating Exposure Components

**Competitive Effect vs. Conversion Effect:**

| Effect | Mechanism | Example |
|--------|-----------|---------|
| **Competitive** | Exchange rate changes affect competitive position | Strong USD hurts US exporters |
| **Conversion** | Converting FC cash flows at different rates | Translating EUR profits to USD |

**Albion Computers Example (Updated Context):**

| Scenario | Assumption | Cash Flow Change |
|----------|------------|------------------|
| **Case 1** | No price flexibility | -26.4% |
| **Case 2** | Full price flexibility | +16.8% |
| **Case 3** | Partial flex + volume loss | -31.7% |

**Key Insight:** Pricing power determines exposure direction and magnitude.

---

## Part 2: Industry Forex Betas (2000-2024)

### Exposure by Industry

| Industry | Forex Beta | Interpretation |
|----------|------------|----------------|
| Health care | +0.31* | Benefits from USD strength |
| Food & kindred | +0.22 | Modest positive |
| Telecom | +0.01 | Minimal exposure |
| Wholesale | +0.02 | Minimal exposure |
| Chemicals | -0.41* | Export-dependent |
| Petroleum | -0.54* | Commodity-linked |
| Mining | -0.59* | Commodity-linked |
| Steel | -0.90* | Export-sensitive |
| Coal | -1.74* | Highly exposed |

*Statistically significant at 10% level

**Contemporary Observations:**
- Tech sector: Mixed (Apple hedges 96%, Amazon doesn't hedge)
- Auto sector: High negative beta (yen, euro sensitivity)
- Pharma sector: Positive beta (import benefits, pricing power)

---

## Part 3: Five Management Strategies

### Strategy 1: Low-Cost Production Sites

**Concept:** Locate production where currency is undervalued or matches revenue.

**2024-2025 Applications:**

| Company | Strategy | Exposure Reduction |
|---------|----------|-------------------|
| **Toyota** | 70% revenue outside Japan, $13.5B US investment | USD costs match USD revenue |
| **BMW** | Spartanburg = largest plant globally | US production for US market |
| **Apple** | India 25% target, Vietnam expansion | Diversified cost base |

**Trade-off:** Flexibility vs. economies of scale

### Strategy 2: Flexible Sourcing

**Concept:** Source inputs from multiple locations; adjust as currencies move.

**Apple Supply Chain Diversification:**
```
Before (2020): 95%+ China-dependent
Now (2025):
- China: ~50%
- India: 15% (→25% by 2027)
- Vietnam: 15% (AirPods, Watch, MacBook)
- Other: 10%

Benefits:
✓ Currency diversification (CNY, INR, VND)
✓ Tariff avoidance
✓ Supply chain resilience
✓ Geopolitical risk reduction
```

### Strategy 3: Market Diversification

**Concept:** Sell in multiple markets; losses in one offset gains in another.

**Application:**
- Currencies not perfectly correlated
- Tariff policies vary by country
- Economic cycles not synchronized
- Geographic spread reduces concentration risk

### Strategy 4: R&D and Product Differentiation

**Concept:** Unique products have pricing power; can pass through currency changes.

| Characteristic | High Pricing Power | Low Pricing Power |
|----------------|-------------------|-------------------|
| **Products** | Pharmaceuticals, luxury | Commodities, bulk goods |
| **Margins** | 60%+ gross margin | Single-digit margin |
| **FX Pass-through** | Can pass to customers | Must absorb |
| **Forex Beta** | Positive or neutral | Negative |

**Example:** Merck (pharma) has positive forex beta; US Steel has negative.

### Strategy 5: Financial Hedging

**Role:** Complement to operational strategies, not substitute.

**Limitations for Operating Exposure:**
- Financial contracts hedge nominal exposure
- Operating exposure involves real changes
- At best, an approximate hedge
- Cannot hedge competitive position changes

**When Appropriate:**
- Operational hedges too costly/slow to implement
- Short-term protection during restructuring
- Residual exposure after operational hedges

---

## Part 4: Updated Market Context

### Supply Chain Restructuring (2024-2025)

**Paradigm Shift:**
```
Pre-2020: "Produce where cheapest" (efficiency)
Post-2020: "Produce where safest" (risk management)
```

**Key Statistics:**
- 56% of executives planning nearshoring/reshoring (2025)
- 40% of US companies relocating to North America by 2026
- CHIPS Act: $102.6 billion semiconductor investment
- Reshoring job announcements up 300%

**Leading Industries:**
| Industry | Share of 2024 Jobs | Key Driver |
|----------|-------------------|------------|
| Semiconductors | 35% | CHIPS Act |
| Electrical/EV batteries | 31% | IRA incentives |
| Automotive | Significant | Tariff avoidance |
| Pharmaceuticals | Growing | Supply security |

### Tariff Impact on Operating Exposure

**2025 Tariff Environment:**

| Tariff | Rate | Impact |
|--------|------|--------|
| Auto (Section 232) | 25% | +$30B costs for automakers |
| US-Japan agreement | 15% | Reduced from 25% (July 2025) |
| China tariffs | 10-25% | Increase in COGS |
| Mexico/Canada | USMCA tensions | Uncertainty |

**Interaction with Currency Exposure:**
- Tariffs add to (or offset) currency effects
- Production location now driven by tariff + currency
- "Total Cost of Ownership" replaces simple FX analysis

---

## Part 5: Total Cost of Ownership Framework

### Beyond Simple Currency Analysis

**TCO Components:**
```
Total Cost = Acquisition + Transport + Storage + Finance
           + Transaction + Environmental + CURRENCY
           + TARIFF + Quality + Opportunity
```

### TCO Calculation Example

**Scenario: Sourcing Decision (China vs. Mexico)**

| Cost Component | China | Mexico |
|----------------|-------|--------|
| Unit price | $80 | $95 |
| Shipping | $8 | $3 |
| Tariffs (25%) | $20 | $0 |
| Inventory (lead time) | $5 | $2 |
| Currency hedge cost | $3 | $1 |
| Quality/compliance | $2 | $3 |
| **Total** | **$118** | **$104** |

**Result:** Despite higher unit price, Mexico is lower TCO.

---

## Part 6: Merck Hedging Framework

### Five-Step Procedure

**Step 1: Exchange Forecasting**
- 5-year horizon
- Multiple source forecasts
- Scenario analysis with probabilities

**Step 2: Strategic Impact Assessment**
- Cumulative (not annual) analysis
- Focus on strategic cash flows
- R&D funding implications

**Step 3: Hedging Rationale**
- Revenue/cost mismatch identified
- R&D funding stability critical
- Decision: YES or NO to hedge

**Step 4: Instrument Selection**
- Options vs. forwards
- Merck chose OPTIONS
- "Insurance premium" mindset
- Preserves upside potential

**Step 5: Program Construction**
- Multi-year hedging
- Declining coverage ratios over time
- Partial coverage (self-insurance component)

### 2025 Relevance

**Framework Still Applicable:**
- Options more expensive (high USD rates)
- Operational restructuring more common
- Tariff exposure adds complexity
- Must address tariff + currency together

---

## Part 7: Key Formulas Summary

### Exposure Measurement
```
P = a + bS + e (Regression model)
b = Cov(P,S)/Var(S) (Exposure coefficient)
Var(P) = b²Var(S) + Var(e) (Variance decomposition)
```

### Hedging Effectiveness
```
Forward Hedge Proceeds = b(F - S)
Residual Variance = Var(e)

Hedge Effectiveness Ratio:
HE = 1 - [Var(Hedged Portfolio) / Var(Unhedged Portfolio)]

Where:
- HE = 1.0: Perfect hedge (100% risk eliminated)
- HE = 0.5: 50% of variance eliminated
- HE = 0: Hedge ineffective
```

### Option Greeks (Sensitivity Measures)
```
| Greek | Measures | Formula (Call) |
|-------|----------|----------------|
| Delta (Δ) | ∂C/∂S | e^(-i_f×T) × N(d₁) |
| Gamma (Γ) | ∂²C/∂S² | n(d₁)/(S×σ×√T) |
| Theta (Θ) | ∂C/∂T | Time decay (usually negative) |
| Vega (ν) | ∂C/∂σ | S×√T×n(d₁)×e^(-i_f×T) |
| Rho (ρ) | ∂C/∂i | T×E×e^(-i×T)×N(d₂) |

Where:
- n(d) = standard normal PDF
- N(d) = standard normal CDF
- Other variables as defined in Black-Scholes
```

### TCO Approximation
```
TCO = Unit Price + Logistics + Tariffs + Hedging Cost + Other
```

### Operating Exposure Impact
```
ΔCash Flow = Competitive Effect + Conversion Effect
           = ΔVolume × Margin + Volume × ΔMargin
```

---

## Part 8: Practice Problems

### Problem 1: Exposure Measurement

**Given:**
UK subsidiary has the following historical data:

| Year | GBP Cash Flow (£M) | Exchange Rate ($/£) |
|------|-------------------|---------------------|
| 1 | 10.0 | 1.40 |
| 2 | 11.5 | 1.50 |
| 3 | 9.8 | 1.35 |
| 4 | 12.0 | 1.55 |
| 5 | 10.5 | 1.45 |

**Questions:**
a) Calculate the exposure coefficient (b) using regression
b) What is the interpretation of this exposure?
c) If the forward rate is $1.42/£ and spot is $1.45/£, calculate forward hedge proceeds

**Solution Approach:**
```
a) Convert £ to $: P = £ × S
   Run regression P on S to get b

b) b interpretation:
   - b > 0: Long pound exposure
   - Magnitude indicates sensitivity

c) Forward hedge: b(F - S)
```

### Problem 2: Operating Exposure Scenario

**Given:**
US firm's Mexican subsidiary:
- Current peso revenue: MXN 500 million
- Current exchange rate: $0.05/MXN
- Expected depreciation: $0.045/MXN
- Operating margin: 20%
- Exposure coefficient: b = MXN 400 million

**Questions:**
a) Calculate current dollar cash flow
b) Calculate exposure effect if peso depreciates to $0.045
c) How much can be hedged with forwards?

**Solution:**
```
a) Current $ CF = MXN 500M × $0.05 = $25M

b) Exposure effect = b × ΔS
   = MXN 400M × ($0.045 - $0.05)
   = MXN 400M × (-$0.005)
   = -$2M

c) Forward hedge covers b = MXN 400M
   Residual exposure (MXN 100M) cannot be hedged
```

---

## Part 9: Discussion Questions

1. **Purely Domestic Exposure:** A US bicycle manufacturer sources only domestic materials and sells only in the US. Explain how it can still face economic exposure to the Taiwanese dollar.

2. **Natural Hedge:** Apple's India manufacturing creates a "natural hedge" for US sales. Explain the mechanism. Why might this be superior to financial hedging?

3. **Pricing Power:** Merck (pharmaceuticals) has positive forex beta while US Steel has negative forex beta. Explain how pricing power affects operating exposure direction.

4. **Reshoring Trade-off:** Toyota operates multiple manufacturing sites (Japan, US, Mexico, UK). What are the costs and benefits of this strategy vs. concentrating in one low-cost location?

5. **Tariff Interaction:** A German automaker faces 25% US tariffs on cars made in Germany. How does this interact with EUR/USD exposure? What operational responses are available?

6. **TCO vs. Unit Cost:** A component costs $80 from China vs. $95 from Mexico. Using the TCO framework, explain how Mexico could have lower total cost despite higher unit price.

---

## Part 10: Key Terms

| Term | Definition |
|------|------------|
| **Economic Exposure** | Sensitivity of firm value to exchange rate changes |
| **Operating Exposure** | Effect of FX on future operating cash flows |
| **Asset Exposure** | Effect of FX on balance sheet items |
| **Exposure Coefficient (b)** | Sensitivity of dollar value to exchange rate |
| **Competitive Effect** | FX impact on competitive position |
| **Conversion Effect** | FX impact when translating cash flows |
| **Natural Hedge** | Matching revenue and cost currencies |
| **Reshoring** | Returning production to home country |
| **Nearshoring** | Moving production to nearby countries |
| **Friend-shoring** | Relocating to geopolitically allied nations |
| **TCO** | Total Cost of Ownership |
| **Forex Beta** | Sensitivity of firm returns to exchange rate |

---

## Quick Reference Card

### Economic Exposure Framework
```
Two Channels:
1. Asset Exposure (balance sheet)
2. Operating Exposure (cash flows)

Measurement:
P = a + bS + e
b = exposure coefficient

Five Management Strategies:
1. Low-cost production sites
2. Flexible sourcing
3. Market diversification
4. R&D/differentiation
5. Financial hedging
```

### Contemporary Statistics (2025)
```
Reshoring:
- 56% executives planning
- 40% US firms relocating by 2026
- $102.6B CHIPS Act investment

Production Localization:
- Toyota: $13.5B US investment
- Apple: 25% India target
- BMW: Largest plant in Spartanburg

Tariffs:
- 25% auto (Section 232)
- 15% US-Japan agreement
- $30B+ automaker impact
```

### Key Formulas
```
Exposure Coefficient: b = Cov(P,S)/Var(S)
Variance: Var(P) = b²Var(S) + Var(e)
Forward Hedge: Proceeds = b(F - S)
```

---

## Document Metadata

**Package Contents:**
- 00-week7-deck-updates.md (Slide instructions)
- 01-case-supply-chain-reshoring-currency-exposure.md (Case study)
- 02-case-merck-hedging-framework-2025.md (Case study)
- 03-sources-verification.md (Citations)
- 04-FINAL-week7-consolidated.md (This document)

**Academic Verification:**
- All formulas verified against Eun & Resnick, 9th Edition
- Industry data from Reshoring Initiative, corporate filings
- Tariff data from official government sources
- Cross-referenced across multiple sources

**Document Version:** 1.0
**Created:** January 2026
**Prepared for:** FNCE210 Week 7 Final Package
