# Part 4: World Financial Markets and Institutions (Chapters 11-15)

## Executive Summary

Part 4 examines global financial infrastructure: **banking systems** (Chapter 11), **bond markets** (Chapter 12), **equity markets** (Chapter 13), **swap instruments** (Chapter 14), and **portfolio investment** (Chapter 15). A critical theme is the **LIBOR to SOFR transition** completed in September 2024.

---

# Chapter 11: International Banking and Money Market

## Learning Objectives

1. **Identify international banking services** - Trade financing, FX, Eurocurrency operations
2. **Distinguish banking office types** - Correspondent, representative, branch, subsidiary, IBF
3. **Understand Eurocurrency market mechanics** - Calculate rollover pricing
4. **Calculate FRA settlements** - Hedge interest rate risk
5. **Explain Basel capital standards** - Evolution from Basel I to III

## Core Concepts

### Types of Banking Offices

| Office Type | Can Accept Deposits | Subject to Fed | Separate Entity |
|-------------|--------------------|--------------------|-----------------|
| Correspondent Bank | N/A (relationship) | No | N/A |
| Representative Office | No | Yes | No |
| Foreign Branch | Yes | No | No |
| Subsidiary | Yes | No | Yes |
| Edge Act Bank | Yes (foreign only) | No | Yes |
| IBF | Yes (non-US only) | No | No |

### Eurocurrency Market

**Definition:** Time deposit in bank located outside currency's home country

**Cost Advantages:**
- NOT subject to reserve requirements (Reg D)
- NOT required to have FDIC insurance
- Lower operating overhead
- **Result:** Higher deposit rates AND lower lending rates

### Eurocurrency Market Mechanics

**Why Eurocurrency Markets Exist:**
| Advantage | Explanation |
|-----------|-------------|
| No reserve requirements | Not subject to Reg D (US) or equivalent |
| No deposit insurance | Lower costs (no FDIC premiums) |
| Lower overhead | London-based, efficient operations |
| **Result** | Higher deposit rates AND lower lending rates |

**SOFR-Based Eurocredit Pricing:**
```
Interest = Principal × (SOFR + Margin) × (days/360)
```

**Worked Example:**
```
Principal: $10,000,000
SOFR: 5.25%
Margin: 1.50%
Period: 90 days

Interest = $10,000,000 × (0.0525 + 0.0150) × (90/360)
Interest = $10,000,000 × 0.0675 × 0.25
Interest = $168,750
```

**Rollover Pricing (Multi-Period Loan):**
```
5-year, $100M SOFR + 2% loan, quarterly reset

Each quarter:
- Reference rate resets to current SOFR
- Margin (2%) remains fixed
- Interest calculated on actual/360 basis
```

### Forward Rate Agreements (FRAs)

**Purpose:** Lock in a future borrowing/lending rate without exchanging principal

**Settlement Formula:**
```
Settlement = [Notional × (Settlement Rate - Contract Rate) × days/360]
             ────────────────────────────────────────────────────────
                        [1 + (Settlement Rate × days/360)]

Or simplified:
Payment = [N × (SR - AR) × days/360] / [1 + (SR × days/360)]
```

**Naming Convention:**
```
"3 × 6" FRA = "3 against 6"
- Contract starts: 3 months from today
- Contract ends: 6 months from today
- Underlying period: 3 months (6 - 3)
```

**Worked Example: 3 × 6 FRA**
```
Notional: $10,000,000
Contract Rate (AR): 5.50%
Settlement Rate (SR): 6.00% (actual SOFR at settlement)
Days: 90

Settlement = [$10M × (0.06 - 0.055) × 90/360] / [1 + (0.06 × 90/360)]
           = [$10M × 0.005 × 0.25] / [1.015]
           = $12,500 / 1.015
           = $12,315 (paid to FRA buyer)
```

**FRA Positions:**
| Position | Pays/Receives | Used By |
|----------|---------------|---------|
| **Buy FRA (Long)** | Receives if SR > AR | Borrower hedging against rate rise |
| **Sell FRA (Short)** | Receives if SR < AR | Investor hedging against rate fall |

