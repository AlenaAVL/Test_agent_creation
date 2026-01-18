# Options Market Hedge

## Overview

One possible shortcoming of both forward and money market hedges is that they **completely eliminate exchange risk exposure**. Consequently, the firm has to forgo the opportunity to benefit from favorable exchange rate changes. **Currency options** provide a flexible "optional" hedge that preserves upside potential while limiting downside risk.

---

## The Limitation of Forward and Money Market Hedges

### The Problem

Suppose the spot exchange rate turns out to be $1.60 per pound on the maturity date (in our Boeing example where F = $1.46/GBP).

**With Forward Hedge**:
- Boeing receives: $14,600,000
- Boeing could have received (unhedged): $16,000,000
- **Forgone opportunity**: $1,400,000

If Boeing had entered into a forward contract, it would **regret** its decision because it missed the opportunity to benefit from the strong pound.

### The Ideal Solution

Boeing ideally would like to:
- **Protect itself** only if the pound weakens
- **Retain the opportunity to benefit** if the pound strengthens

**Currency options provide this flexibility.**

---

## Options Basics Review

### Call Option
A currency **call option** gives the holder the **right, but not the obligation**, to **buy** a certain amount of foreign currency at a specific exchange rate up to or at the maturity date.

### Put Option
A currency **put option** gives the holder the **right, but not the obligation**, to **sell** a certain amount of foreign currency at a specific exchange rate up to or at the maturity date.

### Option Premium
The **price** of call or put options that option buyers must pay is called the **premium**.

---

## Which Option to Use?

| Exposure Type | Option to Buy | Why? |
|--------------|---------------|------|
| Foreign Currency Receivable | **Put Option** | Right to sell FC at exercise price |
| Foreign Currency Payable | **Call Option** | Right to buy FC at exercise price |

**For Boeing (receivable)**: Buy a **put option** on British pounds

---

## The Boeing Example: Options Hedge Setup

### Option Contract Details

| Parameter | Value |
|-----------|-------|
| Contract type | Put option on GBP |
| Underlying amount | GBP 10,000,000 |
| Exercise (strike) price | $1.46/GBP |
| Expiration | One year |
| Option premium | $0.02 per pound |
| Total premium cost | $200,000 |

### What the Option Provides

Boeing has the **right, but not the obligation**, to sell up to GBP 10 million for $1.46/GBP, regardless of the future spot rate.

---

## Scenario Analysis: Options Hedge

### Scenario 1: Pound Depreciates (S_T = $1.30/GBP)

**Decision**: Boeing has the right to sell each pound for $1.46. Since the market rate ($1.30) is lower than the exercise rate ($1.46), Boeing will **exercise the put option**.

**Calculation**:
```
Gross proceeds from exercise: GBP 10,000,000 x $1.46/GBP = $14,600,000
Less: Option cost (with time value): $200,000 x 1.061 = $212,200
Net dollar proceeds: $14,600,000 - $212,200 = $14,387,800
```

### Scenario 2: Pound Appreciates (S_T = $1.60/GBP)

**Decision**: Boeing would have **no incentive to exercise** the option since the market rate ($1.60) exceeds the exercise rate ($1.46). Boeing will **let the option expire** and convert at the spot rate.

**Calculation**:
```
Gross proceeds at spot: GBP 10,000,000 x $1.60/GBP = $16,000,000
Less: Option cost (with time value): $200,000 x 1.061 = $212,200
Net dollar proceeds: $16,000,000 - $212,200 = $15,787,800
```

---

## The Key Advantage of Options Hedging

Options hedging allows the firm to:
- **Limit the downside risk** (minimum proceeds guaranteed)
- **Preserve the upside potential** (benefit from favorable movements)

The firm, however, has to **pay for this flexibility** in terms of the option premium.

> "There rarely exist free lunches in finance!"

**Note**: Neither the forward nor the money market hedge involves any upfront cost.

---

## Exhibit 8.6: Dollar Proceeds from Options Hedge

