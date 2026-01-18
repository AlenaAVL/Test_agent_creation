# Binomial Option-Pricing Model

## Introduction

The option pricing relationships discussed previously have been **lower boundaries** on call and put premiums, rather than exact equality expressions. The **binomial option-pricing model** provides an **exact pricing formula** for a European call or put.

The binomial model was independently derived by:
- Sharpe (1978)
- Rendleman and Bartter (1979)
- Cox, Ross, and Rubinstein (1979)

---

## The One-Step Binomial Model

### Basic Assumption

In the simple one-step case, the binomial model assumes that at the end of the option period, the underlying foreign exchange has either:
- **Appreciated one step upward** from its initial value, OR
- **Depreciated one step downward** from its initial value

### Price Movement Parameters

The spot rate at time T will be either:

**Upward move**:
$$S_{uT} = S_0 \cdot u$$

**Downward move**:
$$S_{dT} = S_0 \cdot d$$

Where:
- $S_0$ = Current spot rate
- $u$ = Upward multiplier = $e^{\sigma\sqrt{T}}$
- $d$ = Downward multiplier = $1/u$
- $\sigma$ = Annualized volatility of exchange rate changes
- $T$ = Time to expiration (in years)

---

## Detailed Example: Valuing the 112 Sep EUR Call

### Given Information

From Exhibit 7.6, the **PHLX 112 Sep EUR European call**:
- Market premium: **3.78 cents per EUR**
- Current spot price: $S_0$ = **113.14 cents**
- Volatility (annualized): $\sigma$ = **6.18%** (from Investing.com)
- Days to expiration: **179 days** (September 20, 2019)
- Time to expiration: $T$ = 179/365 = **0.4904 years**
- Exercise price: $E$ = **112 cents**

### Step 1: Calculate Up and Down Multipliers

**Up multiplier**:
$$u = e^{\sigma\sqrt{T}} = e^{0.0618 \times \sqrt{0.4904}} = e^{0.0618 \times 0.7003} = e^{0.0433} = 1.0442$$

**Down multiplier**:
$$d = \frac{1}{u} = \frac{1}{1.0442} = 0.9576$$

### Step 2: Calculate Possible Future Spot Rates

**If EUR appreciates**:
$$S_{uT} = S_0 \cdot u = 113.14 \times 1.0442 = 118.14 \text{ cents}$$

**If EUR depreciates**:
$$S_{dT} = S_0 \cdot d = 113.14 \times 0.9576 = 108.35 \text{ cents}$$

### Step 3: Calculate Option Values at Expiration

**If EUR appreciates** (S_uT = 118.14):
$$C_{uT} = Max[S_{uT} - E, 0] = Max[118.14 - 112, 0] = 6.14 \text{ cents}$$

The option is **in-the-money** and will be exercised.

**If EUR depreciates** (S_dT = 108.35):
$$C_{dT} = Max[S_{dT} - E, 0] = Max[108.35 - 112, 0] = 0$$

The option is **out-of-the-money** and will not be exercised.

---

## Model Requirement

The binomial option-pricing model only requires that:

$$u > (1 + i_\$) > d$$

### Verification for Our Example

From Example 7.5: $(1 + i_\$) = 1.0133$

Check: $1.0442 > 1.0133 > 0.9576$ **Requirement satisfied**

---

## Risk-Neutral Probabilities

### The Risk-Neutral Pricing Principle

The binomial option-pricing model relies on the **risk-neutral probabilities** of the underlying asset increasing and decreasing in value.

**Key insight**: In a risk-neutral world, all market participants are indifferent to risk and require no compensation for bearing it. An important general principle in option pricing is that **resulting model prices are correct not only in a risk-neutral world, but in other worlds as well**.

### Calculating Risk-Neutral Probability

The risk-neutral probability of the EUR appreciating is:

$$q = \frac{(F_T - S_0 \cdot d)}{S_0(u - d)}$$

