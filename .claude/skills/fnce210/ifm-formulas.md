# IFM Formulas Reference

## Knowledge Base Locations for Detailed Derivations

| Topic | Primary File |
|-------|-------------|
| FX Quotations | `chapter_05/02-spot-market-quotations.md` |
| Cross Rates & Arbitrage | `chapter_05/03-cross-rates-triangular-arbitrage.md` |
| Forward Premiums | `chapter_05/05-forward-market.md` |
| Interest Rate Parity | `chapter_06/02-interest-rate-parity.md` |
| Covered Interest Arbitrage | `chapter_06/03-covered-interest-arbitrage.md` |
| PPP | `chapter_06/05-purchasing-power-parity.md`, `chapter_06/06-ppp-evidence-and-real-exchange-rates.md` |
| Fisher Effects | `chapter_06/07-fisher-effects.md` |
| Futures Pricing | `chapter_07/03-basic-currency-futures-relationships.md` |
| Option Pricing | `chapter_07/06-option-pricing-relationships.md`, `chapter_07/07-binomial-option-pricing-model.md`, `chapter_07/08-european-option-pricing-formula.md` |
| Forward Hedge | `chapter_08/03-forward-market-hedge.md` |
| Money Market Hedge | `chapter_08/04-money-market-hedge.md` |
| Options Hedge | `chapter_08/05-options-market-hedge.md` |
| Economic Exposure | `chapter_09/02-measuring-asset-exposure.md` |
| Translation Methods | `chapter_10/02-translation-methods.md` |
| LIBOR/Eurocredits | `chapter_11/05-eurocredits-and-libor.md` |
| Bond Pricing | `chapter_12/04-bond-instruments.md` |
| Swap Valuation | `chapter_14/03-interest-rate-swaps.md`, `chapter_14/04-currency-swaps.md` |
| Portfolio Returns | `chapter_15/03-exchange-rate-effects.md`, `chapter_15/07-formulas-and-calculations.md` |
| APV Model | `chapter_18/02-adjusted-present-value-model.md` |
| Netting Calculations | `chapter_19/03-netting-systems.md` |
| Banker's Acceptance | `chapter_20/05-bankers-acceptance.md` |
| VAT/Transfer Pricing | `chapter_21/02-types-of-taxation.md`, `chapter_21/05-transfer-pricing.md` |

---

## Part 2: FX Markets & Parity Conditions

### Exchange Rate Quotations
```
Direct Quote (American): $/FC
Indirect Quote (European): FC/$

Conversion: Direct = 1 / Indirect
```

### Cross Rates
```
S(A/C) = S(A/B) × S(B/C)

Example: S(¥/$) = S(¥/€) × S(€/$)
```

### Triangular Arbitrage Test
```
If S(A/C) ≠ S(A/B) × S(B/C), arbitrage exists
```

### Bid-Ask Spread
```
Spread = (Ask - Bid) / Ask × 100%
```

### Forward Premium/Discount
```
Forward Premium = (F - S) / S × (360/days) × 100%

Annualized: [(F/S) - 1] × (360/n)
```

### Interest Rate Parity (IRP)
```
F/S = (1 + i_d) / (1 + i_f)

Forward Premium ≈ i_d - i_f
```

### Covered Interest Arbitrage Profit
```
Profit = S × (1 + i_f) × F - S × (1 + i_d)

No arbitrage if: F/S = (1 + i_d)/(1 + i_f)
```

### Purchasing Power Parity (PPP)
```
Absolute PPP: S = P_d / P_f

Relative PPP: (S_t - S_0)/S_0 = π_d - π_f

Expected Spot: E(S_t) = S_0 × [(1 + π_d)/(1 + π_f)]^t
```

### Real Exchange Rate
```
q = S × (P_f / P_d)

If q > 1: Foreign currency overvalued
If q < 1: Foreign currency undervalued
```

### Fisher Effects
```
Fisher Effect: i = r + E(π)

International Fisher Effect: (S_t - S_0)/S_0 = i_d - i_f

Forward Rate as Predictor: E(S_t) = F_t
```

---

## Part 2: Derivatives

### Futures Pricing
```
F = S × (1 + i_d)/(1 + i_f)

Same as IRP - futures converge to forward prices
```

### Option Intrinsic Value
```
Call: max(0, S - X)
Put: max(0, X - S)
```

### Put-Call Parity
```
C - P = S/(1 + i_f) - X/(1 + i_d)

Or: C + PV(X) = P + S
```

### Binomial Option Pricing
```
u = up factor, d = down factor (d = 1/u)
p = (1 + r - d)/(u - d)  [risk-neutral probability]

C = [p × C_u + (1-p) × C_d] / (1 + r)
```

### Black-Scholes for Currency Options
```
C = S × e^(-r_f×T) × N(d₁) - X × e^(-r_d×T) × N(d₂)

d₁ = [ln(S/X) + (r_d - r_f + σ²/2)T] / (σ√T)
d₂ = d₁ - σ√T
```

---

## Part 3: Exposure Management

