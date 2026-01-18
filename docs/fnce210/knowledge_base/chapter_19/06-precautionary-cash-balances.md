# Reduction in Precautionary Cash Balances

## Overview

A significant benefit of centralized cash management is the ability to **substantially reduce** the MNC's investment in precautionary cash balances without reducing its ability to cover unforeseen expenses. This is achieved through the application of **portfolio theory** to cash holdings.

---

## Understanding Precautionary Cash Balances

### What Are They?
**Precautionary cash balances** are cash reserves maintained in case the firm has underestimated the amount needed to cover transactions during the budget period.

### Why Are They Needed?
- Cash forecasts are imperfect
- Unexpected expenses can arise
- Timing of receipts may be delayed
- Protection against financial embarrassment and loss of credit standing

### The Trade-off
| More Precautionary Cash | Less Precautionary Cash |
|------------------------|------------------------|
| Greater ability to meet unexpected expenses | Less idle cash (can be invested) |
| Lower risk of cash shortage | Higher risk of emergency borrowing |
| Reduced credit risk | Potential financial embarrassment |

---

## Determining Precautionary Balance Size

### Assumptions
1. Cash needs are **normally distributed**
2. Cash needs of one affiliate are **independent** from others (uncorrelated)
3. The firm chooses a desired level of safety (probability of having sufficient cash)

### Standard Deviation and Safety Levels

| Safety Level (Standard Deviations) | Probability of Sufficient Cash |
|-----------------------------------|-------------------------------|
| 1 standard deviation | 84.13% |
| 2 standard deviations | 97.72% |
| 2.5 standard deviations | 99.37% |
| **3 standard deviations** | **99.87%** |

### Teltrex's Policy
Teltrex uses **3 standard deviations** for precautionary purposes:
- Probability of cash shortage: 0.13%
- Probability of sufficient cash: **99.87%**

---

## Exhibit 19.11: Decentralized Cash Balances

### Assumption
Each affiliate must make all planned payments to external parties **before** receiving any cash from external sources.

### Transaction Balance Calculation
From Exhibit 19.7 (external disbursements):
- U.S.: $120,000
- Canada: $165,000
- Germany: $50,000
- U.K.: $155,000

### Complete Cash Requirements (Decentralized)

| Affiliate | Expected Transactions (a) | Standard Deviation (b) | Expected Needs plus Precautionary (a + 3b) |
|-----------|--------------------------|----------------------|-------------------------------------------|
| United States | $120,000 | $50,000 | $270,000 |
| Canada | $165,000 | $70,000 | $375,000 |
| Germany | $50,000 | $20,000 | $110,000 |
| United Kingdom | $155,000 | $65,000 | $350,000 |
| **Total** | **$490,000** | -- | **$1,105,000** |

### Breakdown
```
Total Transaction Balances:     $490,000
Total Precautionary Balances:   $615,000 (sum of 3 x each std dev)
────────────────────────────────────────
Total Cash Required:            $1,105,000
```

### Precautionary Balance Detail
```
U.S.:    3 x $50,000  = $150,000
Canada:  3 x $70,000  = $210,000
Germany: 3 x $20,000  = $60,000
U.K.:    3 x $65,000  = $195,000
─────────────────────────────────
Total:                  $615,000
```

---

## The Portfolio Effect

### Key Insight
Under a centralized system, the amount of cash held by the MNC is viewed as a **portfolio**. Due to diversification effects, the total precautionary balance needed is **less than** the sum of individual balances.

### Why Does This Work?
- Cash shortfalls at different affiliates are **independent** (uncorrelated)
- When one affiliate has a shortage, another may have a surplus
- The **law of large numbers** applies: aggregate variance is less than sum of individual variances

---

## Portfolio Standard Deviation Formula

For N affiliates with **independent** cash needs:

```
Portfolio Std. Dev. = sqrt[(Std. Dev.₁)² + (Std. Dev.₂)² + ... + (Std. Dev.ₙ)²]
```

