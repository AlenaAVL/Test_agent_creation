# Part 2: Foreign Exchange Markets and Derivatives (Chapters 5-7)

## Executive Summary

Part 2 provides the technical foundation for FX markets: understanding **market mechanics** (Chapter 5), **parity conditions** that drive pricing (Chapter 6), and **derivative instruments** for hedging and speculation (Chapter 7). These concepts directly underpin exposure management in Part 3.

---

# Chapter 5: The Market for Foreign Exchange

## Learning Objectives

1. **Describe modern FX market structure** - Electronic trading dominance, participants, $7.5T daily volume
2. **Read and convert exchange rate quotations** - American vs. European terms, bid-ask spreads
3. **Calculate cross-exchange rates** - Identify triangular arbitrage opportunities
4. **Explain forward market mechanics** - Premium/discount, swap transactions, NDFs
5. **Evaluate contemporary developments** - ETFs, fintech disruption, algorithmic trading

## Core Concepts

### Market Structure (2022-2025 Data)

| Feature | Value | Trend |
|---------|-------|-------|
| Daily Volume | **$7.5 trillion** (April 2022 BIS) | +21% from 2019 |
| Electronic Trading | **75-80%** of spot | Increasing |
| Top Center | London (38%), US (19%), Singapore (9%) | London declining |
| Dollar Dominance | **88%** of trades | Stable |

### Five Categories of Participants
1. **International Banks** (~100-200 core market makers)
2. **Bank Customers** (MNCs, money managers ~7%)
3. **Nonbank Dealers** (Hedge funds, investment banks **55%**)
4. **FX Brokers** (Match dealer orders)
5. **Central Banks** (Intervention)

### Exchange Rate Quotation Conventions

| Convention | Definition | Example | Used By |
|------------|------------|---------|---------|
| **American (Direct)** | USD per foreign currency | $1.25/EUR | US financial press |
| **European (Indirect)** | Foreign currency per USD | ¥150/USD | Most professional trading |
| **Base/Quote** | Base currency is unit | EUR/USD 1.25 | Base is 1 unit |

**Key Relationships:**
```
American quote = 1 / European quote
S($/EUR) = 1 / S(EUR/$)
Example: $1.10/EUR = 1 / (€0.909/$)
```

### Bid-Ask Spreads

**Reading Quotes:**
```
EUR/USD: 1.0845 - 1.0850
         Bid      Ask
         (Bank buys EUR) (Bank sells EUR)
```

**Spread Calculation:**
```
Spread (pips) = Ask - Bid = 1.0850 - 1.0845 = 5 pips
Spread (%) = (Ask - Bid)/Ask × 100 = 0.046%
```

**Factors Affecting Spread:**
| Factor | Narrower Spread | Wider Spread |
|--------|-----------------|--------------|
| Liquidity | Major pairs (EUR/USD) | Exotic pairs |
| Volatility | Normal markets | Crisis periods |
| Transaction size | $1-10M | Very large/small |
| Time of day | London/NY overlap | Asian session |

### Key Formulas

| Formula | Description |
|---------|-------------|
| **S($/j) = 1/S(j/$)** | Reciprocal relationship |
| **S(j/k) = S($/k)/S($/j)** | Cross-rate (American terms) |
| **f = [(F-S)/S] × (360/days)** | Annualized forward premium/discount |
| **Bid(foreign) = 1/Ask(domestic)** | Bid-ask reciprocal |

### Forward Market Mechanics

**Forward Premium/Discount:**
```
f = [(F - S)/S] × (360/days) × 100

If f > 0: Forward premium (foreign currency more expensive forward)
If f < 0: Forward discount (foreign currency cheaper forward)
```

**Worked Example:**
```
Spot EUR/USD: 1.0850
90-day Forward: 1.0920
Premium = [(1.0920 - 1.0850)/1.0850] × (360/90) × 100
        = 0.0064 × 4 × 100 = 2.58% annualized
```

