# Comparison of Hedging Strategies and Decision Framework

## Overview

This section provides a comprehensive comparison of hedging strategies and presents the decision framework for choosing among them. It also includes data on what risk management products firms actually use.

---

## Part 1: Exhibit 8.8 - Complete Comparison for Receivables

### Boeing's Alternative Hedging Strategies for Foreign Currency Receivable

**Situation**: GBP 10 million receivable in one year

| Strategy | Transactions | Outcomes |
|----------|--------------|----------|
| **Forward market hedge** | 1. Sell GBP 10,000,000 forward for U.S. dollars now | Assured of receiving **$14,600,000** in one year |
| | 2. In one year, receive GBP 10,000,000 from British client | Future spot exchange rate becomes **irrelevant** |
| | 3. Deliver GBP to counterparty of forward contract | |
| **Money market hedge** | 1. Borrow GBP 9,174,312 | Assured of receiving **$13,761,468 now** |
| | 2. Buy $13,761,468 spot | OR **$14,600,918 in one year** |
| | 3. Invest in the U.S. | Future spot exchange rate becomes **irrelevant** |
| | 4. In one year, collect GBP 10,000,000 from client | |
| | 5. Pay off the pound loan | |
| **Options market hedge** | 1. Buy a put option on GBP 10,000,000 | Assured of receiving **at least $14,387,800** |
| | Premium: $200,000 | Or **more** if future spot rate exceeds exercise price |
| | 2. In one year, decide whether to exercise | Boeing controls downside while retaining upside |

---

## Part 2: Summary Comparison Table for Receivables

### Numerical Comparison

| Hedging Method | Guaranteed Proceeds | Upfront Cost | Upside Potential |
|----------------|--------------------:|-------------:|:----------------:|
| Forward Hedge | $14,600,000 | $0 | No |
| Money Market Hedge | $14,600,918 | $0 | No |
| Options Hedge | $14,387,800 (min) | $200,000 | Yes |

### Ranking

In this example:
1. **Money market hedge** > Forward hedge (by $918)
2. Options hedge provides flexibility but at the cost of premium

---

## Part 3: Break-Even Analysis

### Purpose

Break-even analysis helps determine which hedge is preferable **given expectations** about future exchange rates.

### Key Break-Even Rates for Receivables Example

| Comparison | Break-Even Rate (S_T*) | Formula Used |
|------------|----------------------:|--------------|
| Options vs. Money Market | $1.4813/GBP | $(10M)(S_T) - $212,200 = $14,600,918$ |
| Options vs. Forward | $1.48/GBP | $(10M)(S_T) - $212,200 = $14,600,000$ |

### Decision Rules

**Options vs. Money Market**:
| If Expected S_T... | Preferred Hedge |
|-------------------|-----------------|
| > $1.4813/GBP | Options hedge |
| < $1.4813/GBP | Money market hedge |
| = $1.4813/GBP | Indifferent |

**Options vs. Forward**:
| If Expected S_T... | Preferred Hedge |
|-------------------|-----------------|
| > $1.48/GBP | Options hedge |
| < $1.48/GBP | Forward hedge |
| = $1.48/GBP | Indifferent |

---

## Part 4: Complete Comparison for Payables

### Exhibit 8.9 Summary

**Situation**: GBP 5 million payable in one year

| Hedging Method | Guaranteed Dollar Cost | Notes |
|----------------|----------------------:|-------|
| Forward Hedge | $8,750,000 | Lowest guaranteed cost |
| Money Market Hedge | $8,957,747 | Higher than forward |
| Options Hedge | $9,095,400 (max) | Flexible; can be lower |

### Break-Even Rate for Payables

**Forward vs. Options**:
```
S_T* = ($8,750,000 - $95,400) / 5,000,000 = $1.731/GBP
```

---

## Part 5: Decision Framework

### Step 1: Characterize the Exposure

| Question | Consideration |
|----------|---------------|
| What currency? | Determines available instruments |
| Receivable or payable? | Determines direction of hedge |
| What amount? | Determines contract size |
| What timing? | Determines maturity |
| How certain? | If uncertain, consider options |

### Step 2: Gather Market Inputs

| Data Needed | Source |
|-------------|--------|
| Spot rate (S) | FX market |
| Forward rate (F) | FX market |
| Interest rates (domestic & foreign) | Money market |
| Option prices/volatility | Options market |

### Step 3: Calculate Outcomes for Each Strategy

For each hedging method, calculate:
- Guaranteed proceeds/costs
- Break-even rates
- Payoff profiles

### Step 4: Compare Based on Criteria

| Criterion | Forward | Money Market | Options |
|-----------|:-------:|:------------:|:-------:|
| Eliminates uncertainty | Yes | Yes | Partially |
| Upfront cost | None | None | Premium |
| Preserves upside | No | No | Yes |
| Flexibility | None | Some | High |
| Complexity | Low | Medium | Medium |

### Step 5: Choose Based on Firm Characteristics

| Firm Characteristic | Implication |
|--------------------|-------------|
| **Risk aversion** | Higher aversion favors forward/money market |
| **Currency view** | Strong appreciation view favors options |
| **Liquidity needs** | Money market provides immediate cash |
| **Budget certainty** | Forward provides exact amounts |
| **Contingent exposure** | Options are superior |

### Step 6: Consider Portfolio Effects

- Identify natural hedges
- Net exposures across currencies
- Hedge only residual exposure

---