## CRITICAL UPDATE: LIBOR to SOFR Transition (Completed September 2024)

### Why LIBOR Was Problematic

1. **Manipulation Scandal (2012):** $6B+ penalties, 5 traders jailed
2. **Thin Underlying Market:** Estimated, not actual transactions
3. **Structural Issues:** $350 trillion tied to LIBOR; 1bp = $35B impact

### SOFR Mechanics

| Feature | LIBOR | SOFR |
|---------|-------|------|
| Underlying Market | Unsecured interbank | **Secured Treasury repo** |
| Daily Volume | Limited/declining | **$1+ trillion** |
| Rate Type | Term rates (1M, 3M, 6M) | Overnight (compound) |
| Credit Risk | Bank credit included | **Risk-free** |
| Basis | Expert judgment | **Actual transactions** |

### Regional Alternative Reference Rates

| Rate | Currency | Administrator | Market |
|------|----------|---------------|--------|
| **SOFR** | USD | NY Fed | Treasury repo ($1T+/day) |
| **SONIA** | GBP | Bank of England | Overnight unsecured sterling |
| **TONA** | JPY | Bank of Japan | Overnight call rate |
| **€STR** | EUR | ECB | Overnight unsecured euro |

### Impact on Pricing

**Updated Eurocredit Formula:**
```
Interest = Principal × (SOFR + Margin) × (days/360)
```

**Contract Transition:**
- Legacy contracts: SOFR + credit spread adjustment
- ISDA Protocol: Standardized transition terms
- Spread adjustment compensates for LIBOR's embedded credit risk

### Basel III Capital Requirements

| Component | Requirement |
|-----------|-------------|
| Tier I capital | 6% (up from 4%) |
| Capital conservation buffer | 2.5% |
| **Effective total** | **10.5%** |

---

# Chapter 12: International Bond Market

## Learning Objectives

1. **Distinguish bond types** - Domestic, foreign, Eurobonds
2. **Analyze instruments** - Fixed-rate, FRNs, dual-currency, equity-related
3. **Explain credit ratings** - Investment vs. speculative grade
4. **Understand market structure** - Primary syndicates, secondary clearing
5. **Apply bond indexes** - Performance measurement

## Core Concepts

### Market Segments

| Type | Definition | Example | Registration |
|------|------------|---------|--------------|
| **Domestic** | Domestic issuer, domestic currency, domestic market | IBM USD in US | Full SEC |
| **Foreign** | Foreign issuer in host country market | German in US (Yankee) | Full host |
| **Eurobond** | Outside currency's home country | Dutch USD in London | Generally exempt |

### Named Foreign Bonds
- **Yankee Bonds** (US)
- **Samurai Bonds** (Japan)
- **Bulldog Bonds** (UK)

### Bond Instruments

**Floating-Rate Notes:**
```
Coupon = Reference Rate + Spread
Example: 6-month SOFR + 50 bps
```

**Dual-Currency Bonds:**
- Issue/coupon currency: Currency A
- Principal repayment: Currency B
- Embeds long-term forward contract

## Contemporary Updates

### Green/ESG Bond Market

| Year | Annual Issuance | Outstanding |
|------|-----------------|-------------|
| 2015 | ~$40B | - |
| 2020 | ~$270B | - |
| 2023-24 | **$500B+** | ~$2 trillion |

**ESG Bond Categories:**
- Green bonds (environmental)
- Social bonds (social outcomes)
- Sustainability bonds (combination)
- Sustainability-linked (KPI-based coupon adjustments)

### Negative Yields Era and Reversal

**The Phenomenon (2014-2022):**
- Peak 2020: >$18 trillion negative-yielding debt
- German 10-year: -0.85% (August 2019)

**The Reversal (2022+):**
- Global inflation triggered rate hikes
- German Bunds returned positive (2022)
- Most negative-yielding debt eliminated

### Emerging Market Dollar Debt Concerns

- EM corporate dollar debt: ~$4 trillion
- Currency mismatch risk: Earn local, owe dollars
- Rising US rates increase refinancing costs
- Countries of concern: Argentina, Turkey, Egypt, Sri Lanka (default 2022)

### Chinese Bond Market Opening

