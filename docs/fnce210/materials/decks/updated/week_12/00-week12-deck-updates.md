# Week 12: Interest Rate and Currency Swaps
## Slide Deck Update Instructions

---

## Overview

**Chapter**: 14 - Interest Rate and Currency Swaps
**Topic**: Swap mechanics, QSD, pricing, variations, risks, market structure
**CRITICAL UPDATES**: LIBOR to SOFR transition, market size growth, central clearing evolution

---

## Key Updates Required (2025)

| Category | Old Content (Textbook) | New Content (2025) |
|----------|------------------------|-------------------|
| **IRS Market Size** | $326,690B (2018) | $469+ trillion (H1 2024) |
| **Currency Swap Size** | $24,858B (2018) | ~$25+ trillion |
| **Reference Rate** | LIBOR-based pricing | SOFR-based pricing |
| **LIBOR Status** | Active benchmark | Ceased September 30, 2024 |
| **Central Clearing** | Post-crisis reforms ongoing | Mature, $258T+ cleared |
| **OIS Turnover** | Not emphasized | $5.1T daily (April 2025) |
| **Cross-Currency Basis** | General discussion | $7T+ market, CME futures launching |

---

## Slide-by-Slide Update Instructions

### Slide 1: Title Slide
- **No changes required**
- Topic: Interest Rate and Currency Swaps

### Slide 2: Learning Objectives
- **Update**: Add objective on SOFR-based swap pricing
- **Add**: Understanding post-LIBOR market conventions
- **Add**: Central clearing requirements and impact

### Slide 3: Introduction to Swaps
- **Minor updates**
- Core definition unchanged
- Note: Swap market now $500+ trillion notional

### Slide 4: Types of Swaps
- **No conceptual changes**
- Two main types remain:
  1. Single-currency interest rate swaps (fixed-for-floating)
  2. Cross-currency interest rate swaps (currency swaps)

### Slide 5: World Bank-IBM Swap (1981)
- **No changes required**
- Historical example remains relevant
- Foundation of modern swap market

### Slide 6: Swap Market Size
**REQUIRES MAJOR UPDATE**

**Old Data (Exhibit 14.1, 2009-2018)**:
| Year | Interest Rate Swaps | Currency Swaps |
|------|--------------------:|---------------:|
| 2018 | $326,690B | $24,858B |

**New Data (2024-2025)**:
```
Interest Rate Derivatives (IRD) - End 2024:
- Total IRD notional: $548.3 trillion (+3.5% YoY)
- Interest Rate Swaps (IRS): $469.2 trillion
- IRS share of IRD: 81.1%

OIS Trading Surge (April 2025):
- Daily turnover: $5.1 trillion (+146% vs 2022)
- Euro-denominated: $3.0 trillion (38% of global)
- USD-denominated: $2.4 trillion (+7%)

Currency Swaps:
- Cross-currency swap market: $7+ trillion notional
- 12% increase in trade counts (2024)
- 21% rise in notional volumes

Gross Market Value:
- Total OTC derivatives GMV: $21.8 trillion (June 2025)
- +29% year-on-year increase
```

**Source**: BIS OTC Derivatives Statistics, ISDA

### Slide 7: Swap Bank Role
- **No major changes**
- Two roles: Broker vs. Dealer (Market Maker)
- **Add note**: Major swap dealers now subject to Dodd-Frank/EMIR requirements

### Slide 8: Swap Quotations - Interest Rate Swaps
**CRITICAL UPDATE: LIBOR TO SOFR**

**Old Quotation (LIBOR-based)**:
```
Quote: 8.50 - 8.60 percent against six-month LIBOR flat
```

**New Quotation (SOFR-based, 2025)**:
```
USD Swap Conventions:
- Reference Rate: Compounded SOFR or Term SOFR
- Quote: Fixed rate bid-ask vs. SOFR flat
- Day Count: Act/360 (SOFR), Act/365 (GBP SONIA)
- Payment Frequency: Typically quarterly or semi-annual

Example Current Market Quote (illustrative):
5-year SOFR swap: 3.85 - 3.87% vs. SOFR flat

Term SOFR:
- Administered by CME Group
- Available in 1-, 3-, 6-, 12-month tenors
- Used by 2,870+ firms globally
- BMR compliant, IOSCO-aligned
```

**Source**: CME Group, New York Fed