**Non-Deliverable Forwards (NDFs):**
- Used for currencies with capital controls (CNY, KRW, BRL, INR)
- Cash settlement in USD (no delivery of restricted currency)
- Reference rate set by central bank or fixing

### Cross-Rate and Triangular Arbitrage

**Cross-Rate Calculation:**
```
S(EUR/GBP) = S($/GBP) / S($/EUR)
           = S($/GBP) × S(EUR/$)
```

**Worked Example:**
**Given:** S($/GBP) = 1.2650, S($/EUR) = 1.0850
**Calculate:** S(EUR/GBP) = 1.2650/1.0850 = **1.1659**

**Triangular Arbitrage (if Bank C quotes EUR/GBP = 1.1750):**

| Step | Action | Amount |
|------|--------|--------|
| 1 | Start with USD | $1,000,000 |
| 2 | Buy GBP at 1.2650 | $1M ÷ 1.2650 = £790,514 |
| 3 | Sell GBP for EUR at 1.1750 | £790,514 × 1.1750 = €928,854 |
| 4 | Sell EUR for USD at 1.0850 | €928,854 × 1.0850 = $1,007,807 |
| **Result** | **Profit** | **$7,807 (0.78%)** |

**Why Arbitrage Exists:**
- Quote 1.1750 > Calculated 1.1659 → GBP is overvalued in EUR terms
- Buy GBP cheap ($/GBP), sell GBP expensive (EUR/GBP)

## Contemporary Updates

### Algorithmic and High-Frequency Trading
- **70%+ of orders** submitted by algorithms
- **Benefits**: Narrower spreads, faster price discovery
- **Risks**: Flash crashes (GBP Oct 2016: -6% in seconds; JPY Jan 2019: +4%)

### Retail FX and Fintech Disruption
- **Platforms**: eToro, Robinhood, Revolut
- **Tighter spreads**: 1-3 pips vs. 50+ historically
- **Wise/TransferWise**: Mid-market rates for consumers

### Currency ETFs

| ETF | Currency | Ticker | Notes |
|-----|----------|--------|-------|
| Invesco Euro Trust | EUR | FXE | ~$300M AUM |
| Invesco Yen Trust | JPY | FXY | ~$400M AUM |
| WisdomTree USD Bullish | USD Index | USDU | ~$200M AUM |

### Major Currency Dynamics 2020-2025

**USD/JPY: Extreme Carry Trade**
| Period | Level | Driver |
|--------|-------|--------|
| Jan 2022 | 115 | Pre-divergence |
| Oct 2022 | 151 | Fed hikes vs BOJ |
| Jul 2024 | **161** | Multi-decade high |
| Aug 2024 | 142 | BOJ rate hike shock |

**EUR/USD: Parity Break**
| Period | Level | Driver |
|--------|-------|--------|
| Sep 2022 | **0.96** | Below parity (energy crisis) |
| Jul 2023 | 1.12 | Recovery |
| Dec 2024 | 1.05 | US election, rates |

---

# Chapter 6: International Parity Relationships and FX Forecasting

## Learning Objectives

1. **Derive and apply Interest Rate Parity (IRP)** - Covered interest arbitrage
2. **Explain currency carry trade** - Why UIP often fails empirically
3. **Apply Purchasing Power Parity (PPP)** - Absolute and relative forms
4. **Understand Fisher Effects** - Relationship to other parities
5. **Compare forecasting approaches** - Efficient market, fundamental, technical

## Core Concepts

### Interest Rate Parity (IRP)

**The Fundamental Relationship:**
```
                    (1 + i_$)
Forward Rate = S × ──────────
                    (1 + i_f)

Or equivalently:
(1 + i_$) = (F/S) × (1 + i_f)
```

**IRP Approximation (for small rates):**
```
(F - S)/S ≈ i_$ - i_f

Forward Premium ≈ Interest Rate Differential
```

