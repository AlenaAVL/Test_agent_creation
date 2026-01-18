# European Option-Pricing Formula (Black-Scholes-Merton)

## Theoretical Foundation

### From Binomial to Continuous Time

In the binomial model, we assumed the stock price followed a multiplicative binomial process by subdividing the option period into subperiods. When the number of subperiods goes to **infinity**, the European call and put pricing formulas presented in this section are obtained.

### Model Development

The European option-pricing model was developed by:
- Biger and Hull (1983)
- Garman and Kohlhagen (1983)
- Grabbe (1983)

The evolution of the model can be traced back to European option-pricing models developed by:
- Merton (1973)
- Black (1976)

---

## The European FX Option-Pricing Formulas

### European Call Option (Spot Rate Form)

$$C_e = S_t e^{-i_f T} N(d_1) - E e^{-i_\$ T} N(d_2)$$

**Equation 7.12**

### European Put Option (Spot Rate Form)

$$P_e = E e^{-i_\$ T} N(-d_2) - S_t e^{-i_f T} N(-d_1)$$

**Equation 7.13**

---

## Alternative Formulas Using Forward Price

Invoking Interest Rate Parity (IRP), where with continuous compounding:

$$F_T = S_t e^{(i_\$ - i_f)T}$$

The formulas can be restated using the forward/futures price:

### European Call Option (Forward Price Form)

$$C_e = [F_T N(d_1) - E N(d_2)] e^{-i_\$ T}$$

**Equation 7.14**

### European Put Option (Forward Price Form)

$$P_e = [E N(-d_2) - F_T N(-d_1)] e^{-i_\$ T}$$

**Equation 7.15**

---

## The d1 and d2 Parameters

### Formula for d1

$$d_1 = \frac{\ln(F_T/E) + 0.5 \sigma^2 T}{\sigma \sqrt{T}}$$

### Formula for d2

$$d_2 = d_1 - \sigma \sqrt{T}$$

### Parameter Definitions

| Symbol | Definition |
|--------|------------|
| $F_T$ | Forward (or futures) price for delivery at time T |
| $E$ | Exercise (strike) price |
| $i_\$$ | Annualized U.S. dollar interest rate |
| $i_f$ | Annualized foreign currency interest rate |
| $T$ | Time to maturity (in years) |
| $\sigma$ | Annualized volatility of exchange rate changes $\ln(S_{t+1}/S_t)$ |
| $N(d)$ | Cumulative standard normal distribution function |

---

## Understanding N(d)

### Definition

$N(d)$ denotes the **cumulative area under the standard normal density function** from $-\infty$ to $d_1$ (or $d_2$).

### Interpretation

- $N(d)$ represents the probability that a standard normal random variable is less than $d$
- Values range from 0 to 1
- $N(0) = 0.5$
- $N(-d) = 1 - N(d)$

### Calculation Methods

1. **Standard normal tables**: Look up values in statistical tables
2. **Microsoft Excel**: Use the `NORMSDIST(d)` function
3. **Calculator**: Many financial calculators have this function
4. **Approximation formulas**: Various polynomial approximations exist

---

## Example 7.6: The European Option-Pricing Model

### Problem Setup

Value the **PHLX 112 Sep EUR European call option** from Exhibit 7.6.

### Given Information

| Parameter | Value | Source |
|-----------|-------|--------|
| Option premium (market) | 3.78 cents per EUR | Exhibit 7.6 |
| Quotation date | March 25, 2019 | |
| Last trading day | September 20, 2019 | |
| Days to expiration | 179 days | |
| Time to expiration (T) | 179/365 = **0.4904 years** | |
| September futures price ($F_T$) | $1.1487/EUR = **114.87 cents** | March 25, 2019 |
| Exercise price (E) | **112 cents** | |
| 6-month dollar LIBOR ($i_\$$) | **2.673%** annualized | March 25, 2019 |
| Volatility ($\sigma$) | **6.18%** annualized | Investing.com |

### Step 1: Calculate d1