### Forward Hedge (Receivable)
```
Home Currency Received = FC Receivable × Forward Rate
Certainty: 100%
```

### Money Market Hedge (Receivable)
```
1. Borrow PV of receivable in FC: FC/(1 + i_f)
2. Convert to home currency at spot: × S
3. Invest at home rate: × (1 + i_d)

Net Receipt = [FC/(1 + i_f)] × S × (1 + i_d)
```

### Options Hedge (Receivable)
```
Floor Value = FC × (Strike - Premium × e^(r×T))
Ceiling = Unlimited upside

Net Receipt = FC × max(S_T, X) - Premium × (1 + i_d)
```

### Break-Even Spot Rate
```
Break-even S_T where Options = Forward hedge
```

### Economic Exposure (Asset Exposure)
```
E(V) = α + β × S + ε

β = Cov(V, S) / Var(S)

β > 0: Home currency depreciation increases value
β < 0: Home currency depreciation decreases value
```

### Operating Exposure Hedge
```
Hedge Ratio = β × Asset Value / Spot Rate
```

---

## Part 4: Financial Markets

### LIBOR-Based Loan
```
Interest = Principal × (LIBOR + Spread) × (Days/360)
```

### Forward Rate Agreement (FRA)
```
Settlement = Notional × (Reference Rate - Contract Rate) × (Days/360)
             ───────────────────────────────────────────────────────
                         1 + Reference Rate × (Days/360)
```

### Bond Pricing (Eurobond)
```
P = Σ [C/(1+r)^t] + FV/(1+r)^n

Straight bonds: Annual coupons
Floating rate: LIBOR + spread, quarterly reset
```

### Interest Rate Swap Value
```
V_swap = PV(Fixed Payments) - PV(Floating Payments)

For fixed-rate payer: V = B_floating - B_fixed
```

### Currency Swap Value
```
V = S × B_foreign - B_domestic

Where B = Present value of remaining cash flows
```

### Dollar Return from Foreign Investment
```
R($) = R(local) + e + R(local) × e

Approximation: R($) ≈ R(local) + e

where e = (S_1 - S_0)/S_0
```

### Variance of Dollar Returns
```
Var(R$) = Var(R_local) + Var(e) + 2×Cov(R_local, e)
```

### Sharpe Ratio
```
Sharpe = (R_p - R_f) / σ_p
```

### Portfolio Variance (2 assets)
```
σ²_p = w₁²σ₁² + w₂²σ₂² + 2w₁w₂ρ₁₂σ₁σ₂
```

---

## Part 5: MNC Operations

### Adjusted Present Value (APV)
```
APV = NPV_all-equity + PV(Financing Side Effects)

Financing Side Effects:
+ Interest tax shields: Σ [Interest × Tax Rate / (1+r)^t]
+ Concessionary loan benefit: Face - PV at market rate
- Restricted remittance cost
+ Other tax benefits
```

### PPP-Based FX Forecast for Projects
```
S_t = S_0 × [(1 + π_domestic)/(1 + π_foreign)]^t
```

### Netting Transaction Reduction
```
Without Netting: N(N-1) transactions
Bilateral: N(N-1)/2 transactions
Multilateral: N-1 transactions

Savings = Transactions Reduced × Avg Amount × Transaction Cost %
```

### Precautionary Balance (Centralized)
```
σ_pool = √(σ₁² + σ₂² + ... + σₙ²)

For independent subsidiaries:
σ_pool < Σσᵢ (portfolio effect)
```

### Banker's Acceptance
```
Commission = Face Value × Rate × (Days/360)
Discount = Face Value × (Discount Rate) × (Days/360)
Net Proceeds = Face Value - Commission - Discount
```

### Value Added Tax (VAT)
```
VAT Payable = Output VAT - Input VAT
Output VAT = Sales × VAT Rate
Input VAT = Purchases × VAT Rate
```

### Transfer Pricing Tax Savings
```
Savings = ΔPrice × Quantity × (Tax_high - Tax_low)
```

### Foreign Tax Credit
```
Credit = min(Foreign Tax Paid, Domestic Tax on Foreign Income)
Excess Credit = Foreign Tax - Domestic Tax (if positive)
```

---

## Quick Formula Lookup by Application

### "What exchange rate should I use?"
- Current transaction → **Spot rate**
- Future obligation → **Forward rate** or **Expected spot** (PPP)
- Arbitrage analysis → **Compare IRP, PPP, Fisher**

### "How do I hedge this?"
- Known future CF → **Forward** (certainty) or **Money market** (compare)
- Uncertain CF → **Options**
- Long-term, multiple currencies → **Swaps**
- Operations → **Operational hedging** (matching, shifting)

### "Is there an arbitrage opportunity?"
- FX markets → **Triangular arbitrage** test
- Money markets → **Covered interest arbitrage** test
- Forwards → **IRP deviation** test

### "How do I value this project?"
- Foreign project → **APV model** at parent perspective
- Multiple currencies → **Convert CFs at forecasted rates**
- Tax effects → **Add as financing side effects**