**Why IRP Must Hold (Covered Interest Arbitrage):**
```
If F > IRP-implied forward:
1. Borrow in domestic currency ($)
2. Convert to foreign currency at spot (S)
3. Invest in foreign money market at i_f
4. Sell proceeds forward at F
5. Repay domestic loan
6. → Risk-free profit!

Arbitrage forces F to IRP equilibrium
```

**Covered Interest Arbitrage Example (2024):**

| Given | Value |
|-------|-------|
| Spot S($/EUR) | 1.0850 |
| 6-month US SOFR | 5.35% (annual) → 2.675% semi-annual |
| 6-month Euribor | 3.80% (annual) → 1.90% semi-annual |

**IRP-implied forward:**
```
F = S × (1 + i_$)/(1 + i_f)
F = 1.0850 × (1.02675/1.019)
F = 1.0850 × 1.00761
F = 1.0932 $/EUR
```

**If actual forward = 1.0950 (higher than IRP):**
1. Borrow $1,000,000 at 5.35%
2. Convert to EUR: $1M ÷ 1.0850 = €921,659
3. Invest at Euribor: €921,659 × 1.019 = €939,331
4. Sell forward at 1.0950: €939,331 × 1.0950 = $1,028,568
5. Repay loan: $1,000,000 × 1.02675 = $1,026,750
6. **Profit: $1,818 risk-free**

### Uncovered Interest Parity (UIP) and Carry Trade

**UIP Theory:**
```
E(S_t+1) - S_t
─────────────── = i_$ - i_f
      S_t

Expected depreciation = Interest rate differential
```

**Why UIP Often Fails (Carry Trade Profits):**
- High-yield currencies don't depreciate as much as UIP predicts
- Carry trade exploits this "forward premium puzzle"

**Carry Trade Mechanics:**
```
1. Borrow in low-yield currency (funding)
2. Convert to high-yield currency (investment)
3. Invest in high-yield money market
4. DO NOT HEDGE (take FX risk)
5. Hope investment currency doesn't depreciate
```

**Popular Pairs (Historical):**
| Funding | Investment | Spread | Risk Level |
|---------|------------|--------|------------|
| JPY (0-0.25%) | AUD (4-5%) | 4-5% | High (JPY strength risk) |
| CHF (0-1%) | NZD (3-5%) | 3-4% | High (SNB intervention) |
| EUR (0-2%) | BRL (10-14%) | 8-12% | Very high (EM volatility) |

**Risk Profile:**
```
Returns: "Taking the stairs up" (steady carry income)
Losses: "Elevator down" (sudden funding currency spike)
```

### Purchasing Power Parity (PPP)

**Absolute PPP:**
```
S = P_domestic / P_foreign

Exchange rate equals ratio of price levels
```

**Relative PPP (more useful):**
```
%ΔS ≈ π_domestic - π_foreign

Exchange rate change ≈ Inflation differential
```

**PPP-Based Exchange Rate Forecasting:**
```
S_t = S_0 × [(1 + π_$)/(1 + π_f)]^t
```

**Real Exchange Rate:**
```
q = S × (P_f/P_$)

If q > 1: Domestic goods expensive → Currency overvalued
If q < 1: Domestic goods cheap → Currency undervalued

Or in change form:
Δq = (1 + π_$)/[(1 + %ΔS)(1 + π_f)] - 1
```

**Big Mac Index (January 2024):**
| Country | Big Mac Price | Implied PPP | Actual Rate | Over/Under |
|---------|---------------|-------------|-------------|------------|
| US | $5.69 | - | - | Base |
| Switzerland | CHF 6.90 | 1.21 | 0.88 | +38% overvalued |
| Japan | ¥450 | 79.09 | 149.5 | **-47% undervalued** |
| China | ¥24 | 4.22 | 7.14 | -41% undervalued |
| UK | £4.19 | 0.74 | 0.79 | -7% undervalued |

