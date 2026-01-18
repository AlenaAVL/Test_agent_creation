# FNCE210 Week 9: International Banking and Money Market
## Consolidated Update Package (FINAL)

---

## Document Purpose

This consolidated document provides all updated content for Week 9 of FNCE210, covering international banking services, the Eurocurrency market, reference rates, and capital adequacy standards. **CRITICAL**: This week requires major updates due to the LIBOR to SOFR transition (LIBOR ceased September 2024).

---

## Executive Summary

### Key Updates Made

| Category | Old Content | New Content (2025) |
|----------|------------|-------------------|
| **Reference rate** | LIBOR throughout | SOFR (LIBOR ended Sept 2024) |
| **Eurocredit pricing** | LIBOR + margin | SOFR + credit spread + margin |
| **Interest rate futures** | Eurodollar futures (LIBOR) | SOFR futures |
| **Largest banks data** | 2018 rankings | 2024-2025 rankings |
| **Capital standards** | Basel III | Basel IV/3.1 implementation |
| **BIS data** | $23 trillion (2018) | $32.6 trillion (2024) |

### Files in This Package

1. **00-week9-deck-updates.md** - Slide-by-slide update instructions
2. **01-case-libor-sofr-transition.md** - LIBOR to SOFR transition case
3. **02-case-basel-iv-global-banking-2025.md** - Basel IV and global banking case
4. **03-sources-verification.md** - Academic citation verification
5. **04-FINAL-week9-consolidated.md** - This consolidated document

---

## Part 1: International Banking Services

### Core Services Provided

1. **Trade Financing**: Letters of credit, banker's acceptances, forfaiting
2. **Foreign Exchange Services**: Spot and forward transactions
3. **Hedging Instruments**: Derivatives for risk management
4. **Eurocurrency Operations**: Cross-border deposits and loans
5. **Investment Banking**: Underwriting, M&A advisory

### Types of International Banking Offices

| Type | Description | Regulatory Status |
|------|-------------|-------------------|
| **Correspondent** | Interbank relationships | Home country only |
| **Representative** | Business development | No banking activities |
| **Branch** | Full banking services | Foreign subsidiary of parent |
| **Subsidiary** | Separately incorporated | Local regulation |
| **Edge Act** | International banking only | US-specific |
| **Offshore** | Shell operations | Tax haven locations |
| **IBF** | Domestic location, exempt operations | US-specific |

---

## Part 2: Capital Adequacy Standards

### Basel Framework Evolution

| Framework | Year | Key Features |
|-----------|------|--------------|
| **Basel I** | 1988 | 8% capital ratio; risk-weighted assets |
| **Basel II** | 2004 | Three pillars; IRB approaches |
| **Basel III** | 2010 | Higher quality capital; liquidity ratios |
| **Basel IV/3.1** | 2017-2025 | Output floors; revised approaches |

### Basel III Requirements

```
Minimum Capital Requirements:
- Common Equity Tier 1 (CET1): 4.5%
- Tier 1 Capital: 6.0%
- Total Capital: 8.0%

Buffers:
- Capital Conservation Buffer: 2.5%
- G-SIB Surcharge: 1-3.5% (varies)

Effective Minimums with Buffer:
- Tier 1: 8.5%
- Total Capital: 10.5%
```

### Basel IV/3.1 Implementation (2025)

| Jurisdiction | Status | Effective Date |
|--------------|--------|----------------|
| **European Union** | Implemented (partial) | January 1, 2025 |
| **United Kingdom** | Delayed | January 1, 2027 |
| **United States** | In review | TBD |
| **Canada** | In progress | On track |

**Key Change - Output Floor**:
```
RWA (floored) = Max(RWA_internal, 72.5% × RWA_standardized)
Phase-in: 50% (2023) → 72.5% (2028)
```

---

## Part 3: Eurocurrency Market

### Definition

**Eurocurrency**: A time deposit of money in an international bank located in a country DIFFERENT from the country that issued the currency.

**Examples**:
- Eurodollars: USD deposits outside USA
- Eurosterling: GBP deposits outside UK
- Euroyen: JPY deposits outside Japan

### Why Eurocurrency Markets Exist

```
Cost Advantages:
- No reserve requirements (vs. Regulation D in US)
- No deposit insurance premiums (vs. FDIC)
- Lower operating costs

Result:
- Higher rates on deposits
- Lower rates on loans
- Narrower spreads
```

### Market Size (2024)

| Metric | Value |
|--------|-------|
| Cross-border bank credit | $32.6 trillion |
| Cross-border bank claims | $40.1 trillion |
| USD to non-US non-banks | $13.2 trillion |
| Q1 2025 record | $34.7 trillion |