$$d_1 = \frac{\ln(114.87/112) + 0.5 \times (0.0618)^2 \times 0.4904}{0.0618 \times \sqrt{0.4904}}$$

**Numerator calculation**:
- $\ln(114.87/112) = \ln(1.0256) = 0.0253$
- $0.5 \times (0.0618)^2 \times 0.4904 = 0.5 \times 0.00382 \times 0.4904 = 0.00094$
- Numerator = $0.0253 + 0.00094 = 0.0262$

**Denominator calculation**:
- $0.0618 \times \sqrt{0.4904} = 0.0618 \times 0.7003 = 0.0433$

$$d_1 = \frac{0.0262}{0.0433} = 0.6063$$

### Step 2: Calculate d2

$$d_2 = d_1 - \sigma\sqrt{T} = 0.6063 - (0.0618)\sqrt{0.4904}$$

$$d_2 = 0.6063 - 0.0433 = 0.5630$$

### Step 3: Find N(d1) and N(d2)

Using standard normal tables or Excel's NORMSDIST function:

$$N(0.6063) = 0.7278$$

$$N(0.5630) = 0.7133$$

### Step 4: Calculate Call Option Premium

$$C_e = [F_T N(d_1) - E N(d_2)] e^{-i_\$ T}$$

$$C_e = [114.87 \times 0.7278 - 112 \times 0.7133] \times e^{-0.02673 \times 0.4904}$$

$$C_e = [83.6024 - 79.8896] \times e^{-0.0131}$$

$$C_e = [83.6024 - 79.8896] \times 0.9870$$

$$C_e = 3.7128 \times 0.9870 = 3.67 \text{ cents per EUR}$$

### Result Comparison

| Method | Price |
|--------|-------|
| **Model price** | 3.67 cents per EUR |
| **Market price** | 3.78 cents per EUR |

**The model has done a good job of valuing the EUR call.**

---

## Exhibit 7.12: European FX Option Pricing Model Output (FXOPM.xls)

The textbook provides a spreadsheet tool for option pricing. Sample output:

| Cell | Label | Value | Cell | Label | Value |
|------|-------|-------|------|-------|-------|
| A2 | Spot rate(D) = | 113.14 | E2 | Forward rate(D) = | 114.87 |
| A4 | Spot rate(F) = | 88.39 | E4 | Forward rate(F) = | 87.05 |
| A6 | U.S. interest rate = | 2.6730 | E6 | Foreign interest rate = | -0.4400 |
| A8 | Exercise price = | 112.00 | E8 | Option volatility = | 6.180% |
| A10 | Days to expiration = | 179 | E10 | Years to expiration(T) = | 0.4904 |
| A12 | d1 = | 0.6063 | E12 | N(d1) = | 0.7278 |
| A14 | d2 = | 0.5630 | E14 | N(d2) = | 0.7133 |
| A16 | **Call option premium =** | **3.67** | E16 | **Put option premium =** | **0.84** |

---

## Calculating the Put Option Premium

### Using Equation 7.15

$$P_e = [E N(-d_2) - F_T N(-d_1)] e^{-i_\$ T}$$

### Calculate N(-d1) and N(-d2)

$$N(-d_1) = N(-0.6063) = 1 - N(0.6063) = 1 - 0.7278 = 0.2722$$

$$N(-d_2) = N(-0.5630) = 1 - N(0.5630) = 1 - 0.7133 = 0.2867$$

### Put Option Price

$$P_e = [112 \times 0.2867 - 114.87 \times 0.2722] \times 0.9870$$

$$P_e = [32.11 - 31.27] \times 0.9870$$

$$P_e = 0.84 \times 0.9870 = 0.83 \text{ cents per EUR}$$

**Comparison with market**: Market price = 0.94 cents, Model price = 0.83 cents

---

## Factors Affecting Option Premiums

From Equations 7.14 and 7.15, $C_e$ and $P_e$ are functions of **five variables**:
1. Forward/futures price ($F_T$)
2. Exercise price ($E$)
3. Dollar interest rate ($i_\$$)
4. Time to maturity ($T$)
5. Volatility ($\sigma$)

### Effect of Volatility

