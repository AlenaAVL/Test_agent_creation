# Optimal International Portfolio Selection

## Introduction

Rational investors consider **both risk and return** when selecting portfolios. They may be willing to accept additional risk only if sufficiently compensated by higher expected returns. This section examines:

1. Risk-return characteristics of major world stock markets
2. How to solve for the Optimal International Portfolio (OIP)
3. Quantifying gains from international diversification

## Risk-Return Characteristics of World Markets

### Exhibit 15.4: Summary Statistics (1980-2018, Monthly Returns in U.S. Dollars)

| Stock Market | Mean Return (%) | Standard Deviation (%) | World Beta | Sharpe Ratio | Rank |
|--------------|-----------------|----------------------|------------|--------------|------|
| Australia | 1.019 | 6.83 | 1.03 | 0.098 | 7 |
| Canada | 0.851 | 6.01 | 1.04 | 0.083 | 10 |
| France | 0.956 | 6.39 | 1.12 | 0.095 | 8 |
| Germany | 0.947 | 6.75 | 1.14 | 0.088 | 9 |
| Hong Kong | 1.260 | 8.24 | 1.04 | 0.110 | 5 |
| Italy | 0.917 | 7.64 | 1.10 | 0.074 | 11 |
| Japan | 0.743 | 6.25 | 0.96 | 0.063 | 12 |
| Netherlands | 1.095 | 5.79 | 1.07 | 0.129 | 3 |
| Sweden | 1.370 | 7.34 | 1.22 | 0.139 | 2 |
| Switzerland | 0.975 | 5.27 | 0.88 | 0.119 | 4 |
| United Kingdom | 0.913 | 5.49 | 1.00 | 0.102 | 6 |
| **United States** | **1.008** | **4.61** | **0.91** | **0.143** | **1** |

**Risk-free rate**: 0.3502% per month (average one-month U.S. Treasury bill rate)

### Key Observations

1. **Return Range**: 0.74% (Japan) to 1.37% (Sweden) per month
2. **Risk Range**: 4.61% (U.S.) to 8.24% (Hong Kong)
3. **Highest World Beta**: Sweden (1.22) - most sensitive to world market
4. **Lowest World Beta**: Switzerland (0.88) - least sensitive to world market
5. **Best Sharpe Ratio**: U.S. (0.143) due to low risk
6. **Worst Sharpe Ratio**: Japan (0.063) due to low return
7. **Hong Kong**: High return but ranks 5th due to high risk

## The Sharpe Performance Measure

### Definition (Equation 15.1)

$$SHP_i = \frac{\bar{R}_i - R_f}{\sigma_i}$$

Where:
- $\bar{R}_i$ = mean return of market/portfolio i
- $R_f$ = risk-free interest rate
- $\sigma_i$ = standard deviation of returns

### Interpretation

The Sharpe ratio measures **excess return per unit of risk**:
- Higher SHP = better risk-adjusted performance
- Allows comparison of markets/portfolios with different risk levels
- Also called the "reward-to-variability ratio"

### Example Calculation

For the U.S. market:
$$SHP_{US} = \frac{1.008 - 0.3502}{4.61} = \frac{0.6578}{4.61} = 0.143$$

For Japan:
$$SHP_{JP} = \frac{0.743 - 0.3502}{6.25} = \frac{0.3928}{6.25} = 0.063$$

## World Beta

### Definition

$$\beta_i = \frac{\sigma_{iW}}{\sigma_W^2}$$

Where:
- $\sigma_{iW}$ = covariance between returns of market i and the world market index
- $\sigma_W^2$ = variance of world market returns

### Interpretation

- **World beta > 1**: Market is more volatile than the world average
- **World beta < 1**: Market is less volatile than the world average
- **World beta = 1**: Market moves exactly with the world market

### Examples from Exhibit 15.4

| Market | World Beta | Interpretation |
|--------|------------|----------------|
| Sweden | 1.22 | Amplifies world market movements |
| Germany | 1.14 | Slightly more volatile than world |
| Switzerland | 0.88 | Less volatile; defensive market |
| U.S. | 0.91 | Slightly less volatile than world |

## Solving for the Optimal International Portfolio

### The Optimization Problem

The OIP is found by **maximizing the Sharpe ratio**:

$$\max SHP_p = \frac{E(R_p) - R_f}{\sigma_p}$$

Subject to: $\sum_i x_i = 1$ (weights sum to 1)

Where:
- $E(R_p) = \sum_i x_i \bar{R}_i$ (expected portfolio return)
- $\sigma_p = [\sum_i \sum_j x_i x_j \sigma_{ij}]^{1/2}$ (portfolio standard deviation)

### Two-Asset Case Solution (from Appendix 15B)

For a portfolio of two assets A and B:

$$x_A = \frac{(\bar{R}_A - R_f)\sigma_B^2 - (\bar{R}_B - R_f)\sigma_{AB}}{(\bar{R}_A - R_f)\sigma_B^2 + (\bar{R}_B - R_f)\sigma_A^2 - (\bar{R}_A - R_f + \bar{R}_B - R_f)\sigma_{AB}}$$

