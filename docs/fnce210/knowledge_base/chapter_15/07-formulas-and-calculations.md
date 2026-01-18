# Key Formulas and Calculations

This document consolidates all formulas, equations, and worked examples from Chapter 15, including material from Appendices 15A and 15B.

---

## Part 1: Core Formulas

### 1.1 Sharpe Performance Measure (Equation 15.1)

$$SHP_i = \frac{\bar{R}_i - R_f}{\sigma_i}$$

**Where**:
- $SHP_i$ = Sharpe performance measure for asset/portfolio i
- $\bar{R}_i$ = mean (expected) return
- $R_f$ = risk-free interest rate
- $\sigma_i$ = standard deviation of returns

**Interpretation**: Excess return per unit of risk. Higher is better.

**Example**:
- Mean return: 1.008% per month
- Risk-free rate: 0.3502% per month
- Standard deviation: 4.61%

$$SHP = \frac{1.008 - 0.3502}{4.61} = \frac{0.6578}{4.61} = 0.143$$

---

### 1.2 Gains from International Diversification

#### Change in Sharpe Ratio (Equation 15.2)

$$\Delta SHP = SHP(OIP) - SHP(DP)$$

**Where**:
- $OIP$ = Optimal International Portfolio
- $DP$ = Domestic Portfolio

#### Extra Return at Domestic-Equivalent Risk (Equation 15.3)

$$\Delta R = (\Delta SHP)(\sigma_{DP})$$

**Example** (U.S. Investor):
- $SHP(OIP) = 0.154$
- $SHP(DP) = 0.143$
- $\sigma_{DP} = 4.61\%$

$$\Delta SHP = 0.154 - 0.143 = 0.011$$
$$\Delta R = (0.011)(4.61) = 0.051\% \text{ per month}$$
$$\Delta R_{annual} = 0.051 \times 12 = 0.612\% \text{ per year}$$

---

### 1.3 Dollar Return from Foreign Investment (Equation 15.4)

**Exact formula**:
$$R_{i\$} = (1 + R_i)(1 + e_i) - 1$$

**Expanded**:
$$R_{i\$} = R_i + e_i + R_i e_i$$

**Approximate** (ignoring cross-product):
$$R_{i\$} \approx R_i + e_i$$

**Where**:
- $R_{i\$}$ = dollar return from foreign market i
- $R_i$ = local currency return
- $e_i$ = rate of change in exchange rate (positive = foreign currency appreciation)

**Example** (British Petroleum):
- Local return: $R = 15\%$
- Currency change: $e = -5\%$ (depreciation)

$$R_{i\$} = (1 + 0.15)(1 - 0.05) - 1 = (1.15)(0.95) - 1 = 0.0925 = 9.25\%$$

---

### 1.4 Variance of Dollar Returns (Equation 15.5)

$$Var(R_{i\$}) = Var(R_i) + Var(e_i) + 2Cov(R_i, e_i) + \Delta Var$$

**Where**:
- $Var(R_i)$ = variance of local market returns
- $Var(e_i)$ = variance of exchange rate changes
- $Cov(R_i, e_i)$ = covariance of returns and exchange rate
- $\Delta Var$ = contribution of cross-product term

**Example** (German Stocks):
- $Var(R_i) = 39.10$
- $Var(e_i) = 8.71$
- $2Cov(R_i, e_i) = -1.56$
- $\Delta Var = -0.94$

$$Var(R_{i\$}) = 39.10 + 8.71 - 1.56 - 0.94 = 45.31$$

---

### 1.5 World Beta

$$\beta_i = \frac{\sigma_{iW}}{\sigma_W^2}$$

**Where**:
- $\sigma_{iW}$ = covariance of market i returns with world market
- $\sigma_W^2$ = variance of world market returns

**Interpretation**:
- $\beta > 1$: More volatile than world market
- $\beta < 1$: Less volatile than world market
- $\beta = 1$: Same volatility as world market

---

## Part 2: Portfolio Mathematics

### 2.1 Portfolio Expected Return

$$\bar{R}_p = \sum_i x_i \bar{R}_i$$

