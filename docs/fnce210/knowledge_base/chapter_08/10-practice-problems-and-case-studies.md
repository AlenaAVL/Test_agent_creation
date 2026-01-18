# Practice Problems and Case Studies

## Part 1: End-of-Chapter Questions

### Question 1
**How would you define transaction exposure? How is it different from economic exposure?**

**Answer Framework**:
- Transaction exposure: Sensitivity of realized domestic currency values of contractual cash flows denominated in foreign currencies to unexpected exchange rate changes
- Economic exposure: Extent to which firm value is affected by unanticipated exchange rate changes
- Key difference: Transaction exposure is about specific contracts; economic exposure is about overall firm value and competitive position

### Question 2
**Discuss and compare hedging transaction exposure using the forward contract versus money market instruments. When do alternative hedging approaches produce the same result?**

**Answer Framework**:
- Forward: Sell (buy) FC receivable (payable) forward
- Money market: Borrow (lend) in FC, convert spot, invest (borrow) in DC
- Same result when: Interest Rate Parity holds exactly
- IRP formula: F/S = (1 + i_d)/(1 + i_f)

### Question 3
**Discuss and compare the costs of hedging by forward contracts and options contracts.**

**Answer Framework**:
- Forward: No upfront cost; opportunity cost if FC moves favorably
- Options: Upfront premium required; preserves upside potential
- Trade-off: Certainty vs. flexibility

### Question 4
**What are the advantages of a currency options contract as a hedging tool compared with the forward contract?**

**Answer Framework**:
- Options provide right, not obligation
- Preserve upside potential
- Limit downside risk
- Ideal for contingent exposure
- Flexible - can choose exercise price

### Question 5
**Suppose your company has purchased a put option on the euro to manage exchange exposure associated with an account receivable denominated in that currency. In this case, your company can be said to have an "insurance" policy on its receivable. Explain in what sense this is so.**

**Answer Framework**:
- Premium = insurance premium paid upfront
- Exercise price = minimum guaranteed value
- If EUR depreciates: exercise option (collect on insurance)
- If EUR appreciates: let expire (no claim needed)
- Insurance analogy: protection against adverse outcomes while retaining beneficial outcomes

### Question 6
**Recent surveys of corporate exchange risk management practices indicate that many U.S. firms simply do not hedge. How would you explain this result?**

**Answer Framework**:
- Perfect market arguments: shareholders can hedge themselves
- Cost considerations: hedging has transaction costs
- Natural hedges: offsetting exposures
- Competitive considerations: competitors don't hedge
- Belief that currencies are unpredictable (random walk)

### Question 7
**Should a firm hedge? Why or why not?**

**Answer Framework**:
- Arguments FOR: Information asymmetry, differential transaction costs, default costs, progressive taxes
- Arguments AGAINST: Shareholder redundancy, only systematic risk matters
- Empirical evidence: Hedging adds 2-5% to firm value
- Conclusion: Market imperfections justify corporate hedging

### Question 8
**Using an example, discuss the possible effect of hedging on a firm's tax obligations.**

**Answer Framework**:
- Progressive tax example: 20% on first $10M, 40% on excess
- Firm A (unhedged): $15M or $5M with equal probability
- Expected tax = 1/2($4M) + 1/2($1M) = $2.5M
- Firm B (hedged): Certain $10M, tax = $2M
- Tax savings from hedging = $0.5M

### Question 9
**Explain contingent exposure and discuss the advantages of using currency options to manage this type of currency exposure.**

**Answer Framework**:
- Definition: Uncertain exposure (may or may not materialize)
- Example: Bidding situations
- Why options: Provide flexibility to handle both outcomes
- Forward problem: Creates new exposure if bid rejected
- Options advantage: Maximum loss limited to premium

### Question 10
**Explain cross-hedging and discuss the factors determining its effectiveness.**

**Answer Framework**:
- Definition: Hedge position in one currency using position in another
- Example: Hedge Korean won using yen derivatives
- Effectiveness factors: Correlation stability and strength
- Applications: Minor Asian currencies with JPY, European with EUR
- Also: Commodity futures for commodity-exporting country currencies

---

## Part 2: Numerical Problems

### Problem 1: Cray Research - Forward Hedge Analysis

**Given**:
- Cray Research sold a supercomputer to Max Planck Institute in Germany
- Invoice: EUR 10 million payable in six months
- Six-month forward rate: $1.10/EUR
- FX adviser prediction: spot rate likely to be $1.05/EUR in six months

