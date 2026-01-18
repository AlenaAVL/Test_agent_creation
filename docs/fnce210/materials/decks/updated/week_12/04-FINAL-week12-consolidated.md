# Week 12: Interest Rate and Currency Swaps - FINAL Consolidated Materials
## FNCE210 International Financial Management

---

## Executive Summary

This document consolidates all Week 12 (Chapter 14: Interest Rate and Currency Swaps) updates for the FNCE210 slide deck. The primary changes reflect:

1. **LIBOR Cessation**: Complete transition to SOFR (September 30, 2024)
2. **Market Size Growth**: Interest rate swaps now $469+ trillion
3. **Central Clearing Maturity**: $258+ trillion cleared through CCPs
4. **OIS Trading Surge**: Daily turnover +146% to $5.1 trillion (2025)
5. **Cross-Currency Basis**: $7+ trillion market with record volumes

---

## Part 1: Updated Market Statistics

### OTC Derivatives Market Size

**Textbook Data (2018)**:
| Type | Notional Outstanding |
|------|---------------------|
| Interest Rate Swaps | $326,690B |
| Currency Swaps | $24,858B |

**Updated Data (2024-2025)**:
| Metric | Value | Source |
|--------|-------|--------|
| Total IRD | $548.3 trillion | BIS (end 2024) |
| Interest Rate Swaps | $469.2 trillion | BIS (H1 2024) |
| IRS Share of IRD | 81.1% | BIS |
| OIS Daily Turnover | $5.1 trillion | BIS (April 2025) |
| Gross Market Value | $21.8 trillion | BIS (June 2025) |
| Cross-Currency Swaps | $7+ trillion | Clarus FT (2024) |

### Trading Activity Growth

```
OIS Turnover (April 2025 vs. April 2022):
- Total: +146% to $5.1 trillion daily
- EUR: $3.0 trillion (38% of global)
- USD: $2.4 trillion (+7%)
- GBP: Significant growth
- JPY: Significant growth

Cross-Currency Swaps (2024):
- Trade counts: +12% YoY
- Notional volumes: +21% YoY
- Record activity levels
```

---

## Part 2: LIBOR to SOFR Transition (CRITICAL)

### Transition Complete

```
Final Date: September 30, 2024
- All 35 LIBOR settings permanently ceased
- ~$400 trillion in contracts transitioned
- Synthetic LIBOR bridge concluded
```

### Reference Rate Comparison

| Feature | LIBOR (Discontinued) | SOFR (Current) |
|---------|---------------------|----------------|
| Basis | Survey/estimate | Actual transactions |
| Volume | Thin underlying | ~$1 trillion daily |
| Manipulation risk | High | Low |
| Credit component | Embedded | None (secured) |
| Term structure | Direct quotes | Derived (Term SOFR) |

### SOFR Conventions

```
Day Count: Act/360
Compounding: In arrears (derivatives) or Term SOFR (loans)
Payment Frequency: Typically quarterly
Administrator: New York Federal Reserve
Term SOFR: CME Group (2,870+ users)
```

### Spread Adjustments Applied

| LIBOR Tenor | Spread Adjustment |
|-------------|-------------------|
| 1-month | 11.448 bps |
| 3-month | 26.161 bps |
| 6-month | 42.826 bps |
| 12-month | 71.513 bps |

---

## Part 3: Swap Mechanics (Updated)

### Critical Distinction: Principal Exchange

**Interest Rate Swaps (IRS)**:
```
Principal is NOT exchanged in interest rate swaps.
- The "notional principal" is only a reference amount
- Used solely for calculating interest payments
- Never actually changes hands between counterparties
- Both parties in same currency - no need to exchange principal
```

**Currency Swaps**:
```
Principal IS exchanged in currency swaps.
- Exchange at inception (at spot FX rate)
- Re-exchange at maturity (at original FX rate)
- Essential because parties need actual foreign currency
- Creates FX exposure on principal amounts
```

### Net Settlement in Practice

```
In practice, only the NET difference is exchanged on payment dates.

Interest Rate Swap Example:
- Fixed payer owes: $2.5 million (5% on $100M notional, semi-annual)
- Floating receiver owes: $2.3 million (4.6% SOFR on $100M notional)
- Net payment: Fixed payer pays $200,000 to floating payer

Why Net Settlement?
1. Reduces operational complexity
2. Minimizes settlement risk (Herstatt risk)
3. Lower credit exposure
4. Industry standard since ISDA Master Agreement
```