**Why PPP Deviates:**
1. Transportation costs
2. Trade barriers (tariffs, quotas)
3. Non-traded goods (housing, services)
4. Market imperfections
5. Short-run price stickiness

### Fisher Effects

| Effect | Formula | Description |
|--------|---------|-------------|
| **Fisher Effect** | i ≈ ρ + E(π) | Nominal = Real + Expected inflation |
| **International Fisher** | E(%ΔS) ≈ i_$ - i_f | Expected FX change = rate differential |
| **Fisher Open** | ρ_$ ≈ ρ_f | Real rates equalize globally |

**Parity Conditions Integration:**
```
                    IRP (holds well)
                         ↓
Forward Premium = Interest Differential
                         ↓
        ← PPP →    International Fisher    ← Fisher →
                         ↓
                Expected Depreciation

In equilibrium: Forward premium = Expected depreciation = Inflation differential
```

## Contemporary Updates

### Carry Trade Performance 2020-2025

| Period | Strategy | Return | Notes |
|--------|----------|--------|-------|
| 2020-21 | Long AUD/Short JPY | +15% | Low volatility |
| 2022 | Long MXN/Short USD | +12% | EM high rates |
| 2023 | Long BRL/Short CHF | +20% | Brazil 13.75% |
| Aug 2024 | JPY unwind | **-12%** | BOJ shock |

### PPP Deviations During COVID
- Supply chain disruptions created goods price divergences
- Shipping cost surges widened PPP bands
- European energy prices 5-10x higher than US (2022)
- EUR/USD fell to 0.96 despite PPP suggesting undervaluation

### Machine Learning in FX Forecasting
- LSTM Neural Networks: Modest improvement over random walk
- NLP/Sentiment Analysis: Short-term alpha potential
- **Practical Limitation**: Transaction costs erode marginal improvements
- **Key Finding**: Random walk benchmark remains hard to beat

### Interest Rate Divergence (2024)

| Central Bank | Rate (Dec 2024) | Change from Jan 2022 |
|--------------|-----------------|---------------------|
| Fed (US) | 4.50-4.75% | +450bp |
| ECB | 3.15% | +365bp |
| BOJ | 0.25% | +35bp |
| BOE | 4.75% | +450bp |

---

# Chapter 7: Futures and Options on Foreign Exchange

## Learning Objectives

1. **Distinguish forwards vs. futures** - Exchange vs. OTC, marking-to-market
2. **Understand currency futures specifications** - Contract sizes, margins
3. **Explain option terminology** - Calls, puts, strikes, moneyness
4. **Apply option pricing boundaries** - American vs. European
5. **Use binomial model** - Risk-neutral valuation
6. **Apply Black-Scholes-Merton** - European FX options

## Core Concepts

### Futures vs. Forwards

| Feature | Futures | Forward |
|---------|---------|---------|
| Venue | Exchange (CME) | OTC (banks) |
| Standardization | Yes | Customizable |
| Counterparty | Clearinghouse | Bank |
| Settlement | Daily mark-to-market | At maturity |
| Delivery | ~1% | ~90% |

### CME Currency Futures

| Currency | Contract Size | Tick Value |
|----------|--------------|------------|
| EUR | EUR 125,000 | $6.25 |
| GBP | GBP 62,500 | $6.25 |
| JPY | JPY 12,500,000 | $6.25 |
| CHF | CHF 125,000 | $12.50 |

### Option Fundamentals

**Terminology:**
| Term | Definition |
|------|------------|
| **Call** | Right to BUY the underlying currency |
| **Put** | Right to SELL the underlying currency |
| **Strike (E)** | Exercise price |
| **Premium** | Price paid for the option |
| **Expiration** | Date option expires |
| **American** | Exercise any time before expiration |
| **European** | Exercise only at expiration |