**Questions**:

**(a) What is the expected gain/loss from a forward hedge?**

```
Forward proceeds = EUR 10M x $1.10/EUR = $11,000,000
Expected spot proceeds = EUR 10M x $1.05/EUR = $10,500,000
Expected gain from forward hedge = $11,000,000 - $10,500,000 = $500,000
```

**(b) Would you recommend hedging?**

Yes, because:
- Expected gain is positive ($500,000)
- Forward eliminates uncertainty
- Expected spot rate < Forward rate (Scenario 2 from chapter)

**(c) If future spot rate forecast equals forward rate, would you recommend hedging?**

Yes, because:
- Expected gain/loss = $0
- But hedging eliminates exchange risk
- Risk-averse firm should hedge (free insurance)

**(d) If future spot rate forecast is $1.17/EUR, would you recommend hedging?**

Depends on risk tolerance:
- Forward proceeds: $11,000,000
- Expected unhedged: EUR 10M x $1.17 = $11,700,000
- Expected opportunity cost: $700,000
- Trade-off: Certainty vs. expected higher proceeds
- More risk-averse firms should still hedge

---

### Problem 2: IBM - Money Market Hedge for Payables

**Given**:
- IBM purchased computer chips from NEC (Japan)
- Invoice: JPY 250 million payable in three months
- Spot rate: JPY 105/$
- Three-month forward rate: JPY 100/$
- U.S. interest rate: 8% p.a.
- Japan interest rate: 7% p.a.

**(a) Explain the money market hedge process and compute dollar cost**

**Step 1: Calculate amount to invest in yen**
```
PV of payable = JPY 250,000,000 / (1 + 0.07/4)
              = JPY 250,000,000 / 1.0175
              = JPY 245,700,246
```

**Step 2: Calculate dollar amount needed to buy yen**
```
Dollar amount = JPY 245,700,246 / (JPY 105/$)
              = $2,340,002
```

**Step 3: Borrow this amount in dollars (or use available funds)**

**Step 4: Calculate future value of dollar cost**
```
Dollar cost = $2,340,002 x (1 + 0.08/4)
            = $2,340,002 x 1.02
            = $2,386,802
```

**Guaranteed dollar cost with money market hedge: $2,386,802**

**(b) Cash flow analysis**

| Transaction | Current | At Maturity |
|-------------|---------|-------------|
| Borrow dollars | +$2,340,002 | -$2,386,802 |
| Buy yen spot | -$2,340,002 / +JPY 245,700,246 | |
| Invest in Japan | -JPY 245,700,246 | +JPY 250,000,000 |
| Pay NEC | | -JPY 250,000,000 |
| **Net** | **0** | **-$2,386,802** |

---

### Problem 3: Swiss Franc Call Option

**Given**:
- Trip to Geneva in three months
- Expected cost: CHF 5,000
- Spot rate: $0.60/CHF
- Three-month forward rate: $0.63/CHF
- Call option: Exercise price $0.64/CHF, premium $0.05/CHF
- U.S. interest rate: 6% p.a.
- Swiss interest rate: 4% p.a.

**(a) Expected dollar cost with call option hedge**

Option premium cost at maturity:
```
= CHF 5,000 x $0.05/CHF x (1 + 0.06/4)
= $250 x 1.015
= $253.75
```

If spot rate = $0.63/CHF (expected = forward rate):
- Spot < Exercise price, so don't exercise
- Buy CHF at spot: CHF 5,000 x $0.63 = $3,150
- Total cost: $3,150 + $253.75 = **$3,403.75**

**(b) Dollar cost with forward hedge**
```
= CHF 5,000 x $0.63/CHF = $3,150
```

**(c) Break-even spot rate**

Set forward cost equal to options cost (when exercising):
```
$3,150 = (CHF 5,000 x $0.64) + $253.75
```
Wait - this doesn't work because $3,200 + $253.75 > $3,150

Set forward cost equal to options cost (when NOT exercising):
```
$3,150 = (CHF 5,000 x S_T*) + $253.75
CHF 5,000 x S_T* = $2,896.25
S_T* = $0.5793/CHF
```

**(d) Graphical illustration**

At S_T < $0.5793: Options better (lower cost)
At S_T > $0.5793: Forward better (lower cost)
At S_T > $0.64: Options cost capped at $3,200 + $253.75 = $3,453.75

