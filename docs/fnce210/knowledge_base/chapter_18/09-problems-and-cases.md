# Problems and Mini Cases

## Study Questions

### Conceptual Questions

1. **Why is capital budgeting analysis so important to the firm?**

   Capital budgeting determines the firm's productive capacity, profitability, competitive position, and long-run survival. These investment decisions are typically expensive relative to the firm's overall value and shape the firm's future.

2. **What is the intuition behind the NPV capital budgeting framework?**

   NPV compares the present value of all cash inflows against all cash outflows. A positive NPV means the investment creates shareholder wealth by returning more than it costs in present value terms.

3. **Discuss what is meant by the incremental cash flows of a capital project.**

   Incremental cash flows are the changes in the firm's total cash flows that are directly attributable to the capital expenditure. They exclude sunk costs and include opportunity costs and side effects on other projects.

4. **Discuss the nature of the equation sequence, Equations 18.2a to 18.2f.**

   The sequence shows progressively simplified versions of the cash flow formula:
   - 18.2a: Complete breakdown with interest
   - 18.2b: Expressed using net income
   - 18.2c-d: Excluding interest effects
   - 18.2e-f: Separating operating cash flow from depreciation tax shield

5. **What makes the APV capital budgeting framework useful for analyzing foreign capital expenditures?**

   APV separates different cash flow components, allowing each to be discounted at an appropriate rate. This facilitates analysis of special cash flows common in international projects (concessionary loans, blocked funds, tax shields).

6. **Relate the concept of lost sales to the definition of incremental cash flows.**

   Lost sales occur when a new project cannibalizes existing operations. These must be subtracted from new project revenues to calculate true incremental cash flows.

7. **What problems can enter into the capital budgeting analysis if project debt is evaluated instead of the borrowing capacity created by the project?**

   Using actual project debt rather than borrowing capacity would bias the APV:
   - Favorably if the project is financed with more debt than optimal
   - Unfavorably if financed with less debt than optimal

8. **What is the nature of a concessionary loan and how is it handled in the APV model?**

   A concessionary loan is below-market-rate financing from a host government. The APV model values the benefit as the difference between the face value and the present value of payments discounted at the normal borrowing rate.

9. **What is the intuition of discounting the various cash flows in the APV model at specific discount rates?**

   Each cash flow should be discounted at a rate reflecting its risk. Operating cash flows face business risk (use $K_{ud}$), while tax shields are relatively certain (use $i_d$).

10. **In the Modigliani-Miller equation, why is the market value of the levered firm greater than the market value of an equivalent unlevered firm?**

    The levered firm receives tax savings from the tax deductibility of interest payments. These tax shields represent cash that does not go to the government and thus increases firm value.

11. **Discuss the difference between performing the capital budgeting analysis from the parent firm's perspective as opposed to the subsidiary's perspective.**

    The parent's perspective converts cash flows to home currency and considers only remittable flows. A project can be profitable from the subsidiary's view but unprofitable from the parent's view if funds are blocked or exchange rates move adversely.

12. **Define the concept of a real option. Discuss some of the various real options a firm can be confronted with when investing in real projects.**

    Real options apply options pricing to real investments. Types include:
    - Timing option (delay investment)
    - Growth option (expand if successful)
    - Suspension option (temporarily halt operations)
    - Abandonment option (exit early)
    - Switching options (change inputs/outputs)

13. **Discuss the conditions under which the capital expenditure of a foreign subsidiary might have a positive NPV in local currency terms but be unprofitable from the parent firm's perspective.**

    This can occur when:
    - Cash flows are blocked from repatriation
    - Extra taxes are imposed on remittances
    - The foreign currency depreciates significantly in real terms against the parent's currency

---

## Numerical Problems

### Problem 1: Borrowing Capacity

**The Alpha Company** plans to establish a subsidiary in Hungary to manufacture fashion wristwatches.

**Given:**
- Total assets: $70 million
- Equity financed: $45 million
- Debt financed: $25 million (= $70M - $45M)
- Current optimal debt ratio: 35.7% (= $25M / $70M)
- Construction cost: HUF 2,400,000,000
- Host country loan: HUF 1,800,000,000 (75% of project)

