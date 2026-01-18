# Options Contracts: Some Preliminaries

## What is an Option?

An **option** is a contract giving the owner the **right, but not the obligation**, to buy or sell a given quantity of an asset at a specified price at some time in the future.

### Derivative Nature

Like a futures or forward contract, an option is a **derivative** or **contingent claim** security. Its value is derived from its definable relationship with the underlying asset - in this chapter, foreign currency, or some claim on it.

---

## Types of Options

### Call Options

A **call** option is an option to **buy** the underlying asset.

- Gives the holder the right to **purchase** foreign currency
- Used when expecting the foreign currency to **appreciate**
- Buyer benefits when spot rate rises above exercise price

### Put Options

A **put** option is an option to **sell** the underlying asset.

- Gives the holder the right to **sell** foreign currency
- Used when expecting the foreign currency to **depreciate**
- Buyer benefits when spot rate falls below exercise price

---

## Key Option Terminology

### Exercise (Strike) Price

Buying or selling the underlying asset via the option is known as **exercising** the option. The stated price paid (or received) is known as the **exercise price** or **striking price**.

### Premium

Because the option owner does not have to exercise the option if it is to their disadvantage, the option has a price, or **premium**. This is the cost paid to acquire the option rights.

### Long and Short Positions

| Position | Description | Rights/Obligations |
|----------|-------------|-------------------|
| **Long (Buyer)** | The buyer of an option | Has the **right** to exercise |
| **Short (Writer)** | The seller of an option | Has the **obligation** to fulfill if exercised |

### The Four Basic Option Positions

| Position | Action | Rights/Obligations | Premium |
|----------|--------|-------------------|---------|
| **Call Buyer (Long Call)** | Buys call option | Right to buy underlying currency | Pays premium |
| **Call Writer (Short Call)** | Sells call option | Obligation to sell if buyer exercises | Receives premium |
| **Put Buyer (Long Put)** | Buys put option | Right to sell underlying currency | Pays premium |
| **Put Writer (Short Put)** | Sells put option | Obligation to buy if buyer exercises | Receives premium |

---

## American vs. European Options

The names do not refer to the continents where they are traded, but rather to their **exercise characteristics**.

### European Options

A **European option** can be exercised **only at the maturity or expiration date** of the contract.

**Characteristics**:
- Exercise only on expiration date
- Generally easier to price theoretically
- Common in OTC currency options market

### American Options

An **American option** can be exercised **at any time during the contract**.

**Characteristics**:
- Exercise at any time up to and including expiration
- More flexible for the holder
- Generally worth at least as much as European option (same terms)

### Key Relationship

The American option allows the owner to do everything they can do with a European option, **plus** the right of early exercise.

**Implication**:
```
American Option Value >= European Option Value (same terms)
```

---

## Comparison: Options vs. Futures/Forwards

### Obligation Differences

| Feature | Futures/Forward | Options |
|---------|----------------|---------|
| **Long position obligation** | **Must** buy at contract price | **May** buy at exercise price |
| **Short position obligation** | **Must** sell at contract price | **Must** sell if option exercised |
| **Premium required?** | No (only margin) | Yes, paid by buyer |
| **Symmetric payoff?** | Yes | No (asymmetric) |

### Risk Profiles

| Position | Maximum Loss | Maximum Gain |
|----------|--------------|--------------|
| **Long Futures** | Unlimited | Unlimited |
| **Short Futures** | Unlimited | Unlimited |
| **Long Call** | Premium paid | Unlimited |
| **Short Call** | Unlimited | Premium received |
| **Long Put** | Premium paid | Exercise price - Premium |
| **Short Put** | Exercise price - Premium | Premium received |

---

## Option Moneyness

Options are classified by their relationship between the current spot price and the exercise price:

### In-the-Money (ITM)

An option has **positive intrinsic value** if exercised immediately.

| Option Type | Condition | Example |
|-------------|-----------|---------|
| Call | S_t > E | Spot $1.15, Strike $1.10 |
| Put | E > S_t | Spot $1.05, Strike $1.10 |

### At-the-Money (ATM)

The spot price approximately equals the exercise price: **S_t ≈ E**

### Out-of-the-Money (OTM)

An option has **no intrinsic value** if exercised immediately.

| Option Type | Condition | Example |
|-------------|-----------|---------|
| Call | S_t < E | Spot $1.05, Strike $1.10 |
| Put | E < S_t | Spot $1.15, Strike $1.10 |

---

## Why Use Currency Options?

### Advantages Over Forwards/Futures

1. **Asymmetric payoff**: Limits downside while preserving upside potential
2. **No obligation**: Can let option expire worthless if unfavorable
3. **Insurance-like protection**: Pay premium for protection against adverse moves
4. **Flexibility**: Can benefit from favorable rate moves (unlike locked-in forward)

### When to Use Options vs. Forwards

| Situation | Preferred Instrument | Reason |
|-----------|---------------------|--------|
| Certain future transaction | Forward/Futures | Lower cost, locks in rate |
| Uncertain future transaction | Options | Flexibility if deal falls through |
| Want protection + upside | Options | Asymmetric payoff |
| Budget constraints | Forward/Futures | No premium required |
| High volatility expected | Options | Greater potential value |

---

## Practical Examples of Option Use

### Example 1: Importer with Payable

A U.S. company must pay EUR 1,000,000 in 90 days.

**Concern**: Euro may appreciate, making payment more expensive in USD.

**Solution**: Buy EUR call options
- If EUR appreciates: Exercise option, buy EUR at strike price
- If EUR depreciates: Let option expire, buy EUR cheaper in spot market
- **Cost**: Premium paid for the options

### Example 2: Exporter with Receivable

A U.S. company will receive GBP 500,000 in 60 days.

**Concern**: British pound may depreciate, reducing USD value of receipt.

**Solution**: Buy GBP put options
- If GBP depreciates: Exercise option, sell GBP at strike price
- If GBP appreciates: Let option expire, sell GBP at higher spot rate
- **Cost**: Premium paid for the options

### Example 3: Speculator

A trader believes the Swiss franc will appreciate significantly against the USD.

**Strategy**: Buy CHF call options
- **If correct**: Unlimited upside potential, profit = (S_T - E - Premium) x Contract Size
- **If wrong**: Loss limited to premium paid
- **Leverage**: Small premium controls large notional amount

---

## Key Takeaways

1. **Options provide rights, not obligations** - fundamental difference from forwards/futures
2. **Calls = right to buy; Puts = right to sell** the underlying currency
3. **American options** can be exercised anytime; **European options** only at expiration
4. **Premium** is the price paid for the option rights
5. **Four basic positions**: Long call, short call, long put, short put
6. **Moneyness** (ITM, ATM, OTM) describes relationship between spot and strike prices
7. Options are ideal when **flexibility** or **insurance-like protection** is desired
