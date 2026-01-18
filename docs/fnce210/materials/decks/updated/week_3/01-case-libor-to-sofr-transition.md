# The LIBOR to SOFR Transition
## FNCE210 Week 3 Supplementary Material

---

## Overview

The London Interbank Offered Rate (LIBOR) was once the world's most important benchmark interest rate, underpinning approximately $400 trillion in financial contracts. On September 30, 2024, the final USD LIBOR settings were published, marking the end of a benchmark that had been central to global finance for nearly 50 years. This case study examines why LIBOR failed, how SOFR emerged as its replacement, and the implications for international finance.

---

## Part 1: The Rise and Fall of LIBOR

### What Was LIBOR?

**Definition:** LIBOR (London Interbank Offered Rate) was the average interest rate at which major global banks indicated they could borrow from one another in the interbank market.

**Characteristics:**
| Feature | LIBOR Mechanism |
|---------|-----------------|
| **Basis** | Bank submissions (estimates) |
| **Calculation** | Mean of submissions after trimming outliers |
| **Currencies** | USD, EUR, GBP, JPY, CHF |
| **Tenors** | Overnight to 12 months (7 tenors) |
| **Administrator** | ICE Benchmark Administration |
| **Total Settings** | 35 (5 currencies × 7 tenors) |

**Scope of Use:**
- Corporate loans and syndicated facilities
- Floating-rate bonds and notes
- Interest rate swaps and derivatives
- Mortgages (especially UK, some US ARMs)
- Student loans
- Credit cards

### The Scandal: LIBOR Manipulation

**Discovery (2008-2012):**
During and after the 2008 financial crisis, evidence emerged that banks had been manipulating their LIBOR submissions for two purposes:

1. **Profit Manipulation:** Traders at banks colluded to influence LIBOR in directions favorable to their trading positions.

2. **Reputation Management:** During the crisis, banks submitted artificially low rates to appear more creditworthy than they were.

**Key Evidence:**
- Trader communications: "Dude. I owe you big time!... I'm opening a bottle of Bollinger."
- Systematic underreporting during 2007-2008 crisis
- Coordination across multiple banks

**Regulatory Response:**

| Institution | Fine | Year |
|-------------|------|------|
| Barclays | $450M | 2012 |
| UBS | $1.5B | 2012 |
| Royal Bank of Scotland | $612M | 2013 |
| Deutsche Bank | $2.5B | 2015 |
| **Total Industry Fines** | **~$9B** | 2012-2016 |

**Criminal Prosecutions:**
- Tom Hayes (UBS/Citigroup trader): 14 years (later reduced)
- Multiple traders convicted in UK and US

### Why LIBOR Was Inherently Flawed

| Flaw | Description |
|------|-------------|
| **Expert Judgment** | Based on banks' estimates, not actual transactions |
| **Low Volume** | Underlying interbank lending declined post-2008 |
| **Conflicts of Interest** | Submitting banks also traded LIBOR-linked products |
| **Opacity** | Process not transparent or auditable |
| **Concentration** | Only 16-20 panel banks globally |

**Post-Crisis Reality:**
By 2016, the daily transaction volume underlying USD LIBOR was estimated at less than $1 billion, supporting a benchmark referenced in $400 trillion of contracts.

---

## Part 2: The Transition to SOFR

### What is SOFR?

**Definition:** The Secured Overnight Financing Rate (SOFR) is a broad measure of the cost of borrowing cash overnight collateralized by U.S. Treasury securities.

**Characteristics:**

| Feature | SOFR Mechanism |
|---------|----------------|
| **Basis** | Actual repo transactions |
| **Daily Volume** | ~$1 trillion |
| **Calculation** | Volume-weighted median of transactions |
| **Administrator** | Federal Reserve Bank of New York |
| **Security** | Collateralized by US Treasuries |
| **Tenor** | Overnight only (term rates derived) |
| **Publication** | Daily at 8:00 AM ET |

### LIBOR vs SOFR: Key Differences