### Slide 9: Exhibit 14.2 - Swap Quotations
**REQUIRES UPDATE**

**Old Data (May 2016)**:
- Negative rates in EUR, CHF, JPY
- USD 5-year: 1.236-1.238%

**New Context (2025)**:
```
Current Swap Rate Environment (illustrative):
| Currency | 5-Year Rate | Reference |
|----------|-------------|-----------|
| USD | ~3.5-4.0% | SOFR |
| EUR | ~2.5-3.0% | EURIBOR/ESTR |
| GBP | ~4.0-4.5% | SONIA |
| JPY | ~0.5-1.0% | TONA |
| CHF | ~1.0-1.5% | SARON |

Key Change: Positive rates across all major currencies
(vs. negative rates in 2016 textbook data)
```

**Note**: Swap rates fluctuate daily; provide current Bloomberg/Reuters screenshot in class.

### Slide 10: Quality Spread Differential (QSD)
- **No changes to formula or concept**
- QSD = (Fixed-rate differential) - (Floating-rate differential)
- **Update examples**: Replace LIBOR with SOFR references

### Slide 11: Interest Rate Swap Example
**UPDATE REFERENCE RATES**

**Old Example**:
- Bank A borrows at LIBOR
- Company B borrows at LIBOR + 0.50%
- Swap bank quotes against LIBOR flat

**New Example Format**:
```
Bank A (AAA-rated):
- Fixed-rate: 5.00%
- Floating-rate: SOFR (compounded)

Company B (BBB-rated):
- Fixed-rate: 6.25%
- Floating-rate: SOFR + 0.50%

QSD Calculation:
Fixed differential: 6.25% - 5.00% = 1.25%
Floating differential: (SOFR + 0.50%) - SOFR = 0.50%
QSD = 1.25% - 0.50% = 0.75%

Swap Bank Quote:
5.375 - 5.50% against SOFR flat
```

### Slide 12: Exhibit 14.4 - Swap Structure Diagram
- **Update labels**: Replace "LIBOR" with "SOFR"
- Structure remains identical
- Net settlement concept unchanged

### Slide 13: Swap Pricing After Inception
- **No formula changes**
- Update discount rate references to current levels
- **Key principle unchanged**: At reset, floating leg = notional principal

### Slide 14: Currency Swap Overview
- **No conceptual changes**
- Principal exchange at inception and maturity
- Fixed-for-fixed basic structure

### Slide 15: Currency Swap Example (US MNC/German MNC)
- **No major changes needed**
- Comparative advantage concept unchanged
- May update interest rate assumptions to current levels

### Slide 16: Currency Swap Cash Flows
- **No changes**
- Exchange at inception, interest during term, re-exchange at maturity

### Slide 17: Equivalency via IRP
- **No formula changes**
- Interest Rate Parity demonstration unchanged
- Update rate assumptions if desired

### Slide 18: Currency Swap Pricing
- **Update discount rates** to current market levels
- Formula unchanged: Value = PV(Receive) - PV(Pay) × FX rate

### Slide 19: Swap Variations
- **Add/emphasize**: Basis swaps more important post-LIBOR
- Zero-coupon swaps, amortizing swaps unchanged
- **Add**: SOFR-SOFR basis swaps (Term SOFR vs. Compounded SOFR)

### Slide 20: Swap Risks
- **Update emphasis**:
  - Interest rate risk: Still primary concern
  - Basis risk: Now includes SOFR vs. other RFRs
  - Credit risk: Central clearing mitigates but doesn't eliminate
  - Add: Transition risk (from LIBOR legacy)

### Slide 21: Central Clearing
**REQUIRES UPDATE**

**Old Content**: Post-crisis reforms ongoing

**New Content (2025)**:
```
Central Clearing Status:

Interest Rate Swaps:
- Mandatory clearing in most jurisdictions
- LCH SwapClear: ~$208 trillion notional (dominant)
- Total cleared IRD: $258+ trillion
- EUR cleared at LCH: 80%+, Eurex: 20%

Currency Swaps:
- NOT currently required to be cleared
- Remain bilateral with margin requirements

Major CCPs:
1. LCH SwapClear (LSEG) - Dominant in IRS
2. CME Group - USD focus
3. Eurex Clearing - EUR focus
4. HKEX - Asia focus
5. JSCC - JPY focus

Margin Requirements:
- Initial margin: Posted at inception
- Variation margin: Daily mark-to-market
- Reduces but doesn't eliminate credit risk
```

