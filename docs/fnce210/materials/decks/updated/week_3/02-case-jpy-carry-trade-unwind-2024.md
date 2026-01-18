# The August 2024 Yen Carry Trade Unwind
## FNCE210 Week 3 Supplementary Material

---

## Overview

In August 2024, global financial markets experienced one of the most violent episodes of volatility in years, triggered by the unwinding of the Japanese yen carry trade. On August 5, 2024, Japan's TOPIX index fell 12% in a single day—the worst decline since 1987—while the VIX volatility index briefly spiked to levels not seen since the COVID-19 pandemic. This case study examines the mechanics of the carry trade, what triggered its unwind, and the lessons for understanding Interest Rate Parity in practice.

---

## Part 1: Understanding the Carry Trade

### What is a Carry Trade?

**Definition:** A currency carry trade involves borrowing in a low-interest-rate currency and investing the proceeds in a higher-interest-rate currency or asset.

**Basic Mechanics:**
```
1. Borrow ¥10 million at 0.1% (JPY interest rate)
2. Convert to USD: ¥10M ÷ 150 = $66,667
3. Invest in US assets yielding 5.3%
4. After one year:
   - Earn: $66,667 × 5.3% = $3,533
   - Owe: ¥10M × 0.1% = ¥10,000
   - Net profit (if exchange rate unchanged): ~$3,466
```

### Why the Yen?

**Bank of Japan's Unique Position:**
| Factor | Detail |
|--------|--------|
| **Negative Rates** | BOJ maintained negative rates from 2016 to March 2024 |
| **QQE with YCC** | Quantitative easing + yield curve control |
| **Inflation Target** | Struggled to achieve 2% for decades |
| **Yen Depreciation** | From ¥115/$ (2021) to ¥160/$ (mid-2024) |

The BOJ was the only major central bank maintaining ultra-loose policy while others hiked rates aggressively in 2022-2023.

### Scale of the JPY Carry Trade

**Estimates of Position Size:**
| Source | Estimate |
|--------|----------|
| BIS Bulletin 90 | ¥40 trillion (~$250 billion) |
| Reuters/analysts | Up to $4 trillion (including leveraged positions) |
| IMF | Significant but not precisely quantified |

**Components:**
- Hedge fund positions (leveraged)
- Japanese institutional investors (pension funds, insurers)
- Retail investors ("Mrs. Watanabe")
- Corporate treasury operations

---

## Part 2: The Buildup (2022-2024)

### Rate Divergence

**Federal Reserve Tightening:**
| Date | Fed Funds Rate |
|------|----------------|
| March 2022 | 0.25-0.50% |
| December 2022 | 4.25-4.50% |
| July 2023 | 5.25-5.50% |
| Mid-2024 | 5.25-5.50% (peak) |

**Bank of Japan Holding:**
| Period | BOJ Policy Rate |
|--------|-----------------|
| 2016-March 2024 | -0.1% |
| March 2024 | 0-0.1% (first hike in 17 years) |
| July 2024 | 0.25% (surprise) |

**Interest Rate Differential:** Up to 5%+ at its widest

### Yen Weakness

**USD/JPY Exchange Rate:**
| Date | Rate |
|------|------|
| January 2022 | ¥115/$ |
| October 2022 | ¥150/$ (intervention) |
| January 2024 | ¥145/$ |
| July 2024 | ¥160/$ (multi-decade low) |

**Double Benefit for Carry Traders:**
1. Interest differential: +5% annually
2. Currency appreciation: +10-15% gains from yen weakness

### Why IRP Didn't Hold

**Interest Rate Parity Formula:**
```
F/S = (1 + i_$)/(1 + i_¥)
```

**Theoretical Prediction:**
If i_$ = 5.5% and i_¥ = 0%:
```
F/S = 1.055/1.000 = 1.055
Forward yen should be at 5.5% premium
```

**Actual Market Behavior:**
- Yen depreciated beyond forward rate predictions
- Carry trade profits exceeded theoretical IRP adjustment
- "Uncovered interest parity" was violated

**Why IRP Deviated:**
1. Risk appetite encouraged speculation
2. BOJ intervention uncertainty
3. Momentum trading amplified moves
4. Japanese capital outflows (structural)

---

## Part 3: The Trigger Events

### Week of July 29 - August 5, 2024

| Date | Event | Market Impact |
|------|-------|---------------|
| **July 10** | BOJ currency intervention | ¥ briefly strengthens |
| **July 31** | BOJ raises rate to 0.25% (surprise) | Carry trade pressure begins |
| **August 2** | US jobs report: 114K (below 175K expected) | Fed cut speculation surges |
| **August 5** | **TOPIX -12%, VIX spikes** | Full panic unwind |
| **August 6-7** | BOJ signals no imminent hikes | Partial recovery |

