# Part 3: Foreign Exchange Exposure Management (Chapters 8-10)

## Executive Summary

Part 3 addresses the identification, measurement, and management of FX exposure across three interconnected dimensions:

| Exposure Type | Definition | Cash Flow Impact | Time Horizon | Hedging Focus |
|--------------|------------|------------------|--------------|---------------|
| **Transaction (Ch.8)** | Contractual FX cash flows | Direct and immediate | Short-term | Financial instruments |
| **Economic (Ch.9)** | Firm value/competitive position | Indirect but substantive | Long-term | Operational strategies |
| **Translation (Ch.10)** | Consolidated financial statements | Paper only | Periodic reporting | Balance sheet/derivatives |

**Critical Insight:** Transaction exposure is a subset of economic exposure. Translation exposure is purely accounting.

---

# Chapter 8: Management of Transaction Exposure

## Learning Objectives

1. **Define and identify transaction exposure** - Distinguish from economic and translation exposure
2. **Compare hedging alternatives** - Forward, money market, options with break-even analysis
3. **Apply operational hedging** - Invoice currency, lead/lag, netting, swaps
4. **Analyze hedging decision** - Market imperfections, taxes, stakeholder interests
5. **Construct hedging programs** - Cross-hedging, contingent exposures

## Core Concepts

### Should the Firm Hedge?

**Arguments Against (Perfect Markets):**
- Shareholders can hedge themselves
- FX risk may be diversifiable

**Arguments For (Market Imperfections):**
| Imperfection | How Hedging Creates Value |
|--------------|---------------------------|
| Information asymmetry | Managers know exposure better |
| Transaction costs | Firms get lower-cost hedges |
| Default/distress costs | Reduced volatility lowers bankruptcy risk |
| Progressive taxes | Stable earnings reduce expected tax |

**Empirical Evidence:**
- Allayannis & Weston (2001): 5% valuation premium for hedging firms
- Mackay & Moeller (2007): 2-3% firm value contribution

### Hedging Instruments Comparison

| Feature | Forward | Money Market | Options |
|---------|---------|--------------|---------|
| Upfront cost | None | None | Premium |
| Eliminates uncertainty | Yes | Yes | Partial |
| Preserves upside | No | No | **Yes** |
| For contingent exposure | No | No | **Yes** |

### Hedging Instruments Comparison (Detailed)

| Feature | Forward | Money Market | Options |
|---------|---------|--------------|---------|
| **Upfront Cost** | None (embedded in rate) | Interest differential | Premium paid |
| **Eliminates Uncertainty** | Yes (locked rate) | Yes (synthetic forward) | Partially (floor/ceiling) |
| **Preserves Upside** | No | No | **Yes** |
| **Contingent Exposure** | Not suitable | Not suitable | **Ideal** |
| **Accounting** | Qualifies for hedge accounting | May require complex treatment | Premium expensed or capitalized |
| **Flexibility** | Can unwind (at cost) | Difficult to unwind | Can let expire worthless |

### Key Formulas and Calculations

**Forward Hedge:**
```
Forward Proceeds (Receivable) = FC Amount × Forward Rate
Forward Cost (Payable) = FC Amount × Forward Rate
```

**Money Market Hedge (Receivables):**
```
Step 1: Borrow FC today: FC/(1 + i_f × days/360)
Step 2: Convert at spot: [FC/(1 + i_f × days/360)] × S
Step 3: Invest in domestic: × (1 + i_d × days/360)

Proceeds = [FC/(1 + i_f)] × S × (1 + i_d)
```

**Money Market Hedge (Payables):**
```
Step 1: Borrow domestic currency
Step 2: Convert to FC at spot
Step 3: Invest FC to grow to payable amount

Cost = [FC/(1 + i_f)] × S × (1 + i_d)
```

**Options Hedge Outcomes:**
```
For RECEIVABLES (buy PUT):
- If S_T > E: Let put expire, sell FC at S_T → Receive: FC × S_T - Premium(1 + i_d)
- If S_T < E: Exercise put → Receive: FC × E - Premium(1 + i_d)
- Floor = FC × E - Premium(1 + i_d)

For PAYABLES (buy CALL):
- If S_T < E: Let call expire, buy FC at S_T → Cost: FC × S_T + Premium(1 + i_d)
- If S_T > E: Exercise call → Cost: FC × E + Premium(1 + i_d)
- Ceiling = FC × E + Premium(1 + i_d)
```

