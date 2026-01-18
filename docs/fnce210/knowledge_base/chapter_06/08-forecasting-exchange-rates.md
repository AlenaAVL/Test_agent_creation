# Forecasting Exchange Rates

## The Importance of Exchange Rate Forecasting

Since the advent of the flexible exchange rate system in 1973, exchange rates have become increasingly more **volatile and erratic**. At the same time, the scope of business activities has become highly international.

### Who Needs Exchange Rate Forecasts?

| User | Purpose |
|------|---------|
| **Currency traders** | Speculating, hedging, and arbitrage |
| **Multinational corporations** | Sourcing, production, financing, marketing strategies |
| **Investors** | International portfolio allocation |
| **Risk managers** | Hedging decisions |
| **Central banks** | Policy decisions |

### The Challenge

The quality of corporate decisions **critically depends** on the accuracy of exchange rate forecasts. However, as we will see, accurate forecasting is extremely difficult.

---

## Three Approaches to Exchange Rate Forecasting

| Approach | Basis | Method |
|----------|-------|--------|
| **Efficient Market** | Market prices | Use current spot or forward rate |
| **Fundamental** | Economic theory | Use structural models with economic variables |
| **Technical** | Historical patterns | Identify and project past patterns |

---

## 1. Efficient Market Approach

### The Efficient Market Hypothesis (EMH)

**Definition:** Financial markets are said to be **efficient** if current asset prices fully reflect all available and relevant information.

The EMH is largely attributable to **Professor Eugene Fama** of the University of Chicago, who won the Nobel Prize in Economics in 2013.

### Implications for Forecasting

If foreign exchange markets are efficient:
1. Current exchange rate already reflects all relevant information
   - Money supplies
   - Inflation rates
   - Trade balances
   - Output growth
2. Exchange rate will change only when market receives **new information**
3. Since news is by definition **unpredictable**, exchange rate changes are **random**

### Random Walk Hypothesis

If exchange rate follows a random walk, incremental changes are **independent of past history**.

**Implication:** The future exchange rate is expected to be the same as the current exchange rate:

$$\boxed{S_t = E(S_{t+1})}$$

> **Today's exchange rate is the best predictor of tomorrow's exchange rate.**

### Forward Rate as Predictor

The parity relationships suggest that the forward rate represents the market's **consensus forecast**:

$$\boxed{F_t = E(S_{t+1}|I_t)}$$

Where:
- $F_t$ = Current forward rate
- $E(S_{t+1}|I_t)$ = Expected future spot rate given current information

### Random Walk vs. Forward Rate

| Predictor | Formula | When Different |
|-----------|---------|----------------|
| Random Walk (Spot) | $E(S_{t+1}) = S_t$ | Assumes no interest differential |
| Forward Rate | $E(S_{t+1}) = F_t$ | Incorporates interest differential |

If interest rates are different between countries, forward rate differs from spot rate.

### Empirical Evidence

**Agmon and Amihud (1981):**
- Compared forward rate vs. random walk model
- **Finding:** Forward rate failed to outperform random walk model
- Both models performed comparably

### Characteristics of Efficient Market Approach

| Feature | Description |
|---------|-------------|
| **Cost** | Free - spot and forward rates are public information |
| **Accessibility** | Available to everyone |
| **Performance** | Difficult to outperform without private information |

---

## 2. Fundamental Approach

### Overview

The fundamental approach uses various **structural models** of exchange rate determination. These models relate exchange rates to economic fundamentals.

### The Monetary Approach

One example is the **monetary approach** to exchange rate determination (see Appendix 6A for detailed derivation).

### Structural Model Form (Equation 6.19)

$$\boxed{s = \alpha + \beta_1(m - m^*) + \beta_2(v - v^*) + \beta_3(y^* - y) + u}$$