Where $F_T$ is the forward (or futures) price that spans the option period.

### Example Calculation

Using September EUR futures price on March 25, 2019:
- $F_T = \$1.1487/EUR = 114.87$ cents

$$q = \frac{(114.87 - 108.35)}{(118.14 - 108.35)} = \frac{6.52}{9.79} = 0.666$$

**Risk-neutral probability of appreciation**: $q = 0.666$ (66.6%)

**Risk-neutral probability of depreciation**: $1 - q = 1 - 0.666 = 0.334$ (33.4%)

---

## Binomial Call Option Pricing Formula

### Method 1: Risk-Neutral Expectation

Because the European call option can only be exercised at time T, the binomial call option premium is:

$$C_0 = \frac{[q \cdot C_{uT} + (1-q) \cdot C_{dT}]}{(1 + i_\$)}$$

**Equation 7.10**

### Example Calculation

$$C_0 = \frac{[0.666 \times 6.14 + 0.334 \times 0]}{1.0133}$$

$$C_0 = \frac{[4.09 + 0]}{1.0133} = \frac{4.09}{1.0133} = 4.04 \text{ cents per EUR}$$

---

## Alternative Formula Using Hedge Ratio

### Method 2: Hedge Ratio Approach

Alternatively, (if $C_{uT}$ is positive) the binomial call price can be expressed as:

$$C_0 = \frac{[F_T \cdot h - E((S_0 \cdot u/E)(h-1)+1)]}{(1 + i_\$)}$$

**Equation 7.11**

### The Hedge Ratio

The **hedge ratio** is defined as:

$$h = \frac{(C_{uT} - C_{dT})}{S_0(u - d)}$$

### Interpretation of the Hedge Ratio

The hedge ratio represents the size of the **long (short) position** the investor must have in the underlying asset per option the investor must write (buy) to have a **risk-free offsetting investment** that will result in the investor receiving the **same terminal value at time T** regardless of whether the underlying asset increases or decreases in value.

### Example Hedge Ratio Calculation

$$h = \frac{(6.14 - 0)}{(118.14 - 108.35)} = \frac{6.14}{9.79} = 0.6272$$

### Option Price Using Hedge Ratio

$$C_0 = \frac{[114.87 \times 0.6272 - 112((118.14/112)(0.6272-1)+1)]}{1.0133}$$

$$C_0 = \frac{[72.04 - 112(1.0548 \times (-0.3728) + 1)]}{1.0133}$$

$$C_0 = \frac{[72.04 - 112(1 - 0.3932)]}{1.0133}$$

$$C_0 = \frac{[72.04 - 67.96]}{1.0133} = \frac{4.08}{1.0133} = 4.04 \text{ cents per EUR}$$

**Note**: Equation 7.11 is more intuitive because it is in the same general form as Equation 7.8 (the European call lower bound).

---

## Exhibit 7.11: Schematic of Binomial Option-Pricing Example

```
                           Time Line
        |                                              |
      t = 0                                      t = T = 0.4904 years


                                                  S_uT = S_0 * u
                                                      = 113.14(1.0442)
                                              /       = 118.14
                                             /
                              q = 0.666     /         C_uT = Max[S_uT - E, 0]
                                           /              = Max[118.14 - 112, 0]
       S_0 = 113.14  ----------------------               = 6.14
                                           \
                              1-q = 0.334   \
                                             \        S_dT = S_0 * d
                                              \           = 113.14(0.9576)
                                               \          = 108.35

                                                      C_dT = Max[S_dT - E, 0]
                                                          = Max[108.35 - 112, 0]
                                                          = 0


       C_0 = [C_uT(q) + C_dT(1-q)] / (1 + i_$)
           = [6.14(0.666) + 0(0.334)] / 1.0133
           = 4.04 cents per EUR
```

---

## Model Comparison with Market Price

### Results Summary