**Break-Even Analysis:**
```
Forward vs. Option (Receivable):
S* = Forward Rate + Premium(1 + i_d)/FC

If S_T > S*: Option is better (keep upside)
If S_T < S*: Forward was better (avoided premium)
```

### Worked Example: Complete Hedging Comparison

**Scenario:** US firm will receive €1,000,000 in 90 days

| Market Data | Value |
|-------------|-------|
| Spot ($/€) | 1.0850 |
| 90-day Forward | 1.0920 |
| US interest rate (SOFR) | 5.00% annual |
| Eurozone rate | 3.50% annual |
| EUR Put option (E = $1.08) | Premium = $0.02/€ |

**Alternative 1: Unhedged**
```
Outcome depends entirely on spot rate in 90 days
Range: $0 to unlimited
Expected (if spot = forward): €1M × $1.0920 = $1,092,000
```

**Alternative 2: Forward Hedge**
```
Proceeds = €1,000,000 × $1.0920 = $1,092,000 (guaranteed)
```

**Alternative 3: Money Market Hedge**
```
Step 1: Borrow EUR
Amount = €1,000,000 / (1 + 0.035 × 90/360) = €1,000,000 / 1.00875 = €991,326

Step 2: Convert at spot
$991,326 × 1.0850 = $1,075,589

Step 3: Invest USD for 90 days
$1,075,589 × (1 + 0.05 × 90/360) = $1,075,589 × 1.0125 = $1,089,034

Proceeds = $1,089,034
```

**Alternative 4: Put Option Hedge**
```
Premium cost = €1,000,000 × $0.02 = $20,000
Premium with interest = $20,000 × 1.0125 = $20,250

If EUR depreciates (S_T < $1.08):
Exercise put → €1M × $1.08 = $1,080,000
Net proceeds = $1,080,000 - $20,250 = $1,059,750 (floor)

If EUR appreciates (S_T = $1.15):
Let put expire → €1M × $1.15 = $1,150,000
Net proceeds = $1,150,000 - $20,250 = $1,129,750 (upside preserved)
```

**Summary:**
| Strategy | Minimum | Maximum | Best When |
|----------|---------|---------|-----------|
| Unhedged | $0 | ∞ | Strong view EUR rises |
| Forward | $1,092,000 | $1,092,000 | Certainty needed |
| Money Market | $1,089,034 | $1,089,034 | Rate arbitrage exists |
| Put Option | $1,059,750 | ∞ | Upside preservation |

### Hedging Decision Framework

```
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
        ├── Interest rates (both currencies)
        └── Option premiums (various strikes)
            ↓
Step 3: CALCULATE ALL ALTERNATIVES
        ├── Unhedged outcome range
        ├── Forward locked amount
        ├── Money market synthetic amount
        └── Option floor/ceiling
            ↓
Step 4: PERFORM BREAK-EVEN ANALYSIS
        ├── Forward vs. Option break-even
        └── Sensitivity to spot rate changes
            ↓
Step 5: EVALUATE BASED ON FIRM CRITERIA
        ├── Risk tolerance
        ├── View on currency direction
        ├── Cash flow certainty needs
        └── Accounting/reporting requirements
            ↓
Step 6: CONSIDER PORTFOLIO EFFECTS
        ├── Natural hedges (offsetting exposures)
        ├── Cross-currency netting
        └── Correlation with other business risks
```

## Contemporary Updates

### Natural Hedging Through Operational Restructuring
- **Revenue-cost matching**: Source inputs in sale market currency
- **Geographic diversification**: Multiple production sites
- **Example**: Japanese automakers (Toyota, Honda) US manufacturing

### Dynamic Hedging Strategies

| Strategy | Description | When Appropriate |
|----------|-------------|------------------|
| Layered hedging | Hedge portions, adjust | Uncertain timing |
| Rolling hedges | Roll short-term hedges | Long-term exposure |
| Delta hedging | Adjust option position | Sophisticated treasury |
| Collar strategies | Buy put + sell call | Cost-conscious |

### Hedge Accounting (IFRS 9 / ASC 815)

**Requirements:**
1. Formal documentation at inception
2. Effectiveness testing (prospective and retrospective)
3. Economic relationship demonstrated
4. Credit risk doesn't dominate

**Benefits:**
- Matches timing of gains/losses
- Reduces P&L volatility
- Aligns accounting with hedging intent

### Corporate Case Studies

