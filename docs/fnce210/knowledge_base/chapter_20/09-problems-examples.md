# 09 - Problems, Examples, and Case Study

## Textbook Problems with Solutions

### Problem 1: Banker's Acceptance Calculations (90-Day)

**Given Information:**
- Face amount of promissory note: **$2,000,000**
- Time to maturity: **90 days**
- Acceptance commission: **1.25%** (annual rate)
- Market rate for 90-day B/As: **7%** (discount rate)

**Required:**
1. Amount exporter receives if holding B/A to maturity
2. Amount exporter receives if discounting B/A with importer's bank

---

#### Solution Part 1: Holding to Maturity

**Formula:**
```
Amount = Face Value × [1 - (Commission Rate × Days / 360)]
```

**Calculation:**
```
Amount = $2,000,000 × [1 - (0.0125 × 90/360)]
Amount = $2,000,000 × [1 - (0.0125 × 0.25)]
Amount = $2,000,000 × [1 - 0.003125]
Amount = $2,000,000 × 0.996875
Amount = $1,993,750
```

**Answer:** Exporter receives **$1,993,750** at maturity.

**Acceptance Commission:**
```
Commission = $2,000,000 - $1,993,750 = $6,250
```

---

#### Solution Part 2: Discounting the B/A

**Formula:**
```
Amount = Face Value × [1 - ((B/A Rate + Commission Rate) × Days / 360)]
```

**Calculation:**
```
Total discount rate = 7% + 1.25% = 8.25%

Amount = $2,000,000 × [1 - (0.0825 × 90/360)]
Amount = $2,000,000 × [1 - (0.0825 × 0.25)]
Amount = $2,000,000 × [1 - 0.020625]
Amount = $2,000,000 × 0.979375
Amount = $1,958,750
```

**Answer:** Exporter receives **$1,958,750** immediately.

---

#### Summary Table: Problem 1

| Scenario | Amount Received | When | Difference from Face |
|----------|----------------|------|---------------------|
| Hold to maturity | $1,993,750 | Day 90 | $6,250 (commission) |
| Discount now | $1,958,750 | Day 0 | $41,250 (total) |

---

### Problem 2: Banker's Acceptance Calculations (120-Day)

**Given Information:**
- Face amount: **$1,000,000**
- Time to maturity: **120 days**
- Acceptance commission: **1.75%** (annual rate)
- Market rate for 120-day B/As: **5.75%** (discount rate)
- Exporter's opportunity cost of capital: **11%** (annual)

**Required:**
1. Amount exporter receives if holding B/A to maturity
2. Amount exporter receives if discounting B/A with importer's bank
3. Bond equivalent yield the importer's bank earns from discounting
4. Should the exporter discount or hold to maturity?

---

#### Solution Part 1: Holding to Maturity

**Formula:**
```
Amount = Face Value × [1 - (Commission Rate × Days / 360)]
```

**Calculation:**
```
Amount = $1,000,000 × [1 - (0.0175 × 120/360)]
Amount = $1,000,000 × [1 - (0.0175 × 0.3333)]
Amount = $1,000,000 × [1 - 0.005833]
Amount = $1,000,000 × 0.994167
Amount = $994,167
```

**Answer:** Exporter receives **$994,167** at maturity.

---

#### Solution Part 2: Discounting the B/A

**Formula:**
```
Amount = Face Value × [1 - ((B/A Rate + Commission Rate) × Days / 360)]
```

**Calculation:**
```
Total discount rate = 5.75% + 1.75% = 7.50%

Amount = $1,000,000 × [1 - (0.075 × 120/360)]
Amount = $1,000,000 × [1 - (0.075 × 0.3333)]
Amount = $1,000,000 × [1 - 0.025]
Amount = $1,000,000 × 0.975
Amount = $975,000
```

**Answer:** Exporter receives **$975,000** immediately.

---

#### Solution Part 3: Bank's Bond Equivalent Yield

The bank pays $975,000 and receives $1,000,000 at maturity.

**Formula:**
```
BEY = (Face Value / Purchase Price - 1) × (365 / Days)
```

**Calculation:**
```
BEY = ($1,000,000 / $975,000 - 1) × (365/120)
BEY = (1.02564 - 1) × 3.0417
BEY = 0.02564 × 3.0417
BEY = 7.80%
```

**Answer:** Bank earns **7.80% bond equivalent yield**.

---

#### Solution Part 4: Should Exporter Discount?

