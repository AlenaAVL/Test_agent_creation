# Risk Adjustment in the Capital Budgeting Analysis

## Introduction

The APV model presented in previous sections is suitable for analyzing capital expenditures of **average riskiness** relative to the firm as a whole. However, some projects may be:
- **More risky** than the firm's typical operations
- **Less risky** than the firm's typical operations

This section covers methods for adjusting the capital budgeting analysis to account for differing project risk levels.

---

## Sources of Risk in International Projects

### Business Risk

| Risk Factor | Description |
|-------------|-------------|
| **Demand uncertainty** | Variability in sales volumes and prices |
| **Cost variability** | Fluctuations in production costs |
| **Competition** | Actions of competitors in local and global markets |
| **Technology** | Risk of technological obsolescence |

### Exchange Rate Risk

| Risk Factor | Description |
|-------------|-------------|
| **Transaction exposure** | Risk from known future foreign currency cash flows |
| **Economic exposure** | Impact of exchange rate changes on operating cash flows |
| **Translation exposure** | Accounting impact of currency movements |

### Political Risk

| Risk Factor | Description |
|-------------|-------------|
| **Expropriation** | Government seizure of assets |
| **Currency controls** | Restrictions on fund repatriation |
| **Policy changes** | Changes in tax, trade, or regulatory policies |
| **Political instability** | Risk from elections, coups, civil unrest |

> **Cross-Reference**: Chapter 16 provides detailed coverage of political risk analysis.

---

## Method 1: Risk-Adjusted Discount Rate

### Concept

The **risk-adjusted discount method** is the standard approach for handling projects with non-average risk. It involves adjusting the discount rate:
- **Upward** for projects with higher systematic risk
- **Downward** for projects with lower systematic risk

### Application in APV Framework

In the APV model (Equation 18.7), only the cash flows discounted at $K_{ud}$ incorporate systematic risk. These are:
- After-tax operating cash flows
- Terminal value

**Therefore**: Only $K_{ud}$ needs to be adjusted when project risk differs from the firm's overall risk.

### Which Cash Flows to Adjust

| Cash Flow Type | Discount Rate | Adjust for Project Risk? |
|----------------|---------------|--------------------------|
| Operating cash flows | $K_{ud}$ | **Yes** |
| Terminal value | $K_{ud}$ | **Yes** |
| Depreciation tax shields | $i_d$ | No |
| Interest tax shields | $i_d$ | No |
| Loan payments | $i_d$ | No |

### Risk Adjustment Formula

For a project with different systematic risk:

$$K_{ud}^{adjusted} = r_f + \beta_{project} \times (r_m - r_f)$$

Where:
- $r_f$ = Risk-free rate
- $\beta_{project}$ = Project beta (systematic risk)
- $r_m - r_f$ = Market risk premium

### Finding Project Beta

**Methods for estimating project beta:**

1. **Pure play method**: Find publicly traded firms that operate solely in the project's industry
2. **Accounting beta**: Use accounting returns to estimate sensitivity to market conditions
3. **Bottom-up beta**: Start with industry beta and adjust for financial leverage

---

## Method 2: Certainty Equivalent Method

### Concept

The **certainty equivalent method** extracts the risk premium from expected cash flows to convert them into equivalent riskless cash flows, which are then discounted at the risk-free rate.

### Implementation

Multiply risky cash flows by a **certainty-equivalent factor** ($\alpha_t$):

$$PV = \sum_{t=1}^{T} \frac{\alpha_t \times CF_t}{(1+r_f)^t}$$

**Where:**
- $\alpha_t$ = Certainty-equivalent factor (between 0 and 1)
- $CF_t$ = Expected (risky) cash flow
- $r_f$ = Risk-free rate

### Properties of Certainty-Equivalent Factors

| Property | Description |
|----------|-------------|
| Range | $0 \leq \alpha_t \leq 1$ |
| Riskiness relationship | More risky cash flow implies smaller $\alpha_t$ |
| Time pattern | Generally decreases as $t$ increases (later cash flows are more uncertain) |

### Example

| Year | Expected CF | $\alpha_t$ | Certainty-Equivalent CF |
|------|-------------|------------|-------------------------|
| 1 | $100,000 | 0.95 | $95,000 |
| 2 | $100,000 | 0.90 | $90,000 |
| 3 | $100,000 | 0.85 | $85,000 |
| 4 | $100,000 | 0.80 | $80,000 |
| 5 | $100,000 | 0.75 | $75,000 |

---

## Comparison of Methods

### Risk-Adjusted Discount Rate

**Advantages:**
- Easier to implement
- Single adjustment parameter
- Widely used in practice
- Intuitive interpretation

**Disadvantages:**
- Assumes constant risk premium per period
- May not capture time-varying risk accurately

