# Sensitivity Analysis

## Introduction

The APV analysis presented in previous sections uses **expected values** (point estimates) of relevant cash flows. However, each cash flow has its own **probability distribution**, and the realized value may differ from expectations.

**Sensitivity analysis** examines how the APV changes when key input assumptions are varied. This allows the financial manager to understand the implications of uncertainty and consider contingency plans.

---

## Purpose of Sensitivity Analysis

Sensitivity analysis helps the financial manager analyze:

| Risk Type | What It Addresses |
|-----------|-------------------|
| **Business risk** | Variability in operating performance |
| **Economic exposure** | Impact of exchange rate changes on operations |
| **Exchange rate uncertainty** | Deviation of actual rates from forecasts |
| **Political risk** | Changes in host country policies |
| **Input estimation error** | Uncertainty in forecasted values |

### Benefits

1. **Understand value drivers**: Identify which inputs have the greatest impact on APV
2. **Plan for contingencies**: Consider actions if conditions differ from expectations
3. **Communicate uncertainty**: Provide stakeholders with a range of outcomes
4. **Improve decision-making**: Make more informed go/no-go decisions

---

## Types of Sensitivity Analysis

### 1. Single-Variable Sensitivity (What-If Analysis)

Vary one input at a time while holding all others constant.

**Procedure:**
1. Establish base case APV
2. Change one variable by a fixed percentage (e.g., +/- 10%, 20%)
3. Recalculate APV
4. Compare to base case

**Example: Centralia Corporation**

| Variable | Change | Impact on APV |
|----------|--------|---------------|
| Sales volume | -10% | -$X |
| Exchange rate | -5% | -$Y |
| Operating costs | +10% | -$Z |
| Discount rate | +2% | -$W |

### 2. Scenario Analysis

Examine multiple variables changing together in realistic combinations.

**Common Scenarios:**

| Scenario | Description |
|----------|-------------|
| **Best case** | Optimistic assumptions for all key variables |
| **Base case** | Expected (most likely) values |
| **Worst case** | Pessimistic assumptions for all key variables |
| **Political risk scenario** | Specific political events (policy change, currency controls) |

### 3. Monte Carlo Simulation

Use computer simulation to randomly vary multiple inputs simultaneously based on their probability distributions.

**Software Tools:**
- Crystal Ball (Excel-based)
- @Risk
- Python/R statistical packages

**Outputs:**
- Distribution of possible APV outcomes
- Probability of negative APV
- Value at Risk (VaR) measures

---

## Key Variables to Analyze

### Operating Variables

| Variable | Questions to Ask |
|----------|-----------------|
| **Sales volume** | What if demand is 20% lower than forecast? |
| **Sales price** | What if competitive pressure reduces prices? |
| **Operating costs** | What if labor/materials costs increase? |
| **Growth rate** | What if market growth is slower than expected? |

### Financial Variables

| Variable | Questions to Ask |
|----------|-----------------|
| **Discount rate** | What if project risk is higher than estimated? |
| **Tax rate** | What if host country changes tax policy? |
| **Borrowing rate** | What if interest rates increase? |

### International Variables

| Variable | Questions to Ask |
|----------|-----------------|
| **Exchange rate** | What if PPP does not hold? |
| **Inflation rates** | What if inflation differentials change? |
| **Repatriation** | What if funds become blocked? |
| **Concessionary terms** | What if loan terms change? |

---

## Implementing Sensitivity Analysis

### Step 1: Identify Critical Variables

Focus on variables that are:
- Highly uncertain
- Have large impact on APV
- Subject to external factors beyond management control

### Step 2: Define Ranges

| Approach | Description |
|----------|-------------|
| **Percentage deviation** | +/- 10%, 20%, 30% from base case |
| **Specific values** | Based on historical ranges or expert judgment |
| **Probability-based** | 90% confidence interval bounds |

### Step 3: Calculate APV for Each Scenario

Create a **sensitivity table** showing APV under different assumptions.

### Step 4: Interpret Results

- Identify **breakeven points** (where APV = 0)
- Determine **most sensitive variables**
- Assess **probability of adverse outcomes**

---

## Example: Centralia Sensitivity Analysis

### Base Case Recap
APV = $769,308

### Exchange Rate Sensitivity

Suppose actual exchange rate deviates from PPP forecast:

| Exchange Rate Scenario | Change from PPP | Estimated APV Impact |
|------------------------|-----------------|----------------------|
| Euro appreciates 10% | +10% | Increases APV |
| Euro stable vs. PPP | 0% | Base case |
| Euro depreciates 5% | -5% | Decreases APV |
| Euro depreciates 10% | -10% | Decreases APV significantly |

### Inflation Rate Sensitivity

| Scenario | U.S. Inflation | Euro Inflation | Impact |
|----------|----------------|----------------|--------|
| Base case | 3.0% | 2.1% | APV = $769,308 |
| Higher U.S. inflation | 4.0% | 2.1% | Dollar depreciates faster; APV increases |
| Higher Euro inflation | 3.0% | 3.0% | Dollar stable; APV decreases |
| Lower Euro inflation | 3.0% | 1.0% | Dollar depreciates faster; APV increases |

### Sales Volume Sensitivity

| Sales Volume | APV | Accept/Reject |
|--------------|-----|---------------|
| 30,000 units (Year 1) | Higher | Accept |
| 25,000 units (Base) | $769,308 | Accept |
| 22,000 units | -$55,358 | Reject |
| 20,000 units | More negative | Reject |

