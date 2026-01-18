# Real Options in International Capital Budgeting

## Introduction

Throughout this chapter, the APV framework has been recommended for evaluating capital expenditures in real assets. The APV is determined by making assumptions about revenues, operating costs, exchange rates, and other factors, with risk handled through the discount rate.

However, this traditional approach has a limitation: at the project's inception, management does not know what future decisions it will face because complete information has not yet been revealed. As new information becomes available, management has **alternative paths, or options**, that it can pursue.

**Real options** is the application of options pricing theory to evaluate investment opportunities in real (physical) projects.

---

## The Concept of Real Options

### From Financial Options to Real Options

| Financial Option | Real Option Equivalent |
|------------------|----------------------|
| Stock price | Project value |
| Exercise price | Investment cost |
| Time to expiration | Window of opportunity |
| Volatility | Uncertainty of project value |
| Risk-free rate | Risk-free rate |
| Option premium | Cost of creating flexibility |

### Why Real Options Matter

Traditional NPV/APV analysis:
- Assumes all future operating decisions are optimal
- Treats projects as "now or never" decisions
- Does not explicitly value managerial flexibility

Real options analysis:
- Recognizes that information arrives over time
- Values the flexibility to adapt to changing conditions
- Can significantly increase project value

---

## Types of Real Options

### 1. Timing Option (Option to Defer)

**Definition**: The right to delay an investment decision until more information is available.

**Value**: High when:
- Uncertainty is significant
- Information will be revealed over time
- The investment is largely irreversible

**Example**: Waiting to see how a new market develops before committing to a manufacturing facility.

### 2. Growth Option (Option to Expand)

**Definition**: The right to increase the scale of an investment if conditions are favorable.

**Value**: High when:
- Initial investment creates follow-on opportunities
- Market potential is uncertain but could be large

**Example**: Initial plant that can be expanded, or pilot project that can be scaled up.

### 3. Suspension Option (Option to Suspend/Restart)

**Definition**: The right to temporarily halt operations when conditions are unfavorable.

**Value**: High when:
- Operating costs are significant
- Conditions are volatile
- Restarting is feasible and not too costly

**Example**: Mining operation that can be mothballed when commodity prices fall.

### 4. Abandonment Option (Option to Exit)

**Definition**: The right to terminate a project early and recover some value.

**Value**: High when:
- Significant salvage value exists
- Downside scenarios are possible
- Exit is not too costly

**Example**: Selling a plant if the market does not develop as expected.

### 5. Switching Options

**Definition**: The flexibility to change inputs, outputs, or production processes.

**Types**:
- Input switching (e.g., different energy sources)
- Output switching (e.g., different products)
- Location switching (e.g., production across countries)

---

## Real Options in International Capital Budgeting

### Unique International Uncertainties

MNCs face political uncertainties that make real options particularly valuable:

| Uncertainty | Example |
|-------------|---------|
| **Political regime change** | New government with different FDI policies |
| **Policy changes** | Tax rate changes, currency controls |
| **Monetary policy** | Exchange rate volatility |
| **Economic instability** | Recession, inflation spikes |

### Application to International Projects

Real options analysis is **ideal** for international capital expenditures because:
1. Political environments can change unexpectedly
2. Exchange rate movements create significant uncertainty
3. Entry into foreign markets often involves learning
4. Follow-on investment opportunities are common

> **Important**: Real options analysis should be thought of as an **extension** of discounted cash flow analysis, not a replacement.

---

## Example 18.3: Centralia's Timing Option

### Scenario Setup

Suppose the initial sales forecast for Centralia was only **22,000 units** (instead of 25,000):
- At this lower level, **APV = -$55,358** (negative)
- Centralia would likely not build the facility

### European Central Bank Uncertainty

The ECB is contemplating a change in monetary policy that could cause the euro to:
- **Appreciate** to $1.45/euro (restrictive policy), or
- **Depreciate** to $1.20/euro (expansionary policy)

The effect of this policy will be known in one year.

### APV Under Each Scenario

| ECB Policy | Exchange Rate | APV |
|------------|---------------|-----|
| Restrictive | $1.45/euro | $86,674 (positive) |
| Base case | $1.32/euro | -$55,358 (negative) |
| Expansionary | $1.20/euro | -$186,464 (more negative) |

### The Timing Option

Centralia can **defer** the investment decision by purchasing a one-year option on the land for **euro5,000 ($6,600)**.

**Option Structure:**
- Option premium = euro5,000 (cost of deferral)
- Exercise price = euro5,500,000 (investment cost)
- Expiration = 1 year

### Decision Logic

| If ECB Decides... | Centralia Should... |
|-------------------|---------------------|
| Restrictive policy | Exercise option, build plant (APV > 0) |
| Expansionary policy | Let option expire, do not build |

---

## Example 18.4: Valuing Centralia's Timing Option

### Using the Binomial Options Pricing Model

From Chapter 7, the binomial model can value the timing option.

### Parameters