- Second largest globally (~$20 trillion)
- Bond Connect (2017): Foreign investor access
- FTSE Russell and Bloomberg index inclusion
- Foreign holdings still limited (~3%)
- Challenges: Capital controls, credit opacity, property sector stress

---

# Chapter 13: International Equity Markets

## Learning Objectives

1. **Understand global market structure** - Capitalization, trading mechanisms
2. **Analyze cross-listing benefits/costs** - Bonding theory
3. **Distinguish ADR types** - Level I, II, III, Rule 144A
4. **Apply MSCI indexes** - Portfolio analysis
5. **Understand return factors** - Macro and FX effects

## Core Concepts

### ADR Types

| Feature | Level I | Level II | Level III | 144A |
|---------|---------|----------|-----------|------|
| Trading | OTC | NYSE/NASDAQ | NYSE/NASDAQ | Private |
| SEC Registration | F-6 only | F-6 | F-1 + F-6 | None |
| US GAAP Reconciliation | No | Partial | Full | No |
| Can Raise Capital | No | No | **Yes** | **Yes** |
| SOX Compliance | Exempt | Required | Required | Exempt |

### ADR Pricing

```
ADR Price ($) ≈ (Foreign Price × Spot Rate) / ADR Ratio
```

### Bonding Theory

> Cross-listing into developed markets with strict regulations restricts insiders from consuming private benefits, lowering cost of capital.

## Contemporary Updates

### Rise of Passive Investing

- 2010: ~20% of US equity in passive
- 2024: **~50%+** of US equity in passive
- International ETFs dominate: EFA, VEU, IEFA

### MSCI Index Changes

**China A-shares:**
- 2018: Initial 5% inclusion
- 2019: Increased to 20%
- Full inclusion would make China ~40% of EM

**Notable Changes:**
- Russia removed from all MSCI indexes (March 2022)
- Chinese companies facing exclusion due to US sanctions

### Chinese ADR De-listing Trends

**Regulatory Drivers:**
- Holding Foreign Companies Accountable Act (2020)
- PCAOB audit inspection requirements

**Company Responses:**
- Many pursuing Hong Kong dual listings
- Some going private
- Alibaba, JD.com, Baidu now trade in Hong Kong

### Direct Listing Alternatives

**Notable Examples:** Spotify (2018), Slack (2019), Coinbase (2021)

**Advantages:**
- No underwriting fees (5-7%)
- No lock-up period
- Market-determined price

**Disadvantages:**
- No new capital (traditionally)
- No stabilization
- More first-day volatility

---

# Chapter 14: Interest Rate and Currency Swaps

## Learning Objectives

1. **Define and distinguish** IR swaps vs. currency swaps
2. **Calculate QSD** - Swap feasibility
3. **Construct plain vanilla swaps** - Cash flow diagrams
4. **Price swaps after inception** - PV techniques
5. **Design currency swaps** - Comparative advantage exploitation

## Core Concepts

### Interest Rate Swaps: Structure

**Plain Vanilla Interest Rate Swap:**
```
Party A (Fixed-Rate Payer) ────── Fixed Rate ──────→ Party B
Party A ←────── SOFR (Floating) ────── Party B (Floating-Rate Payer)

NO principal exchange (notional only)
```

**Why Swaps Exist:**
1. Comparative advantage in different markets
2. Transform liability structure (fixed ↔ floating)
3. Asset-liability management
4. Speculation on rates

### Quality Spread Differential (QSD)

**Concept:** Different parties have different relative advantages in fixed vs. floating markets

**Formula:**
```
QSD = (Fixed Spread) - (Floating Spread)
QSD = (r_fixed_B - r_fixed_A) - (r_floating_B - r_floating_A)
```

**Worked Example:**
| Party | Fixed Rate | Floating Rate |
|-------|-----------|---------------|
| Bank A (AAA) | 8.00% | SOFR |
| Company B (BBB) | 9.50% | SOFR + 0.75% |
| **Spread** | 1.50% | 0.75% |

```
QSD = 1.50% - 0.75% = 0.75% (75 basis points)

This 75 bps can be shared between parties as savings
```

