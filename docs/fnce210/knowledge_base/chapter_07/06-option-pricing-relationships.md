# Option-Pricing Relationships

## Basic Option-Pricing Relationships at Expiration

At expiration, a European option and an American option (which has not been previously exercised), both with the same exercise price, will have the **same terminal value**.

---

## Call Option Expiration Value

### Formula

The time T expiration value per unit of foreign currency for call options:

$$C_{aT} = C_{eT} = Max[S_T - E, 0]$$

**Equation 7.2**

Where:
- $C_{aT}$ = Value of American call at expiration
- $C_{eT}$ = Value of European call at expiration
- $E$ = Exercise (strike) price per unit of foreign currency
- $S_T$ = Expiration date spot price
- $Max$ = Maximum of the arguments within brackets

### Interpretation

- If $S_T > E$: Call expires **in-the-money**, exercise value = $S_T - E$
- If $S_T = E$: Call expires **at-the-money**, exercise value = 0
- If $S_T < E$: Call expires **out-of-the-money**, exercise value = 0 (not exercised)

---

## Put Option Expiration Value

### Formula

The time T expiration value per unit of foreign currency for put options:

$$P_{aT} = P_{eT} = Max[E - S_T, 0]$$

**Equation 7.3**

Where:
- $P_{aT}$ = Value of American put at expiration
- $P_{eT}$ = Value of European put at expiration

### Interpretation

- If $E > S_T$: Put expires **in-the-money**, exercise value = $E - S_T$
- If $E = S_T$: Put expires **at-the-money**, exercise value = 0
- If $E < S_T$: Put expires **out-of-the-money**, exercise value = 0 (not exercised)

---

## Example 7.3: Expiration Value of a European Call Option

### Setup

Consider the **PHLX 112 Sep EUR European call option** from Exhibit 7.6:
- Current premium ($C_e$): **3.78 cents per EUR**
- Exercise price: **112 cents per EUR**
- Last day of trading: September 20, 2019
- Contract size: EUR 10,000

### Scenario A: Spot Rate = $1.1625/EUR (116.25 cents)

**Exercise value calculation**:
```
Exercise Value = S_T - E = 116.25 - 112 = 4.25 cents per EUR
```

**Total exercise value for contract**:
```
4.25 cents x EUR 10,000 = $425.00
```

**Interpretation**: The call owner can buy EUR 10,000, worth $11,625 (= EUR 10,000 x $1.1625) in the spot market, for only $11,200 (= EUR 10,000 x $1.12) using the call option.

### Scenario B: Spot Rate = $1.1007/EUR (110.07 cents)

**Exercise value calculation**:
```
Exercise Value = S_T - E = 110.07 - 112 = -1.93 cents per EUR
```

**Decision**: The call buyer is under **no obligation** to exercise if it is to their disadvantage. The option should **expire worthless** (zero value).

**Maximum loss**: Limited to premium paid = 3.78 cents per EUR = **$378.00** for the contract.

### Breakeven Analysis

**Breakeven spot price**:
```
S_T = E + C_e = 112 + 3.78 = 115.78 cents per EUR
```

At this price, neither the call buyer nor writer earns or loses anything.

---

## Exhibit 7.7A/B: Call Option Graphs

### Call Option: Buyer's Perspective

```
                Profit (cents)
                     +
                     |                          Profit
                     |                         /
                     |                        /
                     |                       /
                     |         E = 112      /
           0 --------+------------------+--/---------> S_T (cents/EUR)
        -C_e = -3.78 |                 /
                     |                /
                     |       Loss    /
                     |              /
                     -            S_T = E + C_e
                                  = 112 + 3.78 = 115.78

           Out-of-the    At-the-     In-the-
             Money       Money       Money
```

**Key characteristics (Buyer)**:
- **Maximum loss**: Premium paid ($C_e$ = 3.78 cents)
- **Maximum gain**: Theoretically unlimited (no limit on how high S_T can go)
- **Breakeven**: $S_T = E + C_e = 115.78$ cents

### Call Option: Writer's Perspective

