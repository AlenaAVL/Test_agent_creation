# 07 - Worked Examples, Exhibits, and Practice Problems

## Complete Worked Examples from the Chapter

This section consolidates all worked examples from Chapter 5 with detailed step-by-step solutions.

---

## Example 5.1: Correspondent Banking Relationship

### Scenario

U.S. Importer wants to purchase merchandise from Dutch Exporter invoiced in euros.
- Invoice amount: EUR750,000
- Exchange rate offered by U.S. Bank: $1.3092/EUR1.00

### Step-by-Step Process

**Step 1:** U.S. Importer contacts U.S. Bank for exchange rate
- U.S. Bank quotes $1.3092/EUR1.00

**Step 2:** Calculate dollar amount needed
$$\text{Dollar amount} = EUR750,000 \times \$1.3092/EUR = \$981,900$$

**Step 3:** U.S. Bank debits U.S. Importer's account $981,900

**Step 4:** U.S. Bank instructs correspondent bank (EZ Bank in eurozone):
- Debit U.S. Bank's correspondent account: EUR750,000
- Credit Dutch Exporter's account: EUR750,000

**Step 5:** U.S. Bank credits its books $981,900 to reflect decrease in correspondent bank balance

### Key Takeaway

The correspondent banking network allows seamless international FX transactions through demand deposit accounts maintained between banks.

---

## Example 5.2: Calculating Cross-Rate Bid-Ask Spread

### Given Data

| Currency | American Terms | European Terms |
|----------|---------------|----------------|
| | Bid / Ask | Bid / Ask |
| $/GBP | 1.3153 / 1.3158 | 0.7600 / 0.7603 |
| $/EUR | 1.1228 / 1.1233 | 0.8903 / 0.8906 |

### Calculate EUR/GBP Cross-Rate

**EUR/GBP Bid (Equation 5.12):**
$$S^b(€/£) = S^b(\$/£) \times S^b(€/\$)$$
$$S^b(€/£) = 1.3153 \times 0.8903 = 1.17101$$

**EUR/GBP Ask:**
$$S^a(€/£) = S^a(\$/£) \times S^a(€/\$)$$
$$S^a(€/£) = 1.3158 \times 0.8906 = 1.17185$$

### Calculate GBP/EUR Cross-Rate (Reciprocals)

**GBP/EUR Ask:**
$$S^a(£/€) = \frac{1}{S^b(€/£)} = \frac{1}{1.17101} = 0.8540$$

**GBP/EUR Bid:**
$$S^b(£/€) = \frac{1}{S^a(€/£)} = \frac{1}{1.17185} = 0.8534$$

### Results Summary

| Cross-Rate | Bid | Ask | Spread |
|------------|-----|-----|--------|
| EUR/GBP | 1.17101 | 1.17185 | 0.00084 (8 points) |
| GBP/EUR | 0.8534 | 0.8540 | 0.0006 (6 points) |

### Comparison to Direct Spreads

| Rate | Spread |
|------|--------|
| EUR/$ | 0.0003 (3 points) |
| $/EUR | 0.0005 (5 points) |
| **EUR/GBP** | **0.0008 (8 points)** |

**Conclusion:** Cross-rate spreads are wider because they incorporate two underlying transaction spreads.

---

## Example 5.3: Triangular Arbitrage (Without Bid-Ask)

### Scenario

**Date:** April 3, 2019
**Starting capital:** $1,000,000
**Assumption:** Ignoring bid-ask spreads and transaction costs

### Exchange Rate Quotes

| Bank | Quote |
|------|-------|
| Credit Suisse | S($/SFr) = $1.0018/SFr |
| JPMorgan | S(JPY/$) = JPY111.49/$ |
| Mizuho Bank | S(JPY/SFr) = JPY112.20/SFr |

### Step 1: Calculate Implied Cross-Rate

$$S(¥/SFr)_{implied} = S(\$/SFr) \times S(¥/\$)$$
$$S(¥/SFr)_{implied} = 1.0018 \times 111.49 = ¥111.69/SFr$$

### Step 2: Compare Rates

| Quoted | Implied | Difference |
|--------|---------|------------|
| JPY112.20/SFr | JPY111.69/SFr | 0.51 yen |

