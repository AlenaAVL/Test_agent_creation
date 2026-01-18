# Effects of Changes in the Exchange Rate

## Introduction

The success of foreign investment depends on **two factors**:
1. The performance of the foreign security market
2. The change in the exchange rate between the investor's home currency and the foreign currency

For a U.S. investor, the realized dollar return depends on both the local currency return AND the exchange rate movement.

## The Dollar Return Formula

### Basic Return Equation (Equation 15.4)

$$R_{i\$} = (1 + R_i)(1 + e_i) - 1$$

Expanding:
$$R_{i\$} = R_i + e_i + R_i e_i$$

Where:
- $R_{i\$}$ = dollar rate of return from investing in foreign market i
- $R_i$ = local currency rate of return in foreign market i
- $e_i$ = rate of change in exchange rate (local currency per dollar)
- $R_i e_i$ = cross-product term (interaction effect)

### Sign Convention for Exchange Rate Changes

- **$e_i > 0$**: Foreign currency **appreciates** against the dollar (positive for U.S. investor)
- **$e_i < 0$**: Foreign currency **depreciates** against the dollar (negative for U.S. investor)

### Worked Example: British Petroleum Investment

**Scenario**:
- U.S. investor bought and sold shares of British Petroleum (BP)
- Share price increased 15% in British pounds: $R = 0.15$
- British pound depreciated 5% against dollar: $e = -0.05$

**Calculation**:
$$R_{i\$} = (1 + 0.15)(1 - 0.05) - 1$$
$$R_{i\$} = (1.15)(0.95) - 1$$
$$R_{i\$} = 1.0925 - 1 = 0.0925$$

**Dollar return = 9.25%** (not 10%, due to interaction effect)

**Breakdown**:
- Local return: +15%
- Currency effect: -5%
- Cross-product: (0.15)(-0.05) = -0.75%
- **Total: 15% - 5% - 0.75% = 9.25%**

## Variance of Dollar Returns

### Complete Variance Formula (Equation 15.5)

$$Var(R_{i\$}) = Var(R_i) + Var(e_i) + 2Cov(R_i, e_i) + \Delta Var$$

Where:
- $Var(R_i)$ = variance of local market returns
- $Var(e_i)$ = variance of exchange rate changes
- $Cov(R_i, e_i)$ = covariance between local returns and exchange rate
- $\Delta Var$ = contribution of cross-product term $R_i e_i$

### Three Channels of Exchange Rate Risk

Exchange rate fluctuations contribute to foreign investment risk through:

1. **Own Volatility**: $Var(e_i)$
   - Higher currency volatility = higher risk

2. **Covariance with Local Returns**: $Cov(R_i, e_i)$
   - Can be positive (compounding risk) or negative (natural hedge)

3. **Cross-Product Term**: $\Delta Var$
   - Usually small; often ignored in analysis

## Exhibit 15.9: Decomposition of Variance (1990-2018)

### Bond Markets

| Country | Total Var($R_{i\$}$) | Var($R_i$) | Var($e_i$) | 2Cov($R_i$,$e_i$) | ΔVar |
|---------|---------------------|------------|------------|-------------------|------|
| Australia | 12.25 | 4.48 (36.60%) | 10.42 (85.10%) | -2.84 (-23.15%) | 0.18 (1.44%) |
| Canada | 7.78 | 3.63 (46.63%) | 4.95 (63.64%) | -0.84 (-10.78%) | 0.04 (0.51%) |
| Germany | 11.16 | 2.71 (24.30%) | 8.71 (78.02%) | -0.39 (-3.52%) | 0.13 (1.20%) |
| Japan | 12.17 | 1.88 (15.44%) | 9.46 (77.73%) | 0.71 (5.83%) | 0.12 (1.00%) |
| Switzerland | 11.95 | 1.97 (16.52%) | 10.44 (87.39%) | -0.59 (-4.90%) | 0.12 (0.98%) |
| U.K. | 9.37 | 3.82 (40.81%) | 7.46 (79.63%) | -2.03 (-21.69%) | 0.12 (1.25%) |
| U.S. | 4.45 | 4.45 (100.00%) | 0 | 0 | 0 |