$$x_B = 1 - x_A$$

### Worked Example: U.S. and Netherlands Portfolio

**Given data** (1980-2018):
- $\bar{R}_{US} = 0.647\%$, $\sigma_{US}^2 = 21.07$
- $\bar{R}_{NL} = 0.635\%$, $\sigma_{NL}^2 = 35.64$
- $\sigma_{US,NL} = (4.59)(5.97)(0.73) = 20.00$
- $R_f = 0.023\%$

**Solution**:
$$x_{US} = \frac{(0.647-0.023)(35.64) - (0.635-0.023)(20.0)}{(0.647-0.023)(35.64) + (0.635-0.023)(21.07) - (0.647-0.023+0.635-0.023)(20.0)}$$

$$x_{US} = 0.9606 \text{ (96.06%)}$$
$$x_{NL} = 1 - 0.9606 = 0.0394 \text{ (3.94%)}$$

**Portfolio characteristics**:
- $\bar{R}_{OP} = (0.9606)(0.647) + (0.0394)(0.635) = 0.647\%$
- $\sigma_{OP} = [(0.9606)^2(21.07) + (0.0394)^2(35.64) + 2(0.9606)(0.0394)(20.0)]^{1/2} = 4.58\%$

## Exhibit 15.6: Optimal International Portfolio Composition

### Composition by Investor's Domicile (1980-2018)

| Stock Market | AU | CN | FR | GM | HK | IT | JP | NL | SD | SW | UK | US | LC |
|--------------|------|------|------|------|------|------|------|------|------|------|------|------|------|
| Australia | 0.1152 | - | - | - | - | - | - | - | - | - | - | - | 0.1718 |
| Canada | - | - | - | - | - | - | - | - | - | - | - | - | - |
| France | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Germany | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **Hong Kong** | 0.1604 | 0.1467 | 0.1362 | 0.1052 | 0.1472 | 0.1645 | 0.1856 | 0.1080 | 0.1250 | 0.1254 | 0.1443 | **0.1397** | 0.1402 |
| Italy | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Japan | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **Netherlands** | 0.0211 | 0.0532 | 0.0648 | 0.0852 | - | 0.0082 | 0.0451 | 0.0799 | 0.0871 | 0.0800 | 0.1248 | **0.0282** | - |
| **Sweden** | 0.3710 | 0.3114 | 0.4407 | 0.3942 | 0.1871 | 0.5285 | 0.4645 | 0.3975 | 0.3413 | 0.4012 | 0.4305 | **0.3004** | 0.5078 |
| **Switzerland** | 0.0042 | 0.0360 | 0.1566 | 0.1970 | 0.1503 | 0.0788 | 0.0229 | 0.1923 | 0.2253 | 0.2137 | 0.0292 | **0.0050** | - |
| United Kingdom | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **United States** | 0.3282 | 0.4526 | 0.2017 | 0.2183 | 0.5154 | 0.2200 | 0.2818 | 0.2223 | 0.2214 | 0.1797 | 0.2711 | **0.5267** | 0.1803 |
| **Total** | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

### Key Findings for U.S. Investors

The OIP for U.S. investors comprises:
1. **United States**: 52.67% (home market receives largest allocation)
2. **Sweden**: 30.04%
3. **Hong Kong**: 13.97%
4. **Netherlands**: 2.82%
5. **Switzerland**: 0.50%

**Markets NOT included**: Canada, France, Germany, Italy, Japan, U.K.

### Universal Holdings (in ALL national OIPs)

Four markets appear in every national investor's OIP:
- **Hong Kong**
- **Sweden**
- **Switzerland**
- **United States**

### Local Currency (LC) Portfolio

The LC column shows the OIP without exchange rate effects:
- Sweden: 50.78%
- United States: 18.03%
- Australia: 17.18%
- Hong Kong: 14.02%

**Key insight**: Australia is included in LC portfolio but not in foreign investors' OIPs due to weak Australian dollar. Switzerland is excluded from LC portfolio but included in all OIPs due to strong Swiss franc.

## Exhibit 15.7: Graphical Selection of OIP

The graph illustrates:
- **Efficient frontier**: The curve of optimal risk-return combinations
- **Risk-free rate (Rf)**: Starting point on y-axis
- **OIP (Optimal International Portfolio)**: Tangency point of capital allocation line and efficient frontier
- **MVP (Minimum Variance Portfolio)**: Leftmost point on efficient frontier
- Individual country points plotted by their mean return and standard deviation

## Measuring Gains from International Diversification

### Method 1: Increase in Sharpe Performance Measure (Equation 15.2)

$$\Delta SHP = SHP(OIP) - SHP(DP)$$

Where DP = Domestic Portfolio

This measures the **extra return per unit of risk** from international investment.

### Method 2: Extra Return at Domestic-Equivalent Risk (Equation 15.3)

$$\Delta R = (\Delta SHP)(\sigma_{DP})$$

This measures the **extra return** investors can capture while maintaining the same risk as their domestic portfolio.

## Exhibit 15.8: Gains from International Diversification