| Dimension | LIBOR | SOFR |
|-----------|-------|------|
| **Nature** | Unsecured bank borrowing | Secured repo rate |
| **Transaction Base** | <$1B daily | ~$1T daily |
| **Credit Risk** | Includes bank credit premium | "Risk-free" rate |
| **Forward Looking** | Yes (term rates inherent) | Backward-looking (compounded in arrears) |
| **Manipulation Risk** | High (judgment-based) | Low (transaction-based) |
| **Volatility** | Lower | Higher (quarter-end spikes) |
| **Spread Over Treasury** | Higher (includes credit) | Lower (secured) |

### The Spread Adjustment

Since LIBOR included a bank credit premium and SOFR does not, contracts transitioning from LIBOR to SOFR required a "spread adjustment" to maintain economic equivalence.

**ISDA Fallback Spreads (Fixed):**

| Tenor | Spread Adjustment |
|-------|-------------------|
| 1-month | 11.448 bps |
| 3-month | 26.161 bps |
| 6-month | 42.826 bps |
| 12-month | 71.513 bps |

**Practical Impact:**
```
Old contract: LIBOR + 150 bps
New contract: SOFR + 26.161 bps + 150 bps = SOFR + 176.161 bps (for 3M)
```

---

## Part 3: Transition Timeline

### Key Milestones

| Date | Event |
|------|-------|
| **2017** | UK FCA announces LIBOR will not be sustained after 2021 |
| **2018** | NY Fed begins publishing SOFR |
| **2020** | ARRC recommends SOFR as preferred USD alternative |
| **June 30, 2023** | Most LIBOR settings cease |
| **Sept 30, 2024** | Final synthetic USD LIBOR settings end |

### Transition Architecture

**U.S. Approach (ARRC - Alternative Reference Rates Committee):**
1. New contracts: Use SOFR from start
2. Legacy contracts: Automatic fallback to SOFR + spread
3. Legislative support: NY State law (March 2022) for tough legacy contracts

**Tough Legacy Contracts:**
Some contracts had no fallback provisions or required unanimous consent to modify. Regulators intervened with legislative solutions in US, UK, and EU.

---

## Part 4: Global Benchmark Landscape

### Post-LIBOR Reference Rates

| Currency | New Benchmark | Administrator | Type |
|----------|---------------|---------------|------|
| USD | SOFR | NY Fed | Secured overnight |
| EUR | €STR | ECB | Unsecured overnight |
| GBP | SONIA | Bank of England | Unsecured overnight |
| CHF | SARON | SIX Swiss Exchange | Secured overnight |
| JPY | TONAR/TORF | BOJ | Unsecured overnight |

### Implications for FX Derivatives

**Forward Rate Calculations:**
The shift affects FX forward pricing when different benchmark rates are used:

**Old approach (LIBOR-based):**
```
F/S = (1 + LIBOR_$)/(1 + LIBOR_foreign)
```

**New approach (RFR-based):**
```
F/S = (1 + SOFR_compound)/(1 + Foreign_RFR_compound)
```

**Complications:**
- Compounded rates are backward-looking
- Different day count conventions
- Term SOFR vs compounded SOFR distinction

---

## Part 5: Lessons for International Finance

### 1. Benchmark Governance Matters

**Before LIBOR Scandal:**
- Minimal regulatory oversight
- Self-regulation by banks
- No transaction requirement

**After Transition:**
- Central bank administration
- Transaction-based calculation
- Regular audits and oversight
- IOSCO Principles for Financial Benchmarks

### 2. Market Structure Evolution

**Interbank Lending Decline:**
The market LIBOR was supposed to measure largely disappeared after 2008:
- Banks became risk-averse to unsecured lending
- Central bank facilities provided alternative liquidity
- Regulatory requirements (LCR) favored secured funding

**Lesson:** Benchmarks must reflect actual market activity.

### 3. Transition Risk is Real

**Estimated Impact:**
- $400 trillion in LIBOR-linked contracts required modification
- Legal disputes over fallback language
- Operational costs for system updates
- Basis risk during transition

**Lesson:** Financial infrastructure changes have massive coordination costs.

### 4. Credit Sensitivity Debate