### Stock Markets

| Country | Total Var($R_{i\$}$) | Var($R_i$) | Var($e_i$) | 2Cov($R_i$,$e_i$) | ΔVar |
|---------|---------------------|------------|------------|-------------------|------|
| Australia | 36.66 | 17.25 (47.06%) | 10.42 (28.44%) | 8.21 (22.39%) | 0.77 (2.11%) |
| Canada | 35.06 | 21.04 (60.02%) | 4.95 (14.13%) | 8.71 (24.84%) | 0.35 (1.01%) |
| Germany | 45.31 | 39.10 (86.31%) | 8.71 (19.22%) | -1.56 (-3.45%) | -0.94 (-2.08%) |
| Japan | 37.29 | 35.56 (95.36%) | 9.46 (25.36%) | -9.34 (-25.04%) | 1.61 (4.31%) |
| Switzerland | 25.86 | 23.52 (90.95%) | 10.44 (40.40%) | -7.45 (-28.80%) | -0.66 (-2.55%) |
| U.K. | 25.28 | 18.81 (74.38%) | 7.46 (29.51%) | -0.94 (-3.73%) | -0.04 (-0.17%) |
| U.S. | 20.96 | 20.96 (100.00%) | 0 | 0 | 0 |

## Key Findings from Variance Decomposition

### Bond Markets: Exchange Risk Dominates

1. **Exchange rate volatility exceeds bond market volatility** in all cases
2. **Swiss bonds**: Local variance = only 16.52% of dollar variance
   - Investing in Swiss bonds largely = investing in Swiss franc
3. **German bonds**: Local variance jumps from 2.71 to 11.16 when converted to dollars
4. **Covariance mostly negative**: Provides some natural hedge

**Implication**: Hedging exchange risk is **essential** for international bond portfolios.

### Stock Markets: Local Returns More Important

1. **Local market variance** accounts for majority of dollar variance
2. **Germany**: Local variance = 86.31% of dollar variance
3. **Japan**: Local variance = 95.36% of dollar variance
4. **Exchange rate contribution** ranges from 14% (Canada) to 40% (Switzerland)

### Covariance Patterns

**Positive Covariance (Currency adds risk)**:
- Australia stocks: +22.39%
- Canada stocks: +24.84%

**Negative Covariance (Currency reduces risk)**:
- Japan stocks: -25.04%
- Switzerland stocks: -28.80%
- Germany stocks: -3.45%

**Interpretation**:
- When local stock market rises, currency may strengthen (positive covariance) or weaken (negative covariance)
- Negative covariance provides a **natural hedge**
- Swiss and Japanese stocks: Currency acts as partial hedge against local market declines

### The Swiss Example in Detail

For Swiss stocks:
- Local market variance: 23.52
- Dollar return variance: 25.86
- Difference is small because:
  - Currency variance (10.44) is largely offset by
  - Negative covariance (-7.45)

**Result**: U.S. and Swiss investors face **similar risk** when investing in Swiss stocks.

## Comparing Stocks vs. Bonds

| Characteristic | Bonds | Stocks |
|---------------|-------|--------|
| Exchange rate volatility vs. market volatility | Higher | Lower |
| Importance of hedging | Critical | Beneficial but less critical |
| Local return contribution to dollar variance | 15-47% | 47-95% |
| Currency contribution to risk | Dominant | Significant but secondary |

## Implications for International Investors

### For Bond Investors

1. **Always consider hedging** currency exposure
2. **Exchange risk** can easily dominate bond return risk
3. **Currency forward contracts** can substantially improve efficiency
4. Research by Eun and Resnick (1994) shows hedged international bond portfolios can **dominate** stock portfolios

### For Stock Investors