**Mizuho offers more yen per Swiss franc than implied - arbitrage exists!**

### Step 3: Determine Strategy

Since Mizuho pays too many yen for Swiss francs:
- **Sell SFr to Mizuho for JPY**
- This means: USD → SFr → JPY → USD

### Step 4: Execute Arbitrage

**Transaction 1:** USD to SFr at Credit Suisse
$$\$1,000,000 \div \$1.0018/SFr = SFr998,203.23$$

**Transaction 2:** SFr to JPY at Mizuho
$$SFr998,203.23 \times ¥112.20/SFr = ¥111,998,402.40$$

**Transaction 3:** JPY to USD at JPMorgan
$$¥111,998,402.40 \div ¥111.49/\$ = \$1,004,560.07$$

### Step 5: Calculate Profit

$$\text{Profit} = \$1,004,560.07 - \$1,000,000 = \$4,560.07$$

### Alternative: Starting with Swiss Francs (SFr1,000,000)

**Transaction 1:** SFr to JPY at Mizuho
$$SFr1,000,000 \times ¥112.20/SFr = ¥112,200,000$$

**Transaction 2:** JPY to USD at JPMorgan
$$¥112,200,000 \div ¥111.49/\$ = \$1,006,368.28$$

**Transaction 3:** USD to SFr at Credit Suisse
$$\$1,006,368.28 \div \$1.0018/SFr = SFr1,004,560.07$$

**Profit:** SFr4,560.07

**Key Insight:** The direction of trades remains the same regardless of starting currency.

---

## Example 5.4: Triangular Arbitrage (With Bid-Ask)

### Scenario

Cross-rate trader at Deutsche Bank observes:

| Bank | Quote |
|------|-------|
| BNP Paribas | S^b(EUR/$) = 0.8903 |
| Barclays | S^b($/GBP) = 1.3153 |
| Credit Agricole | S^a(EUR/GBP) = 1.17000 |

**Starting capital:** $5,000,000

### Step 1: Calculate Implied EUR/GBP Bid

$$S^b(€/£)_{implied} = S^b(\$/£) \times S^b(€/\$)$$
$$S^b(€/£)_{implied} = 1.3153 \times 0.8903 = 1.17101$$

### Step 2: Compare with Credit Agricole's Ask

| Credit Agricole Ask | Implied Bid |
|--------------------|-------------|
| 1.17000 | 1.17101 |

**Credit Agricole's ask < Implied bid → Arbitrage opportunity!**

Credit Agricole is selling pounds too cheaply.

### Step 3: Execute Arbitrage

**Strategy:** Buy pounds from Credit Agricole (sell euros to them)

**Transaction 1:** USD to EUR at BNP Paribas
$$\$5,000,000 \times €0.8903/\$ = €4,451,500$$

**Transaction 2:** EUR to GBP at Credit Agricole
$$€4,451,500 \div €1.17000/£ = £3,804,700.86$$

**Transaction 3:** GBP to USD at Barclays
$$£3,804,700.86 \times \$1.3153/£ = \$5,004,323.04$$

### Step 4: Calculate Profit

$$\text{Profit} = \$5,004,323.04 - \$5,000,000 = \$4,323.04$$

### What Eliminates the Arbitrage?

Credit Agricole must raise ask price above EUR1.17101/GBP.

**Test: S^a(EUR/GBP) = 1.17150**

- EUR4,451,500 / 1.17150 = GBP3,799,829.28
- GBP3,799,829.28 x $1.3153 = $4,997,915.45
- **Loss:** $4,997,915.45 - $5,000,000 = **-$2,084.55**

At EUR1.17150/GBP, arbitrage is eliminated.

---

## Example 5.5: Forward Premium/Discount Calculation

### Part A: Japanese Yen (American Terms)

**Given:**
- S($/JPY) = 0.00897
- F_3($/JPY) = 0.00903
- Days to settlement = 91 days

**Formula:**
$$f_{3,¥} = \frac{F_N(\$/j) - S(\$/j)}{S(\$/j)} \times \frac{360}{\text{days}}$$

