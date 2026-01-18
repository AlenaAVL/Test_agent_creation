# Review of Domestic Capital Budgeting

## Introduction

Capital budgeting is the process of evaluating and selecting long-term investments that are consistent with the firm's goal of maximizing shareholder wealth. Capital projects represent investments in capital assets that make up the productive capacity of the firm. These investments:

- Are typically expensive relative to the firm's overall value
- Determine how efficiently the firm will produce its products
- Determine the firm's profitability
- Shape the competitive position of the firm in the marketplace
- Impact the firm's long-run survival

The generally accepted methodology in modern finance for evaluating capital projects is the **Net Present Value (NPV)** discounted cash flow model.

---

## The Net Present Value (NPV) Framework

### Basic NPV Formula

The basic net present value capital budgeting equation is:

$$NPV = \sum_{t=1}^{T} \frac{CF_t}{(1+K)^t} + \frac{TV_T}{(1+K)^T} - C_0 \tag{18.1}$$

**Where:**
- $CF_t$ = expected after-tax cash flow for year $t$
- $TV_T$ = expected after-tax terminal value, including recapture of working capital
- $C_0$ = initial investment at inception
- $K$ = weighted-average cost of capital (WACC)
- $T$ = economic life of the capital project in years

### NPV Decision Rule

| NPV Result | Decision |
|------------|----------|
| NPV >= 0 | **Accept** the project |
| NPV < 0 | **Reject** the project |

The intuition behind the NPV rule is straightforward: the NPV represents the present value of all cash inflows minus the present value of all cash outflows. A positive NPV means the project returns more than it costs in present value terms, thus creating shareholder wealth.

---

## Alternative Capital Budgeting Methods

While NPV is the preferred method, three alternative methods are commonly used:

### 1. Internal Rate of Return (IRR)

**Definition**: The discount rate that causes the NPV to equal zero.

**Decision Rule**: Accept if IRR >= K (cost of capital)

**Limitations**:
- Under certain circumstances, a project may have **multiple IRRs**, making interpretation difficult
- If one or more IRRs are less than K, the simple decision rule becomes problematic
- May give incorrect rankings for mutually exclusive projects

### 2. Payback Method

**Definition**: The period of time required for cumulative cash inflows to "pay back" the initial cash outlay.

**Decision Rule**: The shorter the payback period, the more acceptable the project.

**Limitations**:
- **Ignores the time value of money**
- **Ignores cash flows after the payback period**
- Does not provide a clear accept/reject criterion linked to value creation

### 3. Profitability Index (PI)

**Definition**: Present value of cash inflows divided by the initial outlay.

$$PI = \frac{PV(Cash\ Inflows)}{C_0}$$

**Decision Rule**: The larger the ratio, the more acceptable the project.

**Limitations**:
- When dealing with **mutually exclusive projects**, conflicts may arise between PI and NPV due to the scale of investments
- If the firm is not capital constrained, conflicts should be resolved in favor of NPV

### Summary Comparison

| Method | Considers Time Value? | Considers All Cash Flows? | Gives Correct Ranking? |
|--------|----------------------|---------------------------|------------------------|
| NPV | Yes | Yes | Yes |
| IRR | Yes | Yes | Sometimes |
| Payback | No | No | No |
| PI | Yes | Yes | Sometimes |

> **Key Insight**: The NPV decision rule is considered the **superior framework** for analyzing capital budgeting expenditures.

---

## Incremental Cash Flows

In capital budgeting, we are concerned only with the **change in the firm's total cash flows** that are attributable to the capital expenditure. $CF_t$ represents the incremental change in total firm cash flow for year $t$ resulting from the capital project.

### Detailed Cash Flow Formula

The incremental cash flow can be expressed as:

$$CF_t = (R_t - OC_t - D_t - I_t)(1-\tau) + D_t + I_t(1-\tau) \tag{18.2a}$$

**Which simplifies to:**

$$CF_t = NI_t + D_t + I_t(1-\tau) \tag{18.2b}$$

**Where:**
- $R_t$ = incremental sales revenue in year $t$
- $OC_t$ = incremental operating costs in year $t$
- $D_t$ = depreciation expense in year $t$
- $I_t$ = interest expense in year $t$
- $\tau$ = marginal corporate tax rate
- $NI_t$ = net income in year $t$

### Three Components of Cash Flow

The equation shows that cash flow from a capital project goes to **three different groups**:

| Component | Formula | Recipient |
|-----------|---------|-----------|
| Net Income | $NI_t = (R_t - OC_t - D_t - I_t)(1-\tau)$ | Equity holders |
| Depreciation Add-back | $D_t$ | Recapture of original investment |
| After-tax Interest | $I_t(1-\tau)$ | Debtholders |

### Why Add Back Depreciation?

Depreciation is a **noncash expense**. It is subtracted only for tax purposes in calculating $NI_t$. Since no cash actually flows out of the firm for depreciation in year $t$, we must add it back. Depreciation can be viewed as the **recapture in year $t$** of a portion of the original investment $C_0$.

---

## Simplified Cash Flow Formulas

### Version 1: NOI-Based Formula

Since $I_t(1-\tau)$ is subtracted in determining $NI_t$ and then added back, the two cancel out:

$$CF_t = (R_t - OC_t - D_t)(1-\tau) + D_t \tag{18.2c}$$

$$CF_t = NOI_t(1-\tau) + D_t \tag{18.2d}$$

**Where:**
- $NOI_t$ = Net Operating Income = $R_t - OC_t - D_t$

### Version 2: OCF-Based Formula

Combining the after-tax value of depreciation with its before-tax value:

$$CF_t = (R_t - OC_t)(1-\tau) + \tau D_t \tag{18.2e}$$

$$CF_t = OCF_t(1-\tau) + \tau D_t \tag{18.2f}$$

**Where:**
- $OCF_t$ = Operating Cash Flow = $R_t - OC_t$ (revenue minus operating costs, before depreciation)
- $\tau D_t$ = Tax savings from the depreciation expense (depreciation tax shield)

### Understanding the OCF Formula

| Term | Meaning |
|------|---------|
| $OCF_t(1-\tau)$ | After-tax operating cash flow |
| $\tau D_t$ | Tax savings from depreciation being tax-deductible |

**Example**: If operating cash flow is $100 and depreciation is $30 with a 35% tax rate:
- After-tax OCF = $100 x (1 - 0.35) = $65
- Depreciation tax shield = 0.35 x $30 = $10.50
- Total cash flow = $65 + $10.50 = $75.50

---

## Summary of Cash Flow Equations

| Equation | Formula | Use Case |
|----------|---------|----------|
| 18.2a | $CF_t = (R_t - OC_t - D_t - I_t)(1-\tau) + D_t + I_t(1-\tau)$ | Complete breakdown |
| 18.2b | $CF_t = NI_t + D_t + I_t(1-\tau)$ | When NI is given |
| 18.2c | $CF_t = (R_t - OC_t - D_t)(1-\tau) + D_t$ | Excluding interest |
| 18.2d | $CF_t = NOI_t(1-\tau) + D_t$ | When NOI is given |
| 18.2e | $CF_t = (R_t - OC_t)(1-\tau) + \tau D_t$ | Separating tax shield |
| 18.2f | $CF_t = OCF_t(1-\tau) + \tau D_t$ | For APV analysis |

> **Important**: Equation 18.2f is particularly useful because it clearly separates the operating cash flow component from the depreciation tax shield, which is essential for the Adjusted Present Value (APV) model.

---

## Key Principles

### 1. Incremental Analysis
Only consider cash flows that **change** as a result of the project. Sunk costs (already incurred) should be ignored.

### 2. Relevant Cash Flows
Include:
- Changes in revenue
- Changes in operating costs
- Changes in working capital
- Opportunity costs
- Side effects on other projects (cannibalization)

Exclude:
- Sunk costs
- Allocated overhead (unless incremental)
- Financing costs (handled separately in WACC)

### 3. After-Tax Basis
All cash flows should be evaluated on an after-tax basis since taxes represent real cash outflows.

### 4. Consistency
- If cash flows are nominal, use nominal discount rates
- If cash flows are real, use real discount rates
- The currency denomination must be consistent throughout

---

## Connection to International Capital Budgeting

This domestic framework forms the foundation for international capital budgeting. However, analyzing foreign projects requires additional considerations:

- **Exchange rate conversion** of foreign currency cash flows
- **Different discount rates** for different types of cash flows
- **Special cash flows** unique to international projects (concessionary loans, restricted funds)
- **Parent vs. subsidiary perspective** in evaluating projects

These extensions are developed in the Adjusted Present Value (APV) model covered in subsequent sections.

---

## Cross-References

- **Chapter 17**: Cost of capital determination, WACC calculation
- **Next Section**: [02-adjusted-present-value-model.md](02-adjusted-present-value-model.md) - Development of the APV model

---

*Key Equations for Reference:*
- Basic NPV: Equation 18.1
- Detailed Cash Flow: Equations 18.2a-18.2f
