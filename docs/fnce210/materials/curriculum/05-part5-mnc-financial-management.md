# Part 5: Financial Management of the Multinational Firm (Chapters 18-21)

## Executive Summary

Part 5 integrates prior concepts into MNC financial decision-making: **capital budgeting** (Chapter 18), **cash management** (Chapter 19), **trade finance** (Chapter 20), and **international taxation** (Chapter 21). A critical theme is the **OECD BEPS 2.0 and Pillar Two (15% global minimum tax)**.

---

# Chapter 18: International Capital Budgeting

## Learning Objectives

1. **Apply APV model** - Evaluate foreign projects from parent perspective
2. **Estimate future exchange rates** - PPP-based forecasting
3. **Analyze risk** - Discount rate adjustments, sensitivity analysis
4. **Evaluate real options** - Value of managerial flexibility
5. **Incorporate political/country risk** - Cash flow and rate adjustments

## Core Concepts

### Adjusted Present Value (APV) Framework

**Why APV for International Projects:**
- Separates base-case value from financing effects
- Handles complex tax situations (multiple jurisdictions)
- Captures value from concessionary financing
- Manages restricted funds explicitly

**Lessard's APV Model:**
```
APV = PV(After-tax OCF)              at K_ud (unlevered cost of capital)
    + PV(Depreciation tax shields)    at i_d (domestic risk-free)
    + PV(Interest tax shields)        at i_d
    + PV(Terminal value)              at K_ud
    + PV(Concessionary loan benefit)  at i_d
    - Initial investment (I_0)
    + Restricted funds released
```

**Component Breakdown:**

| Component | Discount Rate | Tax Treatment |
|-----------|---------------|---------------|
| Operating Cash Flows | K_ud (12-20% typical) | After local tax |
| Depreciation Tax Shield | i_d (domestic risk-free) | Additional cash saving |
| Interest Tax Shield | i_d | If debt financed |
| Terminal Value | K_ud | Repatriated value |
| Concessionary Loan | i_d | Present value of subsidy |

**Worked Example: Centralia Corporation**

**Project Data:**
- Investment: €12 million
- Project life: 5 years
- Annual operating CF: €4 million (before tax)
- Local tax rate: 35%
- Depreciation: €2.4 million/year (straight-line)
- K_ud: 18%
- i_d (US risk-free): 5%
- S_0: $1.10/€
- US inflation: 3%, Euro inflation: 2%

**Step 1: PPP-Based Exchange Rate Forecasting**
```
S_t = S_0 × [(1 + π_US)/(1 + π_EUR)]^t

S_1 = 1.10 × (1.03/1.02)^1 = $1.1108
S_2 = 1.10 × (1.03/1.02)^2 = $1.1217
S_3 = 1.10 × (1.03/1.02)^3 = $1.1327
S_4 = 1.10 × (1.03/1.02)^4 = $1.1438
S_5 = 1.10 × (1.03/1.02)^5 = $1.1550
```

**Step 2: Calculate Operating Cash Flows (in $ at forecasted rates)**
```
Annual OCF (after local tax) = €4M × (1 - 0.35) = €2.6M

Year 1: €2.6M × $1.1108 = $2.888M
Year 2: €2.6M × $1.1217 = $2.916M
Year 3: €2.6M × $1.1327 = $2.945M
Year 4: €2.6M × $1.1438 = $2.974M
Year 5: €2.6M × $1.1550 = $3.003M
```

**Step 3: PV of Operating Cash Flows at K_ud = 18%**
```
PV(OCF) = $2.888/1.18 + $2.916/1.18² + $2.945/1.18³ + $2.974/1.18⁴ + $3.003/1.18⁵
        = $2.447 + $2.093 + $1.791 + $1.532 + $1.312
        = $9.175M
```

**Step 4: PV of Depreciation Tax Shields**
```
Annual tax shield = €2.4M × 0.35 = €0.84M
Discount at i_d = 5%

PV(Dep TS) = Σ(€0.84M × S_t) / (1.05)^t
           ≈ $4.0M (present value of 5 years of shields)
```

**Step 5: APV Calculation**
```
APV = PV(OCF) + PV(Dep TS) - I_0
    = $9.175M + $4.0M - ($12M × 1.10)
    = $9.175M + $4.0M - $13.2M
    = -$0.025M

Project is approximately NPV-neutral at parent level
```

