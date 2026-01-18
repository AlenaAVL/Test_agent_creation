# The Adjusted Present Value (APV) Model

## Introduction

The Adjusted Present Value (APV) model is an extension of the NPV technique that is particularly well-suited for analyzing capital expenditures with complex financing arrangements. The APV methodology facilitates the analysis of special cash flows unique to international capital expenditures by separating operating cash flows from financing-related cash flows.

This section develops the APV model by analogy to the Modigliani-Miller equation for the value of a levered firm.

---

## Expanding the NPV Model

To develop the APV model, we substitute Equation 18.2f for $CF_t$ in Equation 18.1, which allows us to restate the NPV formula as:

$$NPV = \sum_{t=1}^{T} \frac{OCF_t(1-\tau)}{(1+K)^t} + \sum_{t=1}^{T} \frac{\tau D_t}{(1+K)^t} + \frac{TV_T}{(1+K)^T} - C_0 \tag{18.3}$$

This formulation separates:
- After-tax operating cash flows: $OCF_t(1-\tau)$
- Tax savings from depreciation: $\tau D_t$
- Terminal value: $TV_T$
- Initial investment: $C_0$

---

## The Modigliani-Miller Framework

### Value of a Levered Firm

In their famous 1963 article, Franco Modigliani and Merton Miller derived a theoretical statement for the market value of a **levered firm** ($V_l$) versus an equivalent **unlevered firm** ($V_u$):

$$V_l = V_u + \tau \cdot Debt \tag{18.4a}$$

**Key Insight**: The value of a levered firm exceeds the value of an equivalent unlevered firm by the present value of the tax shields from debt financing.

### Expanded Form

Assuming the firms are ongoing concerns and the debt is perpetual, Equation 18.4a can be expanded as:

$$\frac{NOI(1-\tau)}{K} = \frac{NOI(1-\tau)}{K_u} + \frac{\tau I}{i} \tag{18.4b}$$

**Where:**
- $i$ = the levered firm's borrowing rate
- $I$ = interest expense = $i \times Debt$
- $K_u$ = the **all-equity cost of equity** (cost of equity for a firm financed only with equity)

---

## Cost of Capital Relationships

### Weighted-Average Cost of Capital (WACC)

From Chapter 17, the WACC can be stated as:

$$K = (1-\lambda)K_l + \lambda i(1-\tau) \tag{18.5a}$$

**Where:**
- $K_l$ = cost of equity for a levered firm
- $\lambda$ = optimal debt ratio (Debt/Total Assets)
- $i$ = borrowing rate
- $\tau$ = marginal tax rate

### Modigliani-Miller WACC Relation

Modigliani and Miller showed that $K$ can be stated as:

$$K = K_u(1-\tau\lambda) \tag{18.5b}$$

**Mathematical Derivation**: To derive Equation 18.5b from 18.5a, one needs to know that:
$$K_l = K_u + (1-\tau)(K_u - i)\frac{Debt}{Equity}$$

### Implications of the M-M Framework

| Scenario | Debt Ratio | WACC | Firm Value |
|----------|------------|------|------------|
| All-equity firm | $\lambda = 0$ | $K = K_u$ | $V_l = V_u$ |
| Levered firm | $\lambda > 0$ | $K_u > K$ | $V_l > V_u$ |

**Key Result**: The value of a levered firm is greater than an equivalent unlevered firm earning the same NOI because the levered firm receives **tax savings from the tax deductibility of interest payments**.

---

## Example 18.1: Tax Savings from Interest Payments

### Exhibit 18.1: Comparison of Cash Flows Available to Investors

| Item | Levered Firm | Unlevered Firm |
|------|--------------|----------------|
| Revenue | $100 | $100 |
| Operating costs | -50 | -50 |
| **Net operating income** | **50** | **50** |
| Interest expense | -10 | -0 |
| Earnings before taxes | 40 | 50 |
| Taxes @ 40% | -16 | -20 |
| **Net income** | **24** | **30** |
| **Cash flow available to investors** | **$24 + $10 = $34** | **$30** |

### Analysis

- The levered firm pays only **$16 in taxes** versus **$20** for the unlevered firm
- Despite having lower net income ($24 vs. $30), the levered firm has **$34** available for investors versus **$30**
- The extra **$4** comes from the tax savings on the $10 before-tax interest payment:

$$Tax\ Savings = \tau \times I = 0.40 \times \$10 = \$4$$

> **Key Insight**: Interest payments to debtholders do not go to the government as taxes. This tax shield creates additional value for levered firms.

---

## The APV Model

### Derivation

By direct analogy to the Modigliani-Miller equation for an unlevered firm, we convert the NPV Equation 18.3 into the Adjusted Present Value (APV) model:

$$APV = \sum_{t=1}^{T} \frac{OCF_t(1-\tau)}{(1+K_u)^t} + \sum_{t=1}^{T} \frac{\tau D_t}{(1+i)^t} + \sum_{t=1}^{T} \frac{\tau I_t}{(1+i)^t} + \frac{TV_T}{(1+K_u)^T} - C_0 \tag{18.6}$$

### Components of the APV Model