**Ongoing Discussion:**
Some argue SOFR's risk-free nature is problematic:
- Bank funding costs include credit risk
- SOFR doesn't compensate for lending risk
- "Credit-sensitive" alternatives proposed (Ameribor, BSBY)

**Regulatory Response:**
Regulators have discouraged credit-sensitive alternatives due to LIBOR-like vulnerabilities.

---

## Part 6: Current State (2025)

### SOFR Adoption Metrics

| Market | SOFR Usage |
|--------|------------|
| Floating-rate notes | ~100% of new issuance |
| Syndicated loans | ~95% of new facilities |
| Interest rate swaps | SOFR dominant |
| Futures/options | CME SOFR futures highly liquid |

### Term SOFR

**CME Term SOFR:**
- 1-month, 3-month, 6-month, 12-month rates
- Derived from SOFR futures
- Published daily
- Provides forward-looking rate like LIBOR

**Usage:**
- Business loans (cash market)
- Trade finance
- Some derivatives (with limitations)

### Remaining Challenges

1. **Liquidity Development:**
   - SOFR derivatives market still maturing
   - Some tenor points less liquid

2. **International Coordination:**
   - Different currencies use different RFRs
   - Cross-currency basis calculations complex

3. **Emerging Markets:**
   - Many EMs still developing RFR alternatives
   - Dependency on USD SOFR for dollar borrowing

---

## Discussion Questions

1. **Benchmark Design:** Why was LIBOR's design (bank submissions without transactions) vulnerable to manipulation? Could this have been predicted before the scandal?

2. **Transition Costs:** The LIBOR-to-SOFR transition affected $400 trillion in contracts. Who bore the costs of this transition? Was it fair?

3. **Credit Sensitivity:** SOFR is a "risk-free" rate that doesn't include bank credit risk. Is this appropriate for loans that do involve credit risk?

4. **International Coordination:** Different currencies now use different overnight rates (SOFR, SONIA, €STR, etc.). What challenges does this create for cross-currency transactions?

5. **Future Benchmarks:** Could another benchmark manipulation scandal occur? What features of SOFR and other RFRs reduce this risk?

---

## Key Terms

| Term | Definition |
|------|------------|
| **LIBOR** | London Interbank Offered Rate (discontinued) |
| **SOFR** | Secured Overnight Financing Rate |
| **RFR** | Risk-Free Rate (overnight benchmark) |
| **Term SOFR** | Forward-looking SOFR rates derived from futures |
| **ARRC** | Alternative Reference Rates Committee (US) |
| **Spread Adjustment** | Fixed spread added to SOFR to compensate for LIBOR credit component |
| **Fallback** | Contractual provision specifying replacement rate if benchmark unavailable |
| **Compounding** | Method of calculating period rates from daily overnight rates |

---

## Sources

### Primary Sources

- Federal Reserve Bank of New York. "Transition from LIBOR." https://www.newyorkfed.org/arrc/sofr-transition
- Federal Reserve Bank of New York. "SOFR Averages and Index Data." https://www.newyorkfed.org/markets/reference-rates/sofr-averages-and-index
- ARRC (Alternative Reference Rates Committee). Various publications. https://www.newyorkfed.org/arrc

### Academic and Industry Sources

- Wall Street Prep. "SOFR Benchmark Rate." https://www.wallstreetprep.com/knowledge/sofr-secured-overnight-funding-rate/
- SRS Acquiom. "Differences Between LIBOR and SOFR." https://www.srsacquiom.com/our-insights/sofr-vs-libor/
- HighRadius. "Ultimate Guide on SOFR." https://www.highradius.com/resources/Blog/secured-overnight-financing-rate-sofr/
- ScienceDirect. "The SOFR Discount" (2024). https://www.sciencedirect.com/science/article/pii/S0304405X24002125

### Regulatory and Legal Sources

- UK Financial Conduct Authority. LIBOR transition announcements.
- ISDA. Fallback Supplement and Protocol documentation.

---

*This case study replaces the outdated "Understanding the LIBOR Scandal" material (2016).*

**Document Version:** 1.0
**Created:** January 2026
**Prepared for:** FNCE210 Week 3 Supplementary Materials