**Four Basic Positions:**
| Position | Rights | Max Loss | Max Gain | Break-Even |
|----------|--------|----------|----------|------------|
| Long Call | Buy underlying | Premium | Unlimited | E + Premium |
| Short Call | Obligation to sell | Unlimited | Premium | E + Premium |
| Long Put | Sell underlying | Premium | E - Premium | E - Premium |
| Short Put | Obligation to buy | E - Premium | Premium | E - Premium |

**Moneyness:**
| State | Call | Put |
|-------|------|-----|
| **In-the-Money** | S > E | S < E |
| **At-the-Money** | S ≈ E | S ≈ E |
| **Out-of-the-Money** | S < E | S > E |

### Option Pricing Bounds

**Lower Bounds:**
```
Call: C ≥ Max[0, S - E×e^(-rT)]
Put:  P ≥ Max[0, E×e^(-rT) - S]
```

**Put-Call Parity (European):**
```
C - P = S×e^(-r_f×T) - E×e^(-r_$×T)

Or rearranged:
C + E×e^(-r_$×T) = P + S×e^(-r_f×T)
```

**Option Value Decomposition:**
```
Option Price = Intrinsic Value + Time Value

Intrinsic Value (Call) = Max[0, S - E]
Intrinsic Value (Put) = Max[0, E - S]
Time Value = Option Price - Intrinsic Value
```

### Key Formulas

**Expiration Values:**
```
Call: C_T = Max[S_T - E, 0]
Put:  P_T = Max[E - S_T, 0]
```

**Binomial Option Pricing:**
```
One-Period Model:
                 S_u = S × u  →  C_u = Max[S_u - E, 0]
S_0 ─────
                 S_d = S × d  →  C_d = Max[S_d - E, 0]

Risk-Neutral Probability:
q = [(1 + i_$)/(1 + i_f) - d] / (u - d)

Option Value:
C_0 = [q × C_u + (1-q) × C_d] / (1 + i_$)
```

**Binomial Example:**
```
Given: S = $1.00/EUR, u = 1.10, d = 0.95, E = $1.00, i_$ = 5%, i_EUR = 3%

Step 1: Future spot prices
S_u = 1.00 × 1.10 = $1.10
S_d = 1.00 × 0.95 = $0.95

Step 2: Option payoffs
C_u = Max[1.10 - 1.00, 0] = $0.10
C_d = Max[0.95 - 1.00, 0] = $0.00

Step 3: Risk-neutral probability
q = [(1.05/1.03) - 0.95] / (1.10 - 0.95)
q = [1.0194 - 0.95] / 0.15 = 0.463

Step 4: Option value
C_0 = [0.463 × 0.10 + 0.537 × 0.00] / 1.05
C_0 = 0.0463 / 1.05 = $0.044
```

**Black-Scholes-Merton (European FX Options):**
```
Call: C = S×e^(-r_f×T)×N(d_1) - E×e^(-r_$×T)×N(d_2)
Put:  P = E×e^(-r_$×T)×N(-d_2) - S×e^(-r_f×T)×N(-d_1)

Where:
d_1 = [ln(S/E) + (r_$ - r_f + σ²/2)×T] / (σ√T)
d_2 = d_1 - σ√T
```

**Option Greeks (Sensitivities):**
| Greek | Measures | Sign (Long Call) |
|-------|----------|------------------|
| **Delta (Δ)** | ∂C/∂S | Positive |
| **Gamma (Γ)** | ∂²C/∂S² | Positive |
| **Theta (Θ)** | ∂C/∂t | Negative |
| **Vega (ν)** | ∂C/∂σ | Positive |
| **Rho (ρ)** | ∂C/∂r | Positive |

### Hedging with Options

**Protective Put (Importer):**
```
Scenario: US importer owes €1M in 90 days
Risk: EUR appreciates → Higher $ cost
Solution: Buy EUR call option (USD put)
Result: Cap maximum cost at Strike + Premium
```

