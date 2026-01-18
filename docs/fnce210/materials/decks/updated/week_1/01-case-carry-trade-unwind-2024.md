# Case Study: The August 2024 Carry Trade Unwind
## FNCE210 Week 1 Supplementary Material

---

## Executive Summary

In early August 2024, global financial markets experienced one of the most dramatic volatility events since the COVID-19 pandemic. The trigger was an unexpected interest rate hike by the Bank of Japan (BOJ), which set off a rapid unwinding of the "yen carry trade" - a strategy that had grown to an estimated $250 billion to $4 trillion in size. This case illustrates fundamental concepts in international finance including interest rate parity, currency risk, and the interconnectedness of global markets.

---

## Background: The Yen Carry Trade

### What is a Carry Trade?

A carry trade involves:
1. **Borrowing** in a low-interest-rate currency (funding currency)
2. **Converting** to a higher-interest-rate currency
3. **Investing** in higher-yielding assets
4. **Profiting** from the interest rate differential (the "carry")

### Why the Japanese Yen?

For over two decades, Japan maintained the world's lowest interest rates:

| Period | BOJ Policy Rate | Context |
|--------|-----------------|---------|
| 1999-2006 | 0% - 0.5% | Post-bubble deflation |
| 2010-2016 | 0% - 0.1% | Global financial crisis response |
| 2016-2024 | -0.1% | Negative interest rate policy (NIRP) |

This made JPY the ideal "funding currency" - investors could borrow yen at near-zero cost.

### Typical Carry Trade Structure

```
EXAMPLE: USD/JPY Carry Trade (Pre-August 2024)

1. Borrow JPY 100 million at 0.1% interest
2. Convert to USD at 160 JPY/USD = $625,000
3. Invest in US T-bills at 5.25% = $32,812 annual return
4. Interest cost: JPY 100,000 = $625

Gross Carry = $32,812 - $625 = $32,187 (5.15% return)

RISK: If JPY appreciates 5%, entire profit wiped out
```

### The Size of the Trade

By mid-2024, the yen carry trade had grown enormously:
- **Conservative estimate:** $250 billion (BIS)
- **High estimate:** $4 trillion (JP Morgan/Reuters)
- USD/JPY reached 161 in July 2024 (33-year high)
- Investments flowed into US tech stocks, emerging markets

---

## The Trigger: July 31, 2024

### BOJ Rate Decision

On July 31, 2024, the Bank of Japan announced:
1. **Rate hike:** From 0-0.1% to 0.25% (larger than expected)
2. **Quantitative tightening:** Plan to reduce bond purchases
3. **Hawkish guidance:** Further hikes possible if inflation persists

### Market Expectations vs Reality

| Factor | Market Expected | BOJ Delivered |
|--------|-----------------|---------------|
| Rate hike | 0.1% or hold | 0.25% |
| QT timing | Gradual | Accelerated |
| Tone | Dovish | Hawkish |

### The Spark to the Fire

Simultaneously, US economic data released on August 2 showed:
- **July payrolls:** 114,000 (vs 175,000 expected)
- **Unemployment:** Rose to 4.3%
- **Fed signals:** Rate cuts coming (September 2024)

**Result:** Interest rate differential between US and Japan expected to NARROW.

---

## The Unwind: August 1-5, 2024

### Day-by-Day Timeline

**August 1 (Thursday):**
- BOJ decision sinks in
- USD/JPY falls from 150 to 148
- Nikkei drops 1.2%

**August 2 (Friday):**
- Weak US jobs report
- USD/JPY falls to 146
- US tech stocks sell off
- Nikkei down 5.8%

**August 5 (Monday) - "Black Monday":**
- USD/JPY crashes to 142
- **Nikkei plunges 12.4%** (worst since 1987)
- **VIX spikes to 65** (from 17, COVID-level fear)
- S&P 500 drops 3%
- Nasdaq-100 down 3.4%

### Currency Movements

| Currency Pair | July 31 | August 5 | Change |
|---------------|---------|----------|--------|
| USD/JPY | 150.00 | 142.00 | -5.3% |
| EUR/JPY | 163.00 | 155.00 | -4.9% |
| USD/MXN | 18.50 | 19.80 | +7.0% |
| USD/BRL | 5.60 | 5.85 | +4.5% |

**Pattern:** JPY (funding currency) appreciated; high-yielding EM currencies collapsed.

---

## The Mechanics of the Unwind

