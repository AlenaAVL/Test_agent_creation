# The End of LIBOR: A $400 Trillion Transition
## FNCE210 Week 12 Supplementary Material

---

## Overview

On September 30, 2024, the London Interbank Offered Rate (LIBOR) was published for the final time, ending nearly 50 years as the world's most important financial benchmark. This case study examines the transition to the Secured Overnight Financing Rate (SOFR) and its implications for the swap market.

---

## Part 1: Understanding LIBOR

### What Was LIBOR?

**Definition**: The London Interbank Offered Rate was a benchmark interest rate indicating the average rate at which major global banks could borrow from one another in the London interbank market.

### LIBOR Characteristics

| Feature | Description |
|---------|-------------|
| **Administrator** | ICE Benchmark Administration (previously BBA) |
| **Methodology** | Survey of panel banks |
| **Currencies** | USD, GBP, EUR, CHF, JPY |
| **Tenors** | Overnight, 1-week, 1/2/3/6/12-month |
| **Total settings** | 35 (5 currencies × 7 tenors) |
| **Contracts referenced** | ~$400 trillion at peak |

### Why LIBOR Mattered

```
LIBOR Referenced:
├── Interest Rate Swaps (~$200+ trillion)
├── Floating-Rate Notes and Bonds
├── Syndicated Loans
├── Mortgages (ARMs)
├── Student Loans
├── Credit Cards
└── Commercial Contracts
```

### The LIBOR Scandal

**2012 Revelations**:
- Banks manipulated LIBOR submissions for profit
- Traders colluded to influence rate settings
- Submissions not based on actual transactions
- Fines exceeded $9 billion globally

**Fundamental Problem**:
- Expert judgment vs. actual transactions
- Declining interbank lending activity
- Incentive to manipulate
- Trust in benchmark compromised

---

## Part 2: The Case for SOFR

### Why Replace LIBOR?

| Issue | LIBOR | SOFR |
|-------|-------|------|
| **Basis** | Survey/estimate | Actual transactions |
| **Volume** | Thin underlying market | ~$1 trillion daily |
| **Manipulation risk** | High (subjective) | Low (objective) |
| **Credit component** | Embedded bank credit risk | Risk-free (secured) |
| **Regulatory support** | Declining | Full backing |

### What Is SOFR?

**Definition**: The Secured Overnight Financing Rate is a broad measure of the cost of borrowing cash overnight collateralized by Treasury securities.

### SOFR Calculation

```
SOFR Components:
1. Tri-party repo data (Bank of New York Mellon)
2. GCF Repo transaction data
3. Bilateral Treasury repo (cleared through FICC DVP)

Methodology:
- Volume-weighted median of transactions
- Published by New York Fed daily at ~8:00 AM ET
- Based on previous day's activity
```

### SOFR Statistics

| Metric | Value |
|--------|-------|
| Daily transaction volume | ~$1 trillion |
| Number of counterparties | Hundreds |
| Collateral | U.S. Treasury securities |
| Publication | New York Federal Reserve |
| First published | April 3, 2018 |

---

## Part 3: The Transition Timeline

### Key Milestones

| Date | Event |
|------|-------|
| July 2017 | UK FCA CEO announces LIBOR will not be sustained |
| April 2018 | SOFR first published |
| October 2020 | ISDA launches IBOR Fallback Protocol |
| January 2022 | No new USD LIBOR loans/derivatives |
| June 30, 2023 | USD LIBOR panel settings cease |
| September 30, 2024 | **Final synthetic LIBOR settings published** |

### Regulatory Framework

**United States**:
- Alternative Reference Rates Committee (ARRC) - Fed-convened
- ARRC recommended SOFR as USD LIBOR replacement
- Adjustable Interest Rate (LIBOR) Act (2022) - federal legislation

**United Kingdom**:
- Financial Conduct Authority (FCA) oversight
- Synthetic LIBOR as temporary bridge
- Bank of England support for SONIA

**European Union**:
- EURIBOR reformed (not replaced)
- ESTR (Euro Short-Term Rate) for EUR-denominated products

### Synthetic LIBOR Explained

```
Purpose: Bridge for legacy contracts without fallback provisions

Calculation:
Synthetic LIBOR = Compounded RFR + Fixed Spread Adjustment

Timeline:
- 1-month USD: Ceased June 30, 2023
- 3-month USD: Ceased September 30, 2024
- 6-month USD: Ceased September 30, 2024

Limitations:
- Not for new contracts
- Temporary solution only
- Representative only for legacy purposes
```