**Question:** What amount of debt should be used to calculate tax shields on interest payments?

**Solution:**

The borrowing capacity is based on the firm's optimal debt ratio, not the actual project financing:

1. Calculate optimal debt ratio: $\lambda = 25/70 = 35.7\%$

2. Calculate borrowing capacity:
   - If the spot rate is, say, HUF 250/$1.00
   - Project cost in dollars = HUF 2,400,000,000 / 250 = $9,600,000
   - Borrowing capacity = 35.7% x $9,600,000 = $3,427,200

3. For tax shield calculations:
   - Ratio to apply = Optimal ratio / Actual loan ratio = 35.7% / 75% = 47.6%
   - Use 47.6% of the HUF 1,800,000,000 loan interest for tax shields

---

### Problem 2: Exchange Rate Forecast with PPP

**Given:**
- Current spot rate: HUF 250/$1.00
- Hungarian inflation: 10% annually
- U.S. inflation: 3% annually

**Question:** What spot exchange rate should be forecast five years into the future?

**Solution:**

Using PPP (Equation 18.8):

$$\bar{S}_5 = S_0 \times \frac{(1+\pi_d)^5}{(1+\pi_f)^5}$$

$$\bar{S}_5 = 250 \times \frac{(1.03)^5}{(1.10)^5}$$

$$\bar{S}_5 = 250 \times \frac{1.1593}{1.6105}$$

$$\bar{S}_5 = 250 \times 0.7198 = 179.95$$

**Answer:** HUF 179.95/$1.00

**Interpretation:** The dollar is expected to appreciate against the forint because U.S. inflation (3%) is lower than Hungarian inflation (10%).

---

### Problem 3: WACC and All-Equity Cost of Capital

**The Beta Corporation:**
- Optimal debt ratio ($\lambda$): 40%
- Cost of equity capital ($K_l$): 12%
- Before-tax borrowing rate ($i$): 8%
- Marginal tax rate ($\tau$): 35%

**Calculate:**
a) Weighted-average cost of capital (WACC)
b) Cost of equity for an equivalent all-equity financed firm ($K_u$)

**Solution:**

**Part (a): WACC**

$$K = (1-\lambda)K_l + \lambda i(1-\tau)$$

$$K = (1-0.40)(0.12) + (0.40)(0.08)(1-0.35)$$

$$K = (0.60)(0.12) + (0.40)(0.08)(0.65)$$

$$K = 0.072 + 0.0208 = 0.0928 = 9.28\%$$

**Part (b): All-Equity Cost of Capital**

Using Equation 18.5b:
$$K = K_u(1-\tau\lambda)$$

Solving for $K_u$:
$$K_u = \frac{K}{1-\tau\lambda} = \frac{0.0928}{1-(0.35)(0.40)} = \frac{0.0928}{0.86} = 10.79\%$$

---

### Problem 4: Concessionary Loan Benefit

**Zeda Inc., a U.S. MNC:**
- Concessionary loan: DKK 15,000,000
- Concessionary rate: 4% per annum
- Normal USD borrowing rate: 6%
- Normal DKK borrowing rate: 5.5%
- Loan repayment: 3 equal annual installments
- Current spot rate: DKK 5.60/$1.00
- U.S. inflation: 3%
- Denmark inflation: 2.5%

**Question:** What is the present value of the benefit of the concessionary loan?

**Solution:**

**Step 1: Calculate expected exchange rates**

$$\bar{S}_t = 5.60 \times \frac{(1.03)^t}{(1.025)^t}$$

| Year | $\bar{S}_t$ (DKK/$) | 1/$\bar{S}_t$ ($/DKK) |
|------|---------------------|----------------------|
| 1 | 5.627 | 0.1777 |
| 2 | 5.654 | 0.1769 |
| 3 | 5.682 | 0.1760 |

**Step 2: Calculate loan payments in DKK**

Annual principal = DKK 15,000,000 / 3 = DKK 5,000,000

