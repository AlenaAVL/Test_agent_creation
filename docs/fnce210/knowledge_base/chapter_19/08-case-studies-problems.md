# Case Studies and Practice Problems

## Overview

This section contains the case studies, discussion questions, and practice problems from Chapter 19. Working through these exercises will reinforce your understanding of multinational cash management concepts.

---

## Mini Case 1: Efficient Funds Flow at Eastern Trading Company

### Company Background

**Eastern Trading Company of Singapore:**
- Purchases spices in bulk from around the world
- Packages them into consumer-size quantities
- Sells through sales affiliates in Hong Kong, the United Kingdom, and the United States

### The Payments Matrix

For a recent month, the following payments matrix of interaffiliate cash flows was forecast (stated in Singapore dollars, S$000):

|                         | **Disbursements** |           |       |       |                  |
|-------------------------|-------------------|-----------|-------|-------|------------------|
| **Receipts**            | Singapore         | Hong Kong | U.K.  | U.S.  | Total Receipts   |
| Singapore               | --                | 40        | 75    | 55    | 170              |
| Hong Kong               | 8                 | --        | --    | 22    | 30               |
| U.K.                    | 15                | --        | --    | 17    | 32               |
| U.S.                    | 11                | 25        | 9     | --    | 45               |
| **Total Disbursements** | 34                | 65        | 84    | 94    | 277              |

### Questions

**Part A:** Show how Eastern Trading can use multilateral netting to minimize the foreign exchange transactions necessary to settle interaffiliate payments.

**Part B:** If foreign exchange transactions cost the company 0.5 percent, what savings result from netting?

---

### Solution to Mini Case 1

#### Part A: Multilateral Netting Analysis

**Step 1: Calculate Net Position for Each Affiliate**

| Affiliate | Total Receipts | Total Disbursements | Net Position |
|-----------|----------------|---------------------|--------------|
| Singapore | S$170,000 | S$34,000 | +S$136,000 (Net Receiver) |
| Hong Kong | S$30,000 | S$65,000 | -S$35,000 (Net Payer) |
| U.K. | S$32,000 | S$84,000 | -S$52,000 (Net Payer) |
| U.S. | S$45,000 | S$94,000 | -S$49,000 (Net Payer) |
| **Total** | S$277,000 | S$277,000 | S$0 |

**Step 2: Verify Balance**
```
Net Receivers: +S$136,000 (Singapore)
Net Payers: -S$35,000 - S$52,000 - S$49,000 = -S$136,000
Balance: S$0 ✓
```

**Step 3: Multilateral Netting Flow Diagram**

```
                    Singapore
                   (Parent/HQ)
                        ^
                        |
              +----S$136,000----+
              |                 |
              |                 |
    S$35,000  |                 | S$52,000
              |                 |
              v                 v
         Hong Kong            U.K.
         (pays)              (pays)

                    S$49,000
                        |
                        v
                      U.S.
                     (pays)
```

**With multilateral netting: 3 transactions**
- Hong Kong pays Singapore: S$35,000
- U.K. pays Singapore: S$52,000
- U.S. pays Singapore: S$49,000

**Total funds transferred with netting: S$136,000**

#### Part B: Cost Savings Calculation

**Without Netting:**
- Number of transactions: N(N-1) = 4(3) = 12 transactions
- Total funds transferred: S$277,000
- Transaction cost: S$277,000 x 0.005 = **S$1,385**

**With Multilateral Netting:**
- Number of transactions: 3 (all affiliates pay Singapore)
- Total funds transferred: S$136,000
- Transaction cost: S$136,000 x 0.005 = **S$680**

**Savings:**
```
Cost without netting:    S$1,385
Cost with netting:       S$680
─────────────────────────────────
Monthly savings:         S$705
Annual savings:          S$705 x 12 = S$8,460
```