### Parent vs. Subsidiary Perspective

| Parent NPV | Subsidiary NPV | Decision |
|------------|----------------|----------|
| > 0 | > 0 | **Accept** |
| < 0 | < 0 | **Reject** |
| < 0 | > 0 | **Reject** (parent controls capital) |
| > 0 | < 0 | Review assumptions (unusual) |

**Why Perspectives Differ:**
- Different tax rates
- Blocked funds (cannot repatriate)
- Withholding taxes on remittances
- Transfer pricing constraints
- Currency restrictions

### PPP-Based Exchange Rate Forecasting

```
S_t = S_0 × [(1 + π_domestic)/(1 + π_foreign)]^t

Where:
- S_t = Forecasted spot rate at time t
- S_0 = Current spot rate
- π_domestic = Domestic (parent country) inflation
- π_foreign = Foreign (project country) inflation
```

**Example:**
```
S_0 = $1.10/€
US inflation = 3%
Eurozone inflation = 2%

5-year forecast:
S_5 = $1.10 × (1.03/1.02)^5 = $1.10 × 1.050 = $1.155/€
```

### Real Options in International Projects

| Option Type | Definition | When Valuable |
|-------------|------------|---------------|
| Timing | Right to delay | High uncertainty |
| Growth | Right to expand | Large potential markets |
| Abandonment | Right to exit | Downside scenarios |
| Switching | Input/output flexibility | Multiple alternatives |

## Contemporary Updates

### Political Risk Quantification (2024-2025)

**Country Risk Premium:**
```
K_ud_adjusted = K_ud_base + CRP
CRP = Sovereign Default Spread × (Equity Vol / Bond Vol)
```

**Typical CRP Ranges:**
| Category | CRP Range |
|----------|-----------|
| Developed markets | 0-1% |
| Emerging (stable) | 2-4% |
| Emerging (volatile) | 4-7% |
| Frontier | 7-12%+ |

**Sanctions Considerations:**
- OFAC compliance screening
- Secondary sanctions exposure
- Currency restrictions
- Asset freezing risk

### Real Options Case Study

**Pharmaceutical in India:**
- Favorable regulatory (40% prob): NPV = $50M
- Unfavorable (60% prob): NPV = -$20M
- Expected NPV: $8M

**With Timing Option (wait 1 year):**
- If favorable: $50M/1.12 = $44.6M
- If unfavorable: $0
- Option Value: 0.40 × $44.6M = $17.8M
- **Value of Waiting: $9.8M**

---

# Chapter 19: Multinational Cash Management

## Learning Objectives

1. **Design netting systems** - Bilateral and multilateral
2. **Establish centralized depositories** - Funds mobilization
3. **Apply portfolio theory** - Optimize precautionary balances
4. **Analyze leading/lagging** - Cash repositioning
5. **Evaluate treasury technology** - Real-time payments

## Core Concepts

### Netting Systems

**Why Netting Matters:**
- Reduces FX transactions (and costs)
- Minimizes currency exposure
- Centralizes treasury operations
- Improves cash visibility

| System | Max Transactions | Formula | Best For |
|--------|-----------------|---------|----------|
| No Netting | N(N-1) | All bilateral | Small MNCs |
| Bilateral | N(N-1)/2 | Net each pair | Medium complexity |
| Multilateral | N-1 | Net all centrally | Large MNCs |

**Comprehensive Netting Example (N=4 subsidiaries):**

**Intercompany Payment Matrix ($ thousands):**

| From \ To | US | UK | Germany | France | Total Payable |
|-----------|-----|-----|---------|--------|---------------|
| **US** | - | 100 | 80 | 50 | 230 |
| **UK** | 60 | - | 40 | 30 | 130 |
| **Germany** | 90 | 70 | - | 60 | 220 |
| **France** | 80 | 50 | 100 | - | 230 |
| **Total Receivable** | 230 | 220 | 220 | 140 | **810** |

**Without Netting:**
```
Transactions: N(N-1) = 4(3) = 12 transfers
Total funds transferred: $810,000
Cost @ 0.5%: $4,050
```

