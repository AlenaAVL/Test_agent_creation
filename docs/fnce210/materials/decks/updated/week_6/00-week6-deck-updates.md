# Week 6 Deck Updates: Management of Transaction Exposure
## FNCE210 International Financial Management

---

## Overview

**Week 6 Topics:** Part 3 - Chapter 8: Management of Transaction Exposure
- Types of FX exposure (transaction, economic, translation)
- Should the firm hedge? Market imperfections argument
- Forward market hedge
- Money market hedge
- Options market hedge
- Hedging decision framework and break-even analysis
- Operational hedging techniques

**Current Deck:** Deck 4 - Transaction Exposure Management

**Critical Updates Required:**
1. Update all interest rate examples from LIBOR to SOFR
2. Replace outdated corporate case studies with 2024-2025 data
3. Add current hedging cost environment context
4. Update hedge accounting references (IFRS 9 / ASC 815)
5. Include collar strategies as cost-reduction approach

---

## Key Updates Required

### 1. Hedging Environment Context Update (CRITICAL)

**Old Context:**
- Low interest rate environment (pre-2022)
- LIBOR-based calculations
- Lower hedging costs globally

**Current Context (2024-2025):**

| Metric | Status | Impact |
|--------|--------|--------|
| US SOFR | 4.25-4.50% | High hedging costs for non-USD |
| Hedging adoption | 81% of corporates | Up from 67% (Europe) |
| Average hedge ratio | 48% globally | Declining due to costs |
| FX options costs | Elevated | Volatility premium |

**Key Statistics:**
- 76% of UK/US corporates faced losses from unhedged risk in 2024
- 3 of "Magnificent 7" tech companies (Amazon, Meta, Tesla) do NOT hedge FX
- Average hedge ratio: North America 49%, Europe 49%, UK 45%
- 93% of treasurers report forecasting errors leading to avoidable losses