```
                Profit (cents)
                     +
          C_e = 3.78 |________
                     |        \  Profit
                     |         \
                     |          \
                     |           \    E = 112
           0 --------+-----------+\---------------> S_T (cents/EUR)
                     |             \
                     |              \
                     |               \  Loss
                     |                \
                     -                 S_T = E + C_e = 115.78

           Out-of-the    At-the-     In-the-
             Money       Money       Money
```

**Key characteristics (Writer)**:
- **Maximum gain**: Premium received ($C_e$ = 3.78 cents)
- **Maximum loss**: Theoretically unlimited
- **Breakeven**: $S_T = E + C_e = 115.78$ cents

**Note**: The two graphs are **mirror images** of one another.

---

## Example 7.4: Expiration Value of a European Put Option

### Setup

Consider the **PHLX 112 Sep EUR European put option**:
- Current premium ($P_e$): **0.94 cents per EUR**
- Exercise price: **112 cents per EUR**
- Contract size: EUR 10,000

### Scenario A: Spot Rate = $1.1007/EUR (110.07 cents)

**Exercise value calculation**:
```
Exercise Value = E - S_T = 112 - 110.07 = 1.93 cents per EUR
```

**Total exercise value for contract**:
```
1.93 cents x EUR 10,000 = $193.00
```

**Interpretation**: The put owner can sell EUR 10,000, worth only $11,007 (= EUR 10,000 x $1.1007) in the spot market, for $11,200 (= EUR 10,000 x $1.12) using the put option.

### Scenario B: Spot Rate = $1.1625/EUR (116.25 cents)

**Exercise value calculation**:
```
Exercise Value = E - S_T = 112 - 116.25 = -4.25 cents per EUR
```

**Decision**: The put buyer should **not exercise** - let it expire worthless.

**Maximum loss**: Limited to premium paid = 0.94 cents per EUR = **$94.00** for the contract.

### Breakeven Analysis

**Breakeven spot price**:
```
S_T = E - P_e = 112 - 0.94 = 111.06 cents per EUR
```

---

## Exhibit 7.8A/B: Put Option Graphs

### Put Option: Buyer's Perspective

```
                Profit (cents)
                     +
    E - P_e = 111.06 |
                     |\
                     | \  Profit
                     |  \
                     |   \
                     |    \    E = 112
           0 --------+-----\-------+----------------> S_T (cents/EUR)
        -P_e = -0.94 |      \
                     |       \   Loss
                     |        \
                     -         S_T = E - P_e = 111.06

           In-the-     At-the-     Out-of-the
            Money       Money       Money
```

**Key characteristics (Buyer)**:
- **Maximum loss**: Premium paid ($P_e$ = 0.94 cents)
- **Maximum gain**: $E - P_e = 112 - 0.94 = 111.06$ cents (if $S_T = 0$)
- **Breakeven**: $S_T = E - P_e = 111.06$ cents

### Put Option: Writer's Perspective

```
                Profit (cents)
                     +
          P_e = 0.94 |              ________
                     |      Profit /
                     |            /
                     |           /
                     |    E = 112
           0 --------+----------+-----------------> S_T (cents/EUR)
                     |         /
                     |        /   Loss
                     |       /
   -(E - P_e) = -111.06     /
                     -     S_T = E - P_e = 111.06

           In-the-     At-the-     Out-of-the
            Money       Money       Money
```

**Key characteristics (Writer)**:
- **Maximum gain**: Premium received ($P_e$ = 0.94 cents)
- **Maximum loss**: $E - P_e = 111.06$ cents (if $S_T = 0$)
- **Breakeven**: $S_T = E - P_e = 111.06$ cents

---

## Speculative Strategies

### Long Call Speculation

**When to use**: Speculator believes $S_T$ will be **in excess of the breakeven point**.

| Outcome | Result |
|---------|--------|
| Correct forecast | Profit realized |
| Incorrect forecast | Loss limited to premium paid |

### Short Call Speculation

**When to use**: Speculator believes $S_T$ will be **less than the breakeven point**.

| Outcome | Result |
|---------|--------|
| Correct forecast | Profit = premium received |
| Incorrect forecast | Very large losses if $S_T$ >> breakeven |

### Long Put Speculation

**When to use**: Speculator believes $S_T$ will be **less than the breakeven point**.