**Swap Construction:**
```
If A wants floating and B wants fixed:

1. A borrows fixed at 8.00% (its advantage)
2. B borrows floating at SOFR + 0.75%
3. They swap:
   - A pays B: SOFR
   - B pays A: 8.40%

Result for A (wants floating):
- Pays: 8.00% + SOFR - 8.40% = SOFR - 0.40%
- Savings: 0.40% vs. direct SOFR

Result for B (wants fixed):
- Pays: (SOFR + 0.75%) + 8.40% - SOFR = 9.15%
- Savings: 0.35% vs. direct 9.50%

Total savings: 0.40% + 0.35% = 0.75% = QSD ✓
```

### Swap Valuation After Inception

**At Inception:** Swap value = 0 (fair deal)

**After Inception:** Rates change → swap has value

```
Swap Value (to fixed-rate payer) = PV(Floating Leg) - PV(Fixed Leg)
```

**Worked Example:**
```
Original 3-year swap: Pay 5% fixed, receive SOFR
Notional: $10M, annual payments
2 years remaining

Current market: 2-year swap rate = 6%

Fixed leg PV = $500,000/1.06 + $500,000/1.06² = $916,393
Floating leg PV = Value of floating rate bond at par = $10,000,000

Swap Value = $10,000,000 - $10,916,393 = -$916,393

(Fixed payer has LOSS because they locked in 5% when rates are now 6%)
```

### Currency Swaps

**Key Differences from IR Swaps:**
| Feature | Interest Rate Swap | Currency Swap |
|---------|-------------------|---------------|
| Principal Exchange | NO | **YES (inception AND maturity)** |
| Currencies | Single | Two different |
| FX Risk | None | Present |
| Settlement | Net payments | Gross payments |

**Currency Swap Structure:**
```
At Inception:
US Firm ────── $10M ──────→ Euro Firm
US Firm ←────── €9.1M ────── Euro Firm (at spot €1 = $1.10)

During Life:
US Firm ────── $ Interest ──────→ Euro Firm
US Firm ←────── € Interest ────── Euro Firm

At Maturity:
US Firm ────── €9.1M ──────→ Euro Firm
US Firm ←────── $10M ────── Euro Firm
```

**Economic Equivalency via IRP:**
```
Currency swap can be replicated by:
1. Spot FX transaction
2. Series of forward contracts

Or equivalently:
F_t = S_0 × [(1 + r_$)/(1 + r_EUR)]^t
```

## Contemporary Updates

### Central Clearing Mandates (Post-Dodd-Frank)

**Regulatory Framework:**
- US: Dodd-Frank (2010), CFTC authority
- EU: EMIR (2012)
- Interest rate swaps: **Central clearing mandatory**
- Currency swaps: Generally not required

**Major CCPs:** LCH Clearnet, CME Clearing, ICE Clear

### SOFR-Based Swap Pricing

**Quotation Example:**
```
5-Year USD Swap: 4.25% - 4.30% vs. SOFR compounded in arrears
```

**Key Differences from LIBOR Swaps:**
- SOFR is overnight (must compound)
- No credit spread embedded
- Swap rates generally lower

### Cross-Currency Basis Swaps

**Definition:** Floating for floating, different currencies, principal exchanged

**Example:**
```
USD SOFR vs. EUR €STR - 20 bps
```
EUR counterparty receives €STR, pays SOFR + 20 bps

**Drivers:** Dollar funding pressures, hedging demand, balance sheet constraints

### CVA/DVA Considerations

- **CVA**: Adjustment for counterparty credit risk
- **DVA**: Adjustment for own credit risk
- Required under IFRS 13 / ASC 820
- Encourages central clearing (no CVA for cleared swaps)

---

# Chapter 15: International Portfolio Investment

## Learning Objectives

1. **Explain diversification benefits** - Lower cross-country correlations
2. **Construct Optimal International Portfolio** - Sharpe ratio maximization
3. **Analyze exchange rate effects** - Return variance decomposition
4. **Evaluate diversification vehicles** - Funds, ETFs, ADRs
5. **Explain home bias puzzle** - Causes and persistence

## Core Concepts

### Why International Diversification Works