### Interest Rate Swap Quotations

**Old Convention (LIBOR Era)**:
```
Quote: 8.50 - 8.60% against 6-month LIBOR flat
```

**New Convention (SOFR Era)**:
```
Quote: Fixed rate bid-ask vs. SOFR flat

Example (5-year USD swap, illustrative):
Quote: 3.85 - 3.87% vs. Compounded SOFR

Interpretation:
- Swap bank PAYS 3.85% fixed, RECEIVES SOFR
- Swap bank RECEIVES 3.87% fixed, PAYS SOFR
```

### Quality Spread Differential (Unchanged)

```
QSD = (r_fixed_B - r_fixed_A) - (r_floating_B - r_floating_A)

Example with SOFR:
Bank A (AAA): Fixed 5.00%, Floating SOFR
Company B (BBB): Fixed 6.25%, Floating SOFR + 0.50%

QSD = (6.25% - 5.00%) - (SOFR + 0.50% - SOFR)
QSD = 1.25% - 0.50%
QSD = 0.75%
```

### Swap Value Formula (Unchanged)

```
At inception: Swap Value = 0 (both sides equal)

After inception:
Swap Value = PV(Receive) - PV(Pay)

For fixed-rate payer:
Swap Value = Notional Principal - PV(Fixed payments at current rate)

Key principle: At any reset date, PV(floating) = Notional Principal
```

### All-in Cost (AIC)

```
Definition: The internal rate of return (IRR) that equates:
- Present value of all future outflows
- To the net proceeds received

AIC Formula:
Net Proceeds = Σ [Payment_t / (1 + AIC)^t]

Use in Swap Decisions:
- Compare AIC of direct borrowing vs. borrowing + swap
- Lower AIC indicates more cost-effective financing
- Accounts for timing of cash flows

Example:
Company can borrow fixed at 6.5% OR float at SOFR + 1.0% and swap to fixed.
- Direct fixed: AIC = 6.5%
- Float + swap: Calculate IRR of all net flows
- Choose option with lower AIC
```

---

## Part 4: Currency Swaps (Updated)

### Basic Structure (Unchanged)

```
At Inception:
- Exchange principals at spot FX rate

During Term:
- Exchange interest payments periodically

At Maturity:
- Re-exchange principals at original FX rate
```

### Currency Swap Pricing

```
Swap Value (to USD receiver) = PV(USD flows) - [PV(Foreign flows) × Spot FX]

Example:
PV(USD) = $54,214,170
PV(EUR) = EUR 41,418,380
Spot = $1.310/EUR

Swap Value = $54,214,170 - (EUR 41,418,380 × $1.310)
           = $54,214,170 - $54,258,078
           = -$43,908
```

### Cross-Currency Basis Swaps

```
Structure:
- Both legs floating (SOFR vs. EURIBOR/ESTR)
- One leg pays flat, other pays +/- basis
- Principal exchanged at inception and maturity

Market (2024-2025):
- Total notional: $7+ trillion
- EUR/USD: Largest (near-zero basis)
- JPY/USD: Second (negative basis, -30 to -50 bps)
- Remains uncleared (bilateral with margin)
```

---

## Part 5: Central Clearing (Updated)

### Current Status

```
Interest Rate Swaps:
- Mandatory clearing in major jurisdictions
- LCH SwapClear: ~$208 trillion (dominant)
- Total cleared IRD: $258+ trillion

Currency Swaps:
- NOT mandatorily cleared
- Bilateral with margin requirements
- Cross-currency basis swaps uncleared
```

### Major CCPs

| CCP | Focus | Market Share |
|-----|-------|--------------|
| LCH SwapClear | Global IRS | ~80% EUR |
| CME Group | USD | Significant |
| Eurex Clearing | EUR | ~20% EUR |
| HKEX | Asia | Regional |
| JSCC | JPY | Regional |

### Margin Requirements

```
Initial Margin: Posted at trade inception
Variation Margin: Daily mark-to-market settlement
Cross-Margining: Portfolio offset benefits (54-80% reduction)
```

---

## Part 6: Swap Risks (Updated)