**Percentage Reduction:**
```
In transaction volume: (S$277,000 - S$136,000) / S$277,000 = 50.9%
In transaction costs: (S$1,385 - S$680) / S$1,385 = 50.9%
```

---

## Mini Case 2: Eastern Trading Company's New MBA

### Background

Eastern Trading Company of Singapore presently follows a **decentralized system** of cash management where it and its affiliates each maintain their own transaction and precautionary cash balances.

### Assumptions
- Cash needs are normally distributed
- Cash needs are independent from one another
- Corporate policy: Maintain **2.5 standard deviations** of cash as precautionary holdings
- At 2.5 standard deviations: 99.37% probability of having enough cash

### Projected Data for Current Month

| Affiliate | Expected Transactions | One Standard Deviation |
|-----------|----------------------|------------------------|
| Singapore | S$125,000 | S$40,000 |
| Hong Kong | S$60,000 | S$25,000 |
| United Kingdom | S$95,000 | S$40,000 |
| United States | S$70,000 | S$35,000 |

### Questions

**Part A:** Determine the amount of cash Eastern Trading needs to hold in precautionary balances under its current decentralized system.

**Part B:** Determine the level of precautionary cash it would need to hold under a centralized system.

**Part C:** Was the new MBA a good hire?

---

### Solution to Mini Case 2

#### Part A: Decentralized System Calculation

**Step 1: Calculate Precautionary Balance for Each Affiliate**

At 2.5 standard deviations:

| Affiliate | Expected Trans. (a) | Std. Dev. (b) | Precautionary (2.5b) | Total (a + 2.5b) |
|-----------|---------------------|---------------|---------------------|------------------|
| Singapore | S$125,000 | S$40,000 | S$100,000 | S$225,000 |
| Hong Kong | S$60,000 | S$25,000 | S$62,500 | S$122,500 |
| U.K. | S$95,000 | S$40,000 | S$100,000 | S$195,000 |
| U.S. | S$70,000 | S$35,000 | S$87,500 | S$157,500 |
| **Total** | **S$350,000** | -- | **S$350,000** | **S$700,000** |

**Decentralized Precautionary Balances: S$350,000**

**Total Cash (Decentralized): S$700,000**

#### Part B: Centralized System Calculation

**Step 1: Calculate Portfolio Standard Deviation**

```
Portfolio Std. Dev. = sqrt[(S$40,000)² + (S$25,000)² + (S$40,000)² + (S$35,000)²]
```

Breaking it down:
```
(S$40,000)² = 1,600,000,000
(S$25,000)² =   625,000,000
(S$40,000)² = 1,600,000,000
(S$35,000)² = 1,225,000,000
───────────────────────────
Sum         = 5,050,000,000

Square root = S$71,063
```

**Step 2: Calculate Centralized Precautionary Balance**

```
Centralized Precautionary Balance = 2.5 x S$71,063 = S$177,658
```

**Step 3: Calculate Total Centralized Cash**

```
Transaction Balances:           S$350,000
Precautionary Balance:          S$177,658
────────────────────────────────────────
Total Cash (Centralized):       S$527,658
```

#### Part C: Was the New MBA a Good Hire?

**Comparison:**

| Component | Decentralized | Centralized | Savings |
|-----------|---------------|-------------|---------|
| Transaction Balances | S$350,000 | S$350,000 | S$0 |
| Precautionary Balances | S$350,000 | S$177,658 | **S$172,342** |
| **Total Cash** | **S$700,000** | **S$527,658** | **S$172,342** |

**Analysis:**
```
Reduction in precautionary cash: S$350,000 - S$177,658 = S$172,342
Percentage reduction: S$172,342 / S$350,000 = 49.2%
```

**Value of the Savings:**
If freed-up cash earns 4% annually:
```
Annual benefit: S$172,342 x 0.04 = S$6,894 per year
```

**Conclusion: Yes, the new MBA was a good hire!**