---

## Part 4: Impact on Swap Markets

### Central Counterparty Conversion

**CCP Transition (June 2023)**:
```
Cleared Swaps Conversion:
- LCH, CME, Eurex, HKEX converted USD LIBOR positions
- Similar to 2021 conversion of CHF/EUR/GBP/JPY LIBOR
- Overnight process replacing floating leg reference
- Spread adjustment applied for value neutrality

Spread Adjustments (ISDA):
- 1-month: 11.448 bps
- 3-month: 26.161 bps
- 6-month: 42.826 bps
- 12-month: 71.513 bps
```

### New Swap Market Conventions

**Before (LIBOR Era)**:
```
5-Year USD Interest Rate Swap:
- Fixed rate: 2.50%
- Floating rate: 3-month LIBOR
- Payment: Semi-annual
- Day count: 30/360 (fixed), Act/360 (float)
```

**After (SOFR Era)**:
```
5-Year USD Interest Rate Swap:
- Fixed rate: 2.50%
- Floating rate: Compounded SOFR (in arrears)
         OR Term SOFR (forward-looking)
- Payment: Quarterly (SOFR), Semi-annual (fixed)
- Day count: Act/360
```

### Term SOFR vs. Compounded SOFR

| Feature | Term SOFR | Compounded SOFR |
|---------|-----------|-----------------|
| **Calculation** | Forward-looking | Backward-looking |
| **Availability** | Beginning of period | End of period |
| **Certainty** | Known in advance | Determined at payment |
| **Administrator** | CME Group | NY Fed (averages) |
| **Derivatives use** | Limited | Standard |
| **Loan use** | Preferred | Less common |

### Market Statistics Post-Transition

```
SOFR Adoption (2025):
- New USD derivatives: 100% SOFR-based
- Legacy LIBOR converted or matured
- Term SOFR users: 2,870+ firms globally
- Daily SOFR trading: $1+ trillion underlying

OIS Surge (BIS April 2025):
- Daily OIS turnover: $5.1 trillion (+146% vs 2022)
- Euro-denominated: $3.0 trillion
- USD-denominated: $2.4 trillion
```

---

## Part 5: Challenges and Solutions

### Key Transition Challenges

| Challenge | Description | Solution |
|-----------|-------------|----------|
| **Legacy contracts** | Trillions without fallbacks | ISDA Protocol, legislation |
| **Spread adjustment** | LIBOR ≠ SOFR economically | Fixed credit spread added |
| **Systems** | IT infrastructure updates | Multi-year implementation |
| **Education** | Market participant understanding | Industry outreach |
| **Liquidity** | Building SOFR derivatives markets | Regulatory support |

### The "Tough Legacy" Problem

```
Contracts Without Clear Fallbacks:
- Some bonds, loans lacked SOFR fallback language
- Amendment required consent (difficult to obtain)
- U.S. legislation provided statutory solution

Adjustable Interest Rate (LIBOR) Act:
- Federal law (signed March 2022)
- Automatic SOFR replacement for certain contracts
- Applies when no practical fallback exists
- Uses Fed-determined spread adjustment
```

### Credit Spread Challenge

**The Issue**: LIBOR included bank credit risk; SOFR is risk-free.

```
LIBOR = Risk-free rate + Bank credit spread
SOFR = Risk-free rate only

Solution: Credit Spread Adjustment (CSA)
- Fixed spread added to SOFR
- Based on 5-year historical median
- Compensates for credit component difference

Example:
Legacy contract: 3-month LIBOR + 200 bps
Converted: Compounded SOFR + 26.161 bps (CSA) + 200 bps
         = Compounded SOFR + 226.161 bps
```

---

## Part 6: Implications for International Finance

### Multi-Currency RFR Landscape

| Currency | IBOR | RFR Replacement | Status |
|----------|------|-----------------|--------|
| USD | LIBOR | SOFR | Complete |
| GBP | LIBOR | SONIA | Complete |
| EUR | EURIBOR | ESTR (parallel) | EURIBOR reformed |
| CHF | LIBOR | SARON | Complete |
| JPY | LIBOR/TIBOR | TONA | Complete |

### Impact on Currency Swaps

