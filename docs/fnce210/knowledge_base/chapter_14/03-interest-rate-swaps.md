# Interest Rate Swaps

## Overview

This section provides a detailed examination of single-currency interest rate swaps, including the necessary conditions for swaps to be feasible, the mechanics of structuring a swap, and how to price (value) swaps after inception. The key concept of the Quality Spread Differential (QSD) is introduced and demonstrated through comprehensive examples.

---

## The Basic Interest Rate Swap

### What is a "Plain Vanilla" Interest Rate Swap?

A **plain vanilla** interest rate swap is a **fixed-for-floating rate swap** where:
- One counterparty exchanges **fixed-rate** interest payments
- The other counterparty exchanges **floating-rate** interest payments (typically tied to LIBOR)
- Both payments are based on the same **notional principal**
- Both debt obligations are in the **same currency**

### Key Features

| Feature | Description |
|---------|-------------|
| **Principal exchange** | None - only notional reference amount |
| **Interest exchange** | Based on notional principal |
| **Settlement** | Net difference only (in practice) |
| **Payment frequency** | Typically semiannual or annual |
| **Floating rate index** | Usually LIBOR (3-month or 6-month) |

---

## The Quality Spread Differential (QSD)

### What is the QSD?

The **Quality Spread Differential (QSD)** is the key necessary condition for a fixed-for-floating interest rate swap to be possible.

**Definition**: The QSD is the difference between:
- The default-risk premium differential on **fixed-rate debt**, and
- The default-risk premium differential on **floating-rate debt**

### Formula

```
QSD = (Fixed-rate differential) - (Floating-rate differential)
QSD = (r_fixed_B - r_fixed_A) - (r_floating_B - r_floating_A)
```

Where:
- A = Higher-rated counterparty (e.g., AAA)
- B = Lower-rated counterparty (e.g., BBB)

### Why Does the QSD Exist?

The QSD typically exists because:
1. The yield curve for **lower-quality debt** tends to be **steeper** than for higher-rated debt
2. Credit risk premiums increase more with maturity for lower-rated borrowers
3. Lenders require greater compensation for longer-term credit risk with weaker credits

**Graphically**:
```
Interest
Rate
    ^
    |         BBB yield curve (steeper)
    |        /
    |       /
    |      /    AAA yield curve (flatter)
    |     /   /
    |    /  /
    |   / /
    |  //
    | /
    +-------------------------> Maturity
       Short         Long
```

### QSD Requirement

**For a swap to be feasible, the QSD must be POSITIVE.**

A positive QSD means the total potential savings can be split among:
- Counterparty A
- Counterparty B
- The swap bank

---

## Comprehensive Example: Fixed-for-Floating Interest Rate Swap

### The Setup

#### Counterparty Profiles

**Bank A (AAA-rated, U.K.)**:
- Needs $10,000,000 to finance floating-rate Eurodollar term loans
- **Best choice without swap**: FRNs (floating-rate notes) to match floating-rate assets
- **Alternative**: Five-year fixed-rate Eurodollar bonds at 10%
- **Floating-rate cost**: LIBOR

**Company B (BBB-rated, U.S.)**:
- Needs $10,000,000 to finance capital expenditure with 5-year economic life
- **Best choice without swap**: Fixed-rate debt to lock in financing cost
- **Alternative**: FRNs at LIBOR + 0.50%
- **Fixed-rate cost**: 11.25%

#### The Problem

| Party | Wants | But Faces Issue |
|-------|-------|-----------------|
| Bank A | Floating-rate debt | Already can borrow at LIBOR; fixed is 10% |
| Company B | Fixed-rate debt | Must pay 11.25% fixed; floating is LIBOR + 0.50% |

### Exhibit 14.3: Calculation of Quality Spread Differential

|  | Company B | Bank A | Differential |
|--|-----------|--------|--------------|
| **Fixed-rate** | 11.25% | 10.00% | 1.25% |
| **Floating-rate** | LIBOR + 0.50% | LIBOR | 0.50% |
|  |  |  | **QSD = 0.75%** |

**Calculation**:
```
QSD = Fixed-rate differential - Floating-rate differential
QSD = (11.25% - 10.00%) - (LIBOR + 0.50% - LIBOR)
QSD = 1.25% - 0.50%
QSD = 0.75%
```

**Result**: A positive QSD of 0.75% exists, making a beneficial swap possible.

### The Swap Bank's Quotation

The swap bank quotes five-year U.S. dollar interest rate swaps at:
```
10.375% - 10.50% against LIBOR flat
```

**Interpretation**:
- Swap bank **pays** 10.375% fixed, **receives** LIBOR
- Swap bank **receives** 10.50% fixed, **pays** LIBOR

