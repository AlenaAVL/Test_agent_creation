# Problems and Exercises

## Review Questions

### Question 1: Defining Economic Exposure
**How would you define economic exposure to exchange risk?**

**Answer Framework:**
Economic exposure can be defined as the extent to which the value of the firm (including its future operating cash flows) would be affected by unexpected changes in exchange rates. It encompasses both:
- **Asset exposure**: Sensitivity of foreign-currency-denominated assets and liabilities
- **Operating exposure**: Sensitivity of operating cash flows through competitive effects

---

### Question 2: Exposure as Regression Coefficient
**Explain the following statement: "Exposure is the regression coefficient."**

**Answer Framework:**
When we regress the dollar value of a foreign asset (P) on the exchange rate (S) using the model P = a + bS + e, the coefficient b measures how sensitive the dollar value is to exchange rate changes. This coefficient b is the exposure coefficient because:
- It quantifies the dollar change in asset value per unit change in exchange rate
- If b = 0, there is no exposure (dollar value doesn't change with exchange rate)
- The larger |b|, the greater the exposure

---

### Question 3: Conditions for No Exposure
**Suppose that your company has an equity position in a French firm. Discuss the condition under which dollar/euro exchange rate uncertainty does not constitute exchange exposure for your company.**

**Answer Framework:**
Dollar/euro uncertainty does not constitute exposure when the euro value of the French equity position moves inversely with the exchange rate such that the dollar value remains constant. Specifically:
- If P* (euro value) increases when S ($/€) decreases, and vice versa
- Such that P = S × P* remains constant
- This creates a natural hedge where local currency price movements offset exchange rate movements
- Example: If the euro depreciates 10% but the euro value of the asset increases by 10%, the dollar value is unchanged

---

### Question 4: Competitive and Conversion Effects
**Explain the competitive and conversion effects of exchange rate changes on the firm's operating cash flow.**

**Answer Framework:**

| Effect | Description | Impact Channel |
|--------|-------------|----------------|
| **Competitive Effect** | Exchange rate changes affect the firm's competitive position, altering operating cash flows in local currency | Changes revenues, costs, volumes, margins |
| **Conversion Effect** | A given local currency cash flow converts to a different home currency amount | Direct translation at new exchange rate |

**Total Impact** = Competitive Effect + Conversion Effect

---

### Question 5: Determinants of Operating Exposure
**Discuss the determinants of operating exposure.**

**Answer Framework:**
Operating exposure is determined by:

1. **Market Structure**
   - Competition from local vs. foreign producers
   - Degree of product differentiation
   - Market power and pricing ability

2. **Demand Characteristics**
   - Price elasticity of demand
   - Customer switching costs

3. **Cost Structure**
   - Currency composition of costs
   - Flexibility in sourcing

4. **Firm Capabilities**
   - Production flexibility
   - Geographic diversification
   - Financial hedging ability

5. **Macroeconomic Factors**
   - PPP deviations
   - Inflation differentials

---

### Question 6: Purchasing Power Parity Implications
**Discuss the implications of purchasing power parity for operating exposure.**

**Answer Framework:**
- If PPP holds, nominal exchange rate changes are offset by inflation differentials
- Real exchange rate remains constant
- Competitive positions are unaffected
- Therefore, operating exposure is eliminated

However:
- PPP does not hold well in the short run
- PPP deviations create real exchange rate changes
- Real exchange rate changes affect competitive positions
- Therefore, operating exposure exists in practice

---

### Question 7: GM in Spain
**General Motors exports cars to Spain, but the strong dollar against the euro hurts sales of GM cars in Spain. In the Spanish market, GM faces competition from Italian and French car makers, such as Fiat and Renault, whose operating currencies are the euro. What kind of measures would you recommend so that GM can maintain its market share in Spain?**

**Answer Framework:**

**Operational Hedges:**
1. **Production relocation**: Establish manufacturing in the eurozone
2. **Sourcing**: Purchase more components from euro-denominated suppliers
3. **Product differentiation**: Invest in features that reduce price sensitivity

**Financial Hedges:**
1. **Currency options**: Protect against further dollar appreciation
2. **Forward contracts**: Lock in exchange rates for planned exports

**Pricing Strategy:**
1. **Accept lower margins**: Maintain price competitiveness in short term
2. **Local pricing**: Price in euros and absorb exchange rate volatility

---

### Question 8: Financial vs. Operational Hedging
**What are the advantages and disadvantages to a firm of financial hedging of its operating exposure compared to operational hedges (such as relocating its manufacturing site)?**

**Answer Framework:**

| Aspect | Financial Hedging | Operational Hedging |
|--------|-------------------|---------------------|
| **Speed** | Quick to implement | Takes years to implement |
| **Cost** | Low upfront, ongoing premiums | High upfront, lower ongoing |
| **Flexibility** | Easy to adjust | Difficult to reverse |
| **Completeness** | Hedges nominal exposure only | Addresses real exposure |
| **Effectiveness** | Approximate hedge | More comprehensive |
| **Time horizon** | Short to medium term | Long term |

---

### Question 9: Multiple Manufacturing Sites
**Discuss the advantages and disadvantages of maintaining multiple manufacturing sites as a hedge against exchange rate exposure.**

**Answer Framework:**

**Advantages:**
- Flexibility to shift production based on exchange rates
- Natural hedge of revenues and costs in same currency
- Reduced transportation costs to local markets
- Risk diversification across currencies

**Disadvantages:**
- Loss of economies of scale
- Higher capital investment
- Management complexity
- Duplication of facilities
- Quality control challenges

---

### Question 10: Business Line Diversification
**Evaluate the following statement: "A firm can reduce its currency exposure by diversifying across different business lines."**

**Answer Framework:**
- **Partial truth**: If different businesses have different currency exposures, firm-level exposure may be lower than individual business exposure
- **Important caveat**: Firms should not enter new businesses solely for currency diversification
- **Reasons against**:
  - Conglomerate expansion can create inefficiency
  - Management distraction from core competencies
  - Each business should be justified on its own merits
  - Shareholders can diversify more efficiently

---

### Question 11: Risk vs. Exposure
**Exchange rate uncertainty may not necessarily mean that firms face exchange risk exposure. Explain why this may be the case.**

**Answer Framework:**
Currency risk (uncertainty) differs from currency exposure (what is at risk):
- A firm may face exchange rate uncertainty but have no exposure if asset/liability values move to offset exchange rate changes
- Example: A property whose local currency price increases when the local currency depreciates maintains constant dollar value
- Natural hedges can eliminate exposure despite rate uncertainty
- The exposure coefficient (b) measures sensitivity - if b = 0, no exposure exists regardless of exchange rate volatility

---

## Quantitative Problems

### Problem 1: London Real Estate

**Suppose that you hold a piece of land in the city of London that you may want to sell in one year. As a U.S. resident, you are concerned with the dollar value of the land. Assume that if the British economy booms in the future, the land will be worth £2,000, and one British pound will be worth $1.40. If the British economy slows down, on the other hand, the land will be worth less, say, £1,500, but the pound will be stronger, say, $1.50/£. You feel that the British economy will experience a boom with a 60 percent probability and a slowdown with a 40 percent probability.**

**a. Estimate your exposure (b) to the exchange risk.**

**b. Compute the variance of the dollar value of your property that is attributable to exchange rate uncertainty.**

**c. Discuss how you can hedge your exchange risk exposure and also examine the consequences of hedging.**

---

**Solution:**

**Setup:**
| State | Probability | P* (£) | S ($/£) | P = S × P* ($) |
|-------|-------------|--------|---------|----------------|
| Boom | 0.60 | £2,000 | $1.40 | $2,800 |
| Slowdown | 0.40 | £1,500 | $1.50 | $2,250 |

**Part (a): Exposure Coefficient**

Step 1: Calculate means
$$\bar{P} = 0.60(2,800) + 0.40(2,250) = 1,680 + 900 = \$2,580$$

$$\bar{S} = 0.60(1.40) + 0.40(1.50) = 0.84 + 0.60 = \$1.44$$

Step 2: Calculate Var(S)
$$Var(S) = 0.60(1.40 - 1.44)^2 + 0.40(1.50 - 1.44)^2$$
$$= 0.60(0.0016) + 0.40(0.0036) = 0.00096 + 0.00144 = 0.0024$$

Step 3: Calculate Cov(P,S)
$$Cov(P,S) = 0.60(2,800 - 2,580)(1.40 - 1.44) + 0.40(2,250 - 2,580)(1.50 - 1.44)$$
$$= 0.60(220)(-0.04) + 0.40(-330)(0.06)$$
$$= -5.28 + (-7.92) = -13.20$$

Step 4: Calculate exposure coefficient
$$b = \frac{Cov(P,S)}{Var(S)} = \frac{-13.20}{0.0024} = -5,500$$

**The exposure coefficient is -£5,500** (negative because P and S move in opposite directions).

**Part (b): Variance Attributable to Exchange Rate**

The exchange rate-related variance is:
$$b^2 \times Var(S) = (-5,500)^2 \times 0.0024 = 30,250,000 \times 0.0024 = 72,600 \text{ (\$)}^2$$

We can verify by calculating total Var(P):
$$Var(P) = 0.60(2,800 - 2,580)^2 + 0.40(2,250 - 2,580)^2$$
$$= 0.60(48,400) + 0.40(108,900) = 29,040 + 43,560 = 72,600 \text{ (\$)}^2$$

Since Var(P) = b²Var(S), there is no residual variance (Var(e) = 0), indicating all variability is exchange rate related.

**Part (c): Hedging**

To hedge, sell £5,500 forward (note: absolute value of b).

Wait - the exposure is negative, meaning P decreases when S increases. To hedge a negative exposure, you should **buy** pounds forward.

If F = $1.44/£ (expected spot rate):

| State | P ($) | Forward Gain: -5,500(F-S) | Hedged Value |
|-------|-------|---------------------------|--------------|
| Boom | 2,800 | -5,500(1.44-1.40) = -220 | 2,580 |
| Slowdown | 2,250 | -5,500(1.44-1.50) = +330 | 2,580 |

**Result:** Hedged position has constant value of $2,580 with zero variance.

---

### Problem 2: French Asset Exposure

**A U.S. firm holds an asset in France and faces the following scenario:**

| | State 1 | State 2 | State 3 | State 4 |
|---|---------|---------|---------|---------|
| Probability | 25% | 25% | 25% | 25% |
| Spot rate | $1.20/€ | $1.10/€ | $1.00/€ | $0.90/€ |
| P* | €1,500 | €1,400 | €1,300 | €1,200 |
| P | $1,800 | $1,540 | $1,300 | $1,080 |

**a. Compute the exchange exposure faced by the U.S. firm.**

**b. What is the variance of the dollar price of this asset if the U.S. firm remains unhedged against this exposure?**

**c. If the U.S. firm hedges against this exposure using a forward contract, what is the variance of the dollar value of the hedged position?**

---

**Solution:**

**Part (a): Exposure Coefficient**

Step 1: Calculate means
$$\bar{P} = 0.25(1,800 + 1,540 + 1,300 + 1,080) = 0.25(5,720) = \$1,430$$

$$\bar{S} = 0.25(1.20 + 1.10 + 1.00 + 0.90) = 0.25(4.20) = \$1.05$$

Step 2: Calculate Var(S)
$$Var(S) = 0.25[(1.20-1.05)^2 + (1.10-1.05)^2 + (1.00-1.05)^2 + (0.90-1.05)^2]$$
$$= 0.25[0.0225 + 0.0025 + 0.0025 + 0.0225] = 0.25(0.05) = 0.0125$$

Step 3: Calculate Cov(P,S)
$$Cov(P,S) = 0.25[(1,800-1,430)(1.20-1.05) + (1,540-1,430)(1.10-1.05)$$
$$+ (1,300-1,430)(1.00-1.05) + (1,080-1,430)(0.90-1.05)]$$
$$= 0.25[(370)(0.15) + (110)(0.05) + (-130)(-0.05) + (-350)(-0.15)]$$
$$= 0.25[55.5 + 5.5 + 6.5 + 52.5] = 0.25(120) = 30$$

Step 4: Calculate exposure coefficient
$$b = \frac{30}{0.0125} = €2,400$$

**The exposure coefficient is €2,400.**

**Part (b): Variance of Unhedged Position**

$$Var(P) = 0.25[(1,800-1,430)^2 + (1,540-1,430)^2 + (1,300-1,430)^2 + (1,080-1,430)^2]$$
$$= 0.25[136,900 + 12,100 + 16,900 + 122,500] = 0.25(288,400) = 72,100 \text{ (\$)}^2$$

**Part (c): Variance of Hedged Position**

Assume F = $1.05/€ (equal to expected spot rate)

Hedged position: HP = P + 2,400(F - S) = P + 2,400(1.05 - S)

| State | P | 2,400(1.05-S) | HP |
|-------|---|---------------|-----|
| 1 | 1,800 | 2,400(-0.15) = -360 | 1,440 |
| 2 | 1,540 | 2,400(-0.05) = -120 | 1,420 |
| 3 | 1,300 | 2,400(0.05) = 120 | 1,420 |
| 4 | 1,080 | 2,400(0.15) = 360 | 1,440 |

Mean HP = 0.25(1,440 + 1,420 + 1,420 + 1,440) = $1,430

$$Var(HP) = 0.25[(1,440-1,430)^2 + (1,420-1,430)^2 + (1,420-1,430)^2 + (1,440-1,430)^2]$$
$$= 0.25[100 + 100 + 100 + 100] = 100 \text{ (\$)}^2$$

**The hedged variance is $100, compared to unhedged variance of $72,100.**

Variance reduction: (72,100 - 100)/72,100 = 99.86%

---

### Problem 3: British Venture Capitalist

**Suppose you are a British venture capitalist holding a major stake in an e-commerce start-up in Silicon Valley. As a British resident, you are concerned with the pound value of your U.S. equity position. Assume that if the American economy booms in the future, your equity stake will be worth $1,000,000, and the exchange rate will be $1.40/£. If the American economy experiences a recession, on the other hand, your American equity stake will be worth $500,000, and the exchange rate will be $1.60/£. You assess that the American economy will experience a boom with a 70 percent probability and a recession with a 30 percent probability.**

**a. Estimate your exposure to the exchange risk.**

**b. Compute the variance of the pound value of your American equity position that is attributable to the exchange rate uncertainty.**

**c. How would you hedge this exposure? If you hedge, what is the variance of the pound value of the hedged position?**

---

**Solution:**

**Setup (from British perspective):**

| State | Probability | P$ (USD) | S ($/£) | P£ = P$/S |
|-------|-------------|----------|---------|-----------|
| Boom | 0.70 | $1,000,000 | $1.40/£ | £714,286 |
| Recession | 0.30 | $500,000 | $1.60/£ | £312,500 |

**Part (a): Exposure Coefficient**

For a British investor, we express exposure in terms of how the pound value changes with the exchange rate.

Using S' = £/$ (inverse rate):
- Boom: S' = £0.714/$
- Recession: S' = £0.625/$

Step 1: Calculate means
$$\bar{P}_{£} = 0.70(714,286) + 0.30(312,500) = 500,000 + 93,750 = £593,750$$

$$\bar{S'} = 0.70(0.714) + 0.30(0.625) = 0.500 + 0.188 = £0.688/\$$$

Step 2: Calculate Var(S')
$$Var(S') = 0.70(0.714 - 0.688)^2 + 0.30(0.625 - 0.688)^2$$
$$= 0.70(0.000676) + 0.30(0.003969) = 0.000473 + 0.001191 = 0.001664$$

Step 3: Calculate Cov(P£, S')
$$Cov(P_£, S') = 0.70(714,286 - 593,750)(0.714 - 0.688) + 0.30(312,500 - 593,750)(0.625 - 0.688)$$
$$= 0.70(120,536)(0.026) + 0.30(-281,250)(-0.063)$$
$$= 2,194 + 5,316 = 7,510$$

Step 4: Calculate exposure coefficient
$$b = \frac{7,510}{0.001664} = \$4,513,822$$

**The exposure is approximately $4.5 million.**

**Part (b): Variance Attributable to Exchange Rate**

$$b^2 \times Var(S') = (4,513,822)^2 \times 0.001664 = 33,893 \times 10^9 (£)^2$$

**Part (c): Hedging**

To hedge, sell $4,513,822 forward (or equivalently, buy pounds forward).

The hedge would stabilize the pound value of the position. With appropriate forward hedging, the variance would be reduced to the residual variance (Var(e)).

---

## Mini Case: Economic Exposure of Albion Computers PLC

### Problem Statement

Consider Case 3 of Albion Computers PLC discussed in the chapter. Now, assume that the pound is expected to depreciate to **$1.50** from the current level of $1.60 per pound. This implies that the pound cost of the imported part (Intel's microprocessors) is **£341** (= $512/$1.50). Other variables, such as the unit sales volume and the U.K. inflation rate, remain the same as in Case 3.

**a. Compute the projected annual cash flow in dollars.**

**b. Compute the projected operating gains/losses over the four-year horizon as the discounted present value of change in cash flows, which is due to the pound depreciation, from the benchmark case presented in Exhibit 9.6.**

**c. What actions, if any, can Albion take to mitigate the projected operating losses due to the pound depreciation?**

---

### Solution

**Given Information (from Case 3):**
- Selling price increases 8% to £1,080
- Local input cost increases 8% to £356
- Sales volume declines to 40,000 units
- New exchange rate: $1.50/£
- Imported input cost: £341 (= $512/$1.50)

**Part (a): Projected Annual Cash Flow**

**Unit Variable Cost:**
- Local inputs: £356
- Imported inputs: £341
- **Total: £697**

**Income Statement:**
| Item | Amount (£) |
|------|------------|
| Sales (40,000 × £1,080) | £43,200,000 |
| Variable costs (40,000 × £697) | (27,880,000) |
| Fixed overhead costs | (4,000,000) |
| Depreciation | (1,000,000) |
| **Net profit before tax** | **£10,320,000** |
| Income tax (50%) | (5,160,000) |
| Profit after tax | £5,160,000 |
| Add back depreciation | 1,000,000 |
| **Operating cash flow (£)** | **£6,160,000** |
| **Operating cash flow ($)** | **$9,240,000** |

**Part (b): Operating Gains/Losses**

**Benchmark cash flow:** $11,600,000 per year
**New cash flow:** $9,240,000 per year
**Annual shortfall:** $2,360,000

**Present Value (4 years at 15%):**

$$PV = 2,360,000 \times \frac{1-(1.15)^{-4}}{0.15} = 2,360,000 \times 2.855 = \$6,737,800$$

**Operating Loss:** Approximately **$6.74 million** in present value terms.

**Comparison with Case 3 ($1.40/£):**
| Scenario | Exchange Rate | Annual CF ($) | 4-Year PV ($) | Loss vs Benchmark |
|----------|---------------|---------------|---------------|-------------------|
| Benchmark | $1.60/£ | $11,600,000 | $33,118,000 | -- |
| Case 3 | $1.40/£ | $7,924,000 | $22,623,000 | -$10,495,000 |
| Mini Case | $1.50/£ | $9,240,000 | $26,380,000 | -$6,738,000 |

The smaller depreciation ($1.50 vs $1.40) results in smaller losses.

**Part (c): Mitigation Actions**

**Operational Hedges:**

1. **Flexible Sourcing**
   - Source microprocessors from non-U.S. suppliers
   - Negotiate pound-denominated contracts with Intel

2. **Production Relocation**
   - Consider moving some production to U.S.
   - Establish manufacturing in eurozone

3. **Market Diversification**
   - Expand sales to dollar-denominated markets
   - Reduce dependence on U.K. market

4. **Product Differentiation**
   - Invest in R&D for unique features
   - Create brand loyalty to support pricing power

5. **Cost Reduction**
   - Improve productivity to offset higher input costs
   - Automate production processes

**Financial Hedges:**

1. **Currency Options**
   - Buy pound put options to protect against further depreciation
   - Preserves upside if pound strengthens

2. **Forward Contracts**
   - Sell expected pound earnings forward
   - Lock in current exchange rates

3. **Dollar Borrowing**
   - Match dollar costs with dollar liabilities
   - Creates natural hedge

---

## Key Words Summary

| Term | Definition |
|------|------------|
| **Asset exposure** | Sensitivity of foreign-currency-denominated assets/liabilities to exchange rate changes |
| **Operating exposure** | Sensitivity of operating cash flows to exchange rate changes |
| **Exposure coefficient** | Regression coefficient measuring sensitivity to exchange rate |
| **Competitive effect** | Impact of FX changes on competitive position and local currency cash flows |
| **Conversion effect** | Impact of translating local currency at different exchange rate |
| **Elastic demand** | High price sensitivity; quantity changes significantly with price |
| **Exchange rate pass-through** | Degree to which FX changes are reflected in prices |
| **Flexible sourcing policy** | Ability to source inputs from different currency locations |
| **Financial hedging** | Using financial instruments to manage exposure |
| **Operational hedging** | Using business operations to manage exposure |