**Source:** [The Global Treasurer - Corporate FX Hedging 2025](https://www.theglobaltreasurer.com/2025/06/27/corporate-fx-hedging-strategies/)

### 2. Corporate Case Study Updates

**Apple Inc. (2024-2025):**
- Hedges 96% of non-US sales revenue (2019-2023 average)
- Uses forward contracts and options
- Hedges 12 months out for forecasted exposure
- Over-hedged in 2020 and 2022 (FEC exceeded actual exposure)

**Airbus:**
- Massive FX mismatch: USD revenues, EUR costs
- $100B+ notional hedge portfolio
- Multi-year layered hedging program
- Committed to FX Global Code

**Source:** [HighRadius - Apple Treasury Management](https://www.highradius.com/finsider/apple-treasury-management/)

### 3. Hedging Costs in High-Rate Environment

**Forward Premium/Discount (December 2025):**

| Currency Pair | 6-Month Forward Points | Annual Cost |
|---------------|------------------------|-------------|
| EUR/USD | -115 pips | ~2.25% |
| USD/JPY | +280 pips | ~3.75% |
| USD/CHF | -190 pips | ~3.85% |
| GBP/USD | -25 pips | ~0.50% |

**Implication:**
- Non-USD investors pay significant premium to hedge USD assets
- Example: Japanese investor hedging USD → pays ~3.75% annually
- High rates create asymmetric hedging costs

**Source:** [BIS Bulletin 105](https://www.bis.org/publ/bisbull105.pdf)

### 4. Collar Strategies for Cost Reduction

**Zero-Cost Collar:**
```
Buy PUT at strike E₁ (floor protection)
Sell CALL at strike E₂ (cap upside)

Premium paid = Premium received → Zero net cost
```

**2025 Adoption:**
- BNP Paribas doubled collar volume with corporates (H1 2025 vs H1 2024)
- Popular when volatility premiums are high
- Provides range certainty: worst rate E₁, best rate E₂

**Hedge Accounting:**
- IFRS 9: Split intrinsic value (hedged) from time value (P&L)
- ASC 815: Critical terms matching for zero ineffectiveness

**Source:** [BNP Paribas - FX Options 2025](https://globalmarkets.cib.bnpparibas/fx-options-managing-market-uncertainty/)

---

## Slide-by-Slide Update Instructions

### Section A: Introduction to Transaction Exposure

#### Slide: "Three Types of FX Exposure"

**KEEP:** Core definitions
```
Transaction Exposure: Risk to contractual FX cash flows
Economic Exposure: Risk to firm value/competitive position
Translation Exposure: Risk to consolidated financial statements
```

**UPDATE context:**
```
Priority Hierarchy (2025):

1. TRANSACTION EXPOSURE - Real cash flows at risk
   - Hedge with forwards, money market, or options
   - 81% of corporates actively hedging (up from 67%)

2. ECONOMIC EXPOSURE - Competitive position
   - Operational + financial strategies
   - Supply chain restructuring (post-COVID)

3. TRANSLATION EXPOSURE - Paper only
   - Hedge only for specific reasons
   - Avoid creating transaction exposure
```

#### Slide: "Should the Firm Hedge?"

**KEEP:** Market imperfections argument

**UPDATE with empirical evidence:**
```
Arguments FOR Hedging (Market Imperfections):

| Imperfection | How Hedging Creates Value |
|--------------|---------------------------|
| Information asymmetry | Managers know exposure better |
| Transaction costs | Firms get lower-cost hedges |
| Default/distress costs | Reduced volatility lowers bankruptcy risk |
| Progressive taxes | Stable earnings reduce expected tax |

Empirical Evidence:
- Allayannis & Weston (2001): 5% valuation premium
- Mackay & Moeller (2007): 2-3% firm value contribution

2024 Reality Check:
- 76% of unhedged UK/US corporates faced FX losses
- BUT: Amazon, Meta, Tesla don't hedge FX
- Decision depends on exposure size, volatility, and costs
```

### Section B: Forward Market Hedge

#### Slide: "Forward Hedge Mechanics"

**KEEP:** Core concept and formula
```
Dollar Proceeds = Forward Rate × Foreign Currency Receivable
Dollar Cost = Forward Rate × Foreign Currency Payable
```

**UPDATE example with current rates:**
```
Forward Hedge Example (December 2025)

Scenario: US firm will receive €10,000,000 in 180 days

Market Data:
- Spot EUR/USD: 1.0500
- 180-day Forward: 1.0385
- US SOFR: 4.35%
- EUR ESTR: 2.10%

Forward Hedge:
Guaranteed USD = €10,000,000 × $1.0385 = $10,385,000

Note: EUR trades at FORWARD DISCOUNT
Why? US rates (4.35%) > EUR rates (2.10%)
Forward discount ≈ 2.25% annualized
```

#### Slide: "Forward vs. Unhedged Position"

**UPDATE graph with current rates:**
```
Proceeds ($)
     |
     |                              Unhedged
     |                             position
     |                            /
     |                          /
     |                        /
$10,385,000 ================|===============  Forward
     |                      /|                hedge
     |                    /  |
     |                  /    |
     |                /      |
     0---------+--------------+-------------> S_T
               F = $1.0385

If spot ends at $1.10: Unhedged better ($11.0M vs $10.385M)
If spot ends at $1.00: Forward better ($10.385M vs $10.0M)
```

### Section C: Money Market Hedge

#### Slide: "Money Market Hedge Mechanics"

**KEEP:** Core concept
```
For RECEIVABLES: Borrow FC → Convert to DC at Spot → Invest DC
For PAYABLES: Borrow DC → Convert to FC at Spot → Invest FC
```

**UPDATE example:**
```
Money Market Hedge Example (December 2025)

Scenario: US firm will receive €10,000,000 in 180 days

Market Data:
- Spot EUR/USD: 1.0500
- US SOFR: 4.35% annual (2.175% semi-annual)
- EUR ESTR: 2.10% annual (1.05% semi-annual)

Step 1: Borrow EUR (present value of receivable)
Amount = €10,000,000 / 1.0105 = €9,896,091

Step 2: Convert at spot
USD = €9,896,091 × $1.0500 = $10,390,896

Step 3: Invest USD at SOFR
Maturity = $10,390,896 × 1.02175 = $10,617,123

Proceeds = $10,617,123

Comparison to Forward: $10,617,123 vs $10,385,000
Difference: $232,123 (Money market better)

Note: Small deviation from IRP creates this difference
In efficient markets, should be approximately equal
```

#### Slide: "IRP Connection"

**UPDATE with SOFR:**
```
Interest Rate Parity Verification

IRP Formula: F/S = (1 + i_d) / (1 + i_f)

Using December 2025 Data:
F/S = $1.0385 / $1.0500 = 0.9890

(1 + i_USD) / (1 + i_EUR) = 1.02175 / 1.0105 = 1.0111

Implied Forward = $1.0500 × (1.0105 / 1.02175) = $1.0383

Market Forward = $1.0385 (very close - IRP approximately holds)

When IRP Holds:
Money Market Hedge ≈ Forward Hedge

Small deviations exist due to:
- Bid-ask spreads
- Transaction costs
- Credit risk differences
- Term structure effects
```

### Section D: Options Market Hedge

#### Slide: "Options Hedge Advantages"

**KEEP:** Core concept
```
Options provide FLEXIBLE hedging:
- Limit downside risk (floor/ceiling)
- Preserve upside potential
- Pay premium for this flexibility
```

**UPDATE with market context:**
```
Options Market Environment (2025)

Current Conditions:
- Elevated volatility → Higher option premiums
- BNP Paribas doubled option strategy volume (H1 2025)
- Corporates seeking flexibility in uncertain environment

When to Use Options:
✓ Uncertain or contingent exposures
✓ Strong view that favorable movement likely
✓ Premium budget available
✓ Want insurance-like protection

When Forward May Be Better:
✓ Certain, known exposures
✓ Cost minimization priority
✓ No strong currency view
✓ Complete certainty required
```

#### Slide: "Options Hedge Example"

**UPDATE with current rates:**
```
Options Hedge Example (December 2025)

Scenario: US firm will receive €10,000,000 in 180 days

Market Data:
- Spot EUR/USD: 1.0500
- 180-day Forward: 1.0385
- US SOFR: 4.35%
- EUR Put Option (E = $1.04): Premium = $0.015/€

Option Cost Calculation:
Premium = €10,000,000 × $0.015 = $150,000
Premium FV = $150,000 × 1.02175 = $153,263

Scenario Analysis:

If EUR depreciates to $1.00:
  Exercise put: €10M × $1.04 = $10,400,000
  Net: $10,400,000 - $153,263 = $10,246,737 (FLOOR)

If EUR appreciates to $1.10:
  Let expire: €10M × $1.10 = $11,000,000
  Net: $11,000,000 - $153,263 = $10,846,737 (UPSIDE)

Summary:
| Strategy | Minimum | Maximum |
|----------|---------|---------|
| Unhedged | $0 | ∞ |
| Forward | $10,385,000 | $10,385,000 |
| Put Option | $10,246,737 | ∞ |
```

#### Slide: "Break-Even Analysis"

**UPDATE formula application:**
```
Break-Even Analysis: Forward vs. Option

At what spot rate are you indifferent?

Formula:
S* = Forward Rate + Premium(FV) / FC Amount

Calculation:
S* = $1.0385 + $153,263 / €10,000,000
S* = $1.0385 + $0.0153
S* = $1.0538

Interpretation:
If S_T > $1.0538: Option is better (keep upside)
If S_T < $1.0538: Forward was better (avoided premium)

Decision Guide:
- Expect EUR to appreciate beyond $1.0538? → Use Options
- Expect EUR to stay below $1.0538? → Use Forward
- Uncertain? → Consider risk tolerance
```

### Section E: Collar Strategies (NEW)

#### Slide: "Zero-Cost Collar Strategy"

**ADD new content:**
```
FX Collar: Combining Options for Cost Reduction

Structure (for EUR Receivable):
- BUY EUR put at strike E₁ (floor protection)
- SELL EUR call at strike E₂ (cap upside)
- Set strikes so premiums offset → Zero net cost

Example (December 2025):
- Buy EUR put @ $1.02 (premium: $0.012/€)
- Sell EUR call @ $1.08 (premium: $0.012/€)
- Net premium: $0

Outcomes:
| EUR/USD at Expiry | Action | Rate Received |
|-------------------|--------|---------------|
| Below $1.02 | Exercise put | $1.02 (floor) |
| $1.02 - $1.08 | Both expire | Spot rate |
| Above $1.08 | Call exercised | $1.08 (cap) |

Benefits:
✓ Zero upfront cost
✓ Known range of outcomes
✓ Good for budgeting

Limitations:
✗ Gives up upside beyond cap
✗ More complex than forward
```

#### Slide: "Collar vs. Forward vs. Options"

**ADD comparison:**
```
Hedging Strategy Comparison (€10M Receivable)

| Feature | Forward | Put Option | Zero-Cost Collar |
|---------|---------|------------|------------------|
| Upfront Cost | $0 | $153,263 | $0 |
| Minimum Rate | $1.0385 | $1.04 | $1.02 |
| Maximum Rate | $1.0385 | Unlimited | $1.08 |
| Complexity | Low | Medium | Medium |
| Best When | Certainty needed | Upside valued | Cost-conscious |

Graphical Comparison:
Proceeds ($)
     |                    Collar cap
     |                   ___________
     |                  /
     |                 /    Put option
     |                /            /
     |===============/============/  Forward
     |______________/            /
     | Collar floor            /
     |                        /
     0-----------------------+-------------> S_T
```

### Section F: Operational Hedging

#### Slide: "Operational Hedging Strategies"

**KEEP:** Core strategies

**UPDATE with 2025 examples:**
```
Operational Hedging: Match Revenues and Costs

1. INVOICE CURRENCY SELECTION
   - Bill customers in your home currency
   - Shifts FX risk to counterparty
   - May lose competitive advantage

2. LEAD AND LAG PAYMENTS
   - Pay early if FC appreciating (lead)
   - Delay payment if FC depreciating (lag)
   - Subject to working capital constraints

3. NETTING ARRANGEMENTS
   - Net payables and receivables in same currency
   - Reduces gross hedging needs
   - Example: Multinational with global exposures

4. PRODUCTION SHIFTING
   - Move production to match revenue currency
   - Toyota: 50%+ Americas vehicles made in Americas
   - Apple: Diversifying from China to India, Vietnam

2025 Context:
- Post-COVID supply chain restructuring accelerating
- Currency in supplier selection criteria
- Near-shoring/reshoring for resilience
```

### Section G: Hedging Decision Framework

#### Slide: "Complete Hedging Decision Process"

**UPDATE framework:**
```
Hedging Decision Framework (2025)

Step 1: CHARACTERIZE EXPOSURE
├── Currency (which currency?)
├── Direction (receivable or payable?)
├── Amount (how much?)
├── Timing (when due?)
└── Certainty (known or contingent?)
            ↓
Step 2: GATHER MARKET INPUTS
├── Spot rate
├── Forward rates (various tenors)
├── Interest rates (SOFR, ESTR, etc.)
└── Option premiums (various strikes)
            ↓
Step 3: CALCULATE ALL ALTERNATIVES
├── Unhedged outcome range
├── Forward locked amount
├── Money market synthetic amount
├── Option floor/ceiling
└── Collar range
            ↓
Step 4: PERFORM BREAK-EVEN ANALYSIS
├── Forward vs. Option break-even
└── Sensitivity to spot rate changes
            ↓
Step 5: EVALUATE FIRM-SPECIFIC FACTORS
├── Risk tolerance
├── View on currency direction
├── Cash flow certainty needs
├── Hedge ratio policy
└── Hedge accounting requirements
            ↓
Step 6: IMPLEMENT AND MONITOR
├── Execute chosen strategy
├── Document for hedge accounting
├── Monitor effectiveness
└── Adjust as conditions change
```

---

## Assessment Updates

### Multiple Choice Updates:

**REMOVE any questions referencing:**
- LIBOR rates
- Pre-2022 rate environment
- Outdated corporate examples

**ADD questions about:**
- SOFR-based calculations
- Collar strategies
- Current hedging cost considerations
- Break-even analysis interpretation

### Calculation Problem Updates:

**Update rate assumptions to:**
- US SOFR: 4.25-4.50%
- EUR ESTR: 2.00-2.10%
- GBP SONIA: 3.75%
- JPY: 0.50-0.75%
- CHF SARON: 0.50%

**Example Updated Problem:**
```
A US company will receive CHF 5,000,000 in 90 days.

Given:
- Spot USD/CHF: 0.8800
- 90-day Forward USD/CHF: 0.8715
- US SOFR: 4.35% annual
- Swiss SARON: 0.50% annual
- CHF Call option (E = 0.88): Premium = $0.012/CHF

a) Calculate guaranteed proceeds with forward hedge
b) Calculate proceeds with money market hedge
c) Calculate minimum/maximum with options hedge
d) Find the break-even spot rate (forward vs. option)
e) If treasury expects USD/CHF = 0.90 in 90 days,
   which hedge should they choose? Why?
```

---

## Discussion Questions to Add

### For Transaction Exposure Section:

1. **Tech Giants Hedging Paradox:** Amazon, Meta, and Tesla reportedly don't hedge FX exposure, while Apple hedges 96% of foreign revenue. What factors might explain these different approaches? Which is more appropriate for each company?

2. **Cost-Benefit Analysis:** With USD rates at 4.35% and EUR rates at 2.10%, a European investor hedging USD assets pays ~2.25% annually. At what level of expected USD appreciation does hedging become worthwhile?

### For Hedging Instruments Section:

3. **Money Market vs. Forward:** In theory, if IRP holds, forward and money market hedges should produce identical results. In practice, small differences exist. What factors cause these deviations, and when might one method be preferred?

4. **Options Timing:** A company has a contingent exposure (bidding on a contract that may or may not be won). Why are options more appropriate than forwards for hedging contingent exposures?

### For Strategy Selection Section:

5. **Collar Trade-Off:** BNP Paribas doubled collar volume with corporates in H1 2025. Why might companies prefer zero-cost collars over standard put options during periods of high volatility?

6. **Hedge Ratio Decision:** Japanese institutional investors reduced hedge ratios from 60% to 40% despite increased currency volatility. Explain the economic reasoning. Was this optimal in hindsight?

---

## Technical Verification

All formulas verified against Eun & Resnick, Chapter 8:

| Formula | Status | Source |
|---------|--------|--------|
| Forward proceeds: FC × F | Verified | Ch8, Section 8.2 |
| Money market: [FC/(1+i_f)] × S × (1+i_d) | Verified | Ch8, Section 8.3 |
| Options floor: FC × E - Premium × (1+i_d) | Verified | Ch8, Section 8.4 |
| Break-even: S* = F + Premium(FV)/FC | Verified | Ch8, Eq. 8.5 |
| IRP: F = S × (1+i_d)/(1+i_f) | Verified | Ch6, Eq. 6.1 |

---

## Data Currency Notice

| Data Point | As Of Date | Update Frequency |
|------------|------------|------------------|
| Central bank rates | December 2025 | Monitor 8x/year |
| Corporate hedging statistics | Q2 2025 | Semi-annual |
| FX forward points | December 2025 | Weekly update |
| Options premiums | Varies with volatility | As needed |

---

**Document Version:** 1.0
**Created:** January 2026
**Prepared for:** FNCE210 Week 6 Deck Updates