```
Before: USD LIBOR vs. EUR LIBOR
After: SOFR vs. EURIBOR (or ESTR)

Implications:
- Different day count conventions
- Different compounding methodologies
- Basis swaps reflect RFR differences
- Cross-currency basis affected
```

### MNC Considerations

**For Multinational Corporations**:
1. **Treasury Systems**: Must handle multiple RFRs
2. **Documentation**: New ISDA protocols adopted
3. **Hedge Accounting**: Basis risk considerations
4. **Budgeting**: Different rate volatility profiles
5. **Counterparty Terms**: Renegotiation of swap terms

---

## Part 7: Lessons Learned

### Regulatory Achievements

```
Successful Aspects:
1. No major market disruption
2. Orderly transition of $400+ trillion in contracts
3. International coordination achieved
4. New, more robust benchmarks established
5. Synthetic LIBOR bridge worked as intended
```

### Industry Observations

**Bank of England Assessment**:
> "The financial stability risks in the UK associated with ceasing GBP and USD LIBOR have effectively been mitigated."

**ARRC Conclusion**:
> "The transition from USD LIBOR to SOFR represents one of the largest and most complex financial infrastructure changes in history, completed successfully through unprecedented industry-wide collaboration."

### Remaining Considerations

| Issue | Status |
|-------|--------|
| Legacy FRNs | Some still reference synthetic rates |
| Emerging market LIBOR | Local transitions ongoing |
| EURIBOR | Reformed but not replaced |
| Historical data | LIBOR no longer available for backtesting |

---

## Discussion Questions

1. **Benchmark Design**: What characteristics make SOFR more robust than LIBOR? Are there any disadvantages to a purely transaction-based rate?

2. **Transition Mechanics**: How did the spread adjustment preserve economic value when converting from LIBOR to SOFR? Why was this necessary?

3. **Term Structure**: Why do loan markets prefer Term SOFR while derivatives markets use compounded SOFR? What are the trade-offs?

4. **International Coordination**: What challenges arose from different countries adopting different RFRs? How were cross-currency products affected?

5. **Future Benchmarks**: Could a similar transition be required for other benchmarks (e.g., EURIBOR)? What lessons apply?

---

## Key Terms

| Term | Definition |
|------|------------|
| **LIBOR** | London Interbank Offered Rate (discontinued) |
| **SOFR** | Secured Overnight Financing Rate |
| **RFR** | Risk-Free Rate |
| **Term SOFR** | Forward-looking SOFR rates (CME) |
| **Compounded SOFR** | Backward-looking average SOFR |
| **SONIA** | Sterling Overnight Index Average (GBP RFR) |
| **ESTR** | Euro Short-Term Rate (EUR RFR) |
| **ISDA Protocol** | Industry agreement for fallback provisions |
| **CSA** | Credit Spread Adjustment |
| **Synthetic LIBOR** | Temporary LIBOR calculated from RFR + spread |

---

## Key Statistics Summary

| Metric | Value |
|--------|-------|
| Contracts referenced by LIBOR | ~$400 trillion (peak) |
| SOFR daily transaction volume | ~$1 trillion |
| Term SOFR users | 2,870+ firms |
| OIS daily turnover (2025) | $5.1 trillion |
| LIBOR final publication | September 30, 2024 |
| Total LIBOR settings | 35 |
| Spread adjustment (3-month) | 26.161 bps |

---

## Sources

### Regulatory Sources

- Federal Reserve Bank of New York. "Transition from LIBOR." https://www.newyorkfed.org/arrc/sofr-transition

- Bank of England. "The end of LIBOR." https://www.bankofengland.co.uk/news/2024/october/the-end-of-libor

- ISDA. "IBOR Fallbacks Protocol." https://www.isda.org

### Market Data

- CME Group. "Term SOFR Rates." https://www.cmegroup.com/market-data/cme-group-benchmark-administration/term-sofr.html

- BIS. "OTC derivatives statistics." https://www.bis.org/statistics/derstats.htm

### Academic Source

- Eun, C. S., & Resnick, B. G. (2021). *International Financial Management* (9th ed.), Chapter 14. McGraw-Hill Education.

---

*This case study supplements FNCE210 Week 12: Interest Rate and Currency Swaps.*

**Document Version**: 1.0
**Created**: January 2026
**Prepared for**: FNCE210 Week 12 Supplementary Materials
