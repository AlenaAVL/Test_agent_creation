# Currency Swaps

## Overview

This section provides a comprehensive examination of cross-currency interest rate swaps (currency swaps), including their structure, the role of comparative advantage, the economic equivalency of swap cash flows, and how to price currency swaps. Currency swaps are essential tools for hedging long-term foreign exchange exposure and obtaining foreign currency financing at reduced costs.

---

## The Basic Currency Swap

### What is a Currency Swap?

A **currency swap** is an agreement where one counterparty exchanges the **debt service obligations** of a bond denominated in one currency for the debt service obligations of the other counterparty denominated in **another currency**.

### Key Characteristics

| Feature | Currency Swap | Interest Rate Swap |
|---------|--------------|-------------------|
| **Currencies** | Two different currencies | Single currency |
| **Principal exchange** | Yes (at inception and maturity) | No |
| **Interest type (basic)** | Fixed-for-fixed | Fixed-for-floating |
| **FX risk hedging** | Yes | No |
| **Interest rate hedging** | Yes | Yes |

### The Basic "Fixed-for-Fixed" Currency Swap

The most basic form involves exchanging fixed-rate debt service in two different currencies:

```
At Inception (Year 0):
Counterparty A ----[Currency A Principal]----> Counterparty B
Counterparty A <---[Currency B Principal]---- Counterparty B

During Term (Years 1 through N-1):
Counterparty A ----[Currency A Interest]-----> Counterparty B
Counterparty A <---[Currency B Interest]----- Counterparty B

At Maturity (Year N):
Counterparty A ----[Currency A Principal + Interest]----> Counterparty B
Counterparty A <---[Currency B Principal + Interest]---- Counterparty B
```

---

## Comprehensive Example: Basic Currency Swap

### The Setup

#### U.S. MNC (Multinational Corporation)

**Situation**:
- Wants to finance a capital expenditure of its **German subsidiary**
- Project cost: **EUR 40,000,000**
- Project economic life: **5 years**
- Current exchange rate: **$1.30/EUR 1.00**
- Dollar equivalent: **$52,000,000**

**Financing Options**:
| Option | Rate | Issue |
|--------|------|-------|
| U.S. capital market (dollars) | 8% | Creates long-term transaction exposure |
| Euro-denominated Eurobonds | 7% | Higher rate due to lack of name recognition |
| Normal euro borrowing rate | 6% | Available to well-known firms |

**The Problem**: If the U.S. MNC borrows dollars and the dollar appreciates against the euro, the German subsidiary may not earn enough euros to service the dollar debt.

#### German MNC

**Situation**:
- Has **mirror-image** financing need
- U.S. subsidiary needs **$52,000,000** for capital expenditure
- Equivalent creditworthiness to U.S. MNC

**Financing Options**:
| Option | Rate | Issue |
|--------|------|-------|
| German capital market (euros) | 6% | Creates long-term transaction exposure |
| Eurodollar bonds | 9% | Higher rate due to lack of name recognition |
| Normal dollar borrowing rate | 8% | Available to well-known firms |

**The Problem**: If the German MNC borrows euros and the euro appreciates against the dollar, the U.S. subsidiary may not earn enough dollars to service the euro debt.

### Exhibit 14.5: Interest Savings from Comparative Advantage

|  | U.S. MNC | German MNC | Difference |
|--|----------|------------|------------|
| **$ Finance** | 8% | 9% | -1% |
| **EUR Finance** | 7% | 6% | +1% |
| **Total savings/earnings** |  |  | **2%** |

**Analysis**:
- U.S. MNC has **comparative advantage** in dollar borrowing (8% vs. 9%)
- German MNC has **comparative advantage** in euro borrowing (6% vs. 7%)
- Total potential savings: **2%** (1% on each currency)

### The Solution: Currency Swap

A swap bank can arrange a currency swap where:
1. Each MNC borrows in its **home market** (comparative advantage)
2. Principal sums are **exchanged** through the swap bank
3. Interest payments are **exchanged** annually
4. Principal is **re-exchanged** at maturity

### Exhibit 14.6: $/EUR Currency Swap Structure

```
                          $ @ 8%
       U.S. MNC  <----------------------  Swap Bank  <----------------------  German MNC
                        EUR @ 6%                        EUR @ 6%
                 ---------------------->            ---------------------->
                          $ @ 8%

          |                                                                      |
          v                                                                      v

    U.S. capital market                                                  German capital market
         @ 8%                                                                  @ 6%
```

### Cash Flow Analysis

#### Initial Exchange (Year 0)