| Investor's Domicile | Domestic Portfolio ||| OIP ||| Gains |||
|---------------------|---------|--------|--------|---------|--------|--------|----------|----------|----------|
| | Mean(%) | SD(%) | SHP | Mean(%) | SD(%) | SHP | ΔSHP | ΔR(%)mo | ΔR(%)yr |
| Australia | 1.02 | 6.83 | 0.098 | 1.26 | 5.08 | 0.146 | 0.048 (49.5%) | 0.33 | 3.97 |
| Canada | 0.85 | 6.01 | 0.083 | 1.17 | 4.79 | 0.150 | 0.067 (80.2%) | 0.40 | 4.83 |
| France | 0.96 | 6.39 | 0.095 | 1.30 | 5.81 | 0.145 | 0.050 (52.6%) | 0.32 | 3.83 |
| **Germany** | 0.95 | 6.75 | 0.088 | 1.20 | 5.63 | 0.155 | **0.067 (75.6%)** | **0.45** | **5.43** |
| Hong Kong | 1.26 | 8.24 | 0.110 | 1.21 | 4.96 | 0.183 | 0.072 (65.6%) | 0.60 | 7.16 |
| Italy | 0.92 | 7.64 | 0.074 | 1.42 | 6.07 | 0.135 | 0.060 (81.4%) | 0.46 | 5.54 |
| **Japan** | 0.74 | 6.25 | 0.063 | 1.11 | 6.57 | 0.139 | **0.076 (120.4%)** | **0.47** | **5.68** |
| Netherlands | 1.09 | 5.79 | 0.129 | 1.21 | 5.65 | 0.154 | 0.025 (19.8%) | 0.15 | 1.77 |
| Sweden | 1.37 | 7.34 | 0.139 | 1.31 | 5.06 | 0.172 | 0.034 (24.2%) | 0.25 | 2.96 |
| Switzerland | 0.98 | 5.27 | 0.119 | 1.11 | 5.99 | 0.149 | 0.031 (25.7%) | 0.16 | 1.93 |
| United Kingdom | 0.91 | 5.49 | 0.102 | 1.34 | 5.75 | 0.143 | 0.041 (39.6%) | 0.22 | 2.67 |
| **United States** | **1.01** | **4.61** | **0.143** | **1.15** | **5.21** | **0.154** | **0.012 (8.2%)** | **0.05** | **0.61** |

### Analysis of Results

**Largest Gainers from International Diversification**:
1. **Japan**: 120.4% increase in Sharpe ratio; 5.68% extra annual return
2. **Italy**: 81.4% increase in Sharpe ratio
3. **Canada**: 80.2% increase in Sharpe ratio
4. **Germany**: 75.6% increase in Sharpe ratio; 5.43% extra annual return

**Smallest Gainers**:
1. **United States**: Only 8.2% increase in Sharpe ratio; 0.61% extra annual return
2. **Netherlands**: 19.8% increase in Sharpe ratio

**Why U.S. Investors Gain Less**:
- U.S. market already has the highest Sharpe ratio
- U.S. market is large and well-diversified domestically
- Many U.S. multinationals provide indirect international exposure

**Why Japanese Investors Gain Most**:
- Japan has the lowest Sharpe ratio among developed markets
- Strong yen performance enhances foreign returns
- Japanese market shows low correlation with high-performing markets

## The Minimum Variance Portfolio (MVP)

The MVP is the portfolio with the **lowest possible risk** among all risky portfolios.

### U.S. Investors' MVP Composition (1980-2018)

| Market | Weight |
|--------|--------|
| Japan | 20.36% |
| Switzerland | 21.66% |
| United Kingdom | 1.16% |
| United States | 56.82% |

**Total**: 100%

The MVP includes defensive markets (Switzerland, Japan) with low world betas.

## Practical Applications

### For Portfolio Construction

1. **Start with home market** as largest allocation (reduces transaction costs)
2. **Add markets with low correlations** to home market
3. **Avoid markets already highly correlated** with existing holdings
4. **Consider currency effects** - strong currency markets may warrant inclusion
5. **Rebalance periodically** as market conditions change

### For Performance Evaluation

1. Compare portfolio Sharpe ratio to benchmark
2. Calculate gains using both ΔSHP and ΔR methods
3. Consider transaction costs and taxes in net gain calculations
4. Account for currency hedging costs if applicable

## Key Takeaways

1. **Sharpe ratio** is the key metric for portfolio optimization
2. **OIP varies by investor domicile** due to currency effects
3. **Four markets** (Hong Kong, Sweden, Switzerland, U.S.) appear in all OIPs
4. **Japanese investors gain most** from international diversification (120% SHP increase)
5. **U.S. investors gain least** but still benefit (8.2% SHP increase)
6. **Currency performance** significantly affects optimal allocations
7. **Some major markets** (Canada, France, Germany, U.K.) may not appear in OIP

---

## Cross-References

- **Chapter 6**: Interest rate parity affects expected currency returns
- **Previous Section**: [01-international-correlation-structure.md](01-international-correlation-structure.md)
- **Next Section**: [03-exchange-rate-effects.md](03-exchange-rate-effects.md)
- **Appendix 15B**: Detailed optimization mathematics