### Certainty Equivalent Method

**Advantages:**
- Allows different risk adjustments for each period
- Theoretically more precise
- Can handle complex risk patterns

**Disadvantages:**
- Difficult to estimate certainty-equivalent factors
- Requires more subjective judgment
- Less intuitive than discount rate adjustment

### Recommendation

> **The textbook favors the risk-adjusted discount rate method** because it is easier to adjust the discount rate than to estimate appropriate certainty-equivalent factors.

---

## International Risk Premium

### Additional Risk Factors for Foreign Projects

International projects often face risks beyond those of domestic projects:

| Risk Category | Examples |
|---------------|----------|
| **Country risk** | Political instability, sovereign default |
| **Currency risk** | Exchange rate volatility |
| **Regulatory risk** | Changes in foreign investment rules |
| **Legal risk** | Differences in legal systems, enforcement |

### Adjusting for International Risk

**Approach 1: Add country risk premium**
$$K_{ud}^{international} = K_{ud}^{domestic} + Country\ Risk\ Premium$$

**Approach 2: Use internationally-estimated beta**
Use a beta that reflects the project's sensitivity to a global market portfolio.

**Approach 3: Scenario analysis**
Model different political/economic scenarios explicitly (see next section).

---

## Practical Implementation

### Step-by-Step Risk Adjustment Process

1. **Identify the base discount rate** ($K_{ud}$) from the firm's cost of capital
2. **Assess project risk relative to firm risk**
   - Is the project in a similar industry?
   - Does it face similar competitive dynamics?
   - What are the unique international risks?
3. **Quantify the risk difference**
   - Estimate project beta if possible
   - Consider country risk ratings
4. **Adjust the discount rate appropriately**
5. **Document assumptions** for review and sensitivity analysis

### Risk Assessment Questions

| Question | If Yes | If No |
|----------|--------|-------|
| Is the project in the firm's core business? | No adjustment needed | Consider adjustment |
| Is the host country politically stable? | Lower risk premium | Higher risk premium |
| Are cash flows in a stable currency? | Lower risk premium | Higher risk premium |
| Can cash flows be freely repatriated? | Lower risk premium | Higher risk premium |
| Does the firm have experience in this market? | Lower risk premium | Higher risk premium |

---

## Numerical Example

### Base Case (Average Risk Project)

Given:
- Base $K_{ud}$ = 12%
- Project expected cash flows: $500,000/year for 5 years
- Initial investment: $1,500,000

$$PV = \sum_{t=1}^{5} \frac{\$500,000}{(1.12)^t} = \$500,000 \times 3.6048 = \$1,802,400$$

$$NPV = \$1,802,400 - \$1,500,000 = \$302,400$$

### Case A: Higher Risk Project (Add 3% Premium)

Adjusted $K_{ud}$ = 15%

$$PV = \sum_{t=1}^{5} \frac{\$500,000}{(1.15)^t} = \$500,000 \times 3.3522 = \$1,676,100$$

$$NPV = \$1,676,100 - \$1,500,000 = \$176,100$$

### Case B: Lower Risk Project (Subtract 2% Premium)

Adjusted $K_{ud}$ = 10%

$$PV = \sum_{t=1}^{5} \frac{\$500,000}{(1.10)^t} = \$500,000 \times 3.7908 = \$1,895,400$$

$$NPV = \$1,895,400 - \$1,500,000 = \$395,400$$

### Summary

| Risk Level | Adjusted $K_{ud}$ | NPV |
|------------|-------------------|-----|
| Higher (+3%) | 15% | $176,100 |
| Average | 12% | $302,400 |
| Lower (-2%) | 10% | $395,400 |

---

## Key Takeaways

1. **Only adjust $K_{ud}$** in the APV framework for project-specific risk
2. **Tax shield discount rates** ($i_d$) are not adjusted because tax shields are relatively certain
3. **Risk-adjusted discount rate** is the preferred method for practical applications
4. **International projects** often require additional risk premiums for country and currency risk
5. **Sensitivity analysis** (covered in next section) complements risk adjustment

---

## Cross-References

- **Previous Section**: [05-centralia-case-study.md](05-centralia-case-study.md) - Case application
- **Next Section**: [07-sensitivity-analysis.md](07-sensitivity-analysis.md) - Sensitivity analysis
- **Chapter 16**: Political risk analysis
- **Chapter 17**: Cost of capital and WACC
- **Chapters 8-10**: Foreign exchange exposure management

---

## Further Reading

- Ross, Westerfield, Jaffe, and Jordan (2019), Chapter 13: Treatment of capital budgeting using discount rates adjusted for project systematic risk
- Brealey, Myers, and Allen (2017), Chapter 9: Detailed discussion of the certainty equivalent method