**Source**: Bank for International Settlements

---

## Part 4: LIBOR to SOFR Transition (CRITICAL UPDATE)

### LIBOR Historical Background

**LIBOR** (London Interbank Offered Rate) was the benchmark rate for $400+ trillion in financial instruments.

**Problems**:
- Based on survey estimates, not transactions
- Sparse actual interbank lending
- Manipulation scandals ($6+ billion in fines)
- Vulnerable to abuse

### LIBOR Cessation Timeline

| Date | Event |
|------|-------|
| **2017** | ARRC selects SOFR as replacement |
| **2018** | NY Fed begins publishing SOFR |
| **June 30, 2023** | USD LIBOR bank panel ceases |
| **September 30, 2024** | All synthetic LIBOR ends |

**Status (2025)**: LIBOR is FULLY DISCONTINUED

### SOFR Definition

**SOFR** (Secured Overnight Financing Rate):
- Published by Federal Reserve Bank of New York
- Based on Treasury repurchase (repo) market
- ~$900 billion daily transaction volume
- Volume-weighted median calculation
- Published at 8:00 AM ET (next business day)

### SOFR vs. LIBOR Comparison

| Feature | LIBOR | SOFR |
|---------|-------|------|
| Basis | Survey estimates | Actual transactions |
| Daily volume | Sparse | ~$900 billion |
| Collateral | Unsecured | Secured (Treasuries) |
| Rate type | Term rates | Overnight |
| Credit risk | Includes bank risk | Near risk-free |

### Other Active Reference Rates (2025)

| Rate | Currency | Administrator |
|------|----------|---------------|
| **SOFR** | USD | NY Fed |
| **SONIA** | GBP | Bank of England |
| **EURIBOR** | EUR | EMMI (reformed) |
| **TONAR/TONA** | JPY | BOJ |
| **SARON** | CHF | SIX |

---

## Part 5: Eurocredit Pricing (UPDATED)

### Old Formula (Pre-2024)

```
Lending Rate = LIBOR + Lending Margin
```

### New Formula (2025)

```
Lending Rate = SOFR + Credit Spread Adjustment + Lending Margin

Where:
- SOFR = Term SOFR or compounded SOFR
- Credit Spread Adjustment = ISDA-defined spread
- Lending Margin = Creditworthiness premium
```

### Credit Spread Adjustments (ISDA)

| Tenor | Spread (basis points) |
|-------|----------------------|
| 1-month | 11.448 |
| 3-month | 26.161 |
| 6-month | 42.826 |
| 12-month | 71.513 |

### Example Calculation

```
3-month Eurocredit Pricing:
- Term SOFR (3-month): 4.50%
- Credit spread adjustment: 0.26%
- Lending margin (investment grade): 0.75%
- Total Rate: 5.51%
```

### Lending Margin Ranges

| Borrower Quality | Margin Range |
|------------------|--------------|
| High Quality | 0.25% - 0.50% |
| Investment Grade | 0.50% - 1.50% |
| Lower Quality | 1.50% - 3.00% |

---

## Part 6: Forward Rate Agreements

### Definition

**FRA**: Interbank contract to hedge interest rate risk from maturity mismatches in deposits and credits.

### Settlement Formula

```
Payment = |Notional × (SR - AR) × (days/360)| / [1 + (SR × days/360)]

Where:
- SR = Settlement Rate (now SOFR-based)
- AR = Agreement Rate
- days = Days in FRA period
```

### Naming Convention

"X against Y" FRA:
- Begins X months from today
- Ends Y months from today
- Period = (Y - X) months

Example: "Three against nine" = 6-month rate starting in 3 months

### Example Calculation

```
Given:
- Notional: $5,000,000
- AR: 4.50%
- SR: 5.00%
- Days: 182

Payment = |$5M × (0.05 - 0.045) × (182/360)| / [1 + (0.05 × 182/360)]
        = |$5M × 0.005 × 0.5056| / [1.0253]
        = $12,638.89 / 1.0253
        = $12,327.06

Result: Buyer receives $12,327.06 (SR > AR)
```

---

## Part 7: Interest Rate Futures (UPDATED)

### SOFR Futures (Replacing Eurodollar Futures)

**CME 3-Month SOFR Futures Specifications**:

| Specification | Detail |
|---------------|--------|
| Contract Size | $1,000,000 notional |
| Price Quote | 100 - implied SOFR rate |
| Tick Size | 0.0025 = $6.25 (near months) |
| Settlement | Cash settled |
| Trading Cycle | March, June, September, December |