| Party | Pays | Receives |
|-------|------|----------|
| U.S. MNC | $52,000,000 | EUR 40,000,000 |
| German MNC | EUR 40,000,000 | $52,000,000 |
| Swap Bank | Exchanges currencies at spot rate $1.30/EUR |

#### Annual Interest Payments (Years 1-4)

| Party | Pays | Receives |
|-------|------|----------|
| U.S. MNC | EUR 2,400,000 (6%) | $4,160,000 (8%) |
| German MNC | $4,160,000 (8%) | EUR 2,400,000 (6%) |
| Swap Bank | Passes through payments |

#### Final Exchange (Year 5)

| Party | Pays | Receives |
|-------|------|----------|
| U.S. MNC | EUR 42,400,000 | $56,160,000 |
| German MNC | $56,160,000 | EUR 42,400,000 |

### Net Cash Flow Summary

| | U.S. MNC | Swap Bank | German MNC |
|--|----------|-----------|------------|
| **Pays** | 8%($) | 8%($) | 8%($) |
| | 6%(EUR) | 6%(EUR) | 6%(EUR) |
| **Receives** | 8%($) | 8%($) | 6%(EUR) |
| | | 6%(EUR) | |
| **Net** | -6%(EUR) | 0% | -8%($) |
| **Savings** | 7%-6% = **1%(EUR)** | **0%** | 9%-8% = **1%($)** |

### Summary of Benefits

| Party | Borrows at | Would have paid | Savings |
|-------|-----------|-----------------|---------|
| U.S. MNC | 6% (EUR) | 7% (EUR) | **1%** |
| German MNC | 8% ($) | 9% ($) | **1%** |
| **Total** | | | **2%** |

---

## Contractual Exchange Rates

### Locked-In FX Rates

The currency swap **locks in exchange rates** for debt service obligations:

| Time | Cash Flow | Contractual FX Rate |
|------|-----------|-------------------|
| Inception | $52,000,000 / EUR 40,000,000 | $1.30/EUR |
| Years 1-4 | $4,160,000 / EUR 2,400,000 | $1.7333/EUR |
| Year 5 | $56,160,000 / EUR 42,400,000 | $1.3245/EUR |

### Importance of Locked-In Rates

- Eliminates foreign exchange uncertainty
- Allows accurate budgeting of debt service
- Removes transaction exposure
- Provides certainty for project planning

---

## Equivalency of Currency Swap Debt Service Obligations

### The Apparent Inequity

It may **superficially appear** that one counterparty gets a worse deal:
- German MNC borrows at 6% (EUR 2,400,000/year)
- But pays 8% ($4,160,000/year)
- Is this unfair?

### The Answer: Economic Equivalency

**No.** The debt service obligations are **economically equivalent** when properly analyzed using **international parity relationships**.

### Exhibit 14.7: Equivalency of Currency Swap Cash Flows

| | Time of Cash Flow | | | | | |
|--|:-:|:-:|:-:|:-:|:-:|:-:|
| | 0 | 1 | 2 | 3 | 4 | 5 | AIC |
| 1. Euro debt cash flow | 40 | -2.40 | -2.40 | -2.40 | -2.40 | -42.40 | 6% |
| 2. $ debt cash flow | 52 | -4.16 | -4.16 | -4.16 | -4.16 | -56.16 | 8% |
| 3. Contractual FX rate | 1.300 | 1.7333 | 1.7333 | 1.7333 | 1.7333 | 1.3245 | NA |
| 4. Implicit FX rate (IRP) | 1.300 | 1.325 | 1.350 | 1.375 | 1.401 | 1.427 | NA |
| 5. Indifference euro cash flow | 40 | -3.14 | -3.08 | -3.03 | -2.97 | -39.35 | 6% |
| 6. Indifference $ cash flow | 52 | -3.18 | -3.24 | -3.30 | -3.36 | -60.50 | 8% |

*Cash flows in millions*

### Understanding the Implicit FX Rate

Using **Interest Rate Parity (IRP)**, the expected future spot rate is:

```
S_t($/EUR) = S_0 x [(1 + r_$)/(1 + r_EUR)]^t
```

**Example Calculation for Year 2**:
```
S_2 = $1.30 x (1.08/1.06)^2
S_2 = $1.30 x (1.0189)^2
S_2 = $1.30 x 1.0382
S_2 = $1.350/EUR
```

### Explanation of Lines 5 and 6

**Line 5: Indifference Euro Cash Flows**
- Convert dollar cash flows to euros at implicit (expected) FX rates
- Example Year 1: $4,160,000 / $1.325 = EUR 3,140,000
- These cash flows have **6% AIC** in euros

**Line 6: Indifference Dollar Cash Flows**
- Convert euro cash flows to dollars at implicit FX rates
- Example Year 1: EUR 2,400,000 x $1.325 = $3,180,000
- These cash flows have **8% AIC** in dollars