### Six Categories of Risk

| Risk Type | Description | 2025 Context |
|-----------|-------------|--------------|
| **Interest Rate** | Rate moves before hedging | Still primary concern |
| **Basis** | Different floating indexes | SOFR vs. Term SOFR |
| **Exchange Rate** | FX moves during position build | Currency swaps |
| **Credit** | Counterparty default | Mitigated by clearing |
| **Mismatch** | Finding exact offset | Portfolio approach |
| **Sovereign** | Government restrictions | EM currencies |

### Credit Risk Mitigation

```
Pre-Crisis: Bilateral assessment, netting, triggers
Post-Crisis: Central clearing, initial/variation margin

Credit exposure: 2-4% of notional (not full notional)
Pattern: Zero at inception → peaks mid-life → declines to maturity
```

### Credit Exposure Profile (Inverted-U Pattern)

```
Time →          Inception    Mid-Life    Maturity
                    |           |           |
Credit Exposure:    0%    →   Peak    →    0%
                    |     /\        \      |
                    |    /  \        \     |
                    |   /    \        \    |
                    |__/      \________\__|

Why Inverted-U Shape?
1. At inception: Swap is at-market, no gain/loss
2. Mid-life: Maximum rate deviation possible
3. At maturity: Few payments remain, exposure declines

For IRS: Peak typically at 30-40% of swap life
For Currency Swaps: Higher due to principal exchange
```

### Potential Future Exposure (PFE)

```
Definition: Maximum expected credit exposure at a future date
at a specified confidence level (typically 95% or 99%)

PFE vs. Current Exposure:
- Current Exposure = today's mark-to-market value if positive
- PFE = potential future positive exposure

Factors Affecting PFE:
1. Remaining maturity
2. Rate volatility
3. Currency volatility (for FX swaps)
4. Correlation between rates and FX

Regulatory Use:
- Basel III capital requirements
- ISDA credit support calculations
- Counterparty credit limit management
```

---

## Part 7: Key Formulas Reference

### Quality Spread Differential
```
QSD = (r_fixed_B - r_fixed_A) - (r_floating_B - r_floating_A)
```

### FRN Coupon (SOFR-based)
```
Coupon = Face Value × (SOFR + Spread) × (Days/360)
```

### Swap Value (Fixed-Rate Payer)
```
Swap Value = PV(Floating received) - PV(Fixed paid)
           = Notional - [Coupon × PVIFA(r,n) + Principal × PVIF(r,n)]
```

### Currency Swap Value
```
Swap Value (A terms) = PV(A cash flows) - [PV(B cash flows) × S(A/B)]
```

### Implicit Forward Rate (IRP)
```
S_t($/FC) = S_0 × [(1 + r_$)/(1 + r_FC)]^t
```

### Duration-Based Swap Value Approximation
```
ΔSwap Value ≈ -Duration × Notional × Δr

Where:
- Duration = Modified duration of the fixed leg
- Notional = Swap notional principal
- Δr = Change in interest rates

For IRS fixed payer:
- Rates rise → Swap value increases (floating received increases)
- Rates fall → Swap value decreases

Example:
Notional: $100 million
Duration: 4.5 years
Rate change: +1% (100 bp)

ΔValue ≈ -4.5 × $100M × (-0.01) = +$4.5 million
(Positive because fixed payer benefits from rate rise)
```

### Potential Future Exposure (PFE)
```
Credit exposure follows "inverted-U" pattern over swap life:

Time 0: Zero exposure (rates unchanged)
Mid-life: Maximum potential exposure
Maturity: Returns to zero

PFE(t) = Notional × Duration(t) × σ_rate × √t × z_confidence

Where z = 2.33 for 99% confidence, 1.65 for 95%
```

---

## Part 8: Slide-by-Slide Summary

