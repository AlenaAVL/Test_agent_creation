# Forward Rate Agreements (FRAs)

## Introduction

A **Forward Rate Agreement (FRA)** is an interbank contract that allows Eurobanks to hedge the interest rate risk in mismatched deposits and credits. This section covers the mechanics, calculations, and applications of FRAs.

---

## The Interest Rate Risk Problem

### Maturity Mismatch Risk

Eurobanks face interest rate risk from a **mismatch in the maturities** of deposits and credits:

| Scenario | Risk |
|----------|------|
| **Deposit maturities > Credit maturities** | If interest rates **fall**, credit rates adjust downward while bank still pays higher deposit rate |
| **Deposit maturities < Credit maturities** | If interest rates **rise**, deposit rates adjust upward while bank still receives lower credit rate |

### When is There No Risk?

**Only when deposit and credit maturities are perfectly matched** will the rollover feature of Eurocredits allow the bank to earn the desired deposit-loan rate spread.

---

## What is an FRA?

### Definition

A **Forward Rate Agreement (FRA)** is an interbank contract that allows the Eurobank to hedge the interest rate risk in mismatched deposits and credits.

### Market Size

As of **December 2018**, the notional value of FRAs outstanding was:

**$67,636 billion**

---

## FRA Structure

### The Two Parties

An FRA involves two parties: a **buyer** and a **seller**

### Payment Obligations

| Party | Pays When |
|-------|-----------|
| **Buyer** | Agrees to pay the seller the increased interest cost on a notional amount if interest rates **fall below** the agreement rate |
| **Seller** | Agrees to pay the buyer the increased interest cost if interest rates **increase above** the agreement rate |

### Terminology

| Term | Symbol | Definition |
|------|--------|------------|
| **Settlement Rate** | SR | Actual market rate at settlement date |
| **Agreement Rate** | AR | Rate agreed upon when FRA is established |
| **Notional Amount** | - | Reference principal (no actual exchange) |

---

## Exhibit 11.6: FRA Payoff Profile

### Graphical Representation

```
        Profit (%)
            │
         AR │                    ╱ Long Position (Buy)
            │                  ╱
            │                ╱
            │              ╱
          0 ├────────────●────────────────── SR (Settlement Rate)
            │          ╱  AR
            │        ╱
            │      ╱
            │    ╱
        -AR │  ╱  Short Position (Sell)
            │
```

### Interpretation

- **Long Position (Buyer)**: Profits when SR > AR (rates rise)
- **Short Position (Seller)**: Profits when SR < AR (rates fall)
- **Break-even**: When SR = AR

---

## FRA Naming Convention

### "X against Y" Format

FRAs are structured to capture maturity mismatches in standard-length Eurodeposits and credits.

**Convention**: "X against Y" means:
- FRA starts **X months** from today
- FRA ends **Y months** from today
- FRA period is **(Y - X) months**

### Example: "Three Against Nine" FRA

```
Timeline:
────────────────────────────────────────────────────────────────
│                │                                    │
Today          3 Months                             9 Months
│                │                                    │
Start          Cash Settlement                        End
               (FRA Period Begins)                   (FRA Period Ends)
│                │                                    │
│←─Agreement─→│←──────────FRA Period────────────────→│
│   Period      │           (6 Months)                │
│  (3 Months)   │                                     │
```

**This FRA**:
- Is on a **six-month interest rate**
- For a six-month period beginning **three months** from today
- And ending **nine months** from today

---

## FRA Settlement Calculation

### The Settlement Formula

The payment amount under an FRA is calculated as the **absolute value** of:

$$\text{Payment} = \frac{\text{Notional Amount} \times (SR - AR) \times \frac{\text{days}}{360}}{1 + (SR \times \frac{\text{days}}{360})}$$

Where:
- **SR** = Settlement Rate (market rate at settlement)
- **AR** = Agreement Rate
- **days** = Number of days in the FRA period

### Why the Denominator?

The denominator **discounts the payment** to present value because:
- Payment is made at the **beginning** of the FRA period
- But the interest differential relates to the **end** of the FRA period

---

## Example 11.2: Three Against Six FRA

### Scenario

A bank has:
- Made a **three-month Eurodollar loan** of $3,000,000
- Against an offsetting **six-month Eurodollar deposit**

**Concern**: Three-month LIBOR will **fall below expectations** when the Eurocredit is rolled over at the new lower base rate, making the six-month deposit unprofitable.

### Hedging Strategy

**Solution**: The bank sells a $3,000,000 "three against six" FRA

- The FRA will be priced such that **AR = expected three-month dollar LIBOR in three months**
- The short hedge protects if interest rates fall below AR

### Given Information

| Variable | Value |
|----------|-------|
| Notional Amount | $3,000,000 |
| Agreement Rate (AR) | 6.00% |
| Settlement Rate (SR) | 5.125% |
| Days in FRA period | 91 days |

### Analysis

**Expected interest** at AR of 6%:
```
Expected Interest = $3,000,000 × 0.06 × (91/360)
                  = $3,000,000 × 0.06 × 0.2528
                  = $45,500
```

**Actual interest** at SR of 5.125%:
```
Actual Interest = $3,000,000 × 0.05125 × (91/360)
                = $3,000,000 × 0.05125 × 0.2528
                = $38,864.58
```

**Shortfall**:
```
Shortfall = $45,500 - $38,864.58 = $6,635.42
```

### FRA Settlement Calculation

Since **SR (5.125%) < AR (6%)**, the bank (seller) receives payment from the buyer:

```
Payment = |$3,000,000 × (0.05125 - 0.06) × (91/360)| / [1 + (0.05125 × 91/360)]

Numerator = |$3,000,000 × (-0.00875) × 0.2528|
          = |$6,635.42|
          = $6,635.42

Denominator = 1 + (0.05125 × 0.2528)
            = 1 + 0.01295
            = 1.01295

Payment = $6,635.42 / 1.01295
        = $6,550.59
```

### Interpretation

**$6,550.59** equals the **present value** (as of the beginning of the 91-day FRA period) of the **$6,635.42 shortfall** from expected Eurodollar loan proceeds needed to meet interest on the Eurodollar deposit.

### Alternative Outcome

If **SR > AR**, the bank (seller) would have **paid the buyer** the present value of the excess interest amount above expectations. The bank would have effectively received the agreement rate on its three-month Eurodollar loan.

---

## FRA for Speculation

### Speculative Uses

FRAs can be used for **speculative purposes** as well as hedging:

| If You Believe... | Position |
|-------------------|----------|
| Rates will be **less than** AR | **Sell** an FRA |
| Rates will be **greater than** AR | **Buy** an FRA |

### Speculative Payoff

| Position | SR < AR | SR > AR |
|----------|---------|---------|
| **Long (Buyer)** | Loss | Profit |
| **Short (Seller)** | Profit | Loss |

---

## Comprehensive Example with Full Timeline

### Scenario Setup

**Today**: March 15
**FRA**: "Six against Twelve" (6 months to settlement, 12 months to end)
**Notional**: $5,000,000
**AR**: 4.50%

### Timeline

```
Mar 15          Sep 15                              Mar 15
(Today)         (Settlement)                        (End)
   │               │                                   │
   │←─6 months───→│←─────────6 months────────────────→│
   │  Agreement    │           FRA Period              │
   │   Period      │          (182 days)               │
```

### If SR = 5.25% at Settlement

```
Payment = |$5,000,000 × (0.0525 - 0.0450) × (182/360)| / [1 + (0.0525 × 182/360)]

        = |$5,000,000 × 0.0075 × 0.5056| / [1 + 0.0265]

        = $18,958.33 / 1.0265

        = $18,469.38
```

**Result**: Buyer receives $18,469.38 from seller (rates rose)

### If SR = 3.75% at Settlement

```
Payment = |$5,000,000 × (0.0375 - 0.0450) × (182/360)| / [1 + (0.0375 × 182/360)]

        = |$5,000,000 × (-0.0075) × 0.5056| / [1 + 0.0190]

        = $18,958.33 / 1.0190

        = $18,604.84
```

**Result**: Seller receives $18,604.84 from buyer (rates fell)

---

## FRA Summary Table

| Element | Description |
|---------|-------------|
| **Purpose** | Hedge interest rate risk from maturity mismatches |
| **Parties** | Buyer and Seller |
| **Buyer profits when** | SR > AR (rates rise) |
| **Seller profits when** | SR < AR (rates fall) |
| **Settlement** | Cash payment at beginning of FRA period |
| **Market size** | $67.6 trillion (Dec 2018) |

---

## Key Takeaways

1. **FRAs are interbank contracts** used to hedge interest rate risk from maturity mismatches.

2. The **"X against Y" naming convention** describes when the FRA period begins and ends.

3. **Settlement is present value** - the payment is discounted because it's made at the beginning of the FRA period.

4. **Buyer profits** when rates rise above AR; **seller profits** when rates fall below AR.

5. FRAs can be used for both **hedging and speculation**.

6. The **market is enormous** - over $67 trillion in notional value outstanding.

---

## Practice Problems

### Problem 1
A bank sells a "two against five" FRA with a notional amount of $10,000,000. The agreement rate is 5.75% and there are 92 days in the FRA period. If the settlement rate is 5.25%, calculate the settlement payment and identify who pays whom.

### Problem 2
You believe six-month LIBOR in three months will be 4.875%, higher than the current "three against nine" FRA agreement rate of 4.50%. The FRA period has 183 days. Should you buy or sell the FRA? If you take a position on $2,000,000 notional and your forecast is correct, what is your profit?

### Problem 3
A treasurer has a $15,000,000 six-month deposit funding a three-month loan. To hedge against falling rates when the loan is rolled over, what FRA position should be taken? If AR = 6.25% and SR turns out to be 5.50% with 91 days in the FRA period, calculate the settlement payment.

---

## Solutions

### Solution 1
```
Payment = |$10,000,000 × (0.0525 - 0.0575) × (92/360)| / [1 + (0.0525 × 92/360)]
        = |$10,000,000 × (-0.005) × 0.2556| / [1.0134]
        = $12,777.78 / 1.0134
        = $12,609.22

Seller receives $12,609.22 from buyer (SR < AR)
```

### Solution 2
```
Buy the FRA (expect rates to rise above AR)

Payment = |$2,000,000 × (0.04875 - 0.0450) × (183/360)| / [1 + (0.04875 × 183/360)]
        = |$2,000,000 × 0.00375 × 0.5083| / [1.0248]
        = $3,812.50 / 1.0248
        = $3,720.24

Profit = $3,720.24 (buyer receives from seller)
```

### Solution 3
```
Sell the FRA to hedge against falling rates

Payment = |$15,000,000 × (0.055 - 0.0625) × (91/360)| / [1 + (0.055 × 91/360)]
        = |$15,000,000 × (-0.0075) × 0.2528| / [1.0139]
        = $28,437.50 / 1.0139
        = $28,048.58

Seller (treasurer) receives $28,048.58 from buyer
```

---

*Previous: [05-eurocredits-and-libor.md](05-eurocredits-and-libor.md)*
*Next: [07-euronotes-eurocp-futures.md](07-euronotes-eurocp-futures.md)*