It can be shown that **both $C_e$ and $P_e$ increase when $\sigma$ becomes larger**.

**Intuition**: Higher volatility means greater probability of large price movements, which increases the value of the option's "insurance" feature.

---

## Volatility and the "Smile"

### At-the-Money vs. Away-from-the-Money

Empirical evidence indicates that for a particular currency, an option has an **implied standard deviation (volatility estimate)** that is **larger the more in- or out-of-the-money** the option is relative to its implied volatility when it is trading at-the-money.

This phenomenon is known as the **volatility smile** or **volatility skew**.

### Practical Implication

For the example above, a larger volatility estimate of **6.595 percent** causes the European option pricing model to yield a call premium of **exactly 3.78 cents** (matching the market price).

---

## Put-Call Parity

### Relationship for European FX Options

Put-call parity relates the prices of European calls and puts with the same strike and expiration:

$$C_e - P_e = (F_T - E) e^{-i_\$ T}$$

Or equivalently using spot rates:

$$C_e - P_e = S_t e^{-i_f T} - E e^{-i_\$ T}$$

### Verification

Using our example values:
- $C_e = 3.67$ cents
- $P_e = 0.83$ cents
- $C_e - P_e = 2.84$ cents

Check:
- $(F_T - E) e^{-i_\$ T} = (114.87 - 112) \times 0.9870 = 2.87 \times 0.9870 = 2.83$ cents

The small difference is due to rounding.

---

## Practical Applications

### Uses of the European Option-Pricing Model

Equations 7.14 and 7.15 are **widely used in practice**, especially by international banks in trading OTC options.

### Steps for Practical Implementation

1. **Gather inputs**: Spot rate, forward rate, interest rates, strike, expiration
2. **Estimate volatility**: Historical or implied from market prices
3. **Calculate d1 and d2**: Using the formulas
4. **Find N(d) values**: From tables or Excel
5. **Compute option price**: Apply the pricing formula
6. **Compare with market**: Check for trading opportunities

### Software Tools

- **Microsoft Excel**: NORMSDIST function for N(d)
- **FXOPM.xls**: Textbook spreadsheet for option pricing
- **Bloomberg/Reuters**: Professional trading terminals
- **Programming languages**: Python, R, MATLAB with statistical libraries

---

## Sensitivity Analysis (The "Greeks")

While not extensively covered in the chapter, option sensitivities are important:

| Greek | Measures Sensitivity To | Call | Put |
|-------|------------------------|------|-----|
| **Delta** ($\Delta$) | Underlying price | $e^{-i_f T} N(d_1)$ | $-e^{-i_f T} N(-d_1)$ |
| **Gamma** ($\Gamma$) | Delta (curvature) | Positive | Positive |
| **Theta** ($\Theta$) | Time decay | Usually negative | Usually negative |
| **Vega** ($\nu$) | Volatility | Positive | Positive |
| **Rho** ($\rho$) | Interest rate | Varies | Varies |

---

## Summary of Key Formulas

### European Call (Forward Form)
$$C_e = [F_T N(d_1) - E N(d_2)] e^{-i_\$ T}$$

### European Put (Forward Form)
$$P_e = [E N(-d_2) - F_T N(-d_1)] e^{-i_\$ T}$$

### d1 and d2
$$d_1 = \frac{\ln(F_T/E) + 0.5 \sigma^2 T}{\sigma \sqrt{T}}$$

$$d_2 = d_1 - \sigma \sqrt{T}$$

### Put-Call Parity
$$C_e - P_e = (F_T - E) e^{-i_\$ T}$$

---

## Key Takeaways

1. **Black-Scholes-Merton** provides exact European option prices under certain assumptions
2. **Five inputs** required: forward price, strike, interest rate, time, volatility
3. **N(d)** is the cumulative standard normal distribution
4. **Volatility** is the key "unknown" parameter and affects both call and put prices positively
5. **Put-call parity** relates call and put prices
6. **Volatility smile/skew** means ATM volatility differs from OTM/ITM volatility
7. The model is **widely used in practice** by international banks for OTC options trading