**With Multilateral Netting:**
```
Net Position per entity:
- US: Receivable $230 - Payable $230 = $0 (balanced)
- UK: Receivable $220 - Payable $130 = +$90 (net receiver)
- Germany: Receivable $220 - Payable $220 = $0 (balanced)
- France: Receivable $140 - Payable $230 = -$90 (net payer)

Settlement:
- France pays $90 to netting center
- Netting center pays $90 to UK

Transactions: 2 (N-1 at most)
Net funds: $90,000
Cost @ 0.5%: $450
```

**Summary:**
| System | Transactions | Funds | Cost | Savings |
|--------|--------------|-------|------|---------|
| No Netting | 12 | $810,000 | $4,050 | - |
| Bilateral | 6 | ~$200,000 | $1,000 | 75% |
| Multilateral | 2 | $90,000 | $450 | **89%** |

### Portfolio Theory for Precautionary Balances

**Concept:** Centralized cash management reduces total precautionary balances due to diversification.

**Formula (assuming independent cash needs):**
```
Decentralized: Total = σ_1 + σ_2 + ... + σ_N (sum of individual buffers)
Centralized: Total = √(σ_1² + σ_2² + ... + σ_N²) (portfolio effect)
```

**Worked Example (Teltrex Corporation):**

| Subsidiary | Mean Cash Need | Std Dev (σ) | 3σ Buffer |
|------------|----------------|-------------|-----------|
| A | $100K | $40K | $120K |
| B | $150K | $65K | $195K |
| C | $80K | $100K | $300K |
| **Total** | **$330K** | - | - |

**Decentralized Approach:**
```
Each subsidiary holds 3σ buffer
Total buffer = $120K + $195K + $300K = $615,000
```

**Centralized Approach:**
```
Portfolio σ = √($40K² + $65K² + $100K²)
            = √(1,600 + 4,225 + 10,000) K²
            = √15,825 K²
            = $125.8K

Central buffer (3σ) = 3 × $125.8K = $377,400
```

**Savings:**
```
Reduction = $615,000 - $377,400 = $237,600
Percentage = 38.6%
```

**Note:** Savings are even larger if cash needs are negatively correlated across subsidiaries.

## Contemporary Updates

### Treasury Management Systems and Fintech

| Platform Type | Features | Examples |
|---------------|----------|----------|
| TMS | Cash forecasting, bank connectivity | Kyriba, SAP TRM |
| Virtual Accounts | Pooling, zero-balancing | Major bank services |
| Real-time Payments | Instant cross-border | SWIFT gpi, Ripple |
| Open Banking APIs | Real-time visibility | Plaid Treasury |

**SWIFT gpi:**
- End-to-end payment tracking
- Same-day use of funds in most corridors
- Fee transparency throughout

**ISO 20022 Migration (2022-2025):**
- New global messaging standard
- Richer structured data
- Improved compliance screening

### Liquidity Under Sanctions

| Risk Type | Mitigation |
|-----------|------------|
| Blocked conversion | Pre-position hard currencies |
| Bank de-risking | Diversify banking relationships |
| Payment routing | Alternative corridors |
| Correspondent access | Direct clearing bank relationships |

---

# Chapter 20: International Trade Finance

## Learning Objectives

1. **Trace document flow** - 16-step trade transaction
2. **Analyze letters of credit** - Counterparty risk mitigation
3. **Calculate banker's acceptance yields** - Exporter and bank perspectives
4. **Compare forfaiting vs. B/As** - Different financing needs
5. **Evaluate supply chain finance** - Fintech innovations

## Core Concepts

### Letter of Credit Types

| Type | Description | Risk Level |
|------|-------------|------------|
| Irrevocable | Cannot modify without consent | Standard |
| Confirmed | Second bank guarantees | Lower |
| Sight | Payment on presentation | Immediate |
| Usance/Time | Future payment | Credit extended |
| Standby | Guarantee only | Backup |

### Banker's Acceptance Calculations

**Key Formulas:**
```
Commission = FV × Rate × (Days/360)
Amount if Discount = FV × [1 - ((BA Rate + Commission) × Days/360)]
BEY = (FV/Price - 1) × (365/Days)
```

### Forfaiting vs. B/As

| Feature | B/A | Forfaiting |
|---------|-----|-----------|
| Term | 30-180 days | 3-7 years |
| Use | Short-term trade | Capital goods |
| Recourse | May have | Without recourse |
| Instrument | Single draft | Series of notes |