### Price-Rate Relationship

```
Price = 100 - SOFR Rate

Examples:
If SOFR = 4.50%, Price = 95.50
If SOFR = 5.00%, Price = 95.00

When rates FALL, futures prices RISE
When rates RISE, futures prices FALL
```

### Hedging Strategy

| Concern | Position | Rationale |
|---------|----------|-----------|
| Rates will FALL | BUY futures | Price rises when rates fall |
| Rates will RISE | SELL futures | Price falls when rates rise |

### Example: Hedging Investment Return

```
Scenario:
- Treasurer expects $20M in 3 months
- Will invest for 90 days
- Wants to lock in current implied rate of 4.50%

Hedge:
- BUY 20 SOFR futures contracts
- Locked-in return: $20M × 4.50% × (90/360) = $225,000

If rates fall to 4.00%:
- Actual interest: $200,000
- Futures profit: $25,000
- Total: $225,000 (rate locked in)
```

---

## Part 8: World's Largest Banks (2024-2025)

### Top 10 by Assets

| Rank | Bank | Country | Assets ($T) |
|------|------|---------|-------------|
| 1 | Industrial & Commercial Bank of China | China | $6.30 |
| 2 | Agricultural Bank of China | China | $5.76 |
| 3 | China Construction Bank | China | $5.53 |
| 4 | Bank of China | China | $4.83 |
| 5 | JPMorgan Chase | USA | $4.00+ |
| 6 | Bank of America | USA | $3.26 |
| 7 | HSBC Holdings | UK | $2.92 |
| 8 | Mitsubishi UFJ Financial | Japan | $2.89 |
| 9 | BNP Paribas | France | $2.87 |
| 10 | Credit Agricole | France | $2.44 |

**Source**: S&P Global Market Intelligence, April 2025

### Key Observations

- Chinese banks hold top 4 positions
- JPMorgan Chase largest non-Chinese bank
- HSBC largest European bank
- Top 100 banks: $95.5 trillion in combined assets

---

## Part 9: Historical Context

### International Debt Crisis (1980s)

```
Timeline:
- August 1982: Mexico requests debt forgiveness
- Peak exposure: $1.2 trillion in LDC debt
- Spring 1989: Brady bonds introduced
- Result: Over $100 billion converted to Brady bonds
```

### Global Financial Crisis (2007-2009)

```
Timeline:
- Summer 2007: Credit crunch begins
- December 2007: US recession officially starts
- October 2008: TED spread hits record 543 bp
- June 2009: US recession trough

Key Factors:
1. Banking deregulation (Glass-Steagall repeal)
2. Global savings glut
3. Low interest rate environment
4. Subprime mortgage crisis

Aftermath:
- Basel III reforms
- Dodd-Frank Act
- LIBOR reform (leading to SOFR transition)
```

---

## Part 10: Key Formulas Summary

### Eurocredit Pricing (2025)
```
Rate = SOFR + Credit Spread + Lending Margin
```

### FRA Settlement
```
Payment = |N × (SR - AR) × (days/360)| / [1 + (SR × days/360)]
```

### SOFR Futures Price
```
Price = 100 - Implied SOFR Rate
```

### Tier 1 Capital Ratio
```
Tier 1 Ratio = Tier 1 Capital / Risk-Weighted Assets
Minimum: 6% + 2.5% buffer = 8.5%
```

### Risk-Weighted Assets
```
RWA = Exposure × Risk Weight
```

### Output Floor (Basel IV)
```
RWA (floored) = Max(RWA_internal, 0.725 × RWA_standardized)
```

---

## Part 11: Practice Problems

### Problem 1: SOFR-Based Eurocredit Pricing

**Given:**
- 6-month Term SOFR: 4.75%
- ISDA credit spread adjustment (6-month): 42.826 bp
- Lending margin: 1.00%
- Loan amount: $10,000,000
- Rollover period: 6 months

**Questions:**
a) Calculate the all-in lending rate
b) Calculate interest for the 6-month period
c) How does this compare to the old LIBOR-based pricing?

**Solution:**
```
a) All-in rate = 4.75% + 0.43% + 1.00% = 6.18%

b) Interest = $10M × 6.18% × (180/360)
            = $10M × 0.0618 × 0.5
            = $309,000

c) Old LIBOR pricing would have been:
   LIBOR + 1.00% margin
   The credit spread adjustment (~43 bp) approximates
   the difference between unsecured LIBOR and secured SOFR
```

### Problem 2: SOFR Futures Hedge

**Given:**
- Company will receive $50 million in 3 months
- Will invest for 90 days
- Current 3-month SOFR futures price: 95.25
- Futures settle at SOFR = 5.00%