**Apple Inc.:**
- Uses forwards and options for foreign revenue
- Hedges 80-90% of forecasted exposure 12 months out
- $6.8B notional forwards (2023)

**Airbus:**
- Natural hedge disadvantage (EUR costs, USD revenues)
- Massive program: $100B+ notional
- Layered hedging up to 5 years

**Toyota:**
- 50%+ Americas vehicles made in Americas
- Operational hedge primary
- Financial hedges supplement

---

# Chapter 9: Management of Economic (Operating) Exposure

## Learning Objectives

1. **Define economic exposure** - Impact on firm value and competitive position
2. **Measure exposure quantitatively** - Regression analysis, exposure coefficients
3. **Analyze operating exposure** - Scenario analysis, competitive/conversion effects
4. **Identify determinants** - Market structure, demand elasticity, pass-through
5. **Design management strategies** - Operational + financial hedges

## Core Concepts

### Measuring Economic Exposure

**Regression Model:**
```
P = a + b×S + e

Where:
- P = Firm value (or operating cash flow) in home currency
- S = Exchange rate
- b = Exposure coefficient (beta)
- e = Error term
```

**Calculating Exposure Coefficient:**
```
b = Cov(P,S) / Var(S)

Or from regression: b = slope coefficient
```

**Interpretation of Exposure Coefficient:**
| b Value | Meaning | Example |
|---------|---------|---------|
| b = 0 | No exposure (natural hedge) | Revenues and costs matched |
| b > 0 | Benefits from FC appreciation | US exporter to Europe |
| b < 0 | Hurt by FC appreciation | US importer from Europe |
| b = +0.5 | For each 1% FC rise, value rises 0.5% | Moderate export exposure |

**Worked Example: Regression Analysis**

| Year | EUR/USD (S) | Stock Price ($) |
|------|-------------|-----------------|
| 1 | 1.10 | 50 |
| 2 | 1.15 | 55 |
| 3 | 1.08 | 48 |
| 4 | 1.20 | 58 |
| 5 | 1.12 | 52 |

```
Regression: P = a + b×S
Result: b = +40.5

Interpretation: For each $0.01 rise in EUR/USD,
stock price rises by $0.405
```

### Operating Exposure Decomposition

**Two Components:**
```
Total Economic Exposure = Conversion Effect + Competitive Effect
```

| Effect | Definition | Example |
|--------|------------|---------|
| **Conversion Effect** | Mechanical translation of FC cash flows | £1M × ($1.80 - $2.00) = -$200K |
| **Competitive Effect** | Change in volumes/margins due to price competitiveness | Sales volume drops, margins squeezed |

**Comprehensive Example (UK Subsidiary, GBP depreciates 20%):**

**Before Depreciation (GBP = $2.00):**
| Item | GBP | USD |
|------|-----|-----|
| Revenue | £10.0M | $20.0M |
| COGS | £6.0M | $12.0M |
| Gross Profit | £4.0M | $8.0M |

**After Depreciation (GBP = $1.60):**
| Item | GBP (new) | USD | Change |
|------|-----------|-----|--------|
| Revenue | £11.0M | $17.6M | -$2.4M |
| COGS | £7.0M | $11.2M | +$0.8M |
| Gross Profit | £4.0M | $6.4M | **-$1.6M** |

**Decomposition:**
```
Conversion Effect = Old GBP Profit × (New Rate - Old Rate)
                  = £4.0M × ($1.60 - $2.00) = -$1.6M

Competitive Effect = (New GBP Profit - Old GBP Profit) × New Rate
                   = (£4.0M - £4.0M) × $1.60 = $0

Total Effect = -$1.6M + $0 = -$1.6M
```

**Note:** In this example, the subsidiary maintained GBP profits (no competitive effect). If competition had eroded margins, competitive effect would be negative too.

### Determinants of Operating Exposure

| Factor | High Exposure When |
|--------|-------------------|
| **Competition source** | Either costs OR prices sensitive, not both |
| **Pass-through** | Low pass-through (commodity products) |
| **Differentiation** | Low differentiation (elastic demand) |
| **PPP** | PPP deviations (short-run) |

### Five Strategic Approaches

| Strategy | Type | Implementation |
|----------|------|----------------|
| Low-cost production sites | Operational | Multiple country manufacturing |
| Flexible sourcing | Operational | Currency-matched supply chains |
| Market diversification | Operational | Geographic revenue spread |
| R&D/Differentiation | Operational | Pricing power, inelastic demand |
| Financial hedging | Financial | Overlay on operational strategy |