### The BOJ Surprise (July 31)

**What Markets Expected:**
- No rate change, or very gradual signaling
- Continued dovish guidance

**What BOJ Did:**
- Raised policy rate from 0.0-0.1% to 0.25%
- Announced QE tapering plan
- Governor Ueda signaled possible further hikes

**Immediate Impact:**
- USD/JPY: Fell from ¥153 to ¥149 within hours
- JGB 10-year yield: Rose to 1.05%
- Nikkei futures: Began falling

### The US Jobs Report (August 2)

**Report Details:**
| Metric | Actual | Expected |
|--------|--------|----------|
| Non-farm payrolls | 114,000 | 175,000 |
| Unemployment rate | 4.3% | 4.1% |

**Market Interpretation:**
- US economy slowing faster than expected
- Fed would cut rates sooner and deeper
- Rate differential with Japan narrowing rapidly

**Combined Effect:**
The BOJ hawkishness + US weakness = Double compression of the carry trade's profit thesis.

---

## Part 4: The Unwind (August 5, 2024)

### Market Carnage

**Equity Markets:**
| Index | One-Day Change | Note |
|-------|----------------|------|
| TOPIX | -12.2% | Worst since 1987 |
| Nikkei 225 | -12.4% | Worst since 1987 |
| S&P 500 | -3.0% | Significant but orderly |
| Nasdaq | -3.4% | Tech sold hard |

**Currency Markets:**
| Pair | Move (July 29 - Aug 5) |
|------|------------------------|
| USD/JPY | 153 → 144 (-6%) |
| EUR/JPY | 168 → 157 (-6.5%) |
| AUD/JPY | 103 → 94 (-9%) |

**Volatility:**
| Metric | Level | Comparison |
|--------|-------|------------|
| VIX | Briefly hit 65 | COVID high: 82 |
| JPY implied vol | 20%+ | Normal: 8-10% |

### The Mechanics of Unwind

**Step 1: Margin Calls**
- Carry trades used leverage (often 5-10x)
- Yen appreciation triggered margin calls
- Forced selling of USD assets to cover

**Step 2: Feedback Loop**
```
Yen strengthens → Carry trade losses → Forced unwind →
Buy yen to repay loans → Yen strengthens more → Repeat
```

**Step 3: Contagion**
- Japanese investors sold most liquid assets (US tech stocks)
- Correlation spike: Everything sold together
- Liquidity dried up in Asia morning session

### Who Was Hit

| Participant Type | Impact |
|------------------|--------|
| **Hedge Funds** | Major losses, some fund closures |
| **Japanese Retail** | "Mrs. Watanabe" positions stopped out |
| **Japanese Insurers** | Hedging costs spiked |
| **US Tech Stocks** | Sold as liquid source of cash |
| **EM Currencies** | Collateral damage from risk-off |

---

## Part 5: The Aftermath

### Stabilization

**BOJ Response (August 6-7):**
- Deputy Governor Uchida signaled no imminent rate hikes
- "We will not raise rates when markets are unstable"
- Effectively put a floor under markets

**Market Recovery:**
| Index | Aug 5 Low | Aug 6 Close | Recovery |
|-------|-----------|-------------|----------|
| TOPIX | -12.2% | +9.4% | Partial |
| Nikkei 225 | -12.4% | +10.2% | Partial |
| USD/JPY | 144 | 147 | Partial |

### Estimated Unwind

**JP Morgan Estimate (Mid-August 2024):**
- 65-75% of global carry trade positions unwound
- Remaining positions more defensively structured

**BIS Assessment:**
- "The market turbulence and carry trade unwind of August 2024"
- Episode highlighted risks of crowded positions
- Leverage amplified initial moves

---

## Part 6: Lessons for International Finance

### 1. Carry Trade ≠ Arbitrage

**Key Distinction:**
- Covered interest arbitrage: Risk-free (IRP enforces)
- Carry trade: Uncovered speculation (currency risk)

**The Difference:**
```
Covered: Lock in forward rate → Guaranteed profit if IRP violated
Carry: No hedge → Vulnerable to exchange rate moves
```

### 2. Interest Rate Parity in Practice

**IRP Relationship:**
```
F/S = (1 + i_$)/(1 + i_¥)

Forward premium on yen ≈ i_$ - i_¥
```

**Key Insight:**
The forward premium exists precisely because the market expects the carry trade to be "paid back" through currency moves. When it isn't (as in 2023-early 2024), the deviation eventually corrects—often violently.

### 3. Leverage Amplifies Everything

**Typical Carry Trade Leverage:**
| Strategy | Leverage |
|----------|----------|
| Institutional (hedge funds) | 5-10x |
| Retail (FX margin) | 10-25x |
| Options/derivatives | Effective leverage higher |