| Year | Principal | Interest | Total Payment (DKK) |
|------|-----------|----------|---------------------|
| 1 | 5,000,000 | 600,000 | 5,600,000 |
| 2 | 5,000,000 | 400,000 | 5,400,000 |
| 3 | 5,000,000 | 200,000 | 5,200,000 |

Interest Year 1 = 0.04 x 15,000,000 = DKK 600,000
Interest Year 2 = 0.04 x 10,000,000 = DKK 400,000
Interest Year 3 = 0.04 x 5,000,000 = DKK 200,000

**Step 3: Convert to dollars and discount at normal rate**

| Year | Payment (DKK) | Payment ($) | PV @ 6% |
|------|---------------|-------------|---------|
| 1 | 5,600,000 | $995,112 | $938,785 |
| 2 | 5,400,000 | $955,260 | $850,321 |
| 3 | 5,200,000 | $915,200 | $768,528 |
| **Total** | | | **$2,557,634** |

**Step 4: Calculate benefit**

Face value in $ = DKK 15,000,000 / 5.60 = $2,678,571

$$Benefit = \$2,678,571 - \$2,557,634 = \$120,937$$

---

### Problem 5: NPV Analysis (South Africa)

**Delta Company:**
- Initial cost: ZAR 10,000
- Cash flows (ZAR): 3,000; 4,000; 5,000; 6,000; 7,000
- Parent's cost of capital: 9.5%
- U.S. inflation: 3%
- South Africa inflation: 7%
- Spot rate: ZAR 3.75/$

**Part (a): NPV in ZAR, then convert**

First, find ZAR discount rate using Fisher effect:
$$1 + K_{ZAR} = \frac{(1 + K_{USD})(1 + \pi_{ZAR})}{(1 + \pi_{USD})} = \frac{(1.095)(1.07)}{(1.03)} = 1.1377$$

$K_{ZAR} = 13.77\%$

$$NPV_{ZAR} = \frac{3,000}{1.1377} + \frac{4,000}{(1.1377)^2} + \frac{5,000}{(1.1377)^3} + \frac{6,000}{(1.1377)^4} + \frac{7,000}{(1.1377)^5} - 10,000$$

$$NPV_{ZAR} = 2,637 + 3,089 + 3,392 + 3,577 + 3,665 - 10,000 = 6,360$$

$$NPV_{USD} = ZAR\ 6,360 / 3.75 = \$1,696$$

**Part (b): Convert cash flows using PPP, then calculate NPV**

Expected rates: $\bar{S}_t = 3.75 \times \frac{(1.03)^t}{(1.07)^t}$

| Year | $\bar{S}_t$ (ZAR/$) | CF (ZAR) | CF ($) | PV @ 9.5% |
|------|---------------------|----------|--------|-----------|
| 1 | 3.609 | 3,000 | 831 | 759 |
| 2 | 3.474 | 4,000 | 1,151 | 960 |
| 3 | 3.344 | 5,000 | 1,495 | 1,139 |
| 4 | 3.219 | 6,000 | 1,864 | 1,297 |
| 5 | 3.098 | 7,000 | 2,260 | 1,436 |
| 0 | 3.75 | -10,000 | -2,667 | -2,667 |
| **Total** | | | | **$1,696** |

**Part (c): Are the NPVs the same?**

Yes, both methods yield **NPV = $1,696**. This is expected because both the exchange rate forecast and discount rate conversion incorporate the same inflation differential (PPP holds).

**Part (d): NPV with actual exchange rates**

Given: S(0)=3.75, S(1)=5.7, S(2)=6.7, S(3)=7.2, S(4)=7.7, S(5)=8.2

| Year | S(t) | CF (ZAR) | CF ($) | PV @ 9.5% |
|------|------|----------|--------|-----------|
| 1 | 5.7 | 3,000 | 526 | 480 |
| 2 | 6.7 | 4,000 | 597 | 498 |
| 3 | 7.2 | 5,000 | 694 | 528 |
| 4 | 7.7 | 6,000 | 779 | 542 |
| 5 | 8.2 | 7,000 | 854 | 542 |
| 0 | 3.75 | -10,000 | -2,667 | -2,667 |
| **Total** | | | | **-$77** |