### Exhibit 14.4: Fixed-for-Floating Interest Rate Swap

#### Swap Structure Diagram

```
                    10.375%
    Bank A  <----------------------  Swap Bank  <----------------------  Company B
    (AAA)        LIBOR                              LIBOR                  (BBB)
            ---------------------->            ---------------------->
                                      10.50%

       |                                                                    |
       v                                                                    v

  Issue Eurodollar                                                    Issue FRNs
  bonds @ 10%                                                       @ LIBOR + 0.50%
```

#### Instructions from Swap Bank

1. **Company B**: Issue FRNs at LIBOR + 0.50% (NOT the desired fixed-rate at 11.25%)
2. **Bank A**: Issue fixed-rate bonds at 10% (NOT the desired FRNs at LIBOR)

### Net Cash Flow Analysis

#### Bank A's Cash Flows

| Direction | Rate | Amount per year* |
|-----------|------|-----------------|
| **Pays** to bondholders | 10% | $1,000,000 |
| **Pays** to swap bank | LIBOR | Variable |
| **Receives** from swap bank | 10.375% | $1,037,500 |
| **Net Cost** | **LIBOR - 0.375%** | Variable |
| **Savings vs. direct floating** | **0.375%** | $37,500 |

*Based on notional principal of $10,000,000

#### Company B's Cash Flows

| Direction | Rate | Amount per year* |
|-----------|------|-----------------|
| **Pays** to FRN holders | LIBOR + 0.50% | Variable |
| **Pays** to swap bank | 10.50% | $1,050,000 |
| **Receives** from swap bank | LIBOR | Variable |
| **Net Cost** | **11.00%** | $1,100,000 |
| **Savings vs. direct fixed** | **0.25%** | $25,000 |

*Based on notional principal of $10,000,000

#### Swap Bank's Cash Flows

| From/To | Rate |
|---------|------|
| **Receives** from Company B | 10.50% |
| **Receives** from Bank A | LIBOR |
| **Pays** to Bank A | 10.375% |
| **Pays** to Company B | LIBOR |
| **Net Earnings** | **0.125%** |

**Swap Bank's Annual Earnings**: 0.125% x $10,000,000 = $12,500

### Summary of Benefits

| Party | All-in Cost | Alternative Cost | Savings |
|-------|-------------|------------------|---------|
| Bank A | LIBOR - 0.375% | LIBOR | 0.375% |
| Company B | 11.00% | 11.25% | 0.25% |
| Swap Bank | -- | -- | 0.125% |
| **Total** | | | **0.75%** |

**Key Insight**: The total savings (0.75%) equals the QSD!

---

## Important Mechanics of Interest Rate Swaps

### No Principal Exchange

In an interest rate swap:
- **Principal is NOT exchanged** (both counterparties borrowed in the same currency)
- Interest payments are based on a **notional principal**
- The notional sum **may not equal** the exact amount borrowed by each counterparty

### Net Settlement

While diagrams show gross exchange of payments:
- In **practice**, only the **net difference** is exchanged
- Reduces operational complexity and settlement risk

**Example**: If LIBOR = 9%

Company B's payment to swap bank:
```
Net Payment = 10.50% - 9.00% = 1.50%
Net Payment = 1.50% x $10,000,000 = $150,000
```

---

## Pricing the Basic Interest Rate Swap

### Value at Inception

At the **inception date** of a swap:
- The market value of **both sides** of the swap are **equal**
- The swap has **zero value** to both counterparties (before transaction costs)

### Value Changes Over Time

As interest rates change:
- The value of cash flows will change
- Both sides may no longer be equal
- This creates **interest rate risk**
- The deviation typically amounts to **2-4% of notional principal**
- Only this small fraction is subject to **credit (default) risk**

### Pricing After Inception

After inception, a counterparty may want to **unwind** or **reverse** the swap. The value of an interest rate swap to a counterparty is:

```
Swap Value = PV(Payments to be Received) - PV(Payments to be Paid)
```

### Key Pricing Principle

On any **reset date**, the present value of future floating-rate payments paid or received at LIBOR on the notional value will always equal the **notional principal**.

**Why?** At each reset, the floating rate is set to the current market rate, so the "floating-rate bond" is always worth par.

### Example: Pricing Company B's Swap After One Year

**Original Position**:
- Company B pays 10.50% to swap bank
- Company B receives LIBOR from swap bank
- Notional principal: $10,000,000

**After One Year**:
- Swap bank quotes four-year dollar swaps at **9.00-9.125%** vs. LIBOR flat
- This is also a reset date for the FRNs

**Step 1: Calculate PV of Floating-Rate Payments**

At any reset date, PV of floating payments = Notional Principal
```
PV(Floating) = $10,000,000
```