---

### Problem 4: Boeing - Forward vs. Money Market Comparison

**Given**:
- Boeing sold a Boeing 737 to Air France
- Invoice: EUR 20 million payable in one year
- Spot rate: $1.05/EUR
- One-year forward rate: $1.10/EUR
- U.S. interest rate: 6% p.a.
- France interest rate: 5% p.a.

**(a) Compare forward hedge and money market hedge**

**Forward Hedge**:
```
Dollar proceeds = EUR 20M x $1.10/EUR = $22,000,000
```

**Money Market Hedge**:
```
Borrow EUR = EUR 20,000,000 / 1.05 = EUR 19,047,619
Convert to USD = EUR 19,047,619 x $1.05/EUR = $20,000,000
Invest at 6% = $20,000,000 x 1.06 = $21,200,000
```

**Recommendation**: Forward hedge is better ($22,000,000 > $21,200,000)

**(b) Break-even forward rate**

Set the two equal:
```
F x EUR 20M = (EUR 20M / 1.05) x $1.05 x 1.06
F x EUR 20M = $21,200,000
F = $1.06/EUR
```

At forward rate of $1.06/EUR, Boeing would be indifferent.

---

### Problem 5: Baltimore Machinery - Free Option

**Given**:
- Baltimore sold drilling machine to Swiss firm
- Choice: Pay $10,000 OR CHF 15,000 in three months

**(a) Implied exercise rate**
```
Implied rate = $10,000 / CHF 15,000 = $0.6667/CHF
```
This is a call option on USD (or put option on CHF) with exercise price $0.6667/CHF.

**(b) If spot rate = $0.62/CHF, which currency will Swiss firm choose?**

```
Cost in CHF: CHF 15,000 x $0.62/CHF = $9,300
Cost in USD: $10,000
```
Swiss firm chooses CHF payment (cheaper at $9,300)

Value of free option for Swiss client:
```
= $10,000 - $9,300 = $700
```

**(c) Best way for Baltimore to deal with exposure**

- Recognize the implicit option given to customer
- Price it into the contract
- Consider hedging the worst-case scenario

---

### Problem 6: Princess Cruise Company - Options vs. Forward

**Given**:
- PCC purchased ship from Mitsubishi Heavy Industry
- Invoice: JPY 500 million payable in one year
- Spot rate: JPY 124/$
- One-year forward rate: JPY 110/$
- U.S. interest rate: 8% p.a.
- Japan interest rate: 5% p.a.
- Call option: Strike $0.0081/JPY (= JPY 123.46/$), premium $0.00014/JPY

**(a) Future dollar costs using money market and forward hedges**

**Forward Hedge**:
```
Dollar cost = JPY 500,000,000 / (JPY 110/$) = $4,545,455
```

**Money Market Hedge**:
```
PV of payable = JPY 500M / 1.05 = JPY 476,190,476
Buy yen spot = JPY 476,190,476 / (JPY 124/$) = $3,840,245
Future value = $3,840,245 x 1.08 = $4,147,465
```

**(b) Expected dollar cost with options hedge**

Option premium at maturity:
```
= JPY 500M x $0.00014/JPY x 1.08 = $75,600
```

If forward rate is best predictor:
- Spot = JPY 110/$ = $0.00909/JPY
- Exercise price = $0.0081/JPY
- Since spot > exercise, exercise the option

Cost when exercising:
```
= JPY 500M x $0.0081/JPY + $75,600
= $4,050,000 + $75,600
= $4,125,600
```

**(c) Break-even spot rate**

Set forward cost equal to options cost (when exercising):
```
$4,545,455 = JPY 500M x $0.0081 + $75,600
```
This gives: $4,545,455 = $4,125,600 (not equal)

The forward cost is higher, so need to find when NOT exercising equals forward:
```
$4,545,455 = JPY 500M x S_T + $75,600
S_T = ($4,545,455 - $75,600) / JPY 500M
S_T = $0.008940/JPY = JPY 111.86/$
```

---

## Part 3: Mini Case - Airbus' Dollar Exposure

### Situation

Airbus sold an A400 aircraft to Delta Airlines (U.S. company) and billed **$30 million** payable in **six months**.

### Market Data