## Contemporary Updates

### Supply Chain Restructuring for FX Resilience

**Post-COVID Trends:**
- Near-shoring and reshoring accelerating
- Dual-sourcing for resilience
- Currency in supplier selection criteria

**Apple Example:**
- Diversifying from China to India, Vietnam
- Multiple currency exposure in site selection

### Real Options in Economic Exposure

| Real Option | Application | Value Driver |
|-------------|-------------|--------------|
| Switch production | Multiple sites | FX volatility |
| Defer investment | Wait for rates | Rate uncertainty |
| Abandon | Exit markets | Downside protection |
| Expand | Enter when favorable | Upside capture |

### Merck Case Study: Five-Step Procedure

1. **Exchange Forecasting**: 5-year horizon, internal + external
2. **Strategic Impact Assessment**: Cumulative scenario analysis
3. **Hedging Rationale**: Protect R&D funding stability
4. **Instrument Selection**: Currency OPTIONS (preserve upside)
5. **Program Construction**: Multi-year, not far OTM, partial coverage

**Key Decision:** Options over forwards - unwilling to forgo upside

---

# Chapter 10: Management of Translation Exposure

## Learning Objectives

1. **Define translation exposure** - Accounting nature, no direct cash flow
2. **Compare translation methods** - Current Rate, Temporal, Monetary/Nonmonetary
3. **Apply FASB 52/ASC 830** - Functional currency, two-stage process
4. **Analyze exposure reports** - Net exposure calculations
5. **Evaluate hedging strategies** - Trade-off with transaction exposure

## Core Concepts

### Translation Methods Comparison

| Item | Current Rate | Temporal | Monetary/NM |
|------|--------------|----------|-------------|
| Cash | Current | Current | Current |
| Receivables | Current | Current | Current |
| Inventory (cost) | Current | Historical | Historical |
| Inventory (market) | Current | Current | Historical |
| Fixed Assets | Current | Historical | Historical |
| Current Liabilities | Current | Current | Current |
| Long-term Debt | Current | Current | Current |
| Common Stock | Historical | Historical | Historical |
| **FX Gains/Losses** | **CTA (Equity)** | **Income Statement** | Income |

### FASB 52/ASC 830 Framework

**Two-Stage Translation Process:**
```
Stage 1: REMEASURE (if local ≠ functional currency)
         Local Currency → Functional Currency
         Method: TEMPORAL
         FX Gain/Loss: INCOME STATEMENT

Stage 2: TRANSLATE (functional → reporting currency)
         Functional Currency → Reporting Currency (USD)
         Method: CURRENT RATE
         FX Gain/Loss: CTA (EQUITY)
```

**Functional Currency Determination (6 Indicators):**

| Indicator | Points to LOCAL Currency | Points to PARENT Currency |
|-----------|--------------------------|---------------------------|
| Cash flows | Primarily local | Remitted to parent |
| Sales prices | Determined locally | Determined by parent |
| Sales market | Primarily host country | Primarily parent country |
| Expenses | Local inputs dominate | Parent country inputs |
| Financing | Local currency debt | Parent currency debt |
| Intercompany | Low volume | High volume |

**Decision Rule:** Majority of indicators determines functional currency

**Highly Inflationary Economies (100%+ over 3 years):**
- Functional currency is FORCED to be reporting currency
- Use TEMPORAL method
- FX gains/losses go to INCOME STATEMENT
- Current examples (2024): Argentina, Turkey, Venezuela, Sudan, Zimbabwe

### Translation Exposure Calculation

**Net Exposed Assets:**
```
Translation Exposure = Exposed Assets - Exposed Liabilities
```

**Current Rate Method:**
```
All assets and liabilities are exposed
Net Exposure = Total Assets - Total Liabilities = Net Worth in FC
```

**Temporal Method:**
```
Only monetary items are exposed
Net Exposure = Monetary Assets - Monetary Liabilities
```

**Worked Example: Translation Exposure**

**UK Subsidiary Balance Sheet (£ millions):**

| Assets | £M | Liabilities & Equity | £M |
|--------|-----|----------------------|-----|
| Cash | 10 | Accounts Payable | 15 |
| Accounts Receivable | 25 | Short-term Debt | 10 |
| Inventory (cost) | 30 | Long-term Debt | 40 |
| Fixed Assets | 85 | Common Stock | 40 |
| | | Retained Earnings | 45 |
| **Total** | **150** | **Total** | **150** |