## Contemporary Updates

### Supply Chain Finance Platforms

| Type | Mechanism | Examples |
|------|-----------|----------|
| Reverse Factoring | Buyer initiates | Taulia, C2FO, PrimeRevenue |
| Dynamic Discounting | Early pay for discount | Coupa, SAP Ariba |
| Inventory Finance | Tied to goods | Bolero, essDOCS |
| PO Finance | Pre-shipment WC | BlueVine, Fundbox |

### Blockchain in Trade Finance

| Platform | Status | Features |
|----------|--------|----------|
| Contour | Operational | Digital L/C, 14 major banks |
| Marco Polo | Operational | 30+ banks network |
| TradeLens | Discontinued 2022 | Lessons learned |

**Benefits:**
- Single source of truth
- Days to hours processing
- Lower fraud risk
- Smart contract automation

### Trade Finance Gap

**Global Gap:** Estimated $1.7-2.5 trillion (WTO/ADB)

**Solutions:**
1. MDB guarantees
2. Fintech cost reduction
3. ICC rules updates (URDG 758, UCP 600)
4. Digital document standards (UNCITRAL MLETR)

---

# Chapter 21: International Tax Environment and Transfer Pricing

## Learning Objectives

1. **Apply foreign tax credit** - Direct and indirect, excess credit limitations
2. **Design transfer pricing** - Arm's-length compliance
3. **Navigate OECD BEPS 2.0** - Pillar Two 15% minimum tax
4. **Analyze US tax provisions** - GILTI, FDII, BEAT
5. **Evaluate organizational structures** - Tax efficiency

## Core Concepts

### Tax Neutrality Principles

| Principle | Definition |
|-----------|------------|
| Capital-Export Neutrality | Tax shouldn't distort global allocation |
| National Neutrality | Same rate on domestic and foreign income |
| Capital-Import Neutrality | Foreign subs face same tax as local firms |

### Foreign Tax Credit

**Limitation:**
```
Maximum FTC = Foreign Source Income × US Tax Rate
```

### Transfer Pricing

**Key Formula:**
```
Tax Savings = (High Price - Low Price) × (High Rate - Low Rate)
```

**Arm's-Length Methods:**
1. Comparable Uncontrolled Price (CUP) - Best
2. Resale Price
3. Cost-Plus
4. Profit Split
5. Comparable Profits

## CRITICAL UPDATE: OECD BEPS 2.0 Framework

### Pillar One: Reallocation of Taxing Rights

- Applies to MNCs with >EUR 20B revenue and >10% profitability
- Reallocates 25% of residual profits to market jurisdictions
- Amount A: New taxing right for market countries
- Amount B: Fixed return for baseline distribution

### Pillar Two: Global Minimum Tax (15%)

| Component | Description | Effective |
|-----------|-------------|-----------|
| **Income Inclusion Rule (IIR)** | Parent pays top-up on low-taxed sub | 2024 |
| **Undertaxed Profits Rule (UTPR)** | Denies deductions if IIR not applied | 2025 |
| **QDMTT** | Countries collect top-up domestically | 2024 |

**Scope:** MNCs with >EUR 750M consolidated revenue

**ETR Calculation:**
```
ETR = Covered Taxes / GloBE Income (per jurisdiction)
If ETR < 15%, Top-Up Tax = (15% - ETR) × Excess Profit
```

**Substance-Based Income Exclusion (SBIE):**
```
Excluded = 5% × Payroll + 5% × Tangible Assets
```

### US Tax Provisions (TCJA and Beyond)

**GILTI (Global Intangible Low-Taxed Income):**
```
GILTI = Net CFC Tested Income - (10% × QBAI)
```
- 50% deduction available → 10.5% effective rate
- After 2025: 37.5% deduction → 13.125% rate

**FDII (Foreign-Derived Intangible Income):**
- 37.5% deduction → 13.125% effective rate
- Incentive for US export of IP-derived income

**BEAT (Base Erosion Anti-Abuse Tax):**
- Alternative minimum tax on deductible payments to foreign related parties
- Rate: 10% (12.5% starting 2026)
- Applies if base erosion payments >3% of deductions

### Digital Services Taxes