Where:
- $s$ = Natural logarithm of spot exchange rate
- $m - m^*$ = Natural log of domestic/foreign money supply
- $v - v^*$ = Natural log of domestic/foreign velocity of money
- $y^* - y$ = Natural log of foreign/domestic output
- $u$ = Random error term with mean zero
- $\alpha, \beta_1, \beta_2, \beta_3$ = Model parameters

**Data source:** www.oecd.org provides macroeconomic data useful for fundamental analysis.

### Three-Step Forecasting Process

```
Step 1: ESTIMATION
- Fit structural model using historical data
- Determine numerical values for parameters (α, β's)
- Use regression analysis

Step 2: PREDICTION OF INDEPENDENT VARIABLES
- Forecast future values of:
  * Relative money supplies (m - m*)
  * Relative velocities (v - v*)
  * Relative outputs (y* - y)

Step 3: GENERATE FORECAST
- Substitute predicted independent variables
- Into estimated structural model
- Obtain exchange rate forecast
```

### Example Application

To predict the exchange rate one year ahead:
1. Estimate what money supplies, velocities, outputs will be in one year
2. Substitute these estimates into the fitted model
3. Calculate the predicted exchange rate

### Difficulties with Fundamental Approach

| Problem | Description |
|---------|-------------|
| **Forecasting inputs** | Must forecast independent variables to forecast exchange rate |
| **Parameter instability** | α and β's may change over time due to policy or structural changes |
| **Model specification** | The model itself may be wrong |

### Empirical Evidence

**Meese and Rogoff (1983) - Landmark Study:**
- Compared fundamental models (monetary approach) vs. random walk
- Used **realized (true) values** for independent variables
- **Finding:** Fundamental models did **worse** than random walk
- Forward rate also didn't beat random walk

**Rossi (2013) - Survey Study:**
- Reviewed large number of studies with various predictors
- **Findings:**
  - Traditional predictors (output, money) generally **lack forecasting ability**
  - Some predictors (net foreign assets) did better
  - Model specification and data transformation matter
  - Success depends on predictor, horizon, sample period, model, and evaluation method

---

## 3. Technical Approach

### Overview

The technical approach (also called **chartism**):
1. Analyzes **past behavior** of exchange rates
2. Identifies **patterns**
3. Projects patterns into the future

### Key Premise

> **History repeats itself** (or at least rhymes with itself)

### Contrast with Other Approaches

| Aspect | Technical | Efficient Market | Fundamental |
|--------|-----------|------------------|-------------|
| Uses past prices | Yes | No (irrelevant) | No |
| Uses economic variables | No | No | Yes |
| Theoretical basis | Pattern recognition | Market efficiency | Economic theory |

### Additional Data Used

Technical analysts sometimes consider:
- Trading volume
- Outstanding interest
- Bid-ask spreads

**Resource:** www.fxstreet.com provides technical analysis and currency charts.

---

## Technical Analysis Tools

### 1. Moving Average Crossover Rule

**Exhibit 6.10: Moving Average Crossover Rule**

```
Exchange Rate ($/£)
       ↑
       │              Death
       │              Cross
       │               D
       │           ╱╲  │  LMA (200-day)
       │         ╱    ╲│╱
       │       ╱       ╲
       │     ╱    G     ╲   SMA (50-day)
       │   ╱   Golden    ╲
       │ ╱     Cross      ╲
       │╱                  ╲
       ├──────────────────────→ Time
              tG         tD
```

**Key Concepts:**

| Term | Definition |
|------|------------|
| **SMA** | Short-term Moving Average (e.g., 50-day) |
| **LMA** | Long-term Moving Average (e.g., 200-day) |
| **Golden Cross** | SMA crosses **above** LMA → Buy signal |
| **Death Cross** | SMA crosses **below** LMA → Sell signal |

**Logic:**
- SMA weights recent changes more heavily
- When SMA > LMA: Recent trend is upward
- When SMA < LMA: Recent trend is downward

**Trading Rules:**