### The Key Insight

**The conversion at implicit exchange rates converts 8% cash flows into 6% cash flows (and vice versa).**

This demonstrates that:
- 6% in euros is **equivalent** to 8% in dollars
- Neither counterparty is disadvantaged
- The difference in nominal rates reflects expected currency movements

### Why Prefer the Swap?

| Cash Flow Type | Certainty | Preference |
|----------------|-----------|------------|
| Swap cash flows (Lines 1, 2) | **Certain** (contractual) | Preferred |
| Indifference cash flows (Lines 5, 6) | **Uncertain** (depends on actual FX rates) | Less preferred |

Borrowers prefer the **certainty** of swap cash flows over the **uncertainty** of unhedged foreign currency obligations.

---

## Pricing the Basic Currency Swap

### Pricing After Inception

After inception, interest rates and exchange rates change, affecting swap value.

### Example: Pricing One Year After Inception

**Original Swap**:
- U.S. MNC receives $, pays EUR
- Dollar rate: 8%, Euro rate: 6%
- Exchange rate at inception: $1.30/EUR

**New Market Conditions (after 1 year)**:
- U.S. dollar rate: decreased from 8% to **6.75%**
- Euro rate: decreased from 6% to **5%**
- New exchange rate: **$1.310/EUR** (dollar appreciated more than expected)

### Step 1: Calculate Market Value of Dollar Debt

Present value of remaining dollar payments:
- 4 remaining coupons of $4,160,000
- Principal repayment of $52,000,000
- Discount rate: 6.75%

```
PV($) = $4,160,000 x PVIFA(6.75%, 4) + $52,000,000 x PVIF(6.75%, 4)
```

Using present value factors:
```
PV($) = $4,160,000 x 3.4083 + $52,000,000 x 0.7700
PV($) = $14,178,528 + $40,040,000
PV($) = $54,214,170 (approximately)
```

### Step 2: Calculate Market Value of Euro Debt

Present value of remaining euro payments:
- 4 remaining coupons of EUR 2,400,000
- Principal repayment of EUR 40,000,000
- Discount rate: 5%

```
PV(EUR) = EUR 2,400,000 x PVIFA(5%, 4) + EUR 40,000,000 x PVIF(5%, 4)
```

Using present value factors:
```
PV(EUR) = EUR 2,400,000 x 3.5460 + EUR 40,000,000 x 0.8227
PV(EUR) = EUR 8,510,400 + EUR 32,908,000
PV(EUR) = EUR 41,418,380 (approximately)
```

### Step 3: Calculate Swap Value

**From U.S. MNC's Perspective** (receives $, pays EUR):

```
Swap Value ($) = PV($) - [PV(EUR) x S]
Swap Value ($) = $54,214,170 - (EUR 41,418,380 x $1.310)
Swap Value ($) = $54,214,170 - $54,258,078
Swap Value ($) = -$43,908
```

**Interpretation**: U.S. MNC should pay **$43,908** to exit the swap.

**From German MNC's Perspective** (receives EUR, pays $):

```
Swap Value (EUR) = PV(EUR) - [PV($) / S]
Swap Value (EUR) = EUR 41,418,380 - ($54,214,170 / $1.310)
Swap Value (EUR) = EUR 41,418,380 - EUR 41,384,863
Swap Value (EUR) = EUR 33,517
```

**Interpretation**: German MNC should receive **EUR 33,517** to exit the swap.

### Verification

```
$43,908 / $1.310 = EUR 33,517 ✓
```

---

## A Basic Currency Swap Reconsidered (With Bid-Ask Spreads)

### More Realistic Example

**Swap Bank Quotations**:
- U.S. dollar: **8.00 - 8.15%** against dollar LIBOR flat
- Euro: **6.00 - 6.10%** against dollar LIBOR flat

### Revised Cash Flows

#### U.S. MNC's Perspective

| Flow | Rate |
|------|------|
| Pays to euro bond market | 7% (EUR) - not relevant, issues in home market |
| Pays to swap bank | 6.10% (EUR) |
| Receives from swap bank | 8.00% ($) |

**Net Euro Cost**: 6.10%
**Savings**: 7% - 6.10% = **0.90%**

#### German MNC's Perspective

| Flow | Rate |
|------|------|
| Pays to swap bank | 8.15% ($) |
| Receives from swap bank | 6.00% (EUR) |

**Net Dollar Cost**: 8.15%
**Savings**: 9% - 8.15% = **0.85%**

#### Swap Bank's Earnings

| Currency | Receives | Pays | Net |
|----------|----------|------|-----|
| EUR | 6.10% | 6.00% | 0.10% |
| USD | 8.15% | 8.00% | 0.15% |