**Calculation:**
$$f_{3,¥} = \frac{0.00903 - 0.00897}{0.00897} \times \frac{360}{91}$$
$$f_{3,¥} = \frac{0.00006}{0.00897} \times 3.956$$
$$f_{3,¥} = 0.00669 \times 3.956 = 0.0265$$

**Result:** The Japanese yen is trading at a **2.65% annual premium** versus the U.S. dollar.

### Part B: U.S. Dollar (European Terms)

**Given:**
- S(JPY/$) = 111.49
- F_3(JPY/$) = 110.70
- Days = 91 days

**Formula:**
$$f_{3,\$} = \frac{F_N(j/\$) - S(j/\$)}{S(j/\$)} \times \frac{360}{\text{days}}$$

**Calculation:**
$$f_{3,\$} = \frac{110.70 - 111.49}{111.49} \times \frac{360}{91}$$
$$f_{3,\$} = \frac{-0.79}{111.49} \times 3.956$$
$$f_{3,\$} = -0.00709 \times 3.956 = -0.0280$$

**Result:** The U.S. dollar is trading at a **2.80% annual discount** versus the Japanese yen.

**Note:** The difference between 2.65% and 2.80% is due to rounding.

---

## Example 5.6: Speculative Forward Position

### Scenario

**Date:** April 3, 2019
**Trader expectation:** Dollar will appreciate against Swiss franc
**Action:** Short SFr5,000,000 forward (3-month)
**Forward rate:** F_3($/SFr) = $1.0104

### Outcome A: Dollar Appreciates

**July 3 spot rate:** S_3($/SFr) = $1.0000

**Calculation:**
- Buy SFr5,000,000 spot at $1.0000 = $5,000,000
- Deliver at forward rate $1.0104 = $5,052,000

**Profit per SFr:** $1.0104 - $1.0000 = $0.0104

**Total Profit:**
$$SFr5,000,000 \times \$0.0104 = \$52,000$$

### Outcome B: Dollar Depreciates

**July 3 spot rate:** S_3($/SFr) = $1.0200

**Calculation:**
- Buy SFr5,000,000 spot at $1.0200 = $5,100,000
- Deliver at forward rate $1.0104 = $5,052,000

**Loss per SFr:** $1.0104 - $1.0200 = -$0.0096

**Total Loss:**
$$SFr5,000,000 \times (-\$0.0096) = -\$48,000$$

---

## Example 5.7: Forward Point Quotations

### Given Data

**Spot SFr/$:** 0.9982 - 0.9985

**Forward Points:**
| Maturity | Points |
|----------|--------|
| One-Month | 29 - 27 |
| Three-Month | 85 - 81 |
| Six-Month | 171 - 165 |

### Step 1: Determine Add or Subtract

Second number < First number → **SUBTRACT**

### Step 2: Calculate Outright Forwards

**One-Month:**
- Bid: 0.9982 - 0.0029 = **0.9953**
- Ask: 0.9985 - 0.0027 = **0.9958**

**Three-Month:**
- Bid: 0.9982 - 0.0085 = **0.9897**
- Ask: 0.9985 - 0.0081 = **0.9904**

**Six-Month:**
- Bid: 0.9982 - 0.0171 = **0.9811**
- Ask: 0.9985 - 0.0165 = **0.9820**

### Step 3: Verify Bid-Ask Spreads

| Maturity | Spread (points) |
|----------|----------------|
| Spot | 3 |
| One-Month | 5 |
| Three-Month | 7 |
| Six-Month | 9 |

**Conclusion:** Spreads increase with maturity as expected.

---

## Mini Case: Shrewsbury Herbal Products Ltd.

### Background

- **Company:** Shrewsbury Herbal Products, located in central England
- **Business:** Producer of herbal teas, seasonings, and medicines
- **Markets:** UK and continental Europe
- **Invoicing practice:** Usually invoices in British pound sterling

### The Situation

**Order received:** From a large French wholesaler
- **Amount:** GBP320,000 of products
- **Conditions:**
  - Delivery in three months
  - Invoice must be in euros

### Controller's Concern

Elton Peters (controller) is concerned about:
- Whether the pound will appreciate versus the euro over three months
- This could eliminate profit when euro receivable is paid

### Exchange Rate Information

**Current spot rate:** S(EUR/GBP) = EUR1.4537
**Invoice amount:** GBP320,000 x EUR1.4537 = **EUR465,184**

