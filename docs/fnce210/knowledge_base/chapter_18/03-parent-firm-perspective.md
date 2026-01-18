# Capital Budgeting from the Parent Firm's Perspective

## Introduction

The APV model as stated in Equation 18.6 is not directly useful for a MNC analyzing a foreign capital expenditure from the parent's perspective. This section develops **Lessard's APV Model**, which adapts the basic APV framework for international capital budgeting by:

1. Converting foreign currency cash flows to the parent's home currency
2. Using appropriate domestic discount rates
3. Incorporating special cash flows unique to international projects

---

## Why the Parent's Perspective Matters

### Divergence Between Parent and Subsidiary Views

It is possible that a project may have:
- **Positive APV from the subsidiary's perspective**, but
- **Negative APV from the parent's perspective**

This divergence can occur when:
- Cash flows are **blocked by the host country** from being legally remitted to the parent
- **Extra taxes** are imposed by the host country on foreign exchange remittances
- Exchange rate movements adversely affect the converted value of cash flows

### The Shareholder Wealth Principle

If we assume:
- The MNC owns the foreign subsidiary
- Domestic shareholders own the MNC parent

Then **the currency of the parent firm is what matters** because cash flows must be converted to that currency to benefit the shareholders whose wealth the MNC is attempting to maximize.

---

## Lessard's APV Model for International Projects

Donald Lessard (1985) developed an APV model suitable for analyzing foreign capital expenditures. The model is:

$$APV = \sum_{t=1}^{T} \frac{\bar{S}_t OCF_t(1-\tau)}{(1+K_{ud})^t} + \sum_{t=1}^{T} \frac{\bar{S}_t \tau D_t}{(1+i_d)^t} + \sum_{t=1}^{T} \frac{\bar{S}_t \tau I_t}{(1+i_d)^t} + \frac{\bar{S}_T TV_T}{(1+K_{ud})^T}$$

$$- S_0 C_0 + S_0 RF_0 + S_0 CL_0 - \sum_{t=1}^{T} \frac{\bar{S}_t LP_t}{(1+i_d)^t} \tag{18.7}$$

### Variable Definitions

| Variable | Definition |
|----------|------------|
| $\bar{S}_t$ | Expected spot exchange rate in year $t$ (domestic/foreign) |
| $S_0$ | Current spot exchange rate |
| $OCF_t$ | Operating cash flow in foreign currency |
| $D_t$ | Depreciation expense in foreign currency |
| $I_t$ | Interest expense in foreign currency |
| $TV_T$ | Terminal value in foreign currency |
| $C_0$ | Initial investment in foreign currency |
| $RF_0$ | Restricted funds freed up by the project |
| $CL_0$ | Concessionary loan amount |
| $LP_t$ | Concessionary loan payment in year $t$ |
| $K_{ud}$ | All-equity cost of capital in domestic currency |
| $i_d$ | Borrowing rate in domestic currency |
| $\tau$ | Marginal corporate tax rate of host country |

---

## Key Features of Lessard's Model

### 1. Currency Conversion

All cash flows are:
- Denominated in the **foreign currency**
- Converted to the **parent's home currency** at expected spot exchange rates $\bar{S}_t$

### 2. Tax Rate Selection

The marginal corporate tax rate $\tau$ is the **tax rate of the host country** (where the subsidiary is incorporated) because the model assumes:
- The parent's home country follows a **territorial tax system**
- A **100% dividend exemption** is allowed on repatriated foreign source income

> **Note**: Under a territorial system, if the parent's tax rate exceeds the host country's rate, no additional taxes are due when income is repatriated.

### 3. Discount Rates

Each discount rate has subscript $d$ (domestic), indicating that once foreign cash flows are converted to home currency, **domestic discount rates** are appropriate:

| Cash Flow | Discount Rate |
|-----------|---------------|
| Operating cash flows | $K_{ud}$ |
| Terminal value | $K_{ud}$ |
| Depreciation tax shields | $i_d$ |
| Interest tax shields | $i_d$ |
| Loan payments | $i_d$ |

---

## Operating Cash Flows ($OCF_t$)

### Remittable Cash Flows Only

In Equation 18.7, $OCF_t$ represents only the portion of operating cash flows that:
- Are available for remittance
- **Can be legally remitted** to the parent firm

### Exclusions

**Do NOT include:**
- Cash flows **blocked** by the host government from repatriation
- Cash flows repatriated through **circumventing restrictions** (illegal or questionable methods)

Blocked funds provide no benefit to parent firm shareholders and are not relevant to the analysis from the parent's perspective.

---

## Incremental Revenue and Operating Costs

### The Cannibalization Problem

When evaluating $OCF_t$, include only **incremental** revenues and operating costs.

**Example: Manufacturing Facility Replacing Sales Affiliate**

A MNC currently has a sales affiliate supplied by the parent. If a manufacturing facility is built:

| Scenario | Incremental Revenue Treatment |
|----------|------------------------------|
| New facility increases total sales | Count the increment over old sales |
| New facility **cannibalizes** existing sales | Subtract lost sales from new facility revenue |
| Sales would be lost anyway (e.g., to competitor) | Count entire new facility sales as incremental |

### Lost Sales Definition

**Lost sales** occur when a new project cannibalizes part of an existing project. The new project's incremental revenue is:

$$Incremental\ Revenue = New\ Facility\ Revenue - Lost\ Sales\ from\ Existing\ Operations$$

---

## Special Cash Flow Terms

### 1. Restricted Funds ($S_0 RF_0$)

**Definition**: Accumulated funds from existing operations in the foreign country that are freed up by the proposed project.

These funds become available **only because of** the proposed project and can offset a portion of the initial capital outlay.