**Step 2: Calculate PV of Fixed-Rate Payments**

Present value of remaining fixed payments at new swap bid rate (9%):

```
PV(Fixed) = PMT x PVIFA(9%, 4) + Principal x PVIF(9%, 4)
PV(Fixed) = $1,050,000 x PVIFA(9%, 4) + $10,000,000 x PVIF(9%, 4)
```

Using present value factors:
- PVIFA(9%, 4) = 3.2397
- PVIF(9%, 4) = 0.7084

```
PV(Fixed) = $1,050,000 x 3.2397 + $10,000,000 x 0.7084
PV(Fixed) = $3,401,685 + $7,084,252
PV(Fixed) = $10,485,937 (approximately $10,485,958 as in text)
```

**Step 3: Calculate Swap Value**

From Company B's perspective (pays fixed, receives floating):
```
Swap Value = PV(Receive) - PV(Pay)
Swap Value = $10,000,000 - $10,485,958
Swap Value = -$485,958
```

**Interpretation**: Company B should be willing to **pay $485,958** to unwind the swap.

### Alternative Calculation Method

The market value equals the present value of the difference in payments:

```
Annual Difference = 10.50% - 9.00% = 1.50%
Annual Dollar Difference = 1.50% x $10,000,000 = $150,000

Swap Value = -$150,000 x PVIFA(9%, 4)
Swap Value = -$150,000 x 3.2397
Swap Value = -$485,958
```

### Summary of Swap Pricing

| If rates have... | Fixed-rate payer's position | Fixed-rate receiver's position |
|------------------|---------------------------|-------------------------------|
| **Fallen** | Negative value (loss) | Positive value (gain) |
| **Risen** | Positive value (gain) | Negative value (loss) |

---

## The All-in Cost (AIC) Concept

### Definition

The **all-in cost (AIC)** is the total cost of financing, including:
- Interest expense
- Transaction costs
- Service charges
- Any fees

### Calculating AIC

The AIC is the internal rate of return that equates:
- The present value of all cash outflows
- With the net proceeds received

### Example AIC Calculation

For Company B in our example:

**Cash Flows**:
| Year | Outflow |
|------|---------|
| 0 | Receive $10,000,000 |
| 1-4 | Pay $1,100,000 (11% of $10M) |
| 5 | Pay $11,100,000 (interest + principal) |

**AIC = 11.00%** (the rate that makes PV of outflows equal to proceeds)

---

## Practical Considerations

### Matching Needs

Swap banks look for counterparties with:
- **Opposite financing preferences** (fixed vs. floating)
- **Similar credit quality** (for comparable risk)
- **Matching notional amounts and tenors**

### Documentation

Most swaps use the **ISDA Master Agreement**, which standardizes:
- Definitions
- Credit support
- Events of default
- Early termination provisions

### Credit Enhancement

To reduce credit risk, parties may use:
- **Collateral requirements**
- **Mark-to-market provisions**
- **Periodic cash settlements**
- **Credit triggers** (allowing termination if credit deteriorates)

---

## Summary

1. **QSD** must be positive for a beneficial swap to exist
2. QSD = Fixed-rate differential - Floating-rate differential
3. Total savings/earnings from swap **equals the QSD**
4. **No principal exchanged** in interest rate swaps
5. Only **net difference** settled in practice
6. At inception, swap has **zero value** to both parties
7. After inception, value changes with interest rate movements
8. **Floating-rate side** always equals notional principal at reset dates
9. Swap value = PV(Receive) - PV(Pay)

---

## Key Formulas

### Quality Spread Differential
```
QSD = (r_fixed_B - r_fixed_A) - (r_floating_B - r_floating_A)
```

### Swap Value (to Fixed-Rate Payer)
```
Swap Value = PV(Floating payments received) - PV(Fixed payments paid)
           = Notional Principal - PV(Fixed payments at current swap rate)
```

### Present Value of Fixed Payments
```
PV(Fixed) = Coupon x PVIFA(r, n) + Principal x PVIF(r, n)
```

Where:
- r = current swap rate
- n = remaining periods

---

## Cross-References

- **Chapter 7**: Eurodollar futures for building swap yield curves; comparison of hedging instruments
- **Chapter 12**: Bond pricing concepts used in swap valuation
- **[01-introduction-types-of-swaps.md](./01-introduction-types-of-swaps.md)**: Basic swap definitions
- **[02-swap-market-size-and-structure.md](./02-swap-market-size-and-structure.md)**: Market quotations and swap bank role
- **[04-currency-swaps.md](./04-currency-swaps.md)**: Cross-currency swap mechanics
- **[06-swap-risks.md](./06-swap-risks.md)**: Interest rate risk in swap portfolios