| Future Spot Exchange Rate (S_T) | Exercise Decision | Gross Dollar Proceeds | Option Cost | Net Dollar Proceeds |
|--------------------------------|-------------------|----------------------|-------------|---------------------|
| $1.30 | Exercise | $14,600,000 | $212,200 | $14,387,800 |
| $1.40 | Exercise | $14,600,000 | $212,200 | $14,387,800 |
| $1.46 | Neutral | $14,600,000 | $212,200 | $14,387,800 |
| $1.50 | Not exercise | $15,000,000 | $212,200 | $14,787,800 |
| $1.60 | Not exercise | $16,000,000 | $212,200 | $15,787,800 |

**Note**: Exercise price (E) is $1.46 in this example.

---

## Exhibit 8.7: Graphical Comparison of Hedging Strategies

```
Proceeds ($)
     |
     |                                    Options
     |                                   hedge  /
     |                                        /
     |                                      /
$14,600,918 ---------------------------------------- Money market
$14,600,000 ----------------------------------------   hedge
$14,387,800 --------------------------------|------   Forward
     |                                     /|         hedge
     |                                   /  |
     |                                 /    |
     |                               /      |
     |                             /        |
     |                           /          |
     0--------------------------+-----------+------> S_T
                             E = $1.46   S_T* = $1.4813
                                       S_T* = $1.48
```

### Key Points from the Graph

1. **Options hedge line**: Horizontal at $14,387,800 until E = $1.46, then slopes upward

2. **Floor value**: Options hedge establishes a minimum of $14,387,800

3. **Break-even points**: Where options hedge equals other methods

4. **Upside preservation**: Options hedge line continues to rise with spot rate above E

---

## Minimum Guaranteed Dollar Receipt

Since Boeing will exercise its put option whenever the future spot exchange rate falls below the exercise rate of $1.46:

```
Minimum Dollar Receipt = (Exercise Price x FC Amount) - Option Cost
                       = ($1.46/GBP x GBP 10,000,000) - $212,200
                       = $14,600,000 - $212,200
                       = $14,387,800
```

Boeing is assured of a **minimum** dollar receipt of **$14,387,800** from the British sale, while retaining unlimited upside potential.

---

## The Insurance Analogy

Boeing can be said to have an **"insurance policy"** against exchange risk:

| Insurance Concept | Options Hedge Equivalent |
|------------------|-------------------------|
| Insurance premium | Option premium ($200,000) |
| Deductible | Difference between forward rate and floor |
| Coverage | Protection against pound depreciation |
| Benefit | Preserves ability to gain from appreciation |

The upfront option cost is explicitly an **insurance premium** paid for avoiding the hazard of exchange risk.

---

## Options Hedge for Payables

When a firm has an account **payable** (rather than receivable) in foreign currency:

- Buy a **call option** on the foreign currency amount
- This sets a **ceiling** for the future dollar cost of buying the foreign currency

This will be demonstrated in detail in the payables section.

---

## Comparison: Options vs. Money Market Hedge

### Break-Even Analysis

The options hedge dominates the money market hedge for future spot rates **greater than** a certain break-even rate, because dollar proceeds from options hedge will exceed those from money market hedge.

### Finding the Break-Even Rate

Set the proceeds from both methods equal:

```
Options Proceeds = Money Market Proceeds
(GBP 10,000,000 x S_T) - $212,200 = $14,600,918
```

**Solving for S_T**:
```
GBP 10,000,000 x S_T = $14,600,918 + $212,200
GBP 10,000,000 x S_T = $14,813,118
S_T* = $14,813,118 / GBP 10,000,000
S_T* = $1.4813/GBP
```

### Interpretation

| If Future Spot Rate... | Better Hedge Is... |
|-----------------------|-------------------|
| S_T > $1.4813/GBP | Options hedge |
| S_T < $1.4813/GBP | Money market hedge |
| S_T = $1.4813/GBP | Indifferent |

---

## Comparison: Options vs. Forward Hedge