**Solnik (1974):** International portfolio = 12% risk vs. domestic = 27%

**Correlation Data (1980-2018):**
| Pair | Correlation |
|------|-------------|
| US - Canada | 0.75 |
| US - UK | 0.69 |
| US - Japan | 0.42 |
| Germany - Netherlands | 0.82 |

### Exchange Rate Effects

**Dollar Return:**
```
R($) = R(local) + e + R(local) × e ≈ R(local) + e
```

**Variance Decomposition:**
```
Var(R$) = Var(R) + Var(e) + 2Cov(R,e) + ΔVar
```

**Key Finding:**
- Bonds: FX variance often dominates → **Hedging critical**
- Stocks: Local returns dominate → Hedging beneficial but less critical

### Home Bias Puzzle

| Country | World Weight | Domestic Allocation | Bias |
|---------|--------------|---------------------|------|
| US | 45% | 87% | +42% |
| Japan | 9% | 98.5% | +89% |
| Germany | 3.2% | 29% | +26% |

**Explanations:**
1. Familiarity bias (primary)
2. Information asymmetry (primary)
3. Transaction costs (secondary)
4. NOT inflation hedging

## Contemporary Updates

### Home Bias Persistence

**Despite globalization:**
- US investors: Still ~75-80% domestic (improved from 99% in 1990)
- Target-date funds include international
- Younger investors more globally oriented

### Currency-Hedged ETFs

**Products:** HEFA, HEDJ, DXJ, DBEF

**Mechanics:**
- Hold foreign equities
- Roll forward currency contracts monthly
- Eliminate/reduce currency impact

### Emerging Markets Post-COVID

**Current Considerations:**
- China weight in MSCI EM: ~25-30% (down from ~40%)
- India gaining: Now ~15%+
- EM-ex-China products emerging

### Correlation Breakdown During Crises

**Evidence:**
- 1987: Correlations spiked globally
- 2008: Average correlation reached 0.81
- March 2020: Near-perfect correlation in selloff

**Implication:** Diversification reduced precisely when needed most, but long-term investors still benefit

---

# Part 4 Key Formulas Reference

| Topic | Formula |
|-------|---------|
| FRA Settlement | [N × (SR-AR) × days/360]/[1+(SR × days/360)] |
| Eurocredit Interest | P × (SOFR + Margin) × days/360 |
| FRN Coupon | Reference Rate + Spread |
| ADR Price | (Foreign Price × Spot)/ADR Ratio |
| QSD | (Fixed Spread) - (Floating Spread) |
| Swap Value (to fixed payer) | PV(Floating Leg) - PV(Fixed Leg) |
| Dollar Return | R($) ≈ R(local) + e |
| Sharpe Ratio | (R_p - R_f)/σ_p |
| Portfolio Variance | σ²_p = Σw_i²σ_i² + ΣΣw_iw_jσ_iσ_jρ_ij |

---

# Practice Problems

## Chapter 11: International Banking

**Problem 1:** Calculate the interest on a $25 million Eurocredit for 180 days if SOFR = 5.00% and the margin is 1.25%.

**Solution:**
```
Interest = Principal × (SOFR + Margin) × (days/360)
Interest = $25,000,000 × (0.05 + 0.0125) × (180/360)
Interest = $25,000,000 × 0.0625 × 0.5
Interest = $781,250
```

**Problem 2:** A company enters a 3 × 6 FRA at a contract rate of 5.50%. At settlement, SOFR is 6.25%. Calculate the settlement payment on a $20 million notional.

**Solution:**
```
Settlement = [N × (SR - AR) × days/360] / [1 + (SR × days/360)]
           = [$20M × (0.0625 - 0.055) × 90/360] / [1 + (0.0625 × 90/360)]
           = [$20M × 0.0075 × 0.25] / [1 + 0.0156]
           = $37,500 / 1.0156
           = $36,924 (paid to FRA buyer)
```

## Chapter 13: International Equity Markets

**Problem 3:** A Japanese company has shares trading at ¥2,500 on the Tokyo Stock Exchange. The ADR ratio is 5:1 (5 ordinary shares per ADR). Current USD/JPY = 150.