The MBA's recommendation to centralize cash management would:
- Free up S$172,342 in precautionary cash
- Reduce total cash requirements by 24.6%
- Generate ongoing annual benefits from investing the freed-up cash

---

## End-of-Chapter Questions

### Question 1

**Describe the key factors contributing to effective cash management within a firm. Why is the cash management process more difficult in a MNC?**

#### Answer

**Key Factors for Effective Cash Management:**

1. **Accurate Cash Forecasting**
   - Reliable predictions of cash receipts and disbursements
   - Understanding of payment patterns and timing

2. **Appropriate Cash Balances**
   - Sufficient transaction balances for scheduled payments
   - Adequate precautionary balances for unexpected needs
   - Avoiding excessive idle cash

3. **Optimal Investment of Excess Funds**
   - Identifying best available rates
   - Matching investment maturities to cash needs
   - Minimizing idle balances

4. **Efficient Borrowing**
   - Access to favorable borrowing rates
   - Appropriate credit facilities in place
   - Quick access to funds when needed

5. **Minimized Transaction Costs**
   - Reduced number of transactions
   - Efficient payment processing
   - Competitive banking arrangements

**Why More Difficult for MNCs:**

| Challenge | Explanation |
|-----------|-------------|
| **Multiple Currencies** | Must manage cash in various denominations |
| **FX Transaction Costs** | Each currency conversion incurs expense (0.25-1.5%) |
| **Exchange Rate Risk** | Currency fluctuations affect cash values |
| **Geographic Dispersion** | Cash scattered across different countries/time zones |
| **Regulatory Differences** | Different rules on netting, capital flows, taxes |
| **Communication Complexity** | Coordinating across multiple affiliates |
| **Different Banking Systems** | Varying banking practices and capabilities |
| **Political Risk** | Potential for capital controls or restrictions |

---

### Question 2

**Discuss the pros and cons of a MNC having a centralized cash manager handle all investment and borrowing for all affiliates of the MNC versus each affiliate having a local manager who performs the cash management activities of the affiliate.**

#### Answer

**Centralized Cash Management:**

| Pros | Cons |
|------|------|
| Global visibility of all cash positions | Requires significant infrastructure |
| Access to best global investment rates | May not respond quickly to local conditions |
| Access to best global borrowing rates | Administrative complexity |
| Reduced precautionary balances (portfolio effect) | Potential resistance from local managers |
| Economies of scale on transactions | Time zone challenges |
| Prevention of mislocated funds | Centralization may not suit all cultures |
| Better coordination and control | Single point of failure risk |
| Professional treasury expertise | Higher initial implementation cost |
| Foundation for transaction exposure management | |
| Reduced FX costs through netting | |

**Decentralized Cash Management:**

| Pros | Cons |
|------|------|
| Local market knowledge | Suboptimal rates (one borrows high while another invests low) |
| Quick response to local conditions | Higher total precautionary balances |
| Autonomy for local managers | Risk of mislocated funds |
| Simpler administrative structure | Higher FX transaction costs |
| No centralization costs | Lack of global visibility |
| Flexibility | Inconsistent practices across affiliates |
| | No netting benefits |

**Recommendation:** The chapter makes a strong case for centralized cash management due to the significant cost savings from netting, reduced precautionary balances, and improved funds mobilization. However, the optimal approach depends on the MNC's size, complexity, and geographic dispersion.

---

## Practice Problem 1

### Problem Statement

Assume that interaffiliate cash flows are uncorrelated with one another. Calculate the standard deviation of the portfolio of cash held by the centralized depository for the following affiliate members:

| Affiliate | Expected Transactions | Standard Deviation |
|-----------|----------------------|-------------------|
| U.S. | $100,000 | $40,000 |
| Canada | $150,000 | $60,000 |
| Mexico | $175,000 | $30,000 |
| Chile | $200,000 | $70,000 |

### Solution

**Step 1: Apply the Portfolio Standard Deviation Formula**