| Outcome | Result |
|---------|--------|
| Correct forecast | Profit realized |
| Incorrect forecast | Loss limited to premium paid |

### Short Put Speculation

**When to use**: Speculator believes $S_T$ will be **in excess of the breakeven point**.

| Outcome | Result |
|---------|--------|
| Correct forecast | Profit = premium received |
| Incorrect forecast | Very large losses if $S_T$ << breakeven |

---

## American Option-Pricing Relationships

An American call or put option can be exercised **at any time prior to expiration**. In a rational marketplace, American options will satisfy the following basic pricing relationships at time $t$ prior to expiration:

### American Call Lower Bound

$$C_a \geq Max[S_t - E, 0]$$

**Equation 7.4**

### American Put Lower Bound

$$P_a \geq Max[E - S_t, 0]$$

**Equation 7.5**

### Interpretation

The American call and put premiums at time $t$ will be **at least as large as the immediate exercise value, or intrinsic value**, of the call or put option.

### Maturity Relationship

Because the owner of a **long-maturity American option** can exercise it on any date that they could exercise a shorter maturity option, or at some later date after the shorter maturity option expires:

**All else remaining the same, the longer-term American option will have a market price at least as large as the shorter-term option.**

---

## Intrinsic Value and Time Value

### Intrinsic Value

**Intrinsic value** is the immediate exercise value of the option:
- Call: $Max[S_t - E, 0]$
- Put: $Max[E - S_t, 0]$

### Time Value

**Time value** is the difference between the option premium and the option's intrinsic value:

$$\text{Time Value} = \text{Option Premium} - \text{Intrinsic Value}$$

For an American call:
$$\text{Time Value} = C_a - Max[S_t - E, 0]$$

### Why Time Value Exists

Investors are willing to pay more than the immediate exercise value because **the option may move more in-the-money**, and thus become more valuable, as time elapses.

### Example Calculation

From textbook data - Japanese yen options:
- Spot price: 92.04 cents per 100 yen
- Strike price: 93 cents
- Call premium: 2.10 cents
- Put premium: 2.20 cents

**Call option**:
- Intrinsic value = Max[92.04 - 93, 0] = **0** (out-of-the-money)
- Time value = 2.10 - 0 = **2.10 cents**

**Put option**:
- Intrinsic value = Max[93 - 92.04, 0] = **0.96 cents** (in-the-money)
- Time value = 2.20 - 0.96 = **1.24 cents**

---

## Exhibit 7.9: Market Value, Time Value, and Intrinsic Value of American Call

```
Option Value, C_at
        |
        |                              Value of call option
        |                                    /
        |                                   /    S_t - E
        |                                  /   /
        |                                 /  /
        |                                / /
        |              Time value ---> /
        |                             /
        |                            / <--- Intrinsic value
        |                           /
        |                          /
      0 +-------------------------+----------------------> S_t
                                  E
               Out-of-the-         In-the-
                 money              money
```

**Key observations**:
1. **Intrinsic value**: The lower bound, equal to $Max[S_t - E, 0]$
2. **Time value**: The gap between market price and intrinsic value
3. **At-the-money options** typically have the highest time value
4. **Deep in-the-money options** have time value approaching zero
5. **Deep out-of-the-money options** have time value approaching zero

---

## European Option-Pricing Relationships

The pricing boundaries for European put and call premiums are more complex because they can **only be exercised at expiration**. Hence, there is a **time value element** to the boundary expressions.

### European Call Lower Bound

$$C_e \geq Max\left[\frac{S_t}{(1 + i_f)} - \frac{E}{(1 + i_\$)}, 0\right]$$

**Equation 7.6**

### European Put Lower Bound

$$P_e \geq Max\left[\frac{E}{(1 + i_\$)} - \frac{S_t}{(1 + i_f)}, 0\right]$$

**Equation 7.7**

Where:
- $i_\$$ = U.S. dollar interest rate for the option period
- $i_f$ = Foreign currency interest rate for the option period

---

## Derivation of European Call Lower Bound (Exhibit 7.10)

### Portfolio Comparison Approach

**Portfolio A**: Buy European call + Lend PV of exercise price at $i_\$$
- Cost: $C_e + E/(1 + i_\$)$