1. **Exchange risk matters** but is secondary to market risk
2. **Natural hedges** may exist (negative covariance)
3. **Selective hedging** may be optimal rather than full hedging
4. **Long-term investors** may accept unhedged currency exposure

### Currency as an Asset Class

The currency component of foreign investment can be viewed as a **separate asset class**:
- Has its own risk-return characteristics
- Can diversify or concentrate overall portfolio risk
- Can be separated via hedging if desired

## When Exchange Rate Changes Reduce Risk

Exchange rate changes may actually **reduce** foreign investment risk when:

1. **Negative Covariance**: $Cov(R_i, e_i) < 0$
   - Currency strengthens when local market falls (automatic hedge)
   - Example: Swiss franc and Japanese yen often strengthen in global crises

2. **Covariance Offset**: $|2Cov(R_i, e_i)| > Var(e_i)$
   - Hedging benefit exceeds currency variance penalty

**Example**: Swiss stock investment
- Currency variance adds risk: +10.44
- Negative covariance reduces risk: -7.45 (x2)
- Net effect: 10.44 - 14.90 = small reduction

## Hedging with Forward Contracts

### Basic Hedging Strategy

Sell expected foreign currency proceeds forward at the forward rate $F_i$.

### Hedged Return Formula (from Appendix 15A)

$$R_{i\$H} = R_i + f_i + R_i e_i + \bar{R}_i(f_i - e_i)$$

Where $f_i = (F_i - S_i)/S_i$ = forward premium/discount

### Expected Hedged Return

$$\bar{R}_{i\$H} \approx \bar{R}_i + f_i$$

### Key Result

If forward rate is an unbiased predictor of future spot rate ($f_i = \bar{e}_i$):
- Expected return is approximately the same whether hedged or unhedged
- But **variance is lower** when hedged

### Variance with Hedging

With effective hedge:
- $Var(e_i) \approx 0$
- $Cov(R_i, e_i) \approx 0$
- $\Delta Var \approx 0$

Therefore:
$$Var(R_{i\$H}) \approx Var(R_i)$$

**Result**: Hedging removes exchange rate contribution to risk without significantly affecting expected return.

## Practical Example: Computing Currency Effect

**Scenario**: U.S. investor in Japanese stocks

**Given** (from Exhibit 15.9):
- Local variance: 35.56
- Exchange variance: 9.46
- 2Cov: -9.34
- ΔVar: 1.61
- Dollar variance: 37.29

**Without exchange rate** (if perfectly hedged):
- Risk: $\sqrt{35.56} = 5.96\%$ standard deviation

**With exchange rate** (unhedged):
- Risk: $\sqrt{37.29} = 6.11\%$ standard deviation

**Currency adds only** 0.15% to standard deviation due to negative covariance.

**Compare to Switzerland**:
- Local SD: 4.85%
- Dollar SD: 5.09%
- Currency adds 0.24% to SD

## Key Takeaways

1. **Dollar returns** depend on both local returns AND exchange rates
2. **Variance formula** includes four components: local variance, FX variance, covariance, cross-product
3. **Bond markets**: Exchange risk dominates; hedging essential
4. **Stock markets**: Local returns dominate; hedging beneficial but less critical
5. **Negative covariance** can provide natural hedge (Japan, Switzerland)
6. **Positive covariance** compounds risk (Australia, Canada)
7. **Hedging** reduces variance without significantly affecting expected returns
8. **Currency** can be viewed as separate asset class in portfolio decisions

---

## Cross-References

- **Chapter 6**: Forward exchange rates and interest rate parity
- **Chapter 8**: Transaction exposure management and hedging techniques
- **Chapter 14**: Currency swaps as hedging instruments
- **Previous Section**: [02-optimal-international-portfolio.md](02-optimal-international-portfolio.md)
- **Next Section**: [04-international-bond-investment.md](04-international-bond-investment.md)
- **Appendix 15A**: Detailed hedging mathematics