| Parameter | Value |
|-----------|-------|
| Domestic risk-free rate ($i_d$) | 8% |
| Foreign risk-free rate ($i_f$) | 7% |
| Up move ($u$) | 1.10 (10% appreciation) |
| Down move ($d$) | 0.91 (= 1/1.10) |

### Risk-Neutral Probability

$$q = \frac{(1+i_d)/(1+i_f) - d}{u - d}$$

$$q = \frac{(1.08)/(1.07) - 0.91}{1.10 - 0.91} = \frac{1.0093 - 0.91}{0.19} = \frac{0.0993}{0.19} = 0.52$$

Probability of depreciation: $1 - q = 0.48$

### Option Payoffs

| Outcome | Probability | APV | Option Payoff |
|---------|-------------|-----|---------------|
| Euro appreciates | 52% | $86,674 | $86,674 (exercise) |
| Euro depreciates | 48% | -$186,464 | $0 (don't exercise) |

### Option Value Calculation

$$C = \frac{q \times Payoff_{up} + (1-q) \times Payoff_{down}}{1 + i_d}$$

$$C = \frac{0.52 \times \$86,674 + 0.48 \times \$0}{1.08}$$

$$C = \frac{\$45,070}{1.08} = \$41,732$$

### Decision

| Comparison | Value |
|------------|-------|
| Value of timing option | $41,732 |
| Cost of purchase option on land | $6,600 |
| **Net benefit** | **$35,132** |

**Conclusion**: Centralia should **definitely** buy the purchase option and wait to see what the ECB decides.

---

## Interpreting the Results

### Value of Flexibility

Without the timing option:
- Centralia would reject the project (APV = -$55,358)
- NPV of immediate investment = -$55,358

With the timing option:
- Expected value = $41,732 - $6,600 = $35,132
- Waiting has positive value

### When Timing Options are Valuable

| Factor | High Value | Low Value |
|--------|------------|-----------|
| Uncertainty | High | Low |
| Time to resolution | Short enough to wait | Too long |
| Investment irreversibility | High | Low (easy to exit) |
| Cost of waiting | Low | High |
| Competitive dynamics | Low first-mover advantage | High first-mover advantage |

---

## Real Options and APV Integration

### The Complete Framework

1. **Calculate base APV** using discounted cash flow analysis
2. **Identify real options** embedded in the project
3. **Value the options** using appropriate methods (binomial, Black-Scholes)
4. **Total project value** = APV + Value of real options

### Formula

$$Total\ Value = APV_{base} + \sum_{i} Value\ of\ Real\ Option_i$$

### Caution

Real options can add significant value, but:
- Do not double-count (options already reflected in expected cash flows)
- Be realistic about exercise conditions
- Consider interactions between options

---

## Practical Implementation

### Identifying Real Options

**Questions to ask:**

1. Can the investment be delayed?
2. Can the project be expanded if successful?
3. Can operations be suspended temporarily?
4. Can the project be abandoned for salvage value?
5. Can inputs or outputs be switched?

### Valuation Methods

| Method | Best For |
|--------|----------|
| **Binomial model** | Discrete decisions, few periods |
| **Black-Scholes** | European options, continuous values |
| **Monte Carlo** | Complex, path-dependent options |
| **Decision trees** | Multiple sequential decisions |

### Common Challenges

| Challenge | Mitigation |
|-----------|------------|
| Estimating volatility | Use scenario analysis, historical data |
| Defining exercise conditions | Be specific about triggers |
| Complex interactions | Model sequentially, simplify |
| Management skepticism | Build intuition with examples |

---

## Summary

| Concept | Key Point |
|---------|-----------|
| **Real options** | Application of options theory to real investments |
| **Types** | Timing, growth, suspension, abandonment, switching |
| **International relevance** | Political and currency uncertainty creates option value |
| **Integration** | Real options extend (not replace) DCF analysis |
| **Centralia example** | Timing option worth $41,732 vs. $6,600 cost |

### Key Takeaway

> Real options analysis recognizes that management has flexibility to respond to new information. This flexibility has value that is not captured by traditional NPV/APV analysis. In international capital budgeting, where political and economic uncertainty is high, real options can significantly affect project valuation and decision-making.

---

## Cross-References

- **Previous Section**: [07-sensitivity-analysis.md](07-sensitivity-analysis.md) - Sensitivity analysis
- **Next Section**: [09-problems-and-cases.md](09-problems-and-cases.md) - Problems and mini cases
- **Chapter 7**: Currency options and binomial pricing model
- **Chapter 16**: Political risk analysis

---

## Further Reading

- Luehrman, Timothy A. "Capital Projects as Real Options: An Introduction." Harvard Business School Note (1995)
- Luehrman, Timothy A. "Investment Opportunities as Real Options: Getting Started on the Numbers." Harvard Business Review (July-August 1998), pp. 51-67
- Endleson, Michael E. "Real Options: Valuing Managerial Flexibility (A)." Harvard Business School Note (1994)
- Luenberger, David G. "Evaluating Real Investment Opportunities." In Investment Science (1998), Chapter 12
