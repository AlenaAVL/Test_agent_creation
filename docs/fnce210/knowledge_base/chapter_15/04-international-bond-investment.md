# International Bond Investment

## Overview

The world bond market is **comparable in capitalization value** to the world stock market, yet it has received less attention in international investment literature. This is partly due to the perception that **exchange risk makes it difficult to realize significant gains** from international bond diversification.

This section explores whether this perception is warranted.

## Bond Market Correlation Structure

### Exhibit 15.10: Summary Statistics (1990-2018, Monthly Returns in U.S. Dollars)

**Correlation Coefficients Between Bond Markets**:

| Bond Market | AU | CN | GM | JP | SW | UK | US |
|-------------|------|------|------|------|------|------|------|
| Australia (AU) | 1.00 | | | | | | |
| Canada (CN) | **0.67** | 1.00 | | | | | |
| Germany (GM) | 0.46 | 0.46 | 1.00 | | | | |
| Japan (JP) | 0.27 | 0.21 | 0.47 | 1.00 | | | |
| Switzerland (SW) | 0.36 | 0.36 | **0.82** | 0.49 | 1.00 | | |
| United Kingdom (UK) | 0.42 | 0.52 | **0.71** | 0.32 | 0.60 | 1.00 | |
| United States (US) | 0.35 | 0.46 | 0.50 | **0.41** | 0.39 | 0.44 | 1.00 |

### Key Correlation Patterns

**High Correlations (same currency bloc or geographic proximity)**:
- Germany-Switzerland: 0.82 (both Euro-influenced currencies)
- Germany-U.K.: 0.71 (European markets)
- Australia-Canada: 0.67 (both "commodity currencies")

**Low Correlations (diversification opportunities)**:
- Japan-Australia: 0.27
- Japan-Canada: 0.21
- Japan-U.S.: 0.41

**Why European Correlations are High**:
- European currencies tend to **float together** against the U.S. dollar
- Similar monetary policy influences (especially within eurozone)
- Geographic and economic integration

**Why Japan Has Low Correlations**:
- Yen often moves independently of other currencies
- Different interest rate environment (historically low rates)
- Unique monetary policy stance

## Risk-Return Characteristics of Bond Markets

### Exhibit 15.10: Summary Statistics

| Bond Market | Mean Return (%) | Std Dev (%) | Sharpe Ratio | Rank |
|-------------|-----------------|-------------|--------------|------|
| Australia | 0.75 | 3.50 | **0.150** | 1 |
| Canada | 0.58 | 2.79 | 0.126 | 2 |
| Germany | 0.58 | 3.35 | 0.106 | 4 |
| Japan | 0.49 | 3.49 | 0.075 | 7 |
| Switzerland | 0.61 | 3.46 | 0.111 | 3 |
| United Kingdom | 0.60 | 3.07 | 0.122 | 3 |
| United States | 0.49 | 2.11 | 0.124 | 2 |

**Risk-free rate**: 0.2252% per month (average during sample period)

### Observations

1. **Highest Mean Return**: Australia (0.75%)
2. **Lowest Mean Return**: Japan and U.S. (0.49%)
3. **Highest Risk**: Australia (3.50%)
4. **Lowest Risk**: U.S. (2.11%)
5. **Best Sharpe Ratio**: Australia (0.150)
6. **Worst Sharpe Ratio**: Japan (0.075)

## Optimal International Bond Portfolio

### Exhibit 15.10: Optimal Portfolio Weights

| Bond Market | Weight in OIP |
|-------------|---------------|
| Australia | **+40.42%** |
| Canada | -0.52% |
| Germany | **-32.11%** |
| Japan | -0.55% |
| Switzerland | **+28.20%** |
| United Kingdom | **+23.61%** |
| United States | **+40.95%** |

**Note**: Short sales are allowed in this optimization.

### Interpretation of Weights

**Positive Weights (Long Positions)**:
- U.S.: 40.95% - Largest allocation; low risk, decent return
- Australia: 40.42% - Highest Sharpe ratio
- Switzerland: 28.20% - Strong currency performance
- U.K.: 23.61% - Diversification benefits

**Negative Weights (Short Positions)**:
- Germany: -32.11% - Borrow in euros
- Japan: -0.55% - Borrow in yen
- Canada: -0.52% - Borrow in Canadian dollars

**Strategy**: Borrow in low-return currencies (Germany, Japan) and invest in high-return markets (Australia, U.S.).

### Optimal Portfolio Performance

| Metric | OIP | U.S. Bond Only |
|--------|-----|----------------|
| Mean Return (%) | **0.62** | 0.49 |
| Standard Deviation (%) | **2.31** | 2.11 |
| Sharpe Ratio | **0.173** | 0.124 |

**Gain**: Sharpe ratio increases from 0.124 to 0.173 (+39.5%)

## The Preponderance of Exchange Risk in Bond Investment

