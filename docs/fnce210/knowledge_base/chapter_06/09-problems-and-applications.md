# Problems and Applications

This section provides worked examples, practice problems, and the mini case from Chapter 6.

---

## Chapter Questions (Conceptual)

### Question 1: Definition of Arbitrage
**Q:** Give a full definition of arbitrage.

**A:** Arbitrage is the act of simultaneously buying and selling the same or equivalent assets or commodities for the purpose of making certain, guaranteed profits. It is characterized by:
- **Zero investment** (self-financing)
- **Zero risk**
- **Positive, guaranteed profit**

---

### Question 2: IRP and Exchange Rate Determination
**Q:** Discuss the implications of interest rate parity for exchange rate determination.

**A:** IRP implies that the spot exchange rate depends on:
1. **Relative interest rates** between countries
2. **The forward (or expected future) exchange rate**

From IRP: $S = \frac{1 + i_£}{1 + i_\$} \times F$

Key implications:
- Higher domestic interest rate → currency appreciation
- People's expectations about future exchange rates are self-fulfilling
- Exchange rates respond to news events that change expectations

---

### Question 3: Forward Rate as Unbiased Predictor
**Q:** Explain the conditions under which the forward exchange rate will be an unbiased predictor of the future spot exchange rate.

**A:** The forward rate will be an unbiased predictor when:
1. **Foreign exchange markets are efficient** (all information reflected in prices)
2. **Investors are risk-neutral** (no risk premium required)

Under these conditions: $F = E(S_{t+1}|I_t)$

If investors are risk-averse, the forward rate may include a risk premium and deviate from the expected future spot rate.

---

### Question 4: Purchasing Power Parity
**Q:** Explain purchasing power parity, both the absolute and relative versions. What causes deviations from purchasing power parity?

**A:**

**Absolute PPP:** $S = P_\$/P^*$
- Exchange rate equals ratio of price levels
- Implies same basket costs same in common currency

**Relative PPP:** $e \approx \pi_\$ - \pi^*$
- Exchange rate change ≈ inflation differential
- May hold even if absolute PPP doesn't

**Causes of Deviations:**
1. Transportation costs
2. Tariffs and trade barriers
3. Non-tradable goods (haircuts, housing)
4. Price stickiness
5. Different consumption baskets
6. Market imperfections

---

### Question 5: PPP Deviations and Competitiveness
**Q:** Discuss the implications of the deviations from purchasing power parity for countries' competitive positions in the world market.

**A:** When PPP doesn't hold, changes in nominal exchange rates cause changes in **real exchange rates**, affecting competitiveness:

- **q < 1** (currency depreciates more than inflation differential): Domestic goods become relatively cheaper → competitiveness **improves**
- **q > 1** (currency depreciates less than inflation differential): Domestic goods become relatively more expensive → competitiveness **deteriorates**

---

### Question 6: International Fisher Effect
**Q:** Explain and derive the international Fisher effect.

**A:**

**Derivation:**
1. Fisher Effect in each country: $i = \rho + E(\pi)$
2. Assume equal real rates: $\rho_\$ = \rho^*$
3. Therefore: $i_\$ - i^* = E(\pi_\$) - E(\pi^*)$
4. Combine with PPP: $E(e) = E(\pi_\$) - E(\pi^*)$
5. Result: $E(e) \approx i_\$ - i^*$

**Interpretation:** The nominal interest rate differential reflects the expected change in exchange rate.

---

### Question 7: Exchange Rate Forecasting Difficulty
**Q:** Researchers found that it is very difficult to forecast future exchange rates more accurately than the forward exchange rate or the current spot exchange rate. How would you interpret this finding?

**A:** This finding supports the **efficient market hypothesis**:
- Current prices (spot, forward) already reflect all available information
- Only unexpected news moves exchange rates
- News is by definition unpredictable
- Therefore, future exchange rate changes are essentially random
- Implies markets are relatively efficient

---

### Question 8: Random Walk Model
**Q:** Explain the random walk model for exchange rate forecasting. Can it be consistent with technical analysis?

**A:**

**Random Walk:** Future exchange rate equals current rate plus random (unpredictable) change:
$$S_{t+1} = S_t + \epsilon_{t+1}$$