| Crossover | Signal | Action |
|-----------|--------|--------|
| SMA crosses above LMA (Point G) | **Golden Cross** | Buy (currency expected to appreciate) |
| SMA crosses below LMA (Point D) | **Death Cross** | Sell (currency expected to depreciate) |

### 2. Head-and-Shoulders Pattern

**Exhibit 6.11: Head-and-Shoulders Pattern**

```
Exchange Rate ($/£)
       ↑
       │
       │           Head
       │            ╱╲
       │    Left   ╱  ╲   Right
       │  Shoulder╱    ╲ Shoulder
       │      ╱╲ ╱      ╲ ╱╲
       │     ╱  ╲        ╲  ╲
       │    ╱    ╲        ╲   ╲
       │───────────────────────── Neckline (Support)
       │                          ↘
       │                           Break out
       │                            ↘
       ├──────────────────────────────→ Time
```

**Components:**
- **Left Shoulder:** First peak, followed by decline to neckline
- **Head:** Higher peak, followed by decline to neckline
- **Right Shoulder:** Lower peak than head, followed by decline
- **Neckline (Support):** Horizontal support level

**Interpretation:**
- Pattern signals **reversal** in an upward trending market
- Indicates currency is **topping out**
- **Breakout** below neckline confirms major reversal
- Predicts significant depreciation

---

## Academic View on Technical Analysis

### Traditional Academic Skepticism

Academic studies tend to **discredit** technical analysis:
- If markets are efficient, past prices shouldn't predict future prices
- Patterns may be random coincidences
- Transaction costs may eliminate profits

### But Practitioners Use It

Many traders depend on technical analysis:
- If others use it, it may be **rational** to use it too
- Predictions can become **self-fulfilling** in short run
- Enough traders acting on signals can move prices

### Dick and Menkhoff (2013)

**Study:** Examined forecasts from ~400 German professional forecasters

**Findings:**

| Aspect | Chartists | Fundamentalists |
|--------|-----------|-----------------|
| Trend following | More often | Less often |
| Forecast direction changes | More frequent | Less frequent |
| Short-term performance | **Relatively better** | - |
| Long-term performance | - | **At least as good** |
| Overall accuracy | Equally good | Equally good |

**Implication:** Chartists survive in the market because they're equally good forecasters as fundamentalists.

---

## Performance of Professional Forecasters

### The Key Question

> **Can professional forecasters outperform the market?**

Many firms pay for forecasting services. The alternative is using free market-determined prices (forward rate).

### Eun and Sabherwal (2002) Study

**Data:**
- Forecasts from 10 major commercial banks
- Published in *Risk* magazine (April 1989 - February 1993)
- Currencies: GBP, DEM, CHF, JPY vs. USD
- Horizons: 3, 6, 9, and 12 months ahead

**Methodology:**

Used spot rate as benchmark (random walk model):

$$R = \frac{MSE(B)}{MSE(S)}$$

Where:
- $MSE(B)$ = Mean squared forecast error of bank
- $MSE(S)$ = Mean squared forecast error of spot rate

**Interpretation:**
- R < 1: Bank outperforms random walk
- R > 1: Bank underperforms random walk
- R = 1: Same performance

### Exhibit 6.12: Forecasting Results (R Ratios)

| Currency | Horizon | Best Bank | R Value | Worst Bank | R Value |
|----------|---------|-----------|---------|------------|---------|
| British Pound | 12 mo | Barclays | 0.60 | ANZ | 1.06 |
| | | Commerzbank | 0.72 | | |
| | | Ind. Bank Japan | 0.68 | | |
| German Mark | 12 mo | Commerzbank | 0.62 | ANZ | 0.80 |
| Swiss Franc | 12 mo | Commerzbank | 0.74 | ANZ | 0.67 |
| Japanese Yen | Any | None beat random walk | All > 1.0 | |

**Key Findings:**

1. **Overall:** Majority of R ratios exceed 1
   - Banks as a whole **could not outperform** random walk