| Country | Rate | Threshold |
|---------|------|-----------|
| France | 3% | EUR 750M global / EUR 25M France |
| UK | 2% | GBP 500M global / GBP 25M UK |
| Italy | 3% | EUR 750M global / EUR 5.5M Italy |
| Canada | 3% | CAD 1.1B global / CAD 20M Canada |

**Pillar One intended to replace unilateral DSTs**

### Transfer Pricing Documentation (OECD Three-Tier)

| Document | Content | Filing |
|----------|---------|--------|
| Master File | Global overview, TP policies | Each jurisdiction |
| Local File | Detailed local transactions | Each jurisdiction |
| CbCR | Revenue, profit, taxes by country | Parent jurisdiction |

### Pillar Two Case Study

**US MNC with Ireland subsidiary (12.5% rate):**

**Pre-Pillar Two:**
- Subsidiary earns $100M
- Irish tax: $12.5M
- No US tax on dividends (100% DRD)
- **Effective rate: 12.5%**

**Post-Pillar Two:**
- ETR: 12.5% (below 15%)
- Top-Up: (15% - 12.5%) × $100M = $2.5M
- **Effective rate: 15%**

**Strategic Responses:**
1. Accept 15% as new floor
2. Increase substance (SBIE reduces top-up)
3. Restructure to higher-tax jurisdictions
4. Re-evaluate holding structure optimality

---

# Part 5 Key Formulas Reference

| Topic | Formula |
|-------|---------|
| PPP FX forecast | S_t = S_0 × [(1+π_d)/(1+π_f)]^t |
| Risk-neutral prob | q = [(1+i_d)/(1+i_f) - d]/(u-d) |
| Netting (no) | N(N-1) transactions |
| Netting (bilateral) | N(N-1)/2 transactions |
| Netting (multilateral) | N-1 transactions |
| Portfolio precautionary | σ_p = √(Σσ_i²) |
| B/A discount | FV × [1 - (Rate × Days/360)] |
| BEY | (FV/Price - 1) × (365/Days) |
| FTC limit | Foreign Income × US Rate |
| TP savings | ΔPrice × ΔRate |
| Pillar Two top-up | (15% - ETR) × Excess Profit |
| GILTI | CFC Income - (10% × QBAI) |

---

# Part 5 Cross-Chapter Connections

```
Part 2 (FX Markets)          Part 3 (Exposure)           Part 4 (Financial Markets)
        |                           |                              |
        v                           v                              v
   Ch 6: PPP for              Ch 8-10: FX exposure         Ch 11-12: Banking
   FX forecasting             affects project CFs           and bond financing
        |                           |                              |
        +---------------------------+------------------------------+
                                    |
                                    v
                    Part 5: MNC Financial Management
        +----------------------------------------------------------+
        |                                                          |
        v                                                          v
   Ch 18: Capital Budgeting                              Ch 21: Tax Planning
   - APV uses PPP forecasts                              - Transfer pricing
   - Exposure affects CFs                                - BEPS compliance
   - Financing from Ch 11-12                             - FTC calculations
        |                                                          |
        +----------------------+----------------------+------------+
                               |                      |
                               v                      v
                    Ch 19: Cash Management    Ch 20: Trade Finance
                    - Netting, pooling       - L/C, B/A, forfaiting
                    - Precautionary balances - Supply chain finance
```

---

# Practice Problems

## Chapter 18: International Capital Budgeting

**Problem 1:** A US company is evaluating a 3-year project in Mexico.

| Data | Value |
|------|-------|
| Initial investment | MXN 100 million |
| Annual operating CF (after local tax) | MXN 40 million |
| Current spot rate | MXN 17.00/$ |
| US inflation | 3% per year |
| Mexico inflation | 6% per year |
| Unlevered cost of capital (K_ud) | 15% |

Calculate the project APV from the parent (US) perspective.

**Solution:**

**Step 1: Forecast exchange rates using PPP**
```
S_t = S_0 × [(1 + π_US)/(1 + π_Mex)]^t

S_1 = 17.00 × (1.03/1.06)^1 = 17.00 × 0.9717 = 16.52 MXN/$
S_2 = 17.00 × (1.03/1.06)^2 = 17.00 × 0.9442 = 16.05 MXN/$
S_3 = 17.00 × (1.03/1.06)^3 = 17.00 × 0.9175 = 15.60 MXN/$
```