**Three-month forward rates vs. USD:**
- F_3($/GBP) = $1.8990/GBP
- F_3($/EUR) = $1.3154/EUR

### Calculate Forward Cross-Rate

$$F_3(€/£) = \frac{F_3(\$/£)}{F_3(\$/€)} = \frac{1.8990}{1.3154} = 1.4437$$

### The Banker's Offer

The banker offers to set up a forward hedge:
- Shrewsbury sells EUR465,184 forward
- Receives GBP at the forward cross-rate

### Forward Hedge Outcome

**If Shrewsbury hedges:**
$$EUR465,184 \div EUR1.4437/£ = £322,295$$

**Comparison:**
- Without hedge (at current spot): GBP320,000
- With forward hedge: **GBP322,295**
- **Guaranteed gain:** GBP2,295

### Recommendation

**Mr. Peters should accept the forward hedge because:**

1. **Risk elimination:** Removes uncertainty about future exchange rate
2. **Guaranteed outcome:** Locks in GBP322,295 regardless of future rates
3. **Slight premium:** Actually receives slightly MORE than the original GBP320,000 invoice

**However, considerations:**
- If pound depreciates (euro appreciates), Shrewsbury would have been better off unhedged
- Forward rate suggests market expects pound to depreciate slightly vs. euro
- For a company not in the speculation business, hedging is prudent

---

## End-of-Chapter Problems with Solutions

### Problem 1: Cross-Rate Matrix

**Task:** Using American term quotes from Exhibit 5.7, calculate a cross-rate matrix for EUR, CHF, JPY, and GBP.

**Given (American Terms):**
- S($/EUR) = 1.1233
- S($/CHF) = 1.0018
- S($/JPY) = 0.00897
- S($/GBP) = 1.3158

**Solution:**

Using S(j/k) = S($/k) / S($/j):

| | EUR | CHF | JPY | GBP |
|--|-----|-----|-----|-----|
| **EUR** | 1 | 0.8918 | 0.00799 | 1.1714 |
| **CHF** | 1.1214 | 1 | 0.00896 | 1.3135 |
| **JPY** | 125.23 | 111.69 | 1 | 146.70 |
| **GBP** | 0.8537 | 0.7614 | 0.00682 | 1 |

**Example calculation (EUR/GBP):**
$$S(€/£) = \frac{S(\$/£)}{S(\$/€)} = \frac{1.3158}{1.1233} = 1.1714$$

### Problem 2: Forward Cross-Rates

**Task:** Calculate 1-, 3-, and 6-month forward cross-rates between AUD and CHF in "Australian terms."

**Given:**

| Maturity | $/AUD | $/CHF |
|----------|-------|-------|
| Spot | 0.7113 | 1.0018 |
| 1-month | 0.7117 | 1.0047 |
| 3-month | 0.7125 | 1.0104 |
| 6-month | 0.7139 | 1.0193 |

**Solution (Australian terms = A$/SFr):**

$$F_N(A\$/SFr) = \frac{F_N(\$/SFr)}{F_N(\$/A\$)}$$

**Spot:**
$$S(A\$/SFr) = \frac{1.0018}{0.7113} = 1.4084$$

**1-month:**
$$F_1(A\$/SFr) = \frac{1.0047}{0.7117} = 1.4118$$

**3-month:**
$$F_3(A\$/SFr) = \frac{1.0104}{0.7125} = 1.4181$$

**6-month:**
$$F_6(A\$/SFr) = \frac{1.0193}{0.7139} = 1.4279$$

### Problem 3: Short Position Analysis

**Given:**
- Trader shorts GBP5,000,000 at S($/GBP) = 1.55
- Rate changes to S($/GBP) = 1.61

**Questions:**
a) Is this good for the trader?
b) How much has the liability changed?

**Solution:**

a) **NO, this is BAD for the trader.**
- Short position profits when currency falls
- GBP has appreciated (1.55 → 1.61)
- Trader will lose money

b) **Liability change:**
- Original liability: GBP5,000,000 x $1.55 = $7,750,000
- New liability: GBP5,000,000 x $1.61 = $8,050,000
- **Increase in liability: $300,000**

### Problem 4: Forward Point Conversion