| Parameter | Value |
|-----------|-------|
| Current spot rate | $1.05/EUR |
| Six-month forward rate | $1.10/EUR |
| Put option on USD | Strike EUR 0.95/$, Premium EUR 0.02/$ |
| Euro zone interest rate | 2.5% p.a. |
| U.S. interest rate | 3.0% p.a. |

### Question 1: Forward Hedge Euro Proceeds

Airbus will receive $30 million and needs to convert to euros.

**Sell $30 million forward**:
```
Euro proceeds = $30,000,000 / ($1.10/EUR)
              = $30,000,000 x (EUR 0.909/$)
              = EUR 27,272,727
```

**Guaranteed euro proceeds: EUR 27,272,727**

### Question 2: Money Market Hedge

**Action required**:
1. Borrow dollars
2. Convert to euros at spot
3. Invest in euro zone

**Step-by-step**:
```
PV of receivable = $30,000,000 / (1 + 0.03/2)
                 = $30,000,000 / 1.015
                 = $29,556,650

Convert at spot = $29,556,650 / $1.05/EUR
                = EUR 28,149,191

Invest at euro rate = EUR 28,149,191 x (1 + 0.025/2)
                    = EUR 28,149,191 x 1.0125
                    = EUR 28,501,056
```

**Guaranteed euro proceeds: EUR 28,501,056**

### Question 3: Options Hedge - Expected Euro Proceeds

**Option details**:
- Put on USD with strike EUR 0.95/$ (Airbus will sell USD)
- Premium: EUR 0.02/$ = EUR 0.02 x $30,000,000 = EUR 600,000

**Option cost at maturity**:
```
= EUR 600,000 x (1 + 0.025/2)
= EUR 600,000 x 1.0125
= EUR 607,500
```

**If forward rate is best predictor of future spot**:
- Expected spot: $1.10/EUR = EUR 0.909/$
- Strike: EUR 0.95/$
- Since EUR 0.95/$ > EUR 0.909/$, exercise the put

**Euro proceeds when exercising**:
```
= $30,000,000 x EUR 0.95/$ - EUR 607,500
= EUR 28,500,000 - EUR 607,500
= EUR 27,892,500
```

**Expected euro proceeds with options: EUR 27,892,500**

### Question 4: Break-Even - Options vs. Money Market

Set options proceeds (when exercising) equal to money market proceeds:
```
$30M x EUR 0.95/$ - EUR 607,500 = EUR 28,501,056
$30M x EUR 0.95/$ = EUR 29,108,556
```
This doesn't solve for spot rate directly since we're exercising.

Set options proceeds (when NOT exercising) equal to money market:
```
$30M x S_T - EUR 607,500 = EUR 28,501,056
$30M x S_T = EUR 29,108,556
S_T = EUR 0.9703/$
```

**Break-even spot rate: EUR 0.9703/$ (or $1.031/EUR)**

If expected spot < EUR 0.9703/$, money market hedge is better.
If expected spot > EUR 0.9703/$, options hedge is better.

---

## Part 4: Case Application - Richard May's Options

### Background

Richard May, Assistant Treasurer at American Digital Graphics (ADG), is evaluating currency hedging options for:
1. **Euro dividend receivable**: EUR 900,000 expected September 15 from ADG Germany
2. **Yen payable**: JPY 2.4 billion (300,000 chips x JPY 8,000) due June 10

### Key Decisions

**For EUR Receivable**:
- Consider put options on EUR
- Compare with forward hedge
- Evaluate premium costs vs. protection

**For JPY Payable**:
- Consider call options on JPY
- Compare with forward hedge
- Evaluate timing and cost

### Analysis Framework

1. Calculate forward hedge outcomes
2. Calculate money market hedge outcomes
3. Evaluate options at various strike prices
4. Consider break-even rates
5. Factor in ADG's risk tolerance and currency views

### When Options Are Superior

May should recommend options when:
- Exposure is contingent
- Strong view on favorable currency movement
- Flexibility is valued
- Premium cost is acceptable relative to exposure size

---

## Key Takeaways from Practice Problems

1. **Always calculate all alternatives** before recommending a hedge
2. **Break-even analysis** provides objective comparison criteria
3. **Consider firm-specific factors** (risk tolerance, currency views, liquidity needs)
4. **Options are not always better** - premium cost may outweigh benefits
5. **Money market and forward** should produce similar results under IRP
6. **Watch the direction** - receivables use puts; payables use calls
