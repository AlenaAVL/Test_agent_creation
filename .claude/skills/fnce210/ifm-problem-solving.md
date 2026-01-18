# IFM Problem-Solving Procedures

## Quick Navigation

| Problem Type | Jump To |
|-------------|---------|
| Triangular Arbitrage | [Section 1](#1-triangular-arbitrage) |
| Covered Interest Arbitrage | [Section 2](#2-covered-interest-arbitrage) |
| Forward Hedge | [Section 3](#3-forward-hedge-receivable) |
| Money Market Hedge | [Section 4](#4-money-market-hedge) |
| Options Hedge | [Section 5](#5-options-hedge) |
| Hedge Comparison | [Section 6](#6-hedge-comparison-decision) |
| Option Pricing | [Section 7](#7-option-pricing) |
| Economic Exposure | [Section 8](#8-economic-exposure-measurement) |
| Translation Exposure | [Section 9](#9-translation-exposure) |
| Swap Valuation | [Section 10](#10-swap-valuation) |
| APV Analysis | [Section 11](#11-apv-capital-budgeting) |
| Netting Analysis | [Section 12](#12-netting-analysis) |
| Transfer Pricing | [Section 13](#13-transfer-pricing-analysis) |

---

## 1. Triangular Arbitrage

**When to use**: Three currencies, three exchange rates given

### Procedure
```
Step 1: Identify the three rates
   - S(A/B), S(B/C), S(A/C)

Step 2: Calculate implied cross rate
   - Implied S(A/C) = S(A/B) × S(B/C)

Step 3: Compare to actual rate
   - If Implied ≠ Actual, arbitrage exists

Step 4: Execute arbitrage (if exists)
   Start with currency where you gain
   - If Implied > Actual: Buy C with A directly
   - If Implied < Actual: Buy C via B

Step 5: Calculate profit
   - Profit = |Actual - Implied| × Amount
```

### Example Template
```
Given: EUR/USD = 1.10, USD/JPY = 110, EUR/JPY = 120
Implied EUR/JPY = 1.10 × 110 = 121
Actual = 120

Arbitrage: Start with EUR
1. Sell EUR, buy JPY at 120 → Get 120 JPY
2. Sell JPY, buy USD at 110 → Get 120/110 = 1.0909 USD
3. Sell USD, buy EUR at 1.10 → Get 1.0909/1.10 = 0.9917 EUR
Wait - this loses money!

Correct direction:
1. Sell EUR, buy USD at 1.10 → Get 1.10 USD
2. Sell USD, buy JPY at 110 → Get 1.10 × 110 = 121 JPY
3. Sell JPY, buy EUR at 120 → Get 121/120 = 1.0083 EUR
Profit = 0.0083 EUR per EUR invested = 0.83%
```

**Detailed examples**: `chapter_05/03-cross-rates-triangular-arbitrage.md`

---

## 2. Covered Interest Arbitrage

**When to use**: Interest rates and forward rates given, testing IRP

### Procedure
```
Step 1: Calculate IRP-implied forward rate
   F_IRP = S × (1 + i_d) / (1 + i_f)

Step 2: Compare to actual forward
   - If F_actual > F_IRP: Borrow domestic, invest foreign
   - If F_actual < F_IRP: Borrow foreign, invest domestic

Step 3: Execute arbitrage
   Starting with borrowed funds of X:

   If F_actual > F_IRP:
   1. Borrow X domestic at i_d
   2. Convert to FC at spot: X × (1/S)
   3. Invest FC at i_f: X × (1/S) × (1 + i_f)
   4. Sell forward at F_actual
   5. Repay: X × (1 + i_d)
   Profit = X × (1/S) × (1 + i_f) × F_actual - X × (1 + i_d)

Step 4: Annualize if needed
   - Adjust rates for actual days: rate × (days/360)
```

### Quick Test
```
IRP Test: (1 + i_d)/(1 + i_f) vs F/S

If (1 + i_d)/(1 + i_f) > F/S: Invest domestic
If (1 + i_d)/(1 + i_f) < F/S: Invest foreign
```

**Detailed examples**: `chapter_06/03-covered-interest-arbitrage.md`

---

## 3. Forward Hedge (Receivable)

**When to use**: Known future FC receivable, want certainty

### Procedure
```
Step 1: Identify exposure
   - Amount: FC receivable
   - Timing: Days until receipt

Step 2: Lock in forward rate
   - Sell FC forward at F
   - Match maturity to receivable timing

Step 3: Calculate certain receipt
   Domestic Currency Receipt = FC × F

Step 4: Compare to expected unhedged
   Expected Unhedged = FC × E(S_T)
```

### Example
```
US firm expects €1,000,000 in 90 days
Spot: $1.10/€, 90-day forward: $1.09/€

Forward Hedge:
Sell €1M forward at $1.09
Certain receipt = €1,000,000 × $1.09 = $1,090,000

If expected spot in 90 days = $1.12/€:
Expected unhedged = €1,000,000 × $1.12 = $1,120,000
Hedge "costs" $30,000 in expected terms
But provides certainty
```

**Detailed examples**: `chapter_08/03-forward-market-hedge.md`

---

## 4. Money Market Hedge

**When to use**: Alternative to forward, may be cheaper

### Procedure (Receivable)
```
Step 1: Calculate present value of receivable
   PV_FC = FC / (1 + i_f × days/360)

Step 2: Borrow PV in foreign currency
   - Borrow PV_FC at foreign interest rate

Step 3: Convert to domestic at spot
   Domestic = PV_FC × S

Step 4: Invest domestic proceeds
   Final Receipt = PV_FC × S × (1 + i_d × days/360)

Step 5: Repay foreign loan with receivable
   - When FC received, pay off FC loan
```

### Procedure (Payable)
```
Step 1: Calculate present value of payable
   PV_FC = FC / (1 + i_f × days/360)

Step 2: Buy PV_FC at spot
   Cost today = PV_FC × S

Step 3: Invest in foreign currency
   - At maturity: PV_FC × (1 + i_f) = FC needed

Step 4: Calculate effective cost
   Effective Cost = PV_FC × S × (1 + i_d × days/360)
```

### Compare to Forward
```
If Money Market Receipt > Forward Receipt: Use money market
If Money Market Receipt < Forward Receipt: Use forward

Difference arises when IRP doesn't hold exactly
```

**Detailed examples**: `chapter_08/04-money-market-hedge.md`

---

## 5. Options Hedge

**When to use**: Want protection with upside potential

### Procedure (Receivable - Buy Put)
```
Step 1: Select strike price
   - ATM (X = S): Maximum flexibility
   - OTM (X < S): Cheaper, less protection
   - ITM (X > S): More expensive, better floor

Step 2: Calculate premium cost
   Total Premium = Premium per unit × FC amount
   Future cost = Premium × (1 + i_d × days/360)

Step 3: Determine payoff scenarios
   If S_T < X: Exercise put, receive X per FC
   If S_T > X: Let expire, sell at S_T

Step 4: Calculate net receipt
   Net = FC × max(S_T, X) - Premium (with interest)

Step 5: Find floor value
   Floor = FC × X - Premium × (1 + i_d)
```

### Break-Even Analysis
```
Break-even spot rate (vs. forward):
S_BE where Options Payoff = Forward Payoff

For receivable with put:
FC × S_BE - Premium(1+i) = FC × F
S_BE = F + Premium(1+i)/FC
```

**Detailed examples**: `chapter_08/05-options-market-hedge.md`

---

## 6. Hedge Comparison Decision

**When to use**: Choosing between forward, money market, options, no hedge

### Decision Matrix
```
                    Certainty  Cost    Upside  Best When...
Forward             100%       Low     None    Risk averse, no view
Money Market        100%       Varies  None    IRP deviation, cost lower
Put Option          Floor      Medium  Yes     Moderate risk, bullish FC
No Hedge            None       Zero    Full    Risk tolerant, strong view

Step 1: Calculate each alternative's outcome

Step 2: Create scenario analysis
   Scenario    Forward   MMH      Options   Unhedged
   S_T = 1.05  $1.09M    $1.088M  $1.05M    $1.05M
   S_T = 1.10  $1.09M    $1.088M  $1.08M    $1.10M
   S_T = 1.15  $1.09M    $1.088M  $1.13M    $1.15M

Step 3: Identify crossover points

Step 4: Recommend based on:
   - Risk tolerance
   - Exchange rate view
   - Cost constraints
```

**Decision framework**: `chapter_08/09-comparison-and-decision-framework.md`

---

## 7. Option Pricing

### Binomial Model
```
Step 1: Build price tree
   u = up factor (e.g., 1.1)
   d = down factor (typically 1/u)
   S_u = S × u
   S_d = S × d

Step 2: Calculate option payoffs at expiration
   Call: C_u = max(0, S_u - X), C_d = max(0, S_d - X)
   Put: P_u = max(0, X - S_u), P_d = max(0, X - S_d)

Step 3: Calculate risk-neutral probability
   p = (1 + r - d) / (u - d)

Step 4: Discount expected payoff
   C = [p × C_u + (1-p) × C_d] / (1 + r)
```

### Black-Scholes (Currency)
```
C = S × e^(-r_f×T) × N(d₁) - X × e^(-r_d×T) × N(d₂)
P = X × e^(-r_d×T) × N(-d₂) - S × e^(-r_f×T) × N(-d₁)

d₁ = [ln(S/X) + (r_d - r_f + σ²/2)T] / (σ√T)
d₂ = d₁ - σ√T

Where:
S = Spot rate
X = Strike price
r_d = Domestic risk-free rate
r_f = Foreign risk-free rate
T = Time to expiration (years)
σ = Volatility
N() = Cumulative normal distribution
```

**Detailed examples**: `chapter_07/07-binomial-option-pricing-model.md`, `chapter_07/08-european-option-pricing-formula.md`

---

## 8. Economic Exposure Measurement

### Regression Approach
```
Step 1: Collect data
   - V_t = Firm value (or cash flows) over time
   - S_t = Exchange rate over time

Step 2: Run regression
   V = α + β × S + ε

Step 3: Interpret beta
   β > 0: Value increases when home currency depreciates
   β < 0: Value decreases when home currency depreciates
   β = 0: No exposure

Step 4: Calculate hedge ratio
   Hedge Amount = β × Average Value / S
```

### Scenario Analysis Approach
```
Step 1: Identify base case
   - Revenue, costs, margins at current S

Step 2: Create scenarios
   - S appreciates 10%
   - S depreciates 10%

Step 3: Calculate impact on operating cash flows
   - How do revenues change?
   - How do costs change?
   - How does competitive position change?

Step 4: Quantify exposure
   Operating Exposure = ΔCash Flow / ΔExchange Rate
```

**Detailed examples**: `chapter_09/02-measuring-asset-exposure.md`

---

## 9. Translation Exposure

### FASB 52 Procedure
```
Step 1: Determine functional currency
   - Primary economic environment
   - Use indicators (cash flows, sales, expenses, financing)

Step 2: Apply appropriate method
   If Functional = Local: Current Rate Method
   If Functional = Parent: Temporal Method

Step 3: Current Rate Method
   - Assets/Liabilities: Current rate
   - Equity: Historical rate
   - Income: Average rate
   - CTA → Equity (not P&L)

Step 4: Temporal Method
   - Monetary items: Current rate
   - Non-monetary items: Historical rate
   - Gain/Loss → Income statement

Step 5: Calculate translation adjustment
   CTA = Net Assets × (End Rate - Begin Rate)
```

**Detailed examples**: `chapter_10/04-fasb52-mechanics-and-case.md`

---

## 10. Swap Valuation

### Interest Rate Swap
```
Step 1: Identify swap parameters
   - Notional principal
   - Fixed rate vs. floating reference
   - Payment frequency
   - Remaining term

Step 2: Value fixed leg
   B_fixed = Σ [Fixed PMT / (1 + r_t)^t] + Notional / (1 + r_n)^n

Step 3: Value floating leg
   B_float = Notional × (1 + current LIBOR × days/360) / (1 + r)
   (At reset date, B_float = Notional)

Step 4: Calculate swap value
   For fixed-rate payer: V = B_float - B_fixed
   For fixed-rate receiver: V = B_fixed - B_float
```

### Currency Swap
```
Step 1: Value domestic currency leg
   B_d = PV of domestic cash flows

Step 2: Value foreign currency leg (in FC)
   B_f = PV of foreign cash flows

Step 3: Convert and calculate value
   V = S × B_f - B_d
   (For party receiving foreign currency)
```

**Detailed examples**: `chapter_14/03-interest-rate-swaps.md`, `chapter_14/04-currency-swaps.md`

---

## 11. APV Capital Budgeting

### Complete APV Framework
```
Step 1: Forecast subsidiary cash flows (in FC)
   - Revenue projections
   - Operating costs
   - Capital expenditures
   - Working capital needs

Step 2: Forecast exchange rates
   S_t = S_0 × [(1 + π_d)/(1 + π_f)]^t

Step 3: Convert to parent currency
   CF_parent(t) = CF_sub(t) × S_t

Step 4: Calculate base-case NPV
   NPV_base = Σ [CF_parent(t) / (1 + k)^t] - Initial Investment

Step 5: Add financing side effects
   + Interest tax shields: Σ [Interest × Tax Rate / (1+r)^t]
   + Concessionary loan: Face Value - PV at market rate
   - Blocked funds cost: PV of lost remittances
   + Other tax benefits

Step 6: Calculate APV
   APV = NPV_base + PV(Financing Effects)

Step 7: Accept if APV > 0
```

**Detailed examples**: `chapter_18/05-centralia-case-study.md`

---

## 12. Netting Analysis

### Multilateral Netting
```
Step 1: Construct payments matrix
   Create N×N matrix where entry (i,j) = payment from i to j

Step 2: Calculate net position for each affiliate
   Net_i = Σ Receipts_i - Σ Payments_i

Step 3: Identify payers and receivers
   If Net_i > 0: Net receiver
   If Net_i < 0: Net payer

Step 4: Calculate settlement
   Each net payer sends to netting center
   Netting center distributes to net receivers

Step 5: Count transactions
   Without netting: N(N-1)
   With multilateral netting: N-1

Step 6: Calculate savings
   Savings = Transactions reduced × Avg transaction amount × Cost %
```

**Detailed examples**: `chapter_19/03-netting-systems.md`

---

## 13. Transfer Pricing Analysis

### Tax Optimization (within arm's length)
```
Step 1: Identify intercompany transactions
   - Goods, services, royalties, interest

Step 2: Identify tax rates
   T_high = High-tax jurisdiction rate
   T_low = Low-tax jurisdiction rate

Step 3: Calculate tax savings from price shift
   Savings = ΔPrice × Quantity × (T_high - T_low)

Step 4: Test arm's length compliance
   - Comparable uncontrolled price
   - Resale price method
   - Cost-plus method

Step 5: Document methodology
   - Functional analysis
   - Economic analysis
   - Comparability adjustments
```

**Detailed examples**: `chapter_21/05-transfer-pricing.md`, `chapter_21/07-case-studies-examples.md`

---

## Common Mistakes to Avoid

### FX Calculations
- Confusing direct/indirect quotes
- Forgetting to match maturities in hedging
- Using wrong interest rate convention (360 vs. 365)

### Options
- Forgetting time value of premium
- Confusing buyer vs. writer payoffs
- Wrong direction (call vs. put for receivable/payable)

### APV
- Mixing subsidiary and parent perspectives
- Double-counting tax effects
- Using wrong discount rate for different cash flows

### Translation
- Applying wrong method for functional currency
- Confusing CTA treatment (equity vs. income)