**Relevant comparison:**
- Receive $975,000 now, OR
- Receive $994,167 in 120 days

**Bond equivalent yield from waiting:**
```
BEY = ($994,167 / $975,000 - 1) × (365/120)
BEY = (1.01966 - 1) × 3.0417
BEY = 0.01966 × 3.0417
BEY = 5.98%
```

**Note:** The acceptance commission is paid regardless of the discount decision, so it is not marginal to this analysis.

**Decision Rule:**
| Exporter's Opportunity Cost | Implicit Return from Waiting | Decision |
|---------------------------|------------------------------|----------|
| 11% | 5.98% | **Discount now** |

Since the exporter's opportunity cost (11%) **exceeds** the implicit return from waiting (5.98%), the exporter should **discount the B/A** and invest the proceeds at their higher opportunity rate.

---

#### Complete Summary: Problem 2

| Metric | Value |
|--------|-------|
| Holding to maturity | $994,167 |
| Discounting immediately | $975,000 |
| Bank's BEY | 7.80% |
| Exporter's implied yield if waiting | 5.98% |
| Exporter's opportunity cost | 11.00% |
| **Recommendation** | **Discount now** |

---

## Additional Practice Problems

### Practice Problem A: Basic B/A Calculation

**Given:**
- Face value: $500,000
- Days to maturity: 60
- Acceptance commission: 1.5%
- B/A market rate: 4.5%

**Calculate:**
1. Amount if held to maturity
2. Amount if discounted

**Solution:**

*Holding to maturity:*
```
Amount = $500,000 × [1 - (0.015 × 60/360)]
Amount = $500,000 × [1 - 0.0025]
Amount = $500,000 × 0.9975
Amount = $498,750
```

*Discounting:*
```
Total rate = 4.5% + 1.5% = 6.0%
Amount = $500,000 × [1 - (0.06 × 60/360)]
Amount = $500,000 × [1 - 0.01]
Amount = $500,000 × 0.99
Amount = $495,000
```

---

### Practice Problem B: Decision Analysis

**Given:**
- Holding amount: $498,750 (Day 60)
- Discounting amount: $495,000 (Day 0)
- Exporter's opportunity cost: 8%

**Question:** Should the exporter discount?

**Solution:**
```
Implied BEY from waiting = ($498,750 / $495,000 - 1) × (365/60)
Implied BEY = (1.00758 - 1) × 6.0833
Implied BEY = 4.61%

Since 8% > 4.61%, DISCOUNT NOW.
```

---

## Mini Case: American Machine Tools Inc.

### Case Background

**Company Profile:**
- Name: American Machine Tools Inc.
- Location: Midwestern United States
- Product: Tool-and-die-making equipment

**Current Situation:**
- Inquiry from Moldovan government representative
- Order size: $5,000,000
- U.S. economy growing, but company having difficult year
- Additional sales would help significantly
- Without sale, layoffs likely

### The Problem

The sales manager is **doubtful** that the Moldovan government will be able to obtain enough **hard currency** to make the purchase.

**Key Question:** Is there a way American Machine Tools can make the sale to Moldova?

---

### Case Analysis

#### Why Traditional Financing May Not Work

| Challenge | Explanation |
|-----------|-------------|
| **Hard currency shortage** | Moldova may lack USD reserves |
| **Credit unavailable** | Banks may not lend to Moldova |
| **L/C infeasible** | Moldovan banks may not be creditworthy |
| **Direct payment impossible** | No foreign exchange for purchase |

---

### Potential Solutions

#### Option 1: Countertrade - Counterpurchase

**Structure:**
- American Machine Tools sells equipment to Moldova ($5M)
- Company agrees to purchase Moldovan goods in return
- Could be agricultural products, raw materials, or manufactured goods

**Advantages:**
- No hard currency needed by Moldova
- Sale can proceed
- Jobs preserved at American Machine Tools

**Challenges:**
- Must find market for Moldovan goods
- Quality/desirability of goods unknown
- Additional transaction costs

---

#### Option 2: Countertrade - Barter

**Structure:**
- Direct exchange of equipment for Moldovan commodities
- Value set at agreed-upon amounts

**Considerations:**
- What does Moldova have to offer?
- Can American Machine Tools use or sell the goods?
- Transportation and logistics

---

#### Option 3: Buy-Back Arrangement

**Structure:**
- Sell equipment that produces exportable goods
- Agree to purchase portion of output
- Moldova uses export proceeds to pay over time