**Examples of restricted funds:**
- Funds whose use is restricted by exchange controls
- Funds on which additional taxes would be due in the parent country if remitted

**Calculation:**
$$RF_0 = Face\ Value\ of\ Restricted\ Funds - Present\ Value\ in\ Next\ Best\ Alternative$$

### 2. Concessionary Loan ($S_0 CL_0$)

**Definition**: Below-market-rate financing offered by the host country to attract foreign investment and create employment.

**Why host countries offer concessionary loans:**
- Attract economic development
- Create employment for citizens
- Promote technology transfer

**Benefit to MNC:**
$$Benefit = S_0 CL_0 - \sum_{t=1}^{T} \frac{\bar{S}_t LP_t}{(1+i_d)^t}$$

Where:
- $S_0 CL_0$ = Face value of concessionary loan in home currency
- $\sum \frac{\bar{S}_t LP_t}{(1+i_d)^t}$ = PV of loan payments at normal borrowing rate

**Intuition**: The loan payments, when discounted at the higher normal rate, yield a present value less than the face amount. This difference represents a **subsidy** from the host country.

---

## Borrowing Capacity and Interest Tax Shields

### The Borrowing Capacity Concept

When a capital project is undertaken:
- The firm's asset base increases
- The firm can handle **more debt** in its capital structure
- **Borrowing capacity** has increased because of the project

### Key Principles

1. **Investment and financing decisions are separate**
2. There is an **optimal capital structure** for the firm
3. Each project is **not** financed with optimal portions of debt and equity individually
4. In the **long run**, the firm maintains its optimal capital structure overall

### Calculating Interest Tax Shields

The interest tax shield term $\bar{S}_t \tau I_t$ recognizes tax shields from the **borrowing capacity created by the project**, regardless of how the project is actually financed.

**Why this approach?**
- Handling tax shields any other way would **bias the APV**:
  - Favorably if financed with more debt than optimal
  - Unfavorably if financed with less debt than optimal

### Treatment of Concessionary Loans

The **benefit of concessionary loans** (which depend on making the investment) is recognized in a **separate term**, not in the interest tax shields.

This is especially important in international capital budgeting because of the **frequency of large concessionary loans**.

---

## Summary Table: APV Components

| Component | Term | Source of Value |
|-----------|------|-----------------|
| Operating cash flows | $\frac{\bar{S}_t OCF_t(1-\tau)}{(1+K_{ud})^t}$ | Core project operations |
| Depreciation tax shields | $\frac{\bar{S}_t \tau D_t}{(1+i_d)^t}$ | Tax deductibility of depreciation |
| Interest tax shields | $\frac{\bar{S}_t \tau I_t}{(1+i_d)^t}$ | Tax deductibility of interest |
| Terminal value | $\frac{\bar{S}_T TV_T}{(1+K_{ud})^T}$ | Residual value at project end |
| Initial investment | $-S_0 C_0$ | Capital outlay (negative) |
| Restricted funds | $+S_0 RF_0$ | Release of blocked funds |
| Concessionary loan benefit | $S_0 CL_0 - \sum \frac{\bar{S}_t LP_t}{(1+i_d)^t}$ | Below-market financing subsidy |

---

## Generality of the APV Model

### Flexibility for Additional Terms

Lessard's APV model includes many terms for cash flows frequently encountered in foreign projects. However, **not all possible terms** are included in Equation 18.7.

The analyst can incorporate **additional terms** for specific cash flows encountered in a particular analysis.

### Additional Cash Flows to Consider

1. **Tax savings or deferrals from multinational operations**
   - Shifting revenues/expenses among affiliates to lower taxes
   - Combining profits from low- and high-tax environments
   - Reinvesting profits in low-tax countries

2. **Repatriation of blocked funds**
   Through:
   - Interaffiliate transfer pricing strategies
   - Licensing arrangements
   - Royalty agreements

### Handling Uncertain Cash Flows

For difficult-to-estimate cash flows (tax savings, blocked fund repatriation):
- Discount at the **all-equity rate** (since they exist regardless of financing)
- It may be difficult to estimate their size or duration accurately

### The Two-Stage Approach

One major benefit of the APV framework:

1. **First**: Analyze the capital expenditure as if difficult cash flows **did not exist**
2. **Second**: If APV is negative, calculate how large additional cash flows need to be to make APV positive
3. **Third**: Estimate whether these other cash inflows will likely be that large

This approach provides clear breakeven analysis for uncertain components.

---

## Decision Framework

### NPV Perspective Combinations

| Parent NPV | Subsidiary NPV | Decision |
|------------|----------------|----------|
| > 0 | > 0 | **Accept** (clear decision) |
| < 0 | < 0 | **Reject** (clear decision) |
| < 0 | > 0 | **Reject** (parent view controls) |
| > 0 | < 0 | **Review assumptions** carefully |

> **Important**: When NPV_parent > 0 but NPV_subsidiary < 0, the firm should carefully review assumptions to ensure consistency between analyses before investing.

---

## Cross-References

- **Previous Section**: [02-adjusted-present-value-model.md](02-adjusted-present-value-model.md) - Basic APV model
- **Next Section**: [04-exchange-rate-estimation.md](04-exchange-rate-estimation.md) - Forecasting exchange rates
- **Chapter 16**: Foreign Direct Investment motivations
- **Chapter 17**: Cost of capital for MNCs
- **Chapter 19**: Transfer pricing, licensing, royalty agreements
- **Chapter 21**: International taxation, withholding taxes, foreign tax credits

---

## World Bank Resource

The World Bank website (www.worldbank.org) provides information on:
- Doing business in the developing world
- Financing instruments available for international projects

---

*Key Equation for Reference:*
- Lessard's International APV Model: Equation 18.7