### Step 1: Initial Selling Pressure
- Hedge funds short JPY saw losses mounting
- Margin calls triggered forced liquidation
- Need to BUY JPY to cover positions

### Step 2: Asset Liquidation
- To buy JPY, investors SELL invested assets
- US tech stocks (highest gains) sold first
- "Sell winners to cover losers"

### Step 3: Feedback Loop
- JPY buying causes further appreciation
- More carry trades underwater
- More forced selling
- Volatility spike triggers risk-off

### Step 4: Contagion
- Japanese institutional investors (pension funds, insurers)
- Life insurers hedge FX exposure with options
- Risk rises = More hedging = More JPY buying

### Diagram: Feedback Loop
```
BOJ Rate Hike
     |
     v
JPY Appreciation
     |
     v
Carry Trade Losses -----> Forced JPY Buying
     |                           |
     v                           |
Asset Liquidation <--------------+
(US Tech, EM Assets)
     |
     v
Global Risk-Off
     |
     v
VIX Spike, Further Selling
```

---

## The Recovery: August 6-15, 2024

### BOJ Response

August 7, 2024: BOJ Deputy Governor Shinichi Uchida stated:
- "We won't raise rates during market instability"
- "We need to maintain monetary easing patiently"

### Market Stabilization

| Date | Nikkei | USD/JPY | VIX |
|------|--------|---------|-----|
| Aug 5 | -12.4% | 142 | 65 |
| Aug 6 | +10.2% | 144 | 38 |
| Aug 9 | +0.6% | 147 | 23 |
| Aug 15 | +3.8% | 149 | 16 |

### Carry Trade Estimate Post-Event

JP Morgan (August 9, 2024):
- Approximately 50-75% of carry trade unwound
- Remaining positions smaller, better hedged
- Risk appetite returning cautiously

---

## Lessons for International Finance

### 1. Interest Rate Parity in Action
The carry trade exists because Covered Interest Rate Parity (CIP) shows:

```
Forward Rate / Spot Rate = (1 + i_domestic) / (1 + i_foreign)
```

When the interest rate differential narrows unexpectedly, the currency adjustment is immediate and brutal.

### 2. Currency Risk Cannot Be Ignored
Even a "sure thing" carry trade (5%+ spread) can be destroyed by a 5% adverse currency move in days.

### 3. Leverage Amplifies Everything
Carry trades are typically leveraged 5-20x. A 5% currency move becomes a 25-100% loss on equity.

### 4. Safe Haven Status is Conditional
JPY is considered a "safe haven" currency. But in August 2024, it appreciated NOT because of risk-off flows, but because of FORCED UNWINDING. The mechanism matters.

### 5. Global Interconnectedness
A rate decision in Tokyo caused:
- Tech selloff in New York
- EM currency collapse in Mexico, Brazil, South Africa
- Volatility spike globally

Modern finance is a tightly coupled system.

---

## Discussion Questions

1. **IRP Application:** If Japan's interest rate is 0.25% and the US rate is 5.25%, what does IRP predict about the forward rate of USD/JPY?

2. **Risk Assessment:** Why might a hedge fund choose NOT to hedge the currency risk in a carry trade? What are the trade-offs?

3. **Central Bank Policy:** Was the BOJ's decision to halt rate hikes during the crisis the right move? What are the risks of such policy?

4. **Portfolio Implications:** If you managed a US pension fund with Japanese equity exposure, how would the August events change your hedging strategy?

5. **Safe Haven Analysis:** Does the August 2024 event support or contradict the "JPY as safe haven" thesis?

---

## Key Takeaways

| Concept | Application |
|---------|-------------|
| Carry Trade | Borrowing low-yield to invest in high-yield |
| Interest Rate Parity | Explains forward rates and arbitrage bounds |
| Currency Risk | Unhedged FX exposure can destroy returns |
| Leverage | Amplifies both gains and losses |
| Contagion | Financial markets are globally interconnected |
| Central Bank Communication | Words matter as much as actions |

---

## Sources

- Bank for International Settlements. "The market turbulence and carry trade unwind of August 2024." BIS Bulletin No. 90.
- Wellington Management. "The Yen Carry Trade Unwind." August 2024.
- Charles Schwab. "Carry Trade Unwind: Is It Really Over?" August 2024.
- Financial Study Association Groningen. "The Collapse of the Yen Carry Trade." September 2024.

---

*Case developed for FNCE210: International Financial Management*
*Version 1.0 - January 2025*