**Breakeven**: Approximately 23,000-24,000 units in Year 1

---

## Breakeven Analysis

### Concept

**Breakeven analysis** determines the value of a variable at which APV = 0.

### Common Breakeven Questions

| Variable | Question |
|----------|----------|
| Sales volume | What minimum sales level makes the project acceptable? |
| Exchange rate | At what exchange rate does APV become zero? |
| Operating costs | How much can costs increase before APV turns negative? |
| Concessionary loan | Would the project be acceptable without the loan subsidy? |

### Example: Exchange Rate Breakeven

From Example 18.2 in the chapter:
- PPP-predicted rate: FC 2.0392/$1.00
- Actual rate causing NPV = 0: Approximately FC 5.00/$1.00

**Interpretation**: The foreign currency would need to depreciate dramatically (in real terms) before the project becomes unprofitable.

---

## Tornado Diagrams

A **tornado diagram** visually displays sensitivity analysis results, showing which variables have the greatest impact on APV.

### Construction

1. Vary each input by a standard amount (e.g., +/- 10%)
2. Calculate the range of APV for each input
3. Sort variables from largest to smallest impact
4. Display as horizontal bars

### Example Format

```
Variable          APV Range ($ millions)
                  -0.5   0    0.5   1.0   1.5
                    |    |     |     |     |
Sales Volume      [=====|===========]
Exchange Rate     [===|=======]
Operating Costs   [==|====]
Discount Rate     [=|===]
Tax Rate          [|==]
```

**Interpretation**: Variables at the top (wider bars) are most critical to monitor.

---

## Scenario Analysis: Centralia Example

### Scenario Definitions

| Scenario | Sales Growth | Exchange Rate | Cost Inflation |
|----------|--------------|---------------|----------------|
| **Optimistic** | 15% | Euro +5% vs. PPP | Costs stable |
| **Base** | 12% | PPP holds | As forecast |
| **Pessimistic** | 8% | Euro -5% vs. PPP | Costs +2% |
| **Severe** | 5% | Euro -10% vs. PPP | Costs +5% |

### Results

| Scenario | APV | Decision |
|----------|-----|----------|
| Optimistic | $1,500,000+ | Strong Accept |
| Base | $769,308 | Accept |
| Pessimistic | $200,000 | Marginal Accept |
| Severe | -$300,000 | Reject |

---

## The Purchasing Power Parity Assumption

### Revisiting PPP

The APV methodology assumes PPP holds for exchange rate forecasting. Key points:

1. **PPP is a reasonable tool** for long-term forecasting when no systematic bias is expected
2. **Short-term deviations** from PPP are common and should be analyzed
3. **Sensitivity analysis** on exchange rates is essential

### When PPP Holds

If PPP holds and all cash flows can be legally repatriated:
- Analysis from **parent perspective** equals analysis from **subsidiary perspective**
- Both approaches incorporate the same inflation differential

### When PPP May Not Hold

Situations requiring extra scrutiny:

| Situation | Risk |
|-----------|------|
| **Currency manipulation** | Government intervention distorts rates |
| **Capital controls** | Interest rate parity may not hold |
| **Structural change** | Fundamental economic shifts |
| **High inflation** | Greater uncertainty in forecasts |

---

## Best Practices

### 1. Focus on Material Variables

Don't analyze every variable; focus on those that:
- Have significant impact on APV
- Have high uncertainty
- Are outside management's control

### 2. Use Realistic Ranges

Base ranges on:
- Historical data
- Industry experience
- Expert judgment
- Economic forecasts

### 3. Consider Correlations

Variables often move together:
- Higher inflation often leads to currency depreciation
- Economic recession affects both sales and exchange rates
- Political instability affects multiple variables

### 4. Plan Responses

For each adverse scenario, consider:
- Can the project be restructured?
- Are there hedging opportunities?
- What are the exit options?

### 5. Document Assumptions

Clearly state:
- What variables were analyzed
- What ranges were used
- What assumptions drive the base case

---

## Tools and Software

### Excel-Based Analysis

- Manual sensitivity tables
- Data tables for two-variable analysis
- Solver for breakeven analysis

### Specialized Software

| Tool | Features |
|------|----------|
| **Crystal Ball** | Monte Carlo simulation, Excel add-in |
| **@Risk** | Distribution fitting, simulation |
| **Python** | Custom analysis, powerful libraries |
| **R** | Statistical analysis, visualization |

---

## Summary

| Analysis Type | Use When | Output |
|---------------|----------|--------|
| **Single-variable** | Initial screening | Impact of each variable |
| **Scenario analysis** | Strategic planning | Range of outcomes |
| **Monte Carlo** | Detailed risk assessment | Probability distributions |
| **Breakeven** | Decision thresholds | Critical values |

**Key Takeaway**: Sensitivity analysis is an essential complement to point-estimate APV analysis. It helps managers understand risk, plan for contingencies, and make better-informed investment decisions.

---

## Cross-References

- **Previous Section**: [06-risk-adjustment.md](06-risk-adjustment.md) - Risk adjustment methods
- **Next Section**: [08-real-options.md](08-real-options.md) - Real options analysis
- **Chapter 6**: Exchange rate forecasting methods
- **Chapters 8-10**: Economic exposure and hedging