**Covered Call (Exporter):**
```
Scenario: US exporter will receive €1M in 90 days
Risk: EUR depreciates → Lower $ revenue
Solution: Buy EUR put option
Result: Floor minimum revenue at Strike - Premium
```

## Contemporary Updates

### FX Derivatives Market Size

| Year | OTC Forwards | OTC Options | Exchange-Traded |
|------|-------------|-------------|-----------------|
| 2019 | $58.2T | $14.3T | $0.3T |
| 2022 | $72.8T | $17.5T | $0.4T |
| 2024E | $85T+ | $20T+ | $0.5T+ |

### Exotic Options in Corporate Hedging

| Type | Description | Use Case |
|------|-------------|----------|
| **Knock-Out** | Expires if barrier hit | Lower premium |
| **Knock-In** | Activates if barrier hit | Contingent protection |
| **Average Rate** | Payoff on average | Cash flow smoothing |
| **Range Forward** | Zero-cost collar | Upside participation |

### Currency Volatility (CVIX Equivalent)

| Period | Level | Interpretation |
|--------|-------|----------------|
| Jan 2020 | ~5 | Low pre-COVID |
| Mar 2020 | ~15 | COVID spike |
| 2021-22 | 6-8 | Normalized |
| Aug 2024 | ~12 | JPY carry unwind |

### Central Counterparty Clearing Post-2008

**Regulatory Framework:**
- Dodd-Frank (US, 2010), EMIR (EU, 2012)
- Interest rate swaps: Clearing mandatory
- FX forwards/swaps: Generally exempt

**Major CCPs:** LCH Clearnet, CME Clearing, ICE Clear

---

# Part 2 Case Studies

## Case Study 1: JPY Weakness and Carry Unwind (2022-2024)

**Background:** USD/JPY moved from 115 to 161 (40% yen depreciation)

**IRP Analysis:**
- 2024: US 5%, Japan 0.1% → Forward premium on JPY ~4.9%
- Carry traders earned ~5% annual plus potential capital gain

**August 2024 Shock:**
- BOJ raised rates to 0.25% (unexpected)
- USD/JPY crashed 161 → 142 (-12% in weeks)
- Estimated $4 trillion in carry trades unwound
- VIX spike from 12 to 65

**Lessons:** Carry trades profitable until sudden reversal; policy changes trigger violent unwinding

## Case Study 2: CHF "Francogeddon" (January 2015)

**Background:** SNB abandoned EUR/CHF 1.20 floor

**Impact:**
- EUR/CHF crashed 1.20 → 0.85 (-30% in minutes)
- Multiple retail FX brokers bankrupt
- $1B+ industry losses

**Lessons:** Central bank intervention has limits; pegged rates can break violently

---

# Part 2 Key Formulas Reference

| Topic | Formula |
|-------|---------|
| Reciprocal rate | S($/j) = 1/S(j/$) |
| Cross-rate | S(j/k) = S($/k)/S($/j) |
| Forward premium | f = [(F-S)/S] × (360/days) |
| IRP (exact) | F = S × (1 + i_$)/(1 + i_f) |
| IRP (approx) | (F-S)/S ≈ i_$ - i_f |
| Relative PPP | %ΔS ≈ π_$ - π_f |
| PPP forecast | S_t = S_0 × [(1+π_$)/(1+π_f)]^t |
| Real FX rate | q = S × (P_f/P_$) |
| Call expiration | C_T = Max[S_T - E, 0] |
| Put expiration | P_T = Max[E - S_T, 0] |
| Put-Call Parity | C - P = S×e^(-r_f×T) - E×e^(-r_$×T) |
| Risk-neutral prob | q = [(1+i_$)/(1+i_f) - d]/(u-d) |
| Option value | C_0 = [q×C_u + (1-q)×C_d]/(1+i_$) |

---

# Practice Problems

## Chapter 5: FX Market Mechanics

