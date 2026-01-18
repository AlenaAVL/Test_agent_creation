# The LIBOR to SOFR Transition: End of an Era in Global Finance
## FNCE210 Week 9 Supplementary Material

---

## Overview

The transition from LIBOR (London Interbank Offered Rate) to SOFR (Secured Overnight Financing Rate) represents one of the most significant changes in global financial markets in decades. This case study examines why the transition occurred, how it was implemented, and its implications for international banking and finance.

---

## Part 1: Understanding LIBOR

### What Was LIBOR?

**Definition**: LIBOR was the average rate at which major global banks estimated they could borrow from one another in the London interbank market.

**Key Characteristics**:
```
Structure:
- 5 currencies (USD, GBP, EUR, CHF, JPY)
- 7 maturities (overnight to 12 months)
- 35 total rates published daily
- Fixed at 11:00 AM London time

Administrator: ICE Benchmark Administration
Previous Administrator: British Bankers Association (until 2013)
```

### LIBOR's Market Significance

| Metric | Value |
|--------|-------|
| Financial instruments referencing LIBOR | ~$400 trillion |
| USD LIBOR contracts alone | ~$200 trillion |
| Product types | Loans, derivatives, mortgages, bonds |

### How LIBOR Was Calculated

```
Calculation Process (Before Cessation):
1. Panel banks submit estimated borrowing rates
2. Top 4 and bottom 4 submissions excluded
3. LIBOR = Average of middle quartiles

Critical Flaw: Based on ESTIMATES, not actual transactions
- Sparse actual interbank lending
- Vulnerable to manipulation
```

---

## Part 2: The LIBOR Scandals

### Scandal 1: Crisis-Era Underreporting (2007-2008)

**What Happened**:
- During the financial crisis, banks understated their borrowing rates
- Banks feared signaling financial weakness
- Little actual interbank trading occurring
- Submissions were hypothetical, not transaction-based

**Impact**:
- LIBOR did not reflect true market conditions
- Misled regulators and market participants about bank health

### Scandal 2: Trader Manipulation (Discovered 2012)

**What Happened**:
- Massive collusion among panel banks
- Traders manipulated submissions for profit
- Internal communications revealed systematic abuse

**Consequences**:
```
Financial Penalties:
- More than $6 billion in fines on 8 major banks
- Barclays: $450 million (first to settle, June 2012)

Criminal Convictions:
- 5 traders jailed for conspiracy (2015-2016)
- Longest sentence: 14 years

Leadership Changes:
- Multiple bank CEOs and chairmen resigned
- Fundamental reform of benchmark administration
```

### Why Manipulation Was So Significant

**One Basis Point Impact**:
```
$400 trillion × 0.0001 = $40 billion annually

Even small manipulations had enormous effects on:
- Interest payments on loans
- Derivative contract values
- Pension fund returns
- Corporate borrowing costs
```

---

## Part 3: The Transition to SOFR

### Why SOFR?

In 2017, the Alternative Reference Rates Committee (ARRC), convened by the Federal Reserve, selected SOFR as the preferred replacement for USD LIBOR.

**SOFR Advantages Over LIBOR**:

| Feature | LIBOR | SOFR |
|---------|-------|------|
| Basis | Survey estimates | Actual transactions |
| Daily volume | Sparse | ~$900 billion |
| Collateral | Unsecured | Secured (Treasuries) |
| Manipulation risk | High | Very low |
| Rate type | Term rates | Overnight |
| Administrator | Private (ICE) | Federal Reserve |

### What is SOFR?

**Definition**: The Secured Overnight Financing Rate is a broad measure of the cost of borrowing cash overnight collateralized by Treasury securities.

**SOFR Calculation**:
```
Data Sources:
1. Tri-party repo transactions (Bank of New York Mellon)
2. GCF Repo transactions (General Collateral Finance)
3. Bilateral DVP repo transactions (cleared through FICC)

Methodology:
- Volume-weighted median of transaction rates
- Published by NY Fed at 8:00 AM ET (next business day)
- Modifications implemented November 2024:
  - Removed affiliated institution transactions
  - Adjusted "specials" mitigation mechanism
```

### SOFR vs. LIBOR: Key Differences

| Aspect | LIBOR | SOFR |
|--------|-------|------|
| Rate Type | Term (e.g., 3-month) | Overnight |
| Security | Unsecured | Secured |
| Look Direction | Forward-looking | Backward-looking |
| Credit Risk | Includes bank credit risk | Near risk-free |
| Volatility | Lower | Higher (quarter-end spikes) |

---

## Part 4: Transition Timeline

### Key Milestones