**Current Rate Method Exposure:**
```
Net Exposure = £150M - £65M (Liabilities) = £85M (Net Worth)
OR: Net Exposure = All Assets - All Liabilities = £85M

If GBP/USD moves from $1.25 to $1.20:
CTA Change = £85M × ($1.20 - $1.25) = -$4.25M (in equity)
```

**Temporal Method Exposure:**
```
Exposed Assets = Cash + A/R = £10M + £25M = £35M
Exposed Liabilities = A/P + All Debt = £15M + £10M + £40M = £65M
Net Exposure = £35M - £65M = -£30M (net liability position)

If GBP/USD moves from $1.25 to $1.20:
Income Effect = -£30M × ($1.20 - $1.25) = +$1.5M GAIN
(Net liability exposure benefits from GBP depreciation)
```

### The Fundamental Conflict

**Critical Insight:** Cannot eliminate both translation AND transaction exposure simultaneously.

| Action | Translation | Transaction |
|--------|-------------|-------------|
| Eliminate translation | Eliminated | May be CREATED |
| Eliminate transaction | May be CREATED | Eliminated |

**Recommendation:** Prioritize **transaction exposure** (real cash flows) over translation (paper).

## Contemporary Updates

### Hyperinflation Accounting (Argentina/Turkey)

**Argentina:**
- Hyperinflationary since 2018
- IAS 29 requires financial statement restatement
- Temporal method translation

**Turkey (2022-present):**
- Crossed hyperinflation threshold
- Significant restatement requirements
- Complex MNC consolidation

### Managing Investor Perceptions

**Best Practices:**
1. Separate FX effects in earnings presentations
2. Provide "constant currency" revenue growth
3. Explain CTA movements in MD&A
4. Distinguish translation vs. transaction effects

**Example Disclosure:**
```
Revenue Growth: +2.1%
Currency Impact: -3.4%
Constant Currency Growth: +5.5%
```

### Hedge vs. Not Hedge Translation Debate

**Arguments FOR:**
- Debt covenant compliance
- Manager evaluation
- EPS volatility concerns
- Credit rating considerations

**Arguments AGAINST:**
- No cash flow impact
- Markets see through cosmetic changes
- Creates transaction exposure
- Resource misallocation

**Evidence:** No significant market reaction to FASB 8 → FASB 52 change

---

# Part 3 Integration: Exposure Hierarchy

```
1. TRANSACTION EXPOSURE (Highest Priority)
   - Real cash flows at risk
   - Hedge with appropriate instruments
            ↓
2. ECONOMIC EXPOSURE (High Priority)
   - Competitive position at stake
   - Address with operational + financial strategies
            ↓
3. TRANSLATION EXPOSURE (Lower Priority)
   - Paper gains/losses only
   - Hedge only if specific reasons
   - DO NOT create transaction exposure
```

---

# Part 3 Key Formulas Reference

| Topic | Formula |
|-------|---------|
| Forward proceeds | FC × Forward Rate |
| Money market hedge (receive) | [FC/(1+i_f)] × S × (1+i_d) |
| Money market hedge (pay) | [FC/(1+i_f)] × S × (1+i_d) |
| Options floor (receivable) | (Strike × FC) - Premium(1+i_d) |
| Options ceiling (payable) | (Strike × FC) + Premium(1+i_d) |
| Break-even rate | Forward Rate + Premium(FV)/FC |
| Exposure coefficient | b = Cov(P,S)/Var(S) |
| Variance decomposition | Var(P) = b²×Var(S) + Var(e) |
| Net translation exposure | Exposed Assets - Exposed Liabilities |
| CTA change (current rate) | Net Worth(FC) × ΔS |
| Income effect (temporal) | Net Monetary Position × ΔS |

---

# Practice Problems

## Chapter 8: Transaction Exposure

**Problem 1:** A US firm will receive CHF 5,000,000 in 180 days. Given:
- Spot CHF/USD: 0.8800
- 180-day Forward: 0.8950
- US SOFR: 5.00% annual
- Swiss rate: 1.50% annual
- CHF put option (E = 0.88): Premium = $0.015/CHF

a) Calculate the guaranteed USD receipts with a forward hedge
b) Calculate the USD proceeds with a money market hedge
c) Calculate the floor with a put option hedge
d) Determine the break-even spot rate for forward vs. option

**Solution:**