**Problem 1:** Given the following quotes:
- Bank A: EUR/USD 1.0845 - 1.0850
- Bank B: GBP/USD 1.2640 - 1.2650

a) What is the bid-ask spread in pips and percentage for EUR/USD?
b) Calculate the cross-rate EUR/GBP (bid and ask)
c) If Bank C quotes EUR/GBP at 0.8570 - 0.8590, is there an arbitrage opportunity?

**Solution:**
a) Spread = 1.0850 - 1.0845 = 5 pips; % = 5/10850 = 0.046%

b) Cross-rate calculation:
- EUR/GBP bid = EUR/USD bid ÷ GBP/USD ask = 1.0845 ÷ 1.2650 = 0.8573
- EUR/GBP ask = EUR/USD ask ÷ GBP/USD bid = 1.0850 ÷ 1.2640 = 0.8586
- EUR/GBP = 0.8573 - 0.8586

c) Bank C quotes 0.8570 - 0.8590, which overlaps with calculated 0.8573 - 0.8586. No arbitrage (spreads overlap).

## Chapter 6: Parity Conditions

**Problem 2:** Given:
- Spot USD/CHF: 0.8800
- 6-month US SOFR: 5.00% (annual)
- 6-month Swiss rate: 1.50% (annual)

a) Calculate the IRP-implied 6-month forward rate
b) Is CHF at a forward premium or discount? By how much annually?
c) If the actual forward is 0.8720, describe the arbitrage strategy

**Solution:**
a) F = S × (1 + i_CHF/2)/(1 + i_$/2) = 0.8800 × (1.0075/1.025) = 0.8800 × 0.9829 = 0.8650

b) Forward premium = [(0.8650 - 0.8800)/0.8800] × 2 × 100 = -3.41% annually
CHF is at a forward DISCOUNT (takes fewer CHF to buy $1 in forward)

c) If actual F = 0.8720 > IRP 0.8650:
- CHF is overpriced forward
- Borrow USD, convert to CHF at spot, invest CHF, sell CHF forward
- Lock in risk-free profit

## Chapter 7: Currency Options

**Problem 3:** A US company will receive €2,000,000 in 90 days. Current data:
- Spot EUR/USD: $1.0850
- 90-day forward: $1.0920
- EUR put option (E = $1.08): Premium = $0.02/EUR
- EUR call option (E = $1.08): Premium = $0.025/EUR

a) If unhedged, what is the range of possible USD receipts?
b) Calculate the guaranteed amount with a forward hedge
c) Calculate the floor (minimum) amount with a put option hedge

**Solution:**
a) Unhedged: Range is theoretically $0 to unlimited (depends on EUR/USD)

b) Forward hedge: €2,000,000 × $1.0920 = $2,184,000 (guaranteed)

c) Put option hedge:
- If EUR falls below $1.08: Exercise put, receive $1.08/EUR
- Premium cost: €2,000,000 × $0.02 = $40,000
- Floor = (€2,000,000 × $1.08) - $40,000 = $2,160,000 - $40,000 = $2,120,000

**Problem 4:** Using the binomial model, value a 1-period EUR call option:
- S = $1.10/EUR
- E = $1.10
- u = 1.09, d = 0.92
- i_$ = 4%, i_EUR = 2%

**Solution:**
```
Step 1: Future spot prices
S_u = 1.10 × 1.09 = $1.199
S_d = 1.10 × 0.92 = $1.012

Step 2: Option payoffs
C_u = Max[1.199 - 1.10, 0] = $0.099
C_d = Max[1.012 - 1.10, 0] = $0.00

Step 3: Risk-neutral probability
q = [(1.04/1.02) - 0.92] / (1.09 - 0.92)
q = [1.0196 - 0.92] / 0.17 = 0.586

Step 4: Option value
C_0 = [0.586 × 0.099 + 0.414 × 0.00] / 1.04
C_0 = 0.058 / 1.04 = $0.056 per EUR
```