### Slide 22: Market Efficiency Discussion
- **No major changes**
- Market completeness argument still valid
- QSD persistence explained by:
  - Information asymmetry
  - Regulatory differences
  - Liquidity premiums
  - Market segmentation

---

## New Slides to Add

### New Slide: LIBOR Cessation and SOFR Transition
```
The End of LIBOR (September 30, 2024):

Historical Context:
- LIBOR referenced in ~$400 trillion of contracts
- Used for nearly 50 years as global benchmark
- Scandal and manipulation concerns led to reform

Transition Timeline:
- 2017: UK FCA announces LIBOR phase-out
- June 30, 2023: USD LIBOR panel settings ceased
- September 30, 2024: Final synthetic LIBOR settings ended
- All 35 LIBOR settings permanently discontinued

SOFR as Replacement:
- Secured Overnight Financing Rate
- Based on ~$1 trillion daily repo transactions
- Administered by New York Fed
- Volume-weighted median of overnight Treasury repo

Key Differences:
| Feature | LIBOR | SOFR |
|---------|-------|------|
| Type | Survey-based | Transaction-based |
| Term | Various tenors | Overnight (Term SOFR derived) |
| Credit risk | Embedded | Risk-free (secured) |
| Reliability | Subject to manipulation | Robust, transparent |

Impact on Swap Market:
- All new USD swaps reference SOFR
- Legacy LIBOR contracts converted
- Spread adjustment applied for economic equivalence
```

### New Slide: Cross-Currency Basis Swaps (2025)
```
Cross-Currency Basis Swap Market:

Market Size (2024):
- Total notional: $7+ trillion
- Trade count growth: +12% YoY
- Notional volume growth: +21% YoY

Major Currency Pairs:
| Pair | Characteristics |
|------|-----------------|
| EUR/USD | Largest market, medium-term focus (5-10y) |
| JPY/USD | Second largest, short-term focus (1-3y) |
| GBP/USD | Long-term focus, declining volumes |

Basis Levels (indicative):
- JPY: Discount (negative basis)
- EUR: Near neutral to slight discount
- GBP, AUD, CAD: Broadly neutral

Market Developments:
- CME launching EUR/USD Cross-Currency Basis futures (Feb 2025)
- On-SEF execution declined to 65% (from 79%)
- Remains uncleared (bilateral with margin)

Trading Implications:
- Basis reflects relative funding costs
- Widens during market stress
- Important for cross-border financing decisions
```

---

## Key Formula Updates

### Interest Rate Swap FRN Coupon
```
Old: Coupon = Face Value × (LIBOR + Spread) × (Days/360)
New: Coupon = Face Value × (SOFR + Spread) × (Days/360)
```

### Quality Spread Differential (Unchanged)
```
QSD = (r_fixed_B - r_fixed_A) - (r_floating_B - r_floating_A)
```

### Swap Value (Unchanged)
```
Swap Value = PV(Payments to be Received) - PV(Payments to be Paid)
```

### Currency Swap Value (Unchanged)
```
Swap Value (A terms) = PV(A cash flows) - [PV(B cash flows) × S(A/B)]
```

---

## Key Terms Updates

| Old Term / Context | New Term / Update |
|--------------------|-------------------|
| LIBOR-based pricing | SOFR-based pricing |
| "Against LIBOR flat" | "Against SOFR flat" |
| Market size $350T | Market size $500T+ |
| Negative rates (EUR, CHF, JPY) | Positive rates globally |
| Post-crisis reform | Mature regulatory framework |

---

## Case Study Opportunities

1. **LIBOR to SOFR Transition Case**
   - $400 trillion contract transition
   - Spread adjustments and fallbacks
   - Legacy contract handling
   - Market infrastructure changes

2. **Cross-Currency Basis Case**
   - Understanding basis movements
   - Implications for MNC financing
   - Relationship to covered interest parity
   - Crisis period dynamics

---

## Academic Verification Checklist

- [x] Verify QSD formula against textbook
- [x] Update market size with BIS data
- [x] Research SOFR transition status
- [x] Verify central clearing statistics
- [x] Update swap quotation conventions
- [x] Cross-reference Chapter 14 concepts

---

**Document Version**: 1.0
**Created**: January 2026
**Prepared for**: FNCE210 Week 12 Deck Updates