## Part 6: What Risk Management Products Do Firms Use?

### Jesswein, Kwok, and Folks (1995) Survey

Survey of **Fortune 500 firms** on use of foreign exchange risk management products.

#### Usage Rates

| Product | Usage Rate |
|---------|:----------:|
| Forward contracts | 93.0% |
| Foreign currency swaps | 52.6% |
| OTC currency options | 48.8% |
| Currency futures | Lower |
| Compound options | 3.8% |
| Look-back options | 5.1% |

#### Key Findings

1. **Traditional forward contracts are most popular** - not supplanted by "fancy" innovations
2. **Most U.S. firms meet their needs** with forwards, swaps, and options
3. **Finance/insurance/real estate industry** is the most frequent user
4. **Usage is positively related** to degree of international involvement

---

### Exhibit 8.12: Marshall (2000) Survey

Survey of ~180 multinational firms in U.K., U.S., and Asia.

#### Currency Derivative Usage by Region

| Type of Product | Asia | U.K. | U.S. |
|-----------------|:----:|:----:|:----:|
| Forward contracts | 88% | 92% | 98% |
| Futures contracts | 24% | 4% | 4% |
| Futures options | 10% | 8% | 9% |
| Options | 58% | 46% | 43% |
| Swaps | 52% | 36% | 54% |

#### Key Observations

1. **Forward contracts dominate globally** - most used regardless of region
2. **Futures more popular in Asia** - especially Japan and Singapore
3. **Options more popular in Asia** (58%) vs. U.S. (43%) and U.K. (46%)
4. **Operational techniques** (netting, matching, lead/lag) widely used in all regions
5. **Combination approaches** are common - firms use both operational and financial techniques

---

### Kim and Chance (2018) Study

Study of **101 largest nonfinancial corporations in South Korea** with high foreign sales.

#### Stated vs. Actual Practices

| Companies' Statement | Actual Practice Rate |
|---------------------|:-------------------:|
| Engage in internal risk management only | 38% actually do |
| Engage in both internal and external | 20% actually do |
| Engage in external risk management | 31% actually do |
| Neither internal nor external | 58% actually do some risk management |

#### Key Finding

**Significant discord** between stated policies and actual practices, mainly due to companies' attempts to **time their hedges**.

---

## Part 7: Chapter Summary

### Key Points

1. **Transaction exposure** is well-defined (equals FC amount) and can be hedged using:
   - Financial contracts: forwards, money market, options, swaps
   - Operational techniques: invoice currency, lead/lag, netting

2. **Forward and money market hedges** eliminate exposure without upfront cost
   - Under IRP, they produce equivalent results
   - Forward hedge is simpler; money market provides immediate cash

3. **Options hedges** provide flexible protection
   - Limit downside while preserving upside
   - Require upfront premium payment
   - Ideal for contingent exposure

4. **Invoice currency choice** can shift, share, or diversify risk
   - Requires market power
   - Currency baskets (SDR) help diversify

5. **Lead/lag strategy** works best for intrafirm transactions

6. **Exposure netting** reduces costs by hedging only residual exposure
   - Reinvoice centers facilitate centralized management

7. **In perfect markets**, shareholders could hedge themselves
   - Market imperfections justify corporate hedging
   - Empirical evidence shows 2-5% firm value premium for hedgers

---

## Master Comparison Table: All Hedging Methods

| Feature | Forward | Money Market | Options | Swap | Invoice Currency | Lead/Lag | Netting |
|---------|:-------:|:------------:|:-------:|:----:|:----------------:|:--------:|:-------:|
| **Type** | Financial | Financial | Financial | Financial | Operational | Operational | Operational |
| **Upfront cost** | None | None | Premium | None | None | None | None |
| **Eliminates risk** | Yes | Yes | Partial | Yes | Varies | Partial | Partial |
| **Preserves upside** | No | No | Yes | No | Varies | Varies | No |
| **Complexity** | Low | Medium | Medium | Medium | Low | Low | Medium |
| **For recurrent exposure** | No | No | No | Yes | Yes | No | Yes |
| **For contingent exposure** | No | No | Yes | No | No | No | No |

---

## Key Formulas Summary

### Forward Hedge

```
Proceeds (Receivable) = F x FC Amount
Cost (Payable) = F x FC Amount
Gain/Loss = (F - S_T) x FC Amount
```

### Money Market Hedge

```
Borrow Amount = FC Receivable / (1 + i_foreign)
Dollar Proceeds = Borrow Amount x S x (1 + i_domestic)
```

### Options Hedge

```
Option Cost at Maturity = Premium x (1 + i_domestic)
Min Proceeds = (E x FC Amount) - Option Cost  [receivables]
Max Cost = (E x FC Amount) + Option Cost  [payables]
```

### Break-Even Rate

```
S_T* = (Alternative Proceeds + Option Cost) / FC Amount
```

---

## Key Takeaways

1. **No single method is universally best** - choice depends on firm circumstances and market conditions

2. **Forward contracts remain the workhorse** - most widely used despite availability of alternatives

3. **Options provide valuable flexibility** - worth the premium for contingent exposure or strong currency views

4. **Operational techniques complement** financial hedging - use both for comprehensive risk management

5. **Net exposures before hedging** - avoid over-hedging like Lufthansa's costly mistake

6. **Break-even analysis guides decisions** - calculate indifference points to compare methods

7. **Stated policies don't always match practice** - firms often try to time hedges despite stated policies