2. **Exceptions:** Some banks outperformed at longer horizons
   - Barclays, Commerzbank, Ind. Bank Japan for GBP (12 months)
   - Commerzbank for DEM and CHF (12 months)

3. **Japanese Yen:** No bank (including Japanese banks) beat random walk at any horizon

4. **Forward Rate:** R ratio approximately 1 (comparable to spot rate)

### More Recent Evidence

**Beckmann and Czudaj (2017):**
- Monthly survey data, 1986-2015
- Four major currencies vs. USD
- 3, 6, and 12-month horizons
- **Finding:** Professionals have hard time predicting exchange rates
- Economic policy uncertainty affects forecast errors

**Dick, MacDonald, and Menkhoff (2015):**
- 1,050 German financial professionals, 1991-2009
- **Finding:** Good USD/EUR forecasters were also good at forecasting fundamentals (interest rates)

**Ince and Molodtsova (2017):**
- Survey data from various forecaster types
- **Findings:**
  - Stronger performance for **developed country** currencies
  - **Long-term forecasts** more accurate than short-term

---

## Summary: Forecasting Approaches

| Approach | Basis | Empirical Performance |
|----------|-------|-----------------------|
| **Efficient Market** | Current spot or forward rate | Benchmark - hard to beat |
| **Fundamental** | Economic models | Generally doesn't beat random walk |
| **Technical** | Past patterns | Comparable to fundamentals |

### The Sobering Conclusion

> Neither the fundamental nor the technical approach consistently outperforms the efficient market approach.

### Why Forecasting is So Difficult

1. **Market efficiency:** Current prices already reflect known information
2. **News is unpredictable:** Exchange rates respond to unexpected events
3. **Self-fulfilling expectations:** Forecasts can become self-fulfilling
4. **Model instability:** Relationships change over time
5. **Multiple factors:** Many variables affect exchange rates

---

## Practical Implications

### For Corporations

| Situation | Approach |
|-----------|----------|
| Need simple forecast | Use forward rate |
| Want fundamental understanding | Build economic models for scenario analysis |
| Short-term trading | Technical analysis may help |
| Long-term planning | Use PPP/fundamental approach |

### For Risk Management

Given forecasting difficulty:
- Don't rely on single point forecast
- Use scenario analysis
- Consider hedging to reduce exposure
- Forward rate provides market consensus

---

## Summary

1. **Three forecasting approaches:** Efficient market, fundamental, technical
2. **Efficient market approach** uses spot or forward rate; is free and widely available
3. **Fundamental approach** uses economic models but doesn't beat random walk
4. **Technical approach** identifies patterns; practitioners use it despite academic skepticism
5. **Professional forecasters** generally can't beat the market
6. **Key finding:** Forward rate/spot rate are hard to outperform
7. **Implication:** Markets are relatively efficient in incorporating information

---

## Key Takeaways

1. Exchange rate forecasting is **extremely difficult**
2. The **forward rate** can be viewed as market's consensus forecast
3. **Random walk** model is surprisingly hard to beat
4. **Economic models** have limited forecasting power
5. **Technical analysis** may work short-term due to self-fulfilling prophecies
6. **No approach consistently outperforms** market-based forecasts
7. For practical purposes, **forward rate** is a reasonable forecast

---

## Review Questions

1. Explain the efficient market hypothesis and its implications for exchange rate forecasting.
2. Why is the forward rate considered a predictor of the future spot rate?
3. Describe the three steps in generating forecasts using the fundamental approach.
4. Explain the moving average crossover rule and what "golden cross" and "death cross" mean.
5. What did the Meese and Rogoff (1983) study find about fundamental models?
6. Why do some practitioners use technical analysis despite academic skepticism?
7. Summarize the findings of the Eun and Sabherwal (2002) study on bank forecasters.

---

*Previous: [Fisher Effects](07-fisher-effects.md)*

*Next: [Problems and Applications](09-problems-and-applications.md)*