```
Portfolio Std. Dev. = sqrt[(Std. Dev.₁)² + (Std. Dev.₂)² + (Std. Dev.₃)² + (Std. Dev.₄)²]
```

**Step 2: Calculate Each Squared Term**

```
($40,000)² = 1,600,000,000
($60,000)² = 3,600,000,000
($30,000)² =   900,000,000
($70,000)² = 4,900,000,000
```

**Step 3: Sum the Squared Terms**

```
Sum = 1,600,000,000 + 3,600,000,000 + 900,000,000 + 4,900,000,000
    = 11,000,000,000
```

**Step 4: Take the Square Root**

```
Portfolio Std. Dev. = sqrt(11,000,000,000) = $104,881
```

**Answer: $104,881**

### Comparison to Decentralized

| Approach | Standard Deviation | Precautionary (3 Std Dev) |
|----------|-------------------|---------------------------|
| Sum of Individual | $200,000 | $600,000 |
| Portfolio | $104,881 | $314,643 |
| **Savings** | **$95,119** | **$285,357** |

---

## Additional Practice Problems

### Problem 2: Bilateral Netting

Given the following interaffiliate payments matrix ($000):

|           | U.S. | Japan | U.K. |
|-----------|------|-------|------|
| U.S.      | --   | 50    | 30   |
| Japan     | 40   | --    | 25   |
| U.K.      | 35   | 20    | --   |

**Questions:**
a) How many transactions occur without netting?
b) How many transactions occur with bilateral netting?
c) What is the total funds transferred with bilateral netting?

### Solution to Problem 2

**a) Without Netting:**
```
Transactions = N(N-1) = 3(2) = 6 transactions
```

**b) With Bilateral Netting:**
```
Maximum transactions = N(N-1)/2 = 3(2)/2 = 3 transactions
```

**c) Bilateral Net Flows:**

| Pair | Gross Flows | Net Flow |
|------|-------------|----------|
| U.S.-Japan | $50K + $40K | $10K (Japan pays U.S.) |
| U.S.-U.K. | $30K + $35K | $5K (U.K. pays U.S.) |
| Japan-U.K. | $25K + $20K | $5K (Japan pays U.K.) |
| **Total** | | **$20K** |

**Total funds transferred with bilateral netting: $20,000**

---

### Problem 3: Cost Savings

Using the data from Problem 2, if transaction costs are 0.75%:

a) What is the cost without netting?
b) What is the cost with bilateral netting?
c) What is the cost with multilateral netting?

### Solution to Problem 3

**a) Without Netting:**
```
Total gross flows = 50 + 30 + 40 + 25 + 35 + 20 = $200,000
Cost = $200,000 x 0.0075 = $1,500
```

**b) With Bilateral Netting:**
```
Total net flows = $20,000
Cost = $20,000 x 0.0075 = $150
Savings = $1,500 - $150 = $1,350
```

**c) With Multilateral Netting:**

First, calculate net positions:
| Affiliate | Receipts | Disbursements | Net |
|-----------|----------|---------------|-----|
| U.S. | $75K | $80K | -$5K |
| Japan | $70K | $65K | +$5K |
| U.K. | $55K | $55K | $0 |

Only one transaction needed: U.S. pays Japan $5,000

```
Total flows = $5,000
Cost = $5,000 x 0.0075 = $37.50
Savings vs. no netting = $1,500 - $37.50 = $1,462.50
```

---

## Key Takeaways from Practice Problems

1. **Multilateral netting** provides the greatest cost savings
2. **Portfolio diversification** significantly reduces precautionary balance needs
3. The **more affiliates** in the system, the greater the potential benefits
4. Always verify that **net positions sum to zero** for interaffiliate flows
5. Consider both **direct cost savings** and **opportunity costs** of freed-up cash

---

*Previous: [Cash Management Systems in Practice](07-cash-management-practice.md)*
*Return to: [Chapter 19 Overview](README.md)*