For two assets:
$$\bar{R}_p = x_A \bar{R}_A + x_B \bar{R}_B$$

**Where**: $x_i$ = weight of asset i; $\sum x_i = 1$

---

### 2.2 Portfolio Variance

**General formula**:
$$\sigma_p^2 = \sum_i \sum_j x_i x_j \sigma_{ij}$$

**Two-asset case**:
$$\sigma_p^2 = x_A^2 \sigma_A^2 + x_B^2 \sigma_B^2 + 2 x_A x_B \sigma_{AB}$$

**Where**: $\sigma_{AB} = \rho_{AB} \sigma_A \sigma_B$ (covariance in terms of correlation)

**Portfolio standard deviation**:
$$\sigma_p = \sqrt{\sigma_p^2}$$

---

### 2.3 Optimal Portfolio (Two-Asset Case) - Appendix 15B

**Maximize**: $SHP_p = \frac{\bar{R}_p - R_f}{\sigma_p}$

**Solution (Equation 15B.6)**:

$$x_A = \frac{(\bar{R}_A - R_f)\sigma_B^2 - (\bar{R}_B - R_f)\sigma_{AB}}{(\bar{R}_A - R_f)\sigma_B^2 + (\bar{R}_B - R_f)\sigma_A^2 - (\bar{R}_A - R_f + \bar{R}_B - R_f)\sigma_{AB}}$$

$$x_B = 1 - x_A$$

---

## Part 3: Worked Examples

### Example 1: Two-Country Portfolio (U.S. and Netherlands)

**Given data** (1980-2018, monthly):
| Parameter | Value |
|-----------|-------|
| $\bar{R}_{US}$ | 0.647% |
| $\bar{R}_{NL}$ | 0.635% |
| $\sigma_{US}^2$ | 21.07 |
| $\sigma_{NL}^2$ | 35.64 |
| $\sigma_{US}$ | 4.59% |
| $\sigma_{NL}$ | 5.97% |
| $\rho_{US,NL}$ | 0.73 |
| $R_f$ | 0.023% |

**Step 1: Calculate covariance**
$$\sigma_{US,NL} = \rho_{US,NL} \times \sigma_{US} \times \sigma_{NL} = (0.73)(4.59)(5.97) = 20.00$$

**Step 2: Calculate optimal weights**
$$x_{US} = \frac{(0.647-0.023)(35.64) - (0.635-0.023)(20.0)}{(0.647-0.023)(35.64) + (0.635-0.023)(21.07) - (0.647-0.023+0.635-0.023)(20.0)}$$

Numerator: $(0.624)(35.64) - (0.612)(20.0) = 22.24 - 12.24 = 10.00$

Denominator: $(0.624)(35.64) + (0.612)(21.07) - (1.236)(20.0)$
$= 22.24 + 12.89 - 24.72 = 10.41$

$$x_{US} = \frac{10.00}{10.41} = 0.9606 \text{ (96.06%)}$$

$$x_{NL} = 1 - 0.9606 = 0.0394 \text{ (3.94%)}$$

**Step 3: Calculate portfolio return**
$$\bar{R}_{OP} = (0.9606)(0.647) + (0.0394)(0.635) = 0.621 + 0.025 = 0.647\%$$

**Step 4: Calculate portfolio variance and standard deviation**
$$\sigma_{OP}^2 = (0.9606)^2(21.07) + (0.0394)^2(35.64) + 2(0.9606)(0.0394)(20.0)$$
$$= (0.923)(21.07) + (0.00155)(35.64) + (0.0757)(20.0)$$
$$= 19.45 + 0.055 + 1.51 = 21.02$$

$$\sigma_{OP} = \sqrt{21.02} = 4.58\%$$

**Step 5: Calculate Sharpe ratio**
$$SHP_{OP} = \frac{0.647 - 0.023}{4.58} = \frac{0.624}{4.58} = 0.136$$

---

### Example 2: Dollar Return Calculation (Problem 1 from text)

**Scenario**: Euro-based investor in Microsoft
- Initial investment: 10,000 euros
- Purchase price: $120/share at $1.15/euro
- Sale price: $135/share at $1.06/euro