| Date | Event |
|------|-------|
| **2017** | ARRC selects SOFR as preferred alternative |
| **2018** | NY Fed begins publishing SOFR |
| **July 2017** | FCA announces LIBOR sustainability concerns |
| **March 2021** | FCA announces USD LIBOR cessation dates |
| **December 31, 2021** | Non-USD LIBOR panels cease |
| **June 30, 2023** | USD LIBOR bank panel ceases |
| **September 30, 2024** | All synthetic LIBOR settings end |
| **October 1, 2024** | LIBOR Working Group winds down |

### The Final Days of LIBOR

```
June 30, 2023:
- Overnight and 12-month USD LIBOR permanently ceased
- 1-, 3-, and 6-month USD LIBOR continued on synthetic basis

September 30, 2024:
- Final synthetic LIBOR publication
- All 35 LIBOR settings permanently ceased
- End of an era dating back to 1986
```

---

## Part 5: Implementation Challenges

### Challenge 1: Legacy Contracts

**The Problem**:
- Trillions of dollars in existing contracts referenced LIBOR
- Many contracts lacked adequate fallback language
- Determining "replacement rate + spread" was complex

**Solutions**:
```
ARRC Recommended Fallback Language:
- Primary: Term SOFR + spread adjustment
- Secondary: Daily compounded SOFR + spread adjustment
- Spread adjustments based on 5-year historical median

U.S. Legislation (March 2022):
- Adjustable Interest Rate (LIBOR) Act
- Federal backstop for "tough legacy" contracts
- Automatic transition to SOFR-based rate
```

### Challenge 2: Term Rate Structure

**LIBOR**: Had natural term structure (1-month, 3-month, etc.)
**SOFR**: Overnight rate only

**Solutions**:
```
CME Term SOFR:
- 1-month, 3-month, 6-month, 12-month
- Forward-looking term rates
- Published daily by CME Group
- Recommended for business loans

SOFR Averages (NY Fed):
- 30-day, 90-day, 180-day compounded averages
- Backward-looking (in arrears)
- Suitable for many financial products
```

### Challenge 3: Credit Spread Adjustment

**The Problem**:
- LIBOR included bank credit risk premium
- SOFR is a secured, near-risk-free rate
- Direct substitution would change economics

**Solution: Spread Adjustment**
```
ISDA Fixed Spread Adjustments (Historical 5-Year Median):
- 1-month: 11.448 basis points
- 3-month: 26.161 basis points
- 6-month: 42.826 basis points
- 12-month: 71.513 basis points

Eurocredit Pricing Example:
Old: LIBOR + 100 bp margin
New: SOFR + 26 bp credit spread + 100 bp margin
    = SOFR + 126 bp
```

---

## Part 6: Impact on International Banking

### Eurocredit Pricing (Updated)

**Old Formula**:
```
Lending Rate = LIBOR + X%
```

**New Formula (2025)**:
```
Lending Rate = SOFR + Credit Spread Adjustment + Margin

Example:
- 3-month Term SOFR: 4.50%
- Credit spread adjustment: 0.26%
- Lending margin (creditworthy borrower): 0.75%
- Total rate: 5.51%
```

### Forward Rate Agreements

**Transition Impact**:
- FRAs now reference SOFR
- Settlement mechanics unchanged
- Agreement rates based on expected SOFR, not LIBOR

### Interest Rate Futures

**Old**: CME Eurodollar Futures (LIBOR-based)
**New**: CME 3-Month SOFR Futures

```
SOFR Futures Specifications:
- Contract Size: $1,000,000 notional
- Tick Size: 0.0025 (=$6.25) for near months
- Price Quote: 100 - implied SOFR rate
- Settlement: Cash settled against compounded SOFR

Trading Volume:
- SOFR futures now dominant
- Eurodollar futures delisted after LIBOR cessation
```

---

## Part 7: Global Reference Rate Reforms

### International Landscape (2025)

| Jurisdiction | Old Rate | New Rate | Status |
|--------------|----------|----------|--------|
| USA | USD LIBOR | SOFR | Complete |
| UK | GBP LIBOR | SONIA | Complete |
| Eurozone | EURIBOR | EURIBOR + ESTR | EURIBOR reformed |
| Japan | JPY LIBOR | TONAR/TONA | Complete |
| Switzerland | CHF LIBOR | SARON | Complete |

### EURIBOR Status

Unlike LIBOR, EURIBOR (Euro Interbank Offered Rate) was reformed rather than replaced:
```
EURIBOR Reforms:
- Hybrid methodology adopted (transaction + expert judgment)
- Enhanced governance and oversight
- EMMI (European Money Markets Institute) administrator
- Still actively published and used

ESTR (Euro Short-Term Rate):
- ECB publishes as backup/complement
- Purely transaction-based
- Used for derivatives and some lending
```

---

## Part 8: Lessons Learned

### Regulatory Lessons