| Slide | Topic | Update Required | Priority |
|-------|-------|-----------------|----------|
| 1 | Title | None | - |
| 2 | Learning Objectives | Add SOFR, clearing | Medium |
| 3 | Introduction | Note market size | Low |
| 4 | Types of Swaps | None | - |
| 5 | World Bank-IBM 1981 | None | - |
| 6 | Market Size | Complete update | HIGH |
| 7 | Swap Bank Role | Minor update | Low |
| 8 | Quotations | Replace LIBOR with SOFR | HIGH |
| 9 | Exhibit 14.2 | Update rate levels | HIGH |
| 10 | QSD | Update examples | Medium |
| 11 | IRS Example | Replace LIBOR | HIGH |
| 12 | Exhibit 14.4 | Replace LIBOR labels | HIGH |
| 13 | Swap Pricing | Update rates | Medium |
| 14-18 | Currency Swaps | Minor rate updates | Low |
| 19 | Variations | Add SOFR basis swaps | Medium |
| 20 | Risks | Update emphasis | Medium |
| 21 | Central Clearing | Major update | HIGH |
| 22 | Market Efficiency | None | - |
| NEW | LIBOR Cessation | Create | HIGH |
| NEW | Cross-Currency Basis | Create | HIGH |

---

## Part 9: Supplementary Case Studies

### Case Study 1: LIBOR to SOFR Transition
**File**: `01-case-libor-to-sofr-transition.md`

Key Topics:
- $400 trillion contract transition
- SOFR characteristics and advantages
- Spread adjustment methodology
- Timeline and regulatory framework
- Implications for swap market

### Case Study 2: Cross-Currency Basis Swaps
**File**: `02-case-cross-currency-basis.md`

Key Topics:
- $7+ trillion market structure
- Relationship to covered interest parity
- Basis drivers and dynamics
- Turn effect (quarter/year-end)
- MNC funding decisions

---

## Part 10: Discussion Questions

1. **LIBOR Legacy**: How has the transition from LIBOR to SOFR affected swap pricing and market conventions? What challenges did market participants face?

2. **Central Clearing**: Why are interest rate swaps mandatorily cleared while currency swaps are not? Should this change?

3. **QSD Persistence**: Why does the Quality Spread Differential persist despite decades of swap trading? How does market completeness theory explain this?

4. **Cross-Currency Basis**: What drives persistent deviations from covered interest parity in cross-currency markets? How do regulatory changes affect the basis?

5. **Risk Management**: How has central clearing changed the credit risk profile of swap transactions? What residual risks remain?

---

## Part 11: Key Terms Glossary

| Term | Definition |
|------|------------|
| **SOFR** | Secured Overnight Financing Rate |
| **Term SOFR** | Forward-looking SOFR rates (CME) |
| **RFR** | Risk-Free Rate |
| **QSD** | Quality Spread Differential |
| **Notional Principal** | Reference amount for interest calculations |
| **CCP** | Central Counterparty |
| **Initial Margin** | Collateral posted at trade inception |
| **Variation Margin** | Daily mark-to-market settlement |
| **Basis Swap** | Floating-for-floating swap |
| **Cross-Currency Basis** | Spread on non-USD leg in XCCY swap |
| **Plain Vanilla** | Standard swap structure |
| **ISDA** | International Swaps and Derivatives Association |
| **CSA** | Credit Support Annex |

---

## Part 12: Sources and Verification

All content verified against:
- Eun & Resnick, *International Financial Management*, 9th Edition
- FNCE210 Knowledge Base (Chapter 14)
- BIS OTC derivatives statistics
- New York Federal Reserve (SOFR data)
- CME Group (Term SOFR)
- ISDA research and protocols
- Bank of England (LIBOR cessation)

Full source citations available in: `03-sources-verification.md`

---

## Document Control

| Field | Value |
|-------|-------|
| Course | FNCE210 International Financial Management |
| Week | 12 |
| Chapter | 14 - Interest Rate and Currency Swaps |
| Version | 1.0 FINAL |
| Created | January 2026 |
| Status | Ready for Implementation |
| Files | 5 (00-deck-updates, 01-case, 02-case, 03-sources, 04-FINAL) |

---

## Implementation Checklist

- [ ] Replace all LIBOR references with SOFR
- [ ] Update market size statistics (Exhibit 14.1)
- [ ] Update swap quotation examples (Exhibit 14.2)
- [ ] Update interest rate swap example (Exhibit 14.4)
- [ ] Add LIBOR cessation context slide
- [ ] Add cross-currency basis slide
- [ ] Update central clearing section
- [ ] Update learning objectives
- [ ] Verify all numerical examples with SOFR
- [ ] Test QSD calculations with current rates

---

**END OF WEEK 12 CONSOLIDATED MATERIALS**