**Task:** Restate outright forward quotes in forward points.

**Given (European Terms):**
| Maturity | Bid | Ask |
|----------|-----|-----|
| Spot | 1.3431 | 1.3436 |
| 1-month | 1.3432 | 1.3442 |
| 3-month | 1.3448 | 1.3463 |
| 6-month | 1.3488 | 1.3508 |

**Solution:**

Forward points = Forward - Spot

**1-month:**
- Bid: 1.3432 - 1.3431 = +0.0001 = **1 point**
- Ask: 1.3442 - 1.3436 = +0.0006 = **6 points**
- Display: **1 - 6**

**3-month:**
- Bid: 1.3448 - 1.3431 = +0.0017 = **17 points**
- Ask: 1.3463 - 1.3436 = +0.0027 = **27 points**
- Display: **17 - 27**

**6-month:**
- Bid: 1.3488 - 1.3431 = +0.0057 = **57 points**
- Ask: 1.3508 - 1.3436 = +0.0072 = **72 points**
- Display: **57 - 72**

### Problem 5: Bid-Ask Spreads in Points

**Using Problem 4 data:**

| Maturity | Spread (points) |
|----------|----------------|
| Spot | 1.3436 - 1.3431 = 5 |
| 1-month | 1.3442 - 1.3432 = 10 |
| 3-month | 1.3463 - 1.3448 = 15 |
| 6-month | 1.3508 - 1.3488 = 20 |

### Problem 6: Forward Premium (JPY vs USD)

**Task:** Calculate 1-, 3-, and 6-month forward premium for JPY (American terms).

**Given:**
| Maturity | S or F ($/JPY) | Days |
|----------|---------------|------|
| Spot | 0.00897 | - |
| 1-month | 0.00899 | 30 |
| 3-month | 0.00903 | 91 |
| 6-month | 0.00910 | 182 |

**Solution:**

**1-month:**
$$f_1 = \frac{0.00899 - 0.00897}{0.00897} \times \frac{360}{30} = 0.00223 \times 12 = 2.68\%$$

**3-month:**
$$f_3 = \frac{0.00903 - 0.00897}{0.00897} \times \frac{360}{91} = 0.00669 \times 3.956 = 2.65\%$$

**6-month:**
$$f_6 = \frac{0.00910 - 0.00897}{0.00897} \times \frac{360}{182} = 0.01450 \times 1.978 = 2.87\%$$

**Interpretation:** The Japanese yen is trading at an annualized premium of approximately 2.65-2.87% versus the USD, indicating the market expects the yen to appreciate (or USD to depreciate).

### Problem 8: Cross-Rate Quote

**Given:**
- SFr/$ = 1.5960 - 1.5970
- A$/$ = 1.7225 - 1.7235

**Task:** Calculate A$/SFr quote for Australian firm.

**Solution:**

The firm wants to know the price of Swiss francs in Australian dollars.

**A$/SFr Bid (what bank pays in A$ for SFr):**
$$S^b(A\$/SFr) = \frac{S^b(A\$/\$)}{S^a(SFr/\$)} = \frac{1.7225}{1.5970} = 1.0786$$

**A$/SFr Ask (what bank charges in A$ for SFr):**
$$S^a(A\$/SFr) = \frac{S^a(A\$/\$)}{S^b(SFr/\$)} = \frac{1.7235}{1.5960} = 1.0799$$

**Quote:** A$/SFr = **1.0786 - 1.0799**

### Problem 10: Triangular Arbitrage (Doug Bernard)

**Given:**
- SFr/$ = 1.5971
- A$/$ = 1.8215
- A$/SFr = 1.1440
- Capital: $1,000,000

**Step 1: Calculate implied A$/SFr**
$$S(A\$/SFr)_{implied} = \frac{S(A\$/\$)}{S(SFr/\$)} = \frac{1.8215}{1.5971} = 1.1405$$

**Step 2: Compare**
- Quoted: 1.1440
- Implied: 1.1405

**The quoted rate is HIGHER - someone is paying too many A$ for SFr.**

**Step 3: Execute arbitrage**

Sell SFr for A$ at the high quoted rate.

**Transaction 1:** $ → SFr
$$\$1,000,000 \times 1.5971 SFr/\$ = SFr1,597,100$$