**Portfolio B**: Lend PV of one unit of foreign currency at $i_f$
- Cost: $S_t/(1 + i_f)$

### Payoffs at Expiration

| State | Portfolio A | Portfolio B |
|-------|-------------|-------------|
| $S_T \leq E$ | 0 + E = E | $S_T$ |
| $S_T > E$ | $(S_T - E) + E = S_T$ | $S_T$ |

### Analysis

- If $S_T > E$: Both portfolios pay off $S_T$ (same)
- If $S_T \leq E$: Portfolio A pays $E$, Portfolio B pays $S_T$ (A is better)

### Conclusion

In a rational marketplace, Portfolio A must cost at least as much as Portfolio B:
$$C_e + \frac{E}{(1 + i_\$)} \geq \frac{S_t}{(1 + i_f)}$$

Rearranging:
$$C_e \geq \frac{S_t}{(1 + i_f)} - \frac{E}{(1 + i_\$)}$$

Since option price cannot be negative:
$$C_e \geq Max\left[\frac{S_t}{(1 + i_f)} - \frac{E}{(1 + i_\$)}, 0\right]$$

---

## Alternative Form Using Forward Prices

Recall that IRP implies: $F_T = S_t[(1 + i_\$)/(1 + i_f)]$

This means: $F_T/(1 + i_\$) = S_t/(1 + i_f)$

### European Call (Alternative Form)

$$C_e \geq Max\left[\frac{(F_T - E)}{(1 + i_\$)}, 0\right]$$

**Equation 7.8**

### European Put (Alternative Form)

$$P_e \geq Max\left[\frac{(E - F_T)}{(1 + i_\$)}, 0\right]$$

**Equation 7.9**

---

## Factors Affecting Option Premiums

From Equations 7.6 and 7.7, the following relationships hold (all else equal):

| Factor Change | Effect on Call ($C_e$) | Effect on Put ($P_e$) |
|---------------|------------------------|----------------------|
| Exchange rate $S_t$ increases | Increases | Decreases |
| Exercise price $E$ increases | Decreases | Increases |
| Foreign interest rate $i_f$ increases | Decreases | Increases |
| Dollar interest rate $i_\$$ increases | Increases | Decreases |
| $i_\$$ relative to $i_f$ increases | Increases | Decreases |

### Effect of Time to Maturity

- When $i_\$$ and $i_f$ are **not too different**: Both call and put increase with longer maturity
- When $i_\$$ >> $i_f$: Call increases, but put may **decrease** with longer maturity
- When $i_f$ >> $i_\$$: Put increases, but call may **decrease** with longer maturity

---

## Example 7.5: European Option-Pricing Valuation

### Verifying Lower Bounds

**Option details**:
- 112 Sep EUR call and put
- Last trading: September 20, 2019 (179 days from March 25, 2019)
- 6-month dollar LIBOR: 2.673%
- $(1 + i_\$) = 1 + 0.02673(179/360) = 1.0133$
- September futures price: $F_T = $1.1487/EUR = 114.87 cents

### Call Option Verification

Actual premium: $C_e$ = 3.78 cents

Lower bound calculation:
$$C_e \geq Max\left[\frac{114.87 - 112}{1.0133}, 0\right] = Max[2.83, 0] = 2.83$$

**Result**: $3.78 \geq 2.83$ - **Lower boundary holds**

### Put Option Verification

Actual premium: $P_e$ = 0.94 cents

Lower bound calculation:
$$P_e \geq Max\left[\frac{112 - 114.87}{1.0133}, 0\right] = Max[-2.83, 0] = 0$$

**Result**: $0.94 \geq 0$ - **Lower boundary holds**

---

## Key Takeaways

1. **At expiration**: Call value = Max[S_T - E, 0]; Put value = Max[E - S_T, 0]
2. **American options** must be worth at least their intrinsic value
3. **Time value** represents the possibility of becoming more in-the-money
4. **European option bounds** incorporate present values of spot and exercise prices
5. **Option premiums** are affected by spot rate, strike, interest rates, and time
6. **Buyer/writer positions** are mirror images with opposite profit profiles