**Step 1: Calculate shares purchased**
- Euros converted to dollars: $10,000 \times 1.15 = \$11,500$
- Shares purchased: $11,500 / 120 = 95.83$ shares

**Step 2: Calculate dollar proceeds**
- Sale value: $95.83 \times 135 = \$12,937.50$

**Step 3: Convert to euros**
- Euro proceeds: $12,937.50 / 1.06 = 12,205.19$ euros

**Step 4: Calculate profit and return**
- Profit: $12,205.19 - 10,000 = 2,205.19$ euros
- Return: $2,205.19 / 10,000 = 22.05\%$

**Decomposition**:
- Stock return (in dollars): $(135-120)/120 = 12.5\%$
- Currency return: $(1.15-1.06)/1.06 \times (1/1) = 8.49\%$ (euro appreciated)
- Interaction: $0.125 \times 0.0849 = 1.06\%$
- Total: $12.5\% + 8.49\% + 1.06\% \approx 22.05\%$

---

### Example 3: Nestlé Investment (Problem 2 from text)

**Scenario**: U.S. investor in Nestlé (Swiss)
- Purchase price: SF4,600
- Sale price: SF5,080
- Dividend received: SF120 (just before sale)
- Exchange rate (purchase): SF1.78/$
- Exchange rate (sale): SF1.60/$

**Step 1: Calculate local currency return**
$$R_{LC} = \frac{5,080 + 120 - 4,600}{4,600} = \frac{600}{4,600} = 13.04\%$$

**Step 2: Calculate exchange rate change**
Initial: $1 = SF1.78 \Rightarrow SF1 = \$0.5618$
Final: $1 = SF1.60 \Rightarrow SF1 = \$0.6250$

$$e = \frac{0.6250 - 0.5618}{0.5618} = \frac{0.0632}{0.5618} = 11.25\%$$
(Swiss franc appreciated)

**Step 3: Calculate dollar return**
$$R_{\$} = (1 + 0.1304)(1 + 0.1125) - 1 = (1.1304)(1.1125) - 1 = 0.2576 = 25.76\%$$

**Verification** (direct calculation):
- Initial investment in dollars: $4,600 / 1.78 = \$2,584.27$
- Final value in dollars: $(5,080 + 120) / 1.60 = \$3,250$
- Dollar return: $(3,250 - 2,584.27) / 2,584.27 = 25.76\%$ ✓

---

### Example 4: Hedging with Forward Contracts (Problem 3 from text)

**Scenario**: Same as Example 3, but hedge SF4,600 forward

**Given**:
- Forward rate: SF1.62/$

**Step 1: Calculate hedged amount in dollars**
$$\text{Hedged USD} = \frac{SF4,600}{1.62} = \$2,839.51$$

**Step 2: Calculate unhedged proceeds**
- Unexpected gain: $SF(5,080 + 120 - 4,600) = SF600$
- At spot rate: $SF600 / 1.60 = \$375$

**Step 3: Calculate total dollar proceeds**
- From hedge: $2,839.51
- From unexpected gain: $375
- Total: $3,214.51

**Step 4: Calculate hedged return**
$$R_{H} = \frac{3,214.51 - 2,584.27}{2,584.27} = \frac{630.24}{2,584.27} = 24.39\%$$

**Comparison**:
- Unhedged return: 25.76%
- Hedged return: 24.39%
- In hindsight, should NOT have hedged (franc appreciated more than forward predicted)

---

### Example 5: Currency Carry Trade (Problem 5 from text)

**Scenario**: Bermuda hedge fund manager borrows in Japan, invests in U.S.
- U.S. interest rate: 6%
- Japan interest rate: 2.8%
- Initial spot rate: ¥95/$
- Final spot rate: ¥105/$
- Amount borrowed: ¥1,000 million

**Step 1: Convert to dollars**
$$\text{USD received} = \frac{¥1,000,000,000}{95} = \$10,526,316$$

**Step 2: Invest in U.S.**
$$\text{USD after 1 year} = \$10,526,316 \times 1.06 = \$11,157,895$$