**Questions:**
a) What position should the company take?
b) How many contracts?
c) Calculate the hedge outcome

**Solution:**
```
a) BUY futures (to hedge against falling rates)

b) Contracts = $50M / $1M = 50 contracts

c) Initial implied rate = 100 - 95.25 = 4.75%
   Final rate = 5.00%
   Final price = 95.00

   Futures loss = (95.00 - 95.25) × 100 bp × $25 × 50
                = -0.25 × 100 × $25 × 50
                = -$31,250

   But actual interest earned higher:
   At 4.75%: $50M × 4.75% × 0.25 = $593,750
   At 5.00%: $50M × 5.00% × 0.25 = $625,000
   Gain from higher rate = $31,250

   Net result: Rate effectively locked at 4.75%
```

### Problem 3: Capital Adequacy with Output Floor

**Given:**
- Bank loan portfolio: $500 million
- Internal model RWA: $150 million
- Standardized approach RWA: $250 million
- Output floor: 72.5%

**Questions:**
a) Calculate the RWA with output floor
b) Calculate required Tier 1 capital (with buffer)
c) Impact of output floor on capital requirement

**Solution:**
```
a) Floor calculation:
   Floor = 72.5% × $250M = $181.25M
   RWA = Max($150M, $181.25M) = $181.25M

b) Tier 1 capital = RWA × 8.5%
                  = $181.25M × 8.5%
                  = $15.41M

c) Without floor: $150M × 8.5% = $12.75M
   With floor: $181.25M × 8.5% = $15.41M
   Impact: +$2.66M (+21% increase)
```

---

## Part 12: Discussion Questions

1. **LIBOR Transition Legacy**: Why did it take several years to transition from LIBOR to SOFR? What lessons does this provide for other benchmark transitions?

2. **Secured vs. Unsecured Rates**: SOFR is a secured rate while LIBOR was unsecured. What are the implications for pricing credit risk in the Eurocredit market?

3. **Basel IV Divergence**: Different jurisdictions are implementing Basel IV at different times. What are the implications for international banking competition?

4. **Chinese Bank Dominance**: The top 4 banks globally are all Chinese. What factors explain this? What are the implications for international banking?

5. **Output Floor Debate**: The output floor limits benefits from internal models. Is this appropriate given banks' investments in sophisticated risk modeling?

---

## Key Terms

| Term | Definition |
|------|------------|
| **SOFR** | Secured Overnight Financing Rate; primary USD reference |
| **Term SOFR** | Forward-looking term rates from SOFR futures (CME) |
| **Eurocurrency** | Currency deposited outside its country of origin |
| **Eurocredit** | Loan denominated in Eurocurrency |
| **FRA** | Forward Rate Agreement; interest rate hedge |
| **Basel IV/3.1** | Latest capital adequacy framework |
| **Output Floor** | Minimum RWA (72.5% of standardized) |
| **CET1** | Common Equity Tier 1 capital |
| **FRTB** | Fundamental Review of Trading Book |

---

## Quick Reference Card

### Current Framework (2025)
```
Reference Rate: SOFR (LIBOR ended September 2024)
Capital Standards: Basel IV/3.1 implementing
Tier 1 Minimum: 6% + 2.5% buffer = 8.5%
```

### Eurocredit Pricing
```
Rate = Term SOFR + Credit Spread Adj + Lending Margin
3-month spread adjustment: 26.161 bp
```

### SOFR Futures
```
Price = 100 - SOFR Rate
Buy to hedge falling rates
Sell to hedge rising rates
```

### Largest Banks (2024-2025)
```
#1 ICBC (China): $6.30T
#2 Agricultural Bank of China: $5.76T
#3 China Construction Bank: $5.53T
#4 Bank of China: $4.83T
#5 JPMorgan Chase (USA): $4.00T+
```

---

## Document Metadata

**Package Contents:**
- 00-week9-deck-updates.md (Slide instructions)
- 01-case-libor-sofr-transition.md (Case study)
- 02-case-basel-iv-global-banking-2025.md (Case study)
- 03-sources-verification.md (Citations)
- 04-FINAL-week9-consolidated.md (This document)

**Academic Verification:**
- All formulas verified against Eun & Resnick, 9th Edition
- SOFR data from Federal Reserve Bank of New York
- Basel requirements from Basel Committee/BIS
- Bank rankings from S&P Global Market Intelligence
- Cross-referenced across multiple sources

**Document Version:** 1.0
**Created:** January 2026
**Prepared for:** FNCE210 Week 9 Final Package