a) Calculate the theoretical ADR price
b) If the ADR trades at $85, is there an arbitrage opportunity?

**Solution:**

a) Theoretical ADR price:
```
ADR Price = (Foreign Price × ADR Ratio) / Spot Rate
          = (¥2,500 × 5) / 150
          = ¥12,500 / 150
          = $83.33
```

b) Arbitrage analysis:
```
Actual ADR: $85.00
Theoretical: $83.33
ADR is overpriced by $1.67 (2%)

Arbitrage Strategy:
1. Short sell ADR at $85
2. Buy 5 Tokyo shares at ¥2,500 each = ¥12,500
3. Convert ¥12,500 at 150 = $83.33
4. Deliver shares to cover ADR short
5. Profit: $85 - $83.33 = $1.67 per ADR

(In practice, transaction costs may eliminate this profit)
```

## Chapter 14: Interest Rate and Currency Swaps

**Problem 4:** Given the following borrowing rates:

| Party | Fixed Rate | Floating Rate |
|-------|-----------|---------------|
| Company A (AA) | 6.00% | SOFR + 0.25% |
| Company B (BBB) | 7.50% | SOFR + 1.00% |

a) Calculate the QSD
b) Company A wants floating; Company B wants fixed. Design a swap where the swap bank takes 0.10% and the remaining gains are split equally.

**Solution:**

a) QSD calculation:
```
Fixed Spread = 7.50% - 6.00% = 1.50%
Floating Spread = (SOFR + 1.00%) - (SOFR + 0.25%) = 0.75%
QSD = 1.50% - 0.75% = 0.75%
```

b) Swap design:
```
Total QSD: 0.75%
Less swap bank: 0.10%
Remaining: 0.65%
Each party saves: 0.325%

Company A (wants floating):
- Borrows fixed at 6.00%
- Receives from B: 6.00%
- Pays B: SOFR
- Net: SOFR (saves 0.25% + 0.075% = 0.325% vs. SOFR + 0.25%)

Actually, let's recalculate:
A's effective rate = 6.00% - 6.00% + SOFR = SOFR
A's savings = (SOFR + 0.25%) - SOFR = 0.25%

Wait, we need to allocate 0.325% savings each...

Alternative design with swap bank:
- A borrows at 6.00% fixed
- B borrows at SOFR + 1.00%
- A pays B: SOFR
- B pays A: 6.325%
- Swap bank takes 0.10% from B

A's effective: 6.00% + SOFR - 6.325% = SOFR - 0.325%
A's savings: 0.575% vs. (SOFR + 0.25%)

B's effective: SOFR + 1.00% + 6.325% - SOFR + 0.10% = 7.425%
B's savings: 0.075% vs. 7.50%

Hmm, unequal. Let's redesign:

For EQUAL 0.325% savings:
- A wants: SOFR - 0.075% (saving 0.325% vs. SOFR + 0.25%)
- B wants: 7.175% (saving 0.325% vs. 7.50%)

Swap flows:
- A pays: SOFR
- A receives: 6.075%
- Net for A: 6.00% + SOFR - 6.075% = SOFR - 0.075% ✓

- B pays: 6.175% (to A) + 0.10% (to bank) = 6.275%
- B receives: SOFR
- Net for B: SOFR + 1.00% + 6.175% - SOFR = 7.175% ✓

Swap bank receives: 6.175% - 6.075% = 0.10% ✓
```

## Chapter 15: International Portfolio Investment

**Problem 5:** A US investor holds a portfolio of Japanese stocks. Over the year:
- Japanese stock return (in yen): +12%
- Yen depreciation vs. USD: -8%

Calculate the dollar return to the US investor.

**Solution:**
```
Dollar Return = (1 + R_local) × (1 + e) - 1
             = (1 + 0.12) × (1 - 0.08) - 1
             = 1.12 × 0.92 - 1
             = 1.0304 - 1
             = 3.04%

Or using approximation:
R($) ≈ R(local) + e = 12% + (-8%) = 4%

(Approximation close but not exact due to cross-product term)

The exact calculation shows the investor earned only 3.04% in dollar terms
despite a 12% local return, due to the 8% yen depreciation.
```