**Consequence:**
A 5% currency move against a 10x levered position = 50% loss.

### 4. Crowded Trades Are Dangerous

**Signs of Crowding:**
- Record short yen positions in futures
- Low implied volatility (complacency)
- Strong consensus view (yen will stay weak)
- Retail participation at elevated levels

**When Everyone Is on the Same Trade:**
Exit becomes impossible at the same time.

### 5. Policy Divergence Has Limits

**The Setup:**
- BOJ = Only major CB not hiking
- Fed, ECB, BOE = All at multi-decade high rates
- Divergence lasted ~2 years

**The Resolution:**
- Eventually, divergence narrows
- The longer the buildup, the more violent the unwind

---

## Part 7: Connecting to Course Concepts

### Interest Rate Parity (IRP)

**Formula:**
```
F/S = (1 + i_$)/(1 + i_¥)
```

**August 2024 Application:**
- Carry trade assumed yen would stay weak
- IRP predicted yen should strengthen (forward premium)
- Reality: Correction was delayed, then sudden

### Covered vs Uncovered Interest Parity

| Concept | Definition | August 2024 |
|---------|------------|-------------|
| **Covered IRP** | Forward rate reflects interest differential | Held throughout |
| **Uncovered IRP** | Spot rate will move to offset interest differential | Violated for years, then corrected |

### Forward Premium Puzzle

**Classic Puzzle:**
Research shows that high-interest-rate currencies tend to appreciate (opposite of IRP prediction).

**August 2024:**
The puzzle was "resolved" suddenly—the yen surged, consistent with IRP's long-run prediction.

### Market Efficiency

**Semi-Strong Form:**
If markets are efficient, carry trades shouldn't earn excess returns systematically.

**Reality:**
Carry trades are profitable on average, but with "negative skew"—small gains most of the time, occasional catastrophic losses.

---

## Discussion Questions

1. **IRP Violation:** If IRP predicts the forward premium should equal the interest differential, why did the yen carry trade remain profitable for so long (2022-2024)? What finally enforced IRP's prediction?

2. **Risk Management:** A hedge fund earned 15% annually from the yen carry trade in 2023. On August 5, 2024, it lost 60% in one day. How should carry trade risks be measured and managed?

3. **Central Bank Communication:** After August 5, the BOJ signaled it would pause rate hikes due to market instability. Is this appropriate monetary policy, or does it encourage excessive risk-taking?

4. **Contagion:** Japanese investors sold US tech stocks during the unwind. Why would a yen carry trade affect US equity markets? What does this suggest about global financial interconnections?

5. **Leverage:** Many retail carry traders used 10-25x leverage. Should regulators limit leverage in FX markets? What are the tradeoffs?

---

## Key Terms

| Term | Definition |
|------|------------|
| **Carry Trade** | Borrowing in low-rate currency, investing in high-rate currency/assets |
| **Uncovered Interest Parity** | Theory that exchange rates will move to offset interest differentials |
| **Margin Call** | Demand for additional collateral when position moves against trader |
| **Leverage** | Using borrowed funds to amplify positions |
| **VIX** | CBOE Volatility Index, measure of expected S&P 500 volatility |
| **Crowded Trade** | Position held by many market participants simultaneously |
| **Negative Skew** | Return distribution with frequent small gains but rare large losses |

---

## Sources

### Official Publications

- Bank for International Settlements. "BIS Bulletin No. 90: The market turbulence and carry trade unwind of August 2024." https://www.bis.org/publ/bisbull90.pdf

- AMRO Asia. "Analytical Note: Understanding Currency Carry Trades." https://amro-asia.org/wp-content/uploads/2024/12/20241219-Analytical_Note_Carry_Trade.pdf

### Market Analysis

- Wellington Management. "The yen carry trade unwind." https://www.wellington.com/en-us/institutional/insights/the-yen-carry-trade-unwind

- Charles Schwab. "Yen-Carry Anniversary Nears, but Worries Fade." https://www.schwab.com/learn/story/yen-carry-anniversary-nears-but-worries-fade

- J.P. Morgan Private Bank. "Amid rate cuts, do carry trades still work." https://privatebank.jpmorgan.com/eur/en/insights/markets-and-investing/amid-rate-cuts-do-carry-trades-still-work

### News Sources

- CNBC. "Carry trade unwind could replicate August mayhem." https://www.cnbc.com/2024/09/09/carry-trade-unwind-could-replicate-august-mayhem-suggests-bks-lein.html

- Financial Study Association Groningen. "The Collapse of the Yen Carry Trade." https://fsgjournal.nl/article/2024-09-25-the-collapse-of-the-yen-carry-trade

---

**Document Version:** 1.0
**Created:** January 2026
**Prepared for:** FNCE210 Week 3 Supplementary Materials