As documented in Exhibit 15.9, exchange risk is the **dominant source of risk** in foreign bond investment:

### Variance Breakdown for Bond Markets

| Country | Local Variance Share | Exchange Variance Share |
|---------|---------------------|------------------------|
| Germany | 24.30% | 78.02% |
| Switzerland | 16.52% | 87.39% |
| Japan | 15.44% | 77.73% |
| Australia | 36.60% | 85.10% |
| U.K. | 40.81% | 79.63% |
| Canada | 46.63% | 63.64% |

**Key Insight**: Exchange rate volatility is **much greater** than local bond market volatility for all foreign bonds.

### Implication

> **Investing in Swiss bonds largely amounts to investing in the Swiss currency.**

For Swiss bonds: Local bond variance accounts for only **16.52%** of dollar return variance.

## Enhancing Gains Through Hedging

### Research Findings

Eun and Resnick (1994) showed that:

1. **When exchange risk is hedged**, international bond portfolios tend to **dominate** international stock portfolios in risk-return efficiency
2. Hedging with currency forward contracts **substantially enhances** bond portfolio efficiency
3. The improvement is more dramatic for bonds than stocks due to the larger role of FX risk

### Why Hedging Matters More for Bonds

| Aspect | Bonds | Stocks |
|--------|-------|--------|
| Local return volatility | Low (1.88-4.48) | High (17.25-39.10) |
| FX volatility | High (4.95-10.44) | High (4.95-10.44) |
| FX as % of total risk | 64-87% | 14-40% |
| Benefit from hedging | **Very high** | Moderate |

## The Euro Effect

### Pre-Euro Era

Before the euro, bonds from different European countries had distinct characteristics:
- **Italian bonds**: High-risk, high-return (weak lira)
- **German bonds**: Low-risk, low-return (strong mark)

### Post-Euro Era

After euro introduction:
- Euro-zone bonds all **denominated in same currency**
- Risk-return characteristics **converged**
- **Nationality became less significant** for risk assessment
- Credit risk differences remain (e.g., German vs. Greek bonds)

### Implications for Diversification

1. **Within eurozone**: Diversification benefits reduced
2. **Non-euro bonds** (British, Swiss, Japanese): Play **enhanced role** in diversification
3. **Currency diversification** now requires going outside eurozone

## Practical Strategies for Bond Investors

### Strategy 1: Currency-Hedged Global Bond Portfolio

1. Invest in global bonds for yield and credit diversification
2. Hedge all currency exposure with forwards
3. Focus on **interest rate** and **credit** diversification
4. Eliminates FX risk; retains local bond market diversification

### Strategy 2: Active Currency Management

1. Separate bond selection from currency decisions
2. Take currency positions based on macro views
3. Treat currency as **separate alpha source**
4. Requires currency forecasting capability

### Strategy 3: Selective Hedging

1. Hedge currencies expected to depreciate
2. Leave exposure to currencies expected to appreciate
3. Balance risk reduction with currency return opportunity
4. Requires active management

### Strategy 4: Duration-Currency Optimization

1. Consider both duration and currency exposure
2. Match liability currency if applicable
3. Diversify across yield curves
4. Integrate interest rate and FX risk management

## Key Bond Market Segments

### Government Bonds
- Lowest credit risk (developed markets)
- Most liquid
- Pure interest rate exposure
- Best for rate diversification

### Corporate Bonds
- Credit risk premium
- Less liquid
- Industry/sector exposure
- Additional diversification dimension

### Emerging Market Bonds
- Higher yields
- Currency risk often greater
- Credit risk considerations
- Lower correlations with developed markets

## Comparison: International Stocks vs. Bonds

| Dimension | Stocks | Bonds |
|-----------|--------|-------|
| Primary risk driver | Local market | Exchange rate |
| Return volatility | High | Low |
| Correlation structure | Moderate | Varies by currency bloc |
| Hedging benefit | Moderate | High |
| Natural hedge possibility | Sometimes | Rarely |
| Diversification benefit unhedged | Good | Limited |
| Diversification benefit hedged | Good | **Excellent** |

## Key Takeaways

1. **World bond market** rivals stock market in size but is less studied
2. **Exchange risk dominates** bond investment risk (60-87% of variance)
3. **European bonds** highly correlated due to currency links
4. **Japanese bonds** provide good diversification (low correlations)
5. **Optimal bond portfolio** involves short positions in some currencies
6. **Hedging is essential** for efficient international bond portfolios
7. **Euro reduced** within-Europe diversification benefits
8. **When hedged**, international bond portfolios can dominate stock portfolios

---

## Cross-References

- **Chapter 6**: Interest rate parity and forward rates for hedging
- **Chapter 14**: Interest rate swaps for bond portfolio management
- **Previous Section**: [03-exchange-rate-effects.md](03-exchange-rate-effects.md)
- **Next Section**: [05-diversification-vehicles.md](05-diversification-vehicles.md)