where $\epsilon$ is unpredictable.

**Consistency with Technical Analysis:**
- Theoretically **inconsistent** - random walk implies past prices can't predict future
- However, if enough traders use technical analysis, predictions may become **self-fulfilling** in the short run
- This doesn't contradict weak-form efficiency if profits don't exceed transaction costs

---

## Numerical Problems

### Problem 1: IBM Treasurer's Investment Decision

**Given:**
- Cash reserve: $100,000,000
- Investment period: 6 months
- U.S. interest rate: 8% per annum
- German interest rate: 7% per annum
- Spot rate: €1.01/$
- 6-month forward rate: €0.99/$
- No exchange risk desired

**Solution:**

**Option A: Invest in U.S.**
$$\text{Maturity Value} = \$100,000,000 \times (1 + 0.08/2) = \$100,000,000 \times 1.04 = \$104,000,000$$

**Option B: Invest in Germany (with forward hedge)**

Step 1: Convert to euros at spot
$$€100,000,000 \times 1.01 = €101,000,000$$

Step 2: Invest in Germany for 6 months
$$€101,000,000 \times (1 + 0.07/2) = €101,000,000 \times 1.035 = €104,535,000$$

Step 3: Sell euros forward
$$€104,535,000 \div €0.99/\$ = \$105,590,909$$

**Decision:** Invest in Germany → **$105,590,909** vs. $104,000,000 in U.S.

---

### Problem 2: Jaguar Purchase Payment Options

**Given:**
- Jaguar price: £35,000 payable in 3 months
- U.S. bank rate: 0.35% per month (compounding monthly)
- Spot rate: $1.45/£
- 3-month forward rate: $1.40/£
- U.K. 3-month rate: 2.0%

**Option A: Keep funds in U.S., buy forward**

Cost today to generate $49,000 in 3 months (£35,000 × $1.40):
$$\text{PV} = \frac{\$49,000}{(1.0035)^3} = \frac{\$49,000}{1.01055} = \$48,488$$

**Option B: Buy pounds spot and invest in U.K.**

Pounds needed today to have £35,000 in 3 months:
$$\frac{£35,000}{1.02} = £34,313.73$$

Dollar cost today:
$$£34,313.73 \times \$1.45/£ = \$49,755$$

**Decision:** Option A costs $48,488 vs. Option B costs $49,755

**Prefer Option A** (buy forward) - saves $1,267

---

### Problem 3: Covered Interest Arbitrage ($/£)

**Given:**
- Spot rate: $1.50/£
- 3-month forward rate: $1.52/£
- U.S. 3-month rate: 8.0% p.a. (2.0% for 3 months)
- U.K. 3-month rate: 5.8% p.a. (1.45% for 3 months)
- Borrowing capacity: $1,500,000 or £1,000,000

**Part (a): Check IRP**

Calculate right-hand side:
$$\frac{F}{S}(1 + i_£) = \frac{1.52}{1.50}(1.0145) = 1.0133 \times 1.0145 = 1.0280$$

Compare to left-hand side:
$$(1 + i_\$) = 1.02$$

Since $1.02 < 1.0280$, **IRP does not hold**.

**Part (b): Arbitrage Strategy**

Since $(1 + i_\$) < (F/S)(1 + i_£)$: Borrow in U.S., lend in U.K.

| Step | Transaction | Amount |
|------|-------------|--------|
| 1 | Borrow USD | $1,500,000 |
| 2 | Buy GBP spot | £1,000,000 |
| 3 | Invest in U.K. at 1.45% | Maturity: £1,014,500 |
| 4 | Sell GBP forward at $1.52 | Receive: $1,542,040 |
| 5 | Repay USD loan | Pay: $1,530,000 |

**Arbitrage Profit = $1,542,040 - $1,530,000 = $12,040**

**Part (c): How IRP is Restored**

As traders execute this arbitrage:
1. U.S. interest rate rises (increased borrowing demand)
2. U.K. interest rate falls (increased lending supply)
3. Spot rate rises (buying pressure on GBP)
4. Forward rate falls (selling pressure on GBP)

These adjustments continue until IRP is restored.

---