1. **Transaction-Based Rates**: Reference rates should be based on actual transactions, not surveys
2. **Adequate Volume**: Underlying markets must have sufficient liquidity
3. **Robust Governance**: Independent administration and oversight essential
4. **Fallback Provisions**: Contracts must include robust fallback language

### Market Lessons

1. **Systemic Importance**: Reference rates are critical infrastructure
2. **Transition Planning**: Major transitions require years of preparation
3. **Legacy Contracts**: Fallback language is not "boilerplate"
4. **Credit Adjustments**: Switching rate bases requires spread adjustments

### Industry Impact

```
Resources Required:
- Billions of dollars in transition costs
- Millions of hours of professional time
- Systems updates across entire financial industry
- Legal review of countless contracts
- Client communication and education
```

---

## Part 9: Current State (2025)

### SOFR Market Development

```
SOFR Market Statistics:
- Daily repo volume: ~$900 billion
- SOFR futures open interest: substantial
- Term SOFR widely adopted for loans
- Derivatives market fully transitioned
```

### Outstanding Issues

1. **Credit Sensitive Rates (CSRs)**:
   - Some market participants prefer rates with credit component
   - Regulators discourage CSRs as LIBOR successors
   - Debate continues about appropriate use cases

2. **International Coordination**:
   - Different jurisdictions use different rates
   - Cross-currency basis swaps affected
   - Some complexity in multi-currency transactions

---

## Discussion Questions

1. **Rate Design**: Why is a transaction-based rate like SOFR considered more robust than a survey-based rate like LIBOR? What are potential drawbacks?

2. **Credit Component**: SOFR is a secured, near-risk-free rate, while LIBOR included bank credit risk. How should lenders price the credit component in SOFR-based loans?

3. **Transition Costs**: The LIBOR transition required enormous resources. Was this cost justified? What could have been done differently?

4. **Legacy Contracts**: Many contracts lacked adequate fallback language. What lessons does this provide for contract drafting in financial markets?

5. **Global Coordination**: Different jurisdictions adopted different replacement rates. What are the implications for international banking and cross-border transactions?

---

## Key Formulas

### SOFR-Based Eurocredit Pricing
```
Lending Rate = Term SOFR + Credit Spread Adjustment + Lending Margin

Credit Spread Adjustments (ISDA):
- 1-month: 11.448 bp
- 3-month: 26.161 bp
- 6-month: 42.826 bp
```

### SOFR Futures Pricing
```
Price = 100 - Implied SOFR Rate

Example: If implied 3-month SOFR = 4.50%
Price = 100 - 4.50 = 95.50
```

### Compounded SOFR (Daily)
```
Compounded SOFR = [(1 + SOFR₁/360) × (1 + SOFR₂/360) × ... × (1 + SOFRₙ/360) - 1] × (360/n)
```

---

## Key Terms

| Term | Definition |
|------|------------|
| **SOFR** | Secured Overnight Financing Rate; primary USD reference rate |
| **Term SOFR** | Forward-looking term rates based on SOFR futures (CME) |
| **SOFR Averages** | Compounded SOFR over 30-, 90-, 180-day periods |
| **Credit Spread Adjustment** | Addition to SOFR to approximate LIBOR economics |
| **Fallback Language** | Contract provisions for rate discontinuance |
| **ARRC** | Alternative Reference Rates Committee (Fed-convened) |
| **Repo Market** | Treasury repurchase agreement market underlying SOFR |

---

## Sources

### Regulatory Sources

- Federal Reserve Bank of New York. "Transition from LIBOR." https://www.newyorkfed.org/arrc/sofr-transition

- Federal Reserve Bank of New York. "Secured Overnight Financing Rate Data." https://www.newyorkfed.org/markets/reference-rates/sofr

- Financial Conduct Authority. "The US dollar LIBOR panel has now ceased." https://www.fca.org.uk/news/news-stories/us-dollar-libor-panel-has-now-ceased

- Bank of England. "The end of LIBOR." https://www.bankofengland.co.uk/news/2024/october/the-end-of-libor

### Industry Sources

- JPMorgan. "LIBOR to SOFR Transition: What You Need to Know." https://www.jpmorgan.com/insights/markets/libor/the-global-move-away-from-LIBOR

- SIFMA. "LIBOR Transition." https://www.sifma.org/explore-issues/libor-transition/

- Chatham Financial. "SOFR: A Comprehensive Guide." https://www.chathamfinancial.com/insights/sofr-end-users-guide

### Academic Sources

- Eun, C. S., & Resnick, B. G. (2021). *International Financial Management* (9th ed.), Chapter 11. McGraw-Hill Education.

---

*This case study supplements FNCE210 Week 9: International Banking and Money Market.*

**Document Version**: 1.0
**Created**: January 2026
**Prepared for**: FNCE210 Week 9 Supplementary Materials