**Feasibility:**
- Depends on what equipment produces
- May require longer-term commitment
- Most applicable if selling manufacturing plant

---

#### Option 4: Government Assistance - Ex-Im Bank

**Structure:**
- Apply for Ex-Im Bank financing
- Direct loan or loan guarantee program
- Credit insurance for political/commercial risk

**Challenges:**
- Ex-Im Bank board limitations
- Moldova may not qualify
- Processing time

**Possibility:**
- Working capital guarantee for production
- Credit insurance if some payment possible

---

#### Option 5: Forfaiting

**Structure:**
- Moldova issues promissory notes
- Forfaiter purchases notes at discount
- American Machine Tools receives cash

**Requirements:**
- Need bank guarantee (aval) on notes
- Finding forfaiter willing to take Moldova risk
- Likely high discount rate

---

#### Option 6: Combination Approach

**Most Realistic Solution:**

1. **Partial counterpurchase**: Moldova pays portion in goods
2. **Partial deferred payment**: Notes for remainder
3. **Credit insurance**: Ex-Im coverage for notes
4. **Forfaiting**: Sell insured notes to forfaiter

---

### Recommended Solution

Given the circumstances, a **countertrade arrangement** (likely counterpurchase or barter) appears most feasible:

**Implementation Steps:**

1. **Identify Moldovan exports**
   - Wine (Moldova is wine producer)
   - Agricultural products
   - Textiles
   - Other commodities

2. **Negotiate counterpurchase terms**
   - $5M equipment sale
   - Commit to purchase $3-4M in Moldovan goods over 3-5 years

3. **Find markets for Moldovan goods**
   - Trading company partnership
   - Direct sales efforts
   - Offset via existing supply needs

4. **Structure payment**
   - Partial cash payment if possible
   - Remainder via counterpurchase obligation

5. **Documentation**
   - Sales contract for equipment
   - Counterpurchase agreement
   - Quality specifications for Moldovan goods

---

### Case Discussion Questions

1. **What are the risks** to American Machine Tools in a countertrade arrangement?

2. **How should the company** value Moldovan goods in the counterpurchase?

3. **What expertise** does the company need to execute countertrade?

4. **Are there trading companies** that specialize in Eastern European countertrade?

5. **Should the company accept below-market value** for Moldovan goods to make the sale?

6. **What is the true cost** of counterpurchase (discount from market + transaction costs)?

---

### Lessons from the Case

| Lesson | Application |
|--------|-------------|
| **Countertrade is practical** | Enables sales otherwise impossible |
| **Flexibility required** | Must adapt to buyer constraints |
| **Hidden costs exist** | Discount on goods, transaction complexity |
| **Expertise needed** | May need trading company assistance |
| **Employment considerations** | Countertrade saves jobs |
| **Creative solutions** | Multiple options should be considered |

---

## Chapter Review Questions

### Conceptual Questions

1. **Why is international trade more difficult and risky** than domestic trade from the exporter's perspective?

2. **What three basic documents** are necessary to conduct a typical foreign commerce trade? Briefly discuss the purpose of each.

3. **How does a time draft become** a banker's acceptance?

4. **Discuss the various ways** the exporter can receive payment after the importer's bank accepts the time draft.

5. **What is a forfaiting transaction?**

6. **What is the purpose** of the Export-Import Bank?

7. **Should a country's government** assist private business in international trade through direct loans, loan guarantees, and/or credit insurance?

8. **Briefly discuss** the various types of countertrade.

9. **Discuss pros and cons** of countertrade from country and firm perspectives.

10. **What is the difference** between a buy-back transaction and a counterpurchase?

---

### Quick Reference: Formula Summary

| Formula | Purpose |
|---------|---------|
| `Commission = FV × Rate × (Days/360)` | Calculate acceptance fee |
| `Maturity Amount = FV × [1 - (Comm × Days/360)]` | Amount if holding |
| `Discount Amount = FV × [1 - ((BA + Comm) × Days/360)]` | Amount if discounting |
| `BEY = (FV/Price - 1) × (365/Days)` | Bond equivalent yield |

---

### Key Numerical Relationships to Remember

| Input | 60-Day Example | 90-Day Example | 120-Day Example |
|-------|---------------|----------------|-----------------|
| Days/360 | 0.1667 | 0.25 | 0.3333 |
| 365/Days | 6.0833 | 4.0556 | 3.0417 |

---

*Previous: [08-countertrade.md](08-countertrade.md)*

*Return to: [README.md](README.md) - Chapter Overview*