Or in mathematical notation:

$$\sigma_{portfolio} = \sqrt{\sigma_1^2 + \sigma_2^2 + \cdots + \sigma_N^2}$$

### Important Assumption
This formula assumes that interaffiliate cash flows are **uncorrelated** with one another.

---

## Teltrex Centralized Calculation

### Step 1: Calculate Portfolio Standard Deviation

```
Portfolio Std. Dev. = sqrt[($50,000)² + ($70,000)² + ($20,000)² + ($65,000)²]
```

Breaking it down:
```
($50,000)² = 2,500,000,000
($70,000)² = 4,900,000,000
($20,000)² =   400,000,000
($65,000)² = 4,225,000,000
───────────────────────────
Sum        = 12,025,000,000

Square root = $109,659
```

### Step 2: Calculate Centralized Precautionary Balance

```
Centralized Precautionary Balance = 3 x $109,659 = $328,977
```

### Step 3: Calculate Total Centralized Cash Requirements

```
Transaction Balances:           $490,000
Precautionary Balance:          $328,977
────────────────────────────────────────
Total Cash Required:            $818,977
```

---

## Comparison: Decentralized vs. Centralized

| Component | Decentralized | Centralized | Difference |
|-----------|---------------|-------------|------------|
| Transaction Balances | $490,000 | $490,000 | $0 |
| Precautionary Balances | $615,000 | $328,977 | **$286,023** |
| **Total Cash** | **$1,105,000** | **$818,977** | **$286,023** |

### Savings Analysis
```
Reduction in precautionary cash: $615,000 - $328,977 = $286,023
Percentage reduction: $286,023 / $615,000 = 46.5%
```

---

## What Happens with the Savings?

The $286,023 reduction in precautionary cash balances can be:
1. **Invested** at favorable rates
2. **Used for operations** (working capital)
3. **Returned to shareholders** (dividends or buybacks)
4. **Used to reduce debt**

### Opportunity Cost Example
If the freed-up cash earns 4% annually:
```
Annual benefit: $286,023 x 0.04 = $11,441
```

---

## How Centralized Precautionary Balances Work

### Under Decentralized System
```
                U.S.              Canada           Germany           U.K.
            +---------+        +---------+       +---------+      +---------+
            |Trans:   |        |Trans:   |       |Trans:   |      |Trans:   |
            |$120,000 |        |$165,000 |       |$50,000  |      |$155,000 |
            +---------+        +---------+       +---------+      +---------+
            |Precaut: |        |Precaut: |       |Precaut: |      |Precaut: |
            |$150,000 |        |$210,000 |       |$60,000  |      |$195,000 |
            +---------+        +---------+       +---------+      +---------+

            Each affiliate maintains its own safety buffer
```

### Under Centralized System
```
                U.S.              Canada           Germany           U.K.
            +---------+        +---------+       +---------+      +---------+
            |Trans:   |        |Trans:   |       |Trans:   |      |Trans:   |
            |$120,000 |        |$165,000 |       |$50,000  |      |$155,000 |
            +---------+        +---------+       +---------+      +---------+
                  \                |                 |                /
                   \               |                 |               /
                    \              v                 v              /
                     \    +---------------------------+           /
                      +-->|   Central Precautionary   |<---------+
                          |   Balance: $328,977       |
                          +---------------------------+

            Shared safety buffer covers all affiliates
```

### Emergency Response
If one affiliate experiences an unexpected cash shortage:
1. Central cash manager is notified
2. Funds are wired from central precautionary pool
3. Other affiliates unaffected
4. Same level of safety maintained with less total cash

---

## Mathematical Intuition

### Why Portfolio Std. Dev. < Sum of Std. Devs.

Consider two affiliates with $100,000 standard deviation each:

**Sum of standard deviations:**
```
$100,000 + $100,000 = $200,000
```