| Method | Calculated Price | Market Price |
|--------|-----------------|--------------|
| Binomial Model | 4.04 cents | 3.78 cents |

### Analysis

The binomial call option-pricing model yielded a price that was **too large** compared to the actual market price of 3.78 cents.

**This is expected** from such a simple model. The one-step binomial model is a simplified approximation. More accurate pricing requires:
- Subdividing the option period into many subperiods (multi-step binomial)
- Using the continuous-time European option-pricing formula (Black-Scholes-Merton)

---

## Extending the Binomial Model

### Multi-Step Binomial

Instead of one step, we could assume the stock price follows a **multiplicative binomial process** by subdividing the option period into **many subperiods**.

In this case:
- $S_T$ and $C_T$ could be **many different values**
- At each node, price either moves up by factor $u$ or down by factor $d$
- Option value calculated by working backward from expiration

### Convergence to Continuous Time

When the number of subperiods into which the option period is subdivided goes to **infinity**, the European call and put pricing formulas (Black-Scholes-Merton) are obtained.

---

## Binomial Put Option Pricing

### Formula

In an analogous manner, a binomial put option-pricing model can be developed:

$$P_0 = \frac{[q \cdot P_{uT} + (1-q) \cdot P_{dT}]}{(1 + i_\$)}$$

Where:
- $P_{uT} = Max[E - S_{uT}, 0]$
- $P_{dT} = Max[E - S_{dT}, 0]$

### Example: 112 Sep EUR Put

Using the same parameters:

**If EUR appreciates** (S_uT = 118.14):
$$P_{uT} = Max[112 - 118.14, 0] = 0$$

**If EUR depreciates** (S_dT = 108.35):
$$P_{dT} = Max[112 - 108.35, 0] = 3.65 \text{ cents}$$

**Put option price**:
$$P_0 = \frac{[0.666 \times 0 + 0.334 \times 3.65]}{1.0133} = \frac{1.22}{1.0133} = 1.20 \text{ cents}$$

---

## Key Concepts Summary

### The Binomial Model Framework

1. **Discrete time periods**: Price can only move up or down at each step
2. **Known up/down factors**: Based on volatility and time step
3. **Risk-neutral valuation**: Use risk-neutral probabilities, discount at risk-free rate
4. **No arbitrage**: Model prices preclude arbitrage opportunities

### Advantages of the Binomial Model

1. **Intuitive**: Easy to understand the step-by-step process
2. **Flexible**: Can handle American options by checking for early exercise
3. **Foundation**: Provides basis for understanding more complex models
4. **Visualization**: Tree structure shows all possible price paths

### Limitations

1. **Simplification**: One-step model is too crude for accurate pricing
2. **Computational**: Multi-step models require more calculation
3. **Assumptions**: Discrete jumps may not match real price behavior

---

## Key Formulas Summary

### Up and Down Multipliers
$$u = e^{\sigma\sqrt{T}}$$
$$d = \frac{1}{u}$$

### Risk-Neutral Probability
$$q = \frac{(F_T - S_0 \cdot d)}{S_0(u - d)}$$

### Binomial Call Price
$$C_0 = \frac{[q \cdot C_{uT} + (1-q) \cdot C_{dT}]}{(1 + i_\$)}$$

### Binomial Put Price
$$P_0 = \frac{[q \cdot P_{uT} + (1-q) \cdot P_{dT}]}{(1 + i_\$)}$$

### Hedge Ratio
$$h = \frac{(C_{uT} - C_{dT})}{S_0(u - d)}$$

---

## Key Takeaways

1. **Binomial model** provides exact option prices (given its assumptions)
2. **Risk-neutral valuation** is the key pricing principle
3. **One-step model** is a simplified approximation
4. **Hedge ratio** enables risk-free replication
5. **Multi-step extensions** increase accuracy
6. **Convergence to Black-Scholes** occurs with infinite subdivisions