**Transaction 2:** SFr → A$ (at favorable quoted rate)
$$SFr1,597,100 \times 1.1440 A\$/SFr = A\$1,827,082.40$$

**Transaction 3:** A$ → $
$$A\$1,827,082.40 \div 1.8215 A\$/\$ = \$1,003,064.10$$

**Profit:** $1,003,064.10 - $1,000,000 = **$3,064.10**

### Problem 12: Forward Speculation

**Given:**
- Current spot: S($/GBP) = $1.95
- 3-month forward: F_3($/GBP) = $1.90
- Expected future spot: E[S_3($/GBP)] = $1.92
- Position size: GBP1,000,000

**Part a: Speculation Strategy**

Since trader expects spot ($1.92) > forward ($1.90):
- **Strategy:** Go LONG the forward (buy GBP forward)
- Buy GBP1,000,000 at $1.90
- Expected to sell at $1.92 spot

**Expected profit:**
$$(\$1.92 - \$1.90) \times £1,000,000 = \$20,000$$

**Part b: If spot = $1.86**

**Actual outcome:**
$$(\$1.86 - \$1.90) \times £1,000,000 = -\$40,000$$

**Loss of $40,000**

---

## Chapter 5 Summary: All Formulas

### Spot Rate Formulas

| Equation | Formula | Description |
|----------|---------|-------------|
| 5.1 | S($/j) = 1/S(j/$) | American = 1/European |
| 5.2 | S(j/$) = 1/S($/j) | European = 1/American |

### Cross-Rate Formulas

| Equation | Formula | Description |
|----------|---------|-------------|
| 5.3 | S(j/k) = S($/k)/S($/j) | American terms quotient |
| 5.4 | S(j/k) = S(j/$)/S(k/$) | European terms quotient |
| 5.7 | S(j/k) = S($/k) x S(j/$) | Product form |
| 5.8 | S(j/k) = S($/k) x S(j/$) | General form |
| 5.9 | S(k/j) = S(k/$) x S($/j) | Reciprocal form |

### Bid-Ask Formulas

| Equation | Formula | Description |
|----------|---------|-------------|
| 5.10 | S^a($/j) = 1/S^b(j/$) | Ask = 1/Bid (cross-term) |
| 5.11 | S^a(j/$) = 1/S^b($/j) | Ask = 1/Bid (cross-term) |
| 5.12 | S^b(j/k) = S^b($/k) x S^b(j/$) | Cross-rate bid |
| 5.13 | S^a(k/j) = S^a(k/$) x S^a($/j) | Cross-rate ask |

### Forward Rate Formulas

| Equation | Formula | Description |
|----------|---------|-------------|
| 5.14 | f = [(F-S)/S] x (360/days) | Forward premium (American) |
| 5.15 | f = [(F-S)/S] x (360/days) | Forward premium (European) |
| 5.16 | F_N(j/k) = F_N($/k)/F_N($/j) | Forward cross-rate |
| 5.17 | F_N(j/k) = F_N(j/$)/F_N(k/$) | Forward cross-rate |
| 5.18 | F_N(j/k) = F_N($/j)/F_N($/k) | Forward cross-rate |
| 5.19 | F_N(k/j) = F_N(k/$)/F_N(j/$) | Forward cross-rate |

---

## Key Terms Glossary

| Term | Definition |
|------|------------|
| **American terms** | Price of foreign currency in U.S. dollars |
| **European terms** | Price of U.S. dollar in foreign currency |
| **Bid price** | Price at which dealer buys |
| **Ask/Offer price** | Price at which dealer sells |
| **Big figure** | Assumed known portion of quote |
| **Small figure** | Last two digits quoted |
| **Cross-exchange rate** | Rate between two non-USD currencies |
| **Triangular arbitrage** | Profit from misaligned cross-rates |
| **Forward premium** | F > S in American terms |
| **Forward discount** | F < S in American terms |
| **Forward points** | Forward - Spot difference |
| **Outright forward** | Uncovered forward position |
| **Swap transaction** | Combined spot and forward |
| **NDF** | Non-deliverable forward (cash settled) |
| **Currency ETF** | Exchange-traded currency fund |