### Problem 4: Australia-U.S. Arbitrage

**Given:**
- Spot rate: $0.85/A$
- 1-year forward rate: $0.81/A$
- U.S. interest rate: 3.5%
- Australian interest rate: 4.2%
- Borrowing capacity: $1,000,000 or A$1,176,471

**Part (a): Check IRP**

$$\frac{F}{S}(1 + i_{A\$}) = \frac{0.81}{0.85}(1.042) = 0.9529 \times 1.042 = 0.9929$$

$$(1 + i_\$) = 1.035$$

Since $1.035 > 0.9929$, **IRP does not hold**.

**Part (b): Arbitrage Strategy**

Since $(1 + i_\$) > (F/S)(1 + i_{A\$})$: Borrow in Australia, lend in U.S.

| Step | Transaction | Amount |
|------|-------------|--------|
| 1 | Borrow AUD | A$1,176,471 |
| 2 | Buy USD spot | $1,000,000 (A$1,176,471 × $0.85) |
| 3 | Invest in U.S. at 3.5% | Maturity: $1,035,000 |
| 4 | Buy AUD forward at $0.81/A$ | Need: A$1,225,882 (A$1,176,471 × 1.042) |
| | Cost: A$1,225,882 × $0.81 | = $993,165 |

**Arbitrage Profit = $1,035,000 - $993,165 = $41,835**

---

### Problem 5: Euro-Dollar Arbitrage

**Given:**
- Spot rate: €0.80/$
- 3-month forward rate: €0.7813/$
- U.S. 3-month rate: 5.6% p.a. (1.4% for 3 months)
- French 3-month rate: 5.40% p.a. (1.35% for 3 months)
- Borrowing capacity: $1,000,000 or €800,000

Convert to American terms:
- Spot: $1.25/€
- Forward: $1.28/€

**Check IRP:**
$$\frac{F}{S}(1 + i_€) = \frac{1.28}{1.25}(1.0135) = 1.024 \times 1.0135 = 1.0378$$

$$(1 + i_\$) = 1.014$$

Since $1.014 < 1.0378$, arbitrage exists.

**Part (a): Profit in USD**

Borrow in U.S., lend in France:

| Step | Transaction | Amount |
|------|-------------|--------|
| 1 | Borrow USD | $1,000,000 |
| 2 | Buy EUR spot | €800,000 |
| 3 | Invest in France | Maturity: €810,800 |
| 4 | Sell EUR forward | Receive: $1,037,824 |
| 5 | Repay USD loan | Pay: $1,014,000 |

**Profit = $1,037,824 - $1,014,000 = $23,824**

**Part (b): Profit in EUR**

Borrow €800,000, invest in U.S., buy EUR forward:

| Step | Transaction | Amount |
|------|-------------|--------|
| 1 | Borrow EUR | €800,000 |
| 2 | Buy USD spot | $1,000,000 |
| 3 | Invest in U.S. | Maturity: $1,014,000 |
| 4 | Buy EUR forward | Receive: €792,188 |
| 5 | Repay EUR loan | Pay: €810,800 |

Wait - this gives a loss! Let's recalculate...

Actually, the arbitrage direction should be: Borrow EUR, lend USD (since USD effective rate is lower).

**Correct approach:** Since $(1 + i_\$) < (F/S)(1 + i_€)$, borrow dollars and lend euros.

For euro profit: Borrow $1,000,000, convert to €800,000, invest, sell forward.

At maturity: €810,800 from French investment
USD needed: $1,014,000/($1.28/€) = €792,188 (to get dollars to repay loan)

Actually need to sell €810,800 forward at $1.28/€ = $1,037,824, then convert profit to euros.

**EUR Profit = $23,824 / $1.28/€ = €18,612.50**

---

### Problem 6: High Turkish Interest Rates

**Q:** Why is the Turkish interest rate 70% while U.S. rate is 5.93%? What does this predict about exchange rate change?

**A:**

**Why high rate:**
- High **expected inflation** in Turkey
- Currency instability
- Risk premium
- Central bank trying to defend currency

**Predicted exchange rate change (IFE):**
$$E(e) \approx i_\$ - i_{TRY} = 5.93\% - 70\% = -64.07\%$$