| Component | Formula | Discount Rate | Risk Level |
|-----------|---------|---------------|------------|
| After-tax operating cash flows | $\frac{OCF_t(1-\tau)}{(1+K_u)^t}$ | $K_u$ (all-equity cost) | Higher (business risk) |
| Depreciation tax shields | $\frac{\tau D_t}{(1+i)^t}$ | $i$ (borrowing rate) | Lower (relatively certain) |
| Interest tax shields | $\frac{\tau I_t}{(1+i)^t}$ | $i$ (borrowing rate) | Lower (relatively certain) |
| Terminal value | $\frac{TV_T}{(1+K_u)^T}$ | $K_u$ (all-equity cost) | Higher (business risk) |
| Initial investment | $C_0$ | N/A | Certain (at time 0) |

---

## Value-Additivity Principle

The APV model is a **value-additivity approach** to capital budgeting. This means:

1. **Each cash flow source is considered individually**
2. **Each cash flow is discounted at a rate consistent with its inherent risk**

### Discount Rate Selection Rationale

| Cash Flow Type | Discount Rate | Rationale |
|----------------|---------------|-----------|
| Operating cash flows ($OCF_t$) | $K_u$ | Subject to full business risk |
| Terminal value ($TV_T$) | $K_u$ | Subject to full business risk |
| Interest tax shields ($\tau I_t$) | $i$ | Relatively certain if debt is maintained |
| Depreciation tax shields ($\tau D_t$) | $i$ | Relatively certain if tax laws are stable |

**Why discount tax shields at the borrowing rate $i$?**
- Tax shields from interest are as certain as the interest payments themselves
- Depreciation tax shields are relatively less risky than operating cash flows, assuming tax laws do not change radically over the project's economic life

---

## APV Decision Rule

| APV Result | Decision |
|------------|----------|
| APV >= 0 | **Accept** the project |
| APV < 0 | **Reject** the project |

### Applications

The APV model is useful for:

1. **Domestic firms** analyzing domestic capital expenditures
2. **Foreign subsidiaries** analyzing capital expenditures from the subsidiary's viewpoint
3. **MNC parents** analyzing foreign capital expenditures (with modifications - see next section)

---

## APV vs. Traditional NPV

### Advantages of APV

| Feature | APV | Traditional NPV |
|---------|-----|-----------------|
| Financing effects | Explicitly valued | Embedded in WACC |
| Tax shields | Separately calculated | Included in WACC |
| Special financing | Easy to incorporate | Difficult to handle |
| Flexibility | High (add/remove terms) | Low (fixed structure) |
| Transparency | Clear value sources | Aggregated result |

### When to Use APV

APV is particularly valuable when:
- Financing arrangements change over the project's life
- Concessionary or subsidized loans are available
- Tax situations are complex
- Blocked funds or restricted remittances exist
- The analyst wants to understand sources of value

---

## Mathematical Summary

### Key Formulas

**All-Equity Cost of Capital Relationship:**
$$K = K_u(1-\tau\lambda)$$

Solving for $K_u$:
$$K_u = \frac{K}{1-\tau\lambda}$$

**Modigliani-Miller Value Equation:**
$$V_l = V_u + \tau \cdot Debt$$

**APV Model (Domestic):**
$$APV = PV(Operating\ Cash\ Flows) + PV(Depreciation\ Tax\ Shields) + PV(Interest\ Tax\ Shields) + PV(Terminal\ Value) - Initial\ Investment$$

---

## Numerical Example

**Given:**
- Project generates $OCF_t = \$500,000$ per year for 5 years
- Initial investment $C_0 = \$1,500,000$
- Depreciation $D_t = \$300,000$ per year (straight-line)
- Interest expense $I_t = \$80,000$ per year
- Tax rate $\tau = 35\%$
- All-equity cost of capital $K_u = 12\%$
- Borrowing rate $i = 8\%$
- Terminal value $TV_5 = \$200,000$

**Solution:**

1. **PV of After-Tax Operating Cash Flows:**
$$\sum_{t=1}^{5} \frac{\$500,000(1-0.35)}{(1.12)^t} = \$325,000 \times 3.6048 = \$1,171,560$$

2. **PV of Depreciation Tax Shields:**
$$\sum_{t=1}^{5} \frac{0.35 \times \$300,000}{(1.08)^t} = \$105,000 \times 3.9927 = \$419,234$$

3. **PV of Interest Tax Shields:**
$$\sum_{t=1}^{5} \frac{0.35 \times \$80,000}{(1.08)^t} = \$28,000 \times 3.9927 = \$111,796$$

4. **PV of Terminal Value:**
$$\frac{\$200,000}{(1.12)^5} = \$113,485$$

5. **APV Calculation:**
$$APV = \$1,171,560 + \$419,234 + \$111,796 + \$113,485 - \$1,500,000 = \$316,075$$

**Decision:** Since APV > 0, **accept the project**.

---

## Cross-References

- **Previous Section**: [01-domestic-capital-budgeting.md](01-domestic-capital-budgeting.md) - NPV fundamentals
- **Next Section**: [03-parent-firm-perspective.md](03-parent-firm-perspective.md) - International APV model
- **Chapter 17**: Cost of capital relationships

---

*Key Equations for Reference:*
- M-M Firm Value: Equation 18.4a, 18.4b
- WACC Relationships: Equations 18.5a, 18.5b
- APV Model: Equation 18.6