The significant real depreciation of the rand makes the project **unprofitable** from the parent's perspective.

---

## Mini Case 1: Dorchester Ltd.

### Background

**Dorchester Ltd.** is a UK-based confectioner specializing in high-quality chocolates, selling throughout Western Europe and North America.

**Current Situation:**
- Maximum supply to US: 225,000 pounds/year
- Market penetration limited to St. Louis (west) and Atlanta (south)
- Canada sales: 65,000 pounds/year
- Current margin: GBP 3.00/pound on exports

**Proposed Project:**
- Build US manufacturing facility
- Initial North American demand: 390,000 pounds
- Growth rate: 5% annually
- Initial price: $7.70/pound
- Operating profit: $4.40/pound
- US inflation: 3%
- UK inflation: 4-5%
- Current spot rate: $1.50/GBP 1.00

**Investment Details:**
- Facility cost: $7,000,000
- Borrowing capacity increase: GBP 2,000,000
- Local concessionary financing: $1,500,000 at 7.75% for 7 years
- Alternative borrowing: GBP at 10.75%, USD at 9.5%
- All-equity cost of capital: 15%
- Depreciation period: 7 years
- Tax rate: 35% (both UK and US)

**Question:** Should Dorchester build the new manufacturing plant?

### Solution Approach

1. Calculate expected exchange rates using PPP
2. Project operating cash flows in USD
3. Calculate lost export sales in GBP, convert to USD
4. Calculate depreciation tax shields
5. Calculate concessionary loan benefit
6. Calculate interest tax shields based on borrowing capacity
7. Sum all components to find APV
8. Make decision based on APV sign

---

## Mini Case 2: Strik-it-Rich Gold Mining Company

### Background

**Strik-it-Rich** is considering expanding operations by purchasing gold-rich land.

**Given:**
- Additional production: 2,000 troy ounces/year
- Expansion cost: $2,500,000
- Current gold price: $1,400/ounce
- One-year gold futures: $1,484 (= $1,400 x 1.06)
- Extraction cost: $1,050/ounce
- Cost of capital: 10%

**Initial NPV Analysis:**
$$NPV = \frac{(\$1,400 - \$1,050) \times 2,000}{0.10} - \$2,500,000$$
$$NPV = \frac{\$350 \times 2,000}{0.10} - \$2,500,000 = \$7,000,000 - \$2,500,000 = \$4,500,000$$

**Uncertainty:**
- Russia/UK gold sales could drive price to $1,100
- Return to gold standard could raise price to $1,600
- Outcome will be known in one year

**Timing Option:**
- Purchase option on land: $250,000
- Option duration: 1 year

**Question:** What should management do?

### Solution Approach

**Scenario NPVs:**

At $1,100/ounce:
$$NPV = \frac{(\$1,100 - \$1,050) \times 2,000}{0.10} - \$2,500,000 = \$1,000,000 - \$2,500,000 = -\$1,500,000$$

At $1,600/ounce:
$$NPV = \frac{(\$1,600 - \$1,050) \times 2,000}{0.10} - \$2,500,000 = \$11,000,000 - \$2,500,000 = \$8,500,000$$

**Option Analysis:**
- If price = $1,600: Exercise option, NPV = $8,500,000
- If price = $1,100: Don't exercise, NPV = $0 (just lose option premium)

**Expected Value with Option:**
Assuming 50/50 probability:
$$E[NPV] = 0.5 \times \$8,500,000 + 0.5 \times \$0 = \$4,250,000$$

**Decision:**
- Without option: NPV = $4,500,000 (but risky)
- With option: Expected NPV = $4,250,000 - $250,000 = $4,000,000

However, the option protects against the downside ($1.5M loss becomes $250K loss). The decision depends on risk preferences and the actual probabilities assigned to each scenario.

---

## Cross-References

- **Previous Section**: [08-real-options.md](08-real-options.md) - Real options theory
- **README**: [README.md](README.md) - Chapter overview and table of contents

---

*These problems and cases illustrate the practical application of international capital budgeting concepts covered throughout Chapter 18.*