The Turkish lira is expected to **depreciate** by approximately 64% against the dollar over the year.

---

### Problem 7: Brazilian Real Forecast

**Given:**
- Current rate: R$1.95/$
- U.S. expected inflation: 2.6%
- Brazil expected inflation: 20.0%

**Solution (using PPP):**

$$E(S_1) = S_0 \times \frac{1 + \pi_{Brazil}}{1 + \pi_{US}} = R\$1.95 \times \frac{1.20}{1.026} = R\$2.28/\$$$

The real is expected to depreciate from R$1.95/$ to approximately **R$2.28/$** by November 2000.

---

### Problem 8: Omni Advisors PPP/IFE Application

**Given Data:**
| Variable | Value |
|----------|-------|
| Base price level | 100 |
| Current U.S. price level | 105 |
| Current S. African price level | 111 |
| Base ZAR spot rate | $0.175 |
| Current ZAR spot rate | $0.158 |
| Expected U.S. inflation | 7% |
| Expected S. African inflation | 5% |
| Expected U.S. 1-year rate | 10% |
| Expected S. African 1-year rate | 8% |

**Part (a): PPP-Implied Current Rate**

Using relative PPP from base:
$$S_{PPP} = S_0 \times \frac{P_{US}}{P_{SA}} = \$0.175 \times \frac{105}{111} = \$0.1655$$

**Part (b): IFE-Predicted Rate in One Year**

$$E(S_1) = S_0 \times \frac{1 + i_{US}}{1 + i_{SA}} = \$0.158 \times \frac{1.10}{1.08} = \$0.161$$

**Part (c): PPP-Predicted Rate in Four Years**

$$E(S_4) = S_0 \times \frac{(1 + \pi_{US})^4}{(1 + \pi_{SA})^4} = \$0.158 \times \frac{(1.07)^4}{(1.05)^4} = \$0.158 \times \frac{1.3108}{1.2155} = \$0.170$$

---

## Mini Case: Turkish Lira and Purchasing Power Parity

### Background

**Veritas Emerging Market Fund** is interested in Turkish stock markets. Mr. Henry Mobaus is concerned about volatile Turkish exchange rates and wants to understand if PPP holds for the Turkish lira.

### Task 1: Plot Exchange Rate Changes vs. Inflation Differentials

Students should:
1. Obtain annual inflation data for Turkey and U.S. (past 20 years)
2. Obtain annual TRY/USD exchange rate data
3. Calculate annual exchange rate changes
4. Calculate annual inflation differentials (Turkey - U.S.)
5. Create scatter plot with:
   - X-axis: Inflation differential
   - Y-axis: Exchange rate change

### Task 2: Regression Analysis

Run regression:
$$e_t = \alpha + \beta(\pi_{Turkey,t} - \pi_{US,t}) + \varepsilon_t$$

**Interpretation:**

If relative PPP holds:
- $\alpha$ should be close to **0**
- $\beta$ should be close to **1**

**Expected findings for Turkey:**
- High inflation periods → large lira depreciation
- PPP likely holds better than for low-inflation countries
- $\beta$ may be significant and positive
- Some deviations expected due to capital flows, interventions

### Data Sources
- data.un.org (variable code 186AEZF for exchange rate)
- IMF International Financial Statistics
- World Bank data

---

## Key Formulas Summary

| Formula | Application |
|---------|-------------|
| $F = S \times \frac{1 + i_d}{1 + i_f}$ | IRP - Calculate forward rate |
| $(F/S)(1 + i_f) - (1 + i_d)$ | Check IRP violation |
| $S = P_d/P_f$ | Absolute PPP |
| $e \approx \pi_d - \pi_f$ | Relative PPP |
| $q = \frac{1 + \pi_d}{(1 + e)(1 + \pi_f)}$ | Real exchange rate |
| $i \approx \rho + E(\pi)$ | Fisher Effect |
| $E(e) \approx i_d - i_f$ | International Fisher Effect |

---

*Previous: [Forecasting Exchange Rates](08-forecasting-exchange-rates.md)*

*Next: [Appendix: Monetary Approach](10-appendix-monetary-approach.md)*