**Step 2: Convert cash flows to USD**
```
Year 1: MXN 40M ÷ 16.52 = $2.422M
Year 2: MXN 40M ÷ 16.05 = $2.492M
Year 3: MXN 40M ÷ 15.60 = $2.564M
```

**Step 3: Calculate PV of operating cash flows**
```
PV = $2.422/1.15 + $2.492/1.15² + $2.564/1.15³
   = $2.106 + $1.885 + $1.686
   = $5.677M
```

**Step 4: Calculate APV**
```
Initial investment in USD = MXN 100M ÷ 17.00 = $5.882M

APV = PV(OCF) - I_0
    = $5.677M - $5.882M
    = -$0.205M

Project has negative NPV from parent perspective.
```

## Chapter 19: Cash Management

**Problem 2:** An MNC has 3 subsidiaries with the following intercompany payments ($ thousands):

| From \ To | A | B | C |
|-----------|-----|-----|-----|
| A | - | 50 | 80 |
| B | 30 | - | 60 |
| C | 70 | 40 | - |

a) How many transactions without netting?
b) Calculate each subsidiary's net position with multilateral netting
c) How many transactions with multilateral netting?

**Solution:**

a) Without netting: N(N-1) = 3(2) = 6 transactions

b) Net positions:
```
A: Receives (30 + 70) - Pays (50 + 80) = 100 - 130 = -$30K (net payer)
B: Receives (50 + 40) - Pays (30 + 60) = 90 - 90 = $0 (balanced)
C: Receives (80 + 60) - Pays (70 + 40) = 140 - 110 = +$30K (net receiver)
```

c) With multilateral netting: 2 transactions (A pays $30K to netting center; center pays $30K to C)

## Chapter 20: Trade Finance

**Problem 3:** A US exporter sells $1 million of equipment to a Brazilian buyer with 180-day payment terms. The exporter's bank offers to create a banker's acceptance with:
- Face value: $1,000,000
- B/A discount rate: 5.00% (annual)
- Bank commission: 1.00% (annual)

Calculate:
a) The discount amount
b) The net proceeds to the exporter
c) The bond-equivalent yield (BEY) to the investor

**Solution:**

a) Discount amount:
```
Total discount rate = 5.00% + 1.00% = 6.00%
Discount = FV × Rate × (Days/360)
         = $1,000,000 × 0.06 × (180/360)
         = $1,000,000 × 0.06 × 0.5
         = $30,000
```

b) Net proceeds:
```
Proceeds = Face Value - Discount
         = $1,000,000 - $30,000
         = $970,000
```

c) Bond-equivalent yield:
```
BEY = (FV/Price - 1) × (365/Days)
    = ($1,000,000/$970,000 - 1) × (365/180)
    = (1.0309 - 1) × 2.028
    = 0.0309 × 2.028
    = 6.27%
```

## Chapter 21: International Taxation

**Problem 4:** A US MNC has an Irish subsidiary with the following data:

| Item | Value |
|------|-------|
| GloBE Income (Ireland) | €80 million |
| Covered Taxes (Ireland) | €10 million |
| Payroll in Ireland | €20 million |
| Tangible Assets in Ireland | €50 million |

Calculate the Pillar Two top-up tax, if any.

**Solution:**

**Step 1: Calculate Effective Tax Rate (ETR)**
```
ETR = Covered Taxes / GloBE Income
    = €10M / €80M
    = 12.5%
```

**Step 2: Calculate Substance-Based Income Exclusion (SBIE)**
```
SBIE = 5% × Payroll + 5% × Tangible Assets
     = 0.05 × €20M + 0.05 × €50M
     = €1M + €2.5M
     = €3.5M
```

**Step 3: Calculate Excess Profit**
```
Excess Profit = GloBE Income - SBIE
              = €80M - €3.5M
              = €76.5M
```

**Step 4: Calculate Top-Up Tax**
```
Top-Up Tax = (15% - ETR) × Excess Profit
           = (15% - 12.5%) × €76.5M
           = 2.5% × €76.5M
           = €1.9125M

Top-Up Tax ≈ €1.91 million
```

**Result:** The Irish subsidiary owes a top-up tax of approximately €1.91 million to bring the effective rate to 15%.