**Portfolio standard deviation (assuming independence):**
```
sqrt[($100,000)² + ($100,000)²] = sqrt[20,000,000,000] = $141,421
```

**Ratio:**
```
$141,421 / $200,000 = 70.7%
```

### General Relationship
For N identical affiliates with standard deviation σ:
```
Portfolio Std. Dev. = σ x sqrt(N)
Sum of Std. Devs. = σ x N

Ratio = sqrt(N) / N = 1 / sqrt(N)
```

| N Affiliates | Portfolio as % of Sum |
|--------------|----------------------|
| 2 | 70.7% |
| 4 | 50.0% |
| 9 | 33.3% |
| 16 | 25.0% |
| 25 | 20.0% |

**The more affiliates, the greater the diversification benefit!**

---

## Worked Example: Calculating Portfolio Standard Deviation

### Given Data
| Affiliate | Standard Deviation |
|-----------|--------------------|
| U.S. | $50,000 |
| Canada | $70,000 |
| Germany | $20,000 |
| U.K. | $65,000 |

### Step-by-Step Calculation

**Step 1: Square each standard deviation**
```
U.S.:    ($50,000)² = $2,500,000,000
Canada:  ($70,000)² = $4,900,000,000
Germany: ($20,000)² = $400,000,000
U.K.:    ($65,000)² = $4,225,000,000
```

**Step 2: Sum the squared values**
```
Total = $2,500,000,000 + $4,900,000,000 + $400,000,000 + $4,225,000,000
      = $12,025,000,000
```

**Step 3: Take the square root**
```
Portfolio Std. Dev. = sqrt($12,025,000,000) = $109,659
```

**Step 4: Apply safety factor**
```
Precautionary Balance = 3 x $109,659 = $328,977
```

---

## Conditions for the Diversification Benefit

### Required Assumptions
1. **Cash needs are normally distributed**
   - Bell curve distribution
   - Most outcomes near the mean

2. **Cash needs are independent (uncorrelated)**
   - Shortage at one affiliate doesn't predict shortage at another
   - No systematic factors affecting all affiliates simultaneously

3. **Central cash manager can transfer funds quickly**
   - Wire transfer capability
   - Real-time visibility into positions

### When Assumptions May Not Hold
- **Economic shocks** affect all affiliates simultaneously
- **Industry downturns** create correlated shortfalls
- **Currency crises** impact multiple regions
- **Seasonal patterns** that are synchronized

In these cases, the diversification benefit may be reduced.

---

## Key Takeaways

1. **Precautionary balances** protect against forecast errors and unexpected expenses
2. **Decentralized systems** require each affiliate to maintain its own buffer
3. **Centralized systems** can use **portfolio theory** to reduce total precautionary cash
4. The formula assumes **independent (uncorrelated)** cash needs across affiliates
5. Teltrex example: **46.5% reduction** in precautionary balances ($286,023 saved)
6. The more affiliates, the **greater the diversification benefit**
7. Freed-up cash can be **invested productively** elsewhere

---

## Key Formulas

### Portfolio Standard Deviation (Independent Cash Flows)
```
σ_portfolio = sqrt(σ₁² + σ₂² + ... + σₙ²)
```

### Precautionary Balance (at k standard deviations)
```
Precautionary Balance = k x σ
```

Where k = number of standard deviations (e.g., 3 for 99.87% confidence)

### Savings from Centralization
```
Savings = (Sum of Individual Precautionary Balances) - (Centralized Precautionary Balance)
        = k x (σ₁ + σ₂ + ... + σₙ) - k x sqrt(σ₁² + σ₂² + ... + σₙ²)
        = k x [Σσᵢ - sqrt(Σσᵢ²)]
```

---

*Previous: [Bilateral Netting of Internal and External Net Cash Flows](05-bilateral-netting-internal-external.md)*
*Next: [Cash Management Systems in Practice](07-cash-management-practice.md)*