### Exhibit 14.8: $/EUR Currency Swap with Bid-Ask Spreads

```
                          $ @ 8%
       U.S. MNC  <----------------------  Swap Bank  <----------------------  German MNC
                       EUR @ 6.10%                      EUR @ 6%
                 ---------------------->            ---------------------->
                          $ @ 8.15%

          |                                                                      |
          v                                                                      v

    Euro-denominated                                                        Eurodollar
    Eurobond market                                                       Eurobond market
         @ 7%                                                                  @ 9%
```

### Summary of Benefits with Bid-Ask Spread

| Party | Savings/Earnings |
|-------|-----------------|
| U.S. MNC | 0.90% (EUR) |
| German MNC | 0.85% ($) |
| Swap Bank | 0.10% (EUR) + 0.15% ($) |
| **Total** | **2.00%** |

**Note**: Total still equals 2%, the combined savings from Exhibit 14.5.

---

## Exhibit 14.9: Cross-Currency Swap Analyzer (CURSWAP.xls)

### Sample Spreadsheet Output

From German MNC's perspective:

| Year | FC Bond Cash Flow | FC Received | $ Paid | Actual $ Cash Flow |
|------|------------------|-------------|--------|-------------------|
| 0 | 40,000,000 | -40,000,000 | 52,000,000 | 52,000,000 |
| 1 | -2,400,000 | 2,400,000 | -4,238,000 | -4,238,000 |
| 2 | -2,400,000 | 2,400,000 | -4,238,000 | -4,238,000 |
| 3 | -2,400,000 | 2,400,000 | -4,238,000 | -4,238,000 |
| 4 | -2,400,000 | 2,400,000 | -4,238,000 | -4,238,000 |
| 5 | -42,400,000 | 42,400,000 | -56,238,000 | -56,238,000 |

**AIC Analysis**:
| Currency | AIC |
|----------|-----|
| Euro (FC) | 6.00% |
| Dollar ($) | 8.15% |

**Input Parameters**:
- Face value: EUR 40,000,000
- Coupon rate: 6.00%
- Offering price: 100% of par
- Underwriting fee: 0.00%
- Spot FX rate: 0.76923 (EUR/$ = 1/$1.30)
- FC swap rate: 6.00% bid, 6.10% ask
- $ swap rate: 8.00% bid, 8.15% ask

---

## Practical Applications of Currency Swaps

### Use Case 1: Financing Foreign Subsidiaries

- Parent company borrows in home market
- Swaps to foreign currency needed by subsidiary
- Eliminates FX exposure on debt service

### Use Case 2: Accessing Restricted Markets

- Bypass borrowing limits in certain currencies
- Obtain indirect access to foreign capital markets
- Example: World Bank's original swap to access DM/CHF

### Use Case 3: Cost Reduction

- Exploit comparative advantage in home market
- Lower all-in cost than direct foreign borrowing
- Share savings between counterparties

### Use Case 4: Long-Term FX Hedging

- Lock in exchange rates for multi-year periods
- Hedge economic exposure on foreign operations
- Provide certainty for budgeting and planning

---

## Summary

1. Currency swaps exchange debt service in **different currencies**
2. **Principal is exchanged** at inception and maturity
3. **Comparative advantage** drives cost savings
4. Debt service obligations are **economically equivalent** per IRP
5. Swap **locks in exchange rates** for debt service
6. Borrowers prefer swap certainty over FX uncertainty
7. **Value after inception** = PV(Receive) - PV(Pay) x FX rate
8. **Bid-ask spreads** represent swap bank compensation
9. Total savings always equal comparative advantage differential

---

## Key Formulas

### Implicit Forward Exchange Rate (IRP)
```
S_t($/FC) = S_0 x [(1 + r_$)/(1 + r_FC)]^t
```

### Currency Swap Value (to receiver of Currency A)
```
Swap Value (A terms) = PV(A cash flows) - [PV(B cash flows) x S(A/B)]
```

### All-in Cost (AIC)
The internal rate of return that equates cash inflows with the present value of all outflows.

---

## Cross-References

- **Chapter 5**: Forward contracts for FX hedging comparison
- **Chapters 8-10**: Transaction and economic exposure management
- **Chapter 12**: International bond markets (Eurobonds, foreign bonds)
- **[01-introduction-types-of-swaps.md](./01-introduction-types-of-swaps.md)**: Basic swap definitions
- **[03-interest-rate-swaps.md](./03-interest-rate-swaps.md)**: Single-currency swap mechanics
- **[05-swap-variations.md](./05-swap-variations.md)**: Variations including fixed-for-floating currency swaps