### Break-Even Analysis

The options hedge dominates the forward hedge for future spot rates **greater than** a certain break-even rate.

### Finding the Break-Even Rate

Set the proceeds from both methods equal:

```
Options Proceeds = Forward Proceeds
(GBP 10,000,000 x S_T) - $212,200 = $14,600,000
```

**Solving for S_T**:
```
GBP 10,000,000 x S_T = $14,600,000 + $212,200
GBP 10,000,000 x S_T = $14,812,200
S_T* = $14,812,200 / GBP 10,000,000
S_T* = $1.4812/GBP ≈ $1.48/GBP
```

### Interpretation

| If Future Spot Rate... | Better Hedge Is... |
|-----------------------|-------------------|
| S_T > $1.48/GBP | Options hedge |
| S_T < $1.48/GBP | Forward hedge |
| S_T = $1.48/GBP | Indifferent |

---

## Exercise Price Selection

### Multiple Exercise Prices Available

Unlike forward contracts (which have only one forward rate for a given maturity), **options contracts have multiple exercise prices** available.

### Trade-off: Higher Exercise Price

For a put option on receivables:

| Higher Exercise Price | Effect |
|----------------------|--------|
| Higher minimum dollar receipt | Benefit |
| Higher option premium | Cost |

> "There is no free lunch."

### Choosing the Right Exercise Price

The choice depends on the extent to which the firm is **willing to bear exchange risk**:

| Firm Objective | Recommended Exercise Price |
|----------------|---------------------------|
| Avoid only major depreciations | Low exercise price (out-of-the-money) |
| Strong downside protection | At-the-money or in-the-money |
| Cost minimization | Out-of-the-money put option |

**Example**: If Boeing's objective is only to avoid very unfavorable exchange rate changes (major depreciation of the pound), it should consider buying an **out-of-the-money put option** with a low exercise price, thereby saving on option costs.

---

## Summary: Options Hedge Characteristics

| Characteristic | Description |
|----------------|-------------|
| **Minimum proceeds** | $14,387,800 (floor) |
| **Upfront cost** | $200,000 (option premium) |
| **Upside potential** | Preserved (unlimited) |
| **Downside protection** | Yes (at exercise price minus premium) |
| **Flexibility** | High (choose whether to exercise) |

---

## Key Formulas

### Option Cost at Maturity (Time Value Adjusted)

```
Option Cost at Maturity = Premium x (1 + Domestic Interest Rate)
```

### Net Dollar Proceeds - When Exercising

```
Net Proceeds = (Exercise Price x FC Amount) - Option Cost at Maturity
```

### Net Dollar Proceeds - When Not Exercising

```
Net Proceeds = (Spot Rate x FC Amount) - Option Cost at Maturity
```

### Break-Even Spot Rate (Options vs. Forward)

```
(FC Amount x S_T*) - Option Cost = Forward Proceeds
S_T* = (Forward Proceeds + Option Cost) / FC Amount
```

---

## When to Use Options Hedging

### Options are Most Appropriate When:

1. **Uncertainty about exposure realization** (contingent exposure)
2. **Belief that favorable movement is likely** but protection needed
3. **Budget for premium cost** is available
4. **Flexibility** is valued highly
5. **Risk tolerance** allows for some exposure to exchange movements

### Options May Be Less Appropriate When:

1. **Cost minimization** is paramount
2. **Complete certainty** is required (forward may be better)
3. **Premium cost** is prohibitive
4. **Exposure is certain** and timing is known

---

## Key Takeaways

1. **Options provide flexible hedging** - limit downside while preserving upside

2. **There is a cost** - the option premium must be paid upfront regardless of whether the option is exercised

3. **Exercise decision** depends on comparing spot rate to exercise price at maturity

4. **Break-even analysis** helps determine which hedge is preferable for expected exchange rates

5. **Exercise price selection** involves a trade-off between protection level and premium cost

6. **Options act as insurance** - premium is the cost of eliminating unfavorable outcomes while keeping favorable ones