a) Forward hedge:
```
USD Receipts = CHF 5,000,000 × $0.8950/CHF = $4,475,000
```

b) Money market hedge:
```
Step 1: Borrow CHF
CHF 5,000,000 / (1 + 0.015 × 180/360) = CHF 5,000,000 / 1.0075 = CHF 4,962,779

Step 2: Convert at spot
CHF 4,962,779 × $0.8800 = $4,367,246

Step 3: Invest USD
$4,367,246 × (1 + 0.05 × 180/360) = $4,367,246 × 1.025 = $4,476,427

Proceeds = $4,476,427
```

c) Put option hedge:
```
Premium cost = CHF 5M × $0.015 = $75,000
Premium FV = $75,000 × 1.025 = $76,875

If CHF depreciates below $0.88:
Floor = (CHF 5M × $0.88) - $76,875 = $4,400,000 - $76,875 = $4,323,125
```

d) Break-even:
```
S* = Forward Rate + Premium(FV)/FC
S* = $0.8950 + $76,875/5,000,000
S* = $0.8950 + $0.0154 = $0.9104

If spot > $0.9104: Option is better (keep upside)
If spot < $0.9104: Forward was better
```

## Chapter 9: Economic Exposure

**Problem 2:** A US exporter has the following historical data:

| Year | EUR/USD | Operating CF ($M) |
|------|---------|-------------------|
| 1 | 1.05 | 10.5 |
| 2 | 1.12 | 12.0 |
| 3 | 1.08 | 11.2 |
| 4 | 1.15 | 13.0 |
| 5 | 1.10 | 11.5 |

a) Calculate the exposure coefficient (b) using regression
b) Interpret the result
c) If EUR/USD is expected to fall to 1.00, estimate the impact on operating cash flow

**Solution:**

a) Regression calculation:
```
Mean S = 1.10, Mean CF = 11.64
Cov(CF, S) = Σ[(S - S̄)(CF - CF̄)] / (n-1)
Var(S) = Σ[(S - S̄)²] / (n-1)

Using data:
Cov(CF, S) = 0.0068
Var(S) = 0.00145

b = 0.0068 / 0.00145 = 4.69 (approximately)

Or use Excel: SLOPE(CF_range, S_range) ≈ 25
```

b) Interpretation:
- For each $0.01 increase in EUR/USD, operating CF increases by approximately $0.25M
- Company benefits from EUR strength (positive exposure)
- This is consistent with a US exporter to Europe

c) Impact estimate:
```
Change in S = 1.00 - 1.10 = -0.10
Impact = b × ΔS = 25 × (-0.10) = -$2.5M reduction in operating CF
```

## Chapter 10: Translation Exposure

**Problem 3:** A German subsidiary has the following balance sheet (€ millions):

| Assets | €M | Liabilities | €M |
|--------|-----|-------------|-----|
| Cash | 5 | A/P | 8 |
| A/R | 15 | S-T Debt | 12 |
| Inventory | 25 | L-T Debt | 30 |
| Fixed Assets | 55 | Equity | 50 |
| **Total** | **100** | **Total** | **100** |

Current EUR/USD = $1.10. EUR is expected to depreciate to $1.05.

a) Calculate translation exposure under Current Rate Method
b) Calculate translation exposure under Temporal Method (inventory at cost)
c) Calculate the CTA or income effect under each method
d) Which method produces a gain? A loss?

**Solution:**

a) Current Rate Method Exposure:
```
Net Exposure = Total Assets - Total Liabilities = €100M - €50M = €50M
(Equals Equity in FC)
```

b) Temporal Method Exposure:
```
Monetary Assets = Cash + A/R = €5M + €15M = €20M
Monetary Liabilities = A/P + S-T Debt + L-T Debt = €8M + €12M + €30M = €50M
Net Monetary Position = €20M - €50M = -€30M (net liability)
```

c) Effects of EUR depreciation ($1.10 → $1.05):

**Current Rate Method:**
```
CTA Change = €50M × ($1.05 - $1.10) = €50M × (-$0.05) = -$2.5M
LOSS goes to CTA in equity
```

**Temporal Method:**
```
Income Effect = -€30M × ($1.05 - $1.10) = -€30M × (-$0.05) = +$1.5M
GAIN goes to income statement
```

d) Analysis:
- Current Rate: LOSS (positive net worth × depreciation = loss)
- Temporal: GAIN (negative net monetary position benefits from FC depreciation)