**Step 3: Calculate yen repayment**
$$\text{Yen owed} = ¥1,000,000,000 \times 1.028 = ¥1,028,000,000$$

**Step 4: Convert dollars to yen for repayment**
$$\text{Yen from USD} = \$11,157,895 \times 105 = ¥1,171,578,947$$

**Step 5: Calculate profit**
$$\text{Profit in yen} = ¥1,171,578,947 - ¥1,028,000,000 = ¥143,578,947$$
$$\text{Profit in USD} = \frac{¥143,578,947}{105} = \$1,367,418$$

**Return analysis**:
- Interest differential earned: 6% - 2.8% = 3.2%
- Currency gain: (105-95)/95 = 10.53%
- Total approximate gain: 13.73% on borrowed amount

---

## Part 4: Appendix 15A - Hedging Formulas

### 4.1 Hedged Return Formula

**Equation 15A.5**:
$$R_{i\$H} = [1 + \bar{R}_i](1 + f_i) + [R_i - \bar{R}_i](1 + e_i) - 1$$

Simplified:
$$R_{i\$H} = R_i + f_i + R_i e_i + \bar{R}_i(f_i - e_i)$$

**Where**:
- $f_i = (F_i - S_i)/S_i$ = forward premium/discount
- $\bar{R}_i$ = expected local return
- $R_i$ = actual local return
- $e_i$ = actual exchange rate change

### 4.2 Expected Hedged Return

**Equation 15A.6**:
$$\bar{R}_{i\$H} \approx \bar{R}_i + f_i$$

**Key insight**: If forward rate is unbiased ($f_i = \bar{e}_i$), expected return is same whether hedged or not.

### 4.3 Variance with Hedging

With effective hedging:
$$Var(R_{i\$H}) \approx Var(R_i)$$

Because $Var(e_i) \approx 0$ and $Cov(R_i, e_i) \approx 0$ when hedged.

---

## Part 5: Quick Reference Formulas

| Concept | Formula |
|---------|---------|
| **Sharpe Ratio** | $SHP = (\bar{R} - R_f) / \sigma$ |
| **Dollar Return** | $R_{\$} = (1+R)(1+e) - 1$ |
| **Portfolio Return** | $\bar{R}_p = \sum x_i \bar{R}_i$ |
| **Portfolio Variance (2 assets)** | $\sigma_p^2 = x_A^2\sigma_A^2 + x_B^2\sigma_B^2 + 2x_Ax_B\sigma_{AB}$ |
| **Covariance** | $\sigma_{AB} = \rho_{AB}\sigma_A\sigma_B$ |
| **World Beta** | $\beta_i = \sigma_{iW} / \sigma_W^2$ |
| **Gain in Sharpe** | $\Delta SHP = SHP(OIP) - SHP(DP)$ |
| **Extra Return** | $\Delta R = \Delta SHP \times \sigma_{DP}$ |

---

## Part 6: Practice Problems Summary

### From Chapter Problems

| Problem | Topic | Key Concepts |
|---------|-------|--------------|
| 1 | Euro investor in Microsoft | Dollar return, FX effect |
| 2 | Nestlé investment | Local return + FX return |
| 3 | Forward hedging | Hedge effectiveness |
| 4 | Japan Life Insurance | Yen return calculation |
| 5 | Carry trade | Interest differential + FX |
| 6 | US-UK portfolio | Portfolio math |
| 7 | Seven-country OIP | Optimization |
| 8-10 | CFA-style | Multi-part analysis |

### Mini Case

**Task**: Solve for optimal portfolio with U.S. and U.K. markets
1. Graph risk-return combinations
2. Solve for OIP with $R_f = 0.5\%$
3. Calculate extra return at U.S.-equivalent risk

---

## Cross-References

- **Chapter 6**: Forward rates and interest rate parity
- **Chapter 8**: Transaction exposure and hedging
- **Previous Section**: [06-home-bias.md](06-home-bias.md)
- **Spreadsheet**: MPTSolver.xls for portfolio optimization
