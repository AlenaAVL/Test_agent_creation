# Currency Options Markets

## Overview of Currency Options Markets

Currency options trade in two primary venues:
1. **Over-the-Counter (OTC)** market - customized contracts between banks and clients
2. **Exchange-traded** market - standardized contracts on organized exchanges

---

## Over-the-Counter (OTC) Options Market

### Historical Development

Prior to 1982, **all currency option contracts were over-the-counter options** written by:
- International banks
- Investment banks
- Brokerage houses

### Characteristics of OTC Options

| Feature | Description |
|---------|-------------|
| **Customization** | Tailor-made according to buyer's specifications |
| **Maturity length** | Customized to client needs |
| **Exercise price** | Set to meet specific requirements |
| **Contract amount** | Specified by client |
| **Minimum size** | Generally at least **$1,000,000** of currency |
| **Style** | Typically **European style** |

### Common OTC Option Currencies

**Primary currencies** (most frequently traded):
- U.S. dollar (USD)
- Euro (EUR)
- British pound (GBP)
- Japanese yen (JPY)
- Canadian dollar (CAD)
- Swiss franc (CHF)

Options are also available on **less actively traded currencies**.

### OTC Market Volume

According to the **Bank for International Settlements**, in 2019 the average daily OTC options trading volume was **$294 billion**.

**Comparison**: Exchange-traded currency option volume is **negligible** by comparison.

### Regulatory Status

OTC currency options are **not exempt** from regulation as "swaps" under the **Dodd-Frank Act** (unlike exchange-traded options and currency futures).

---

## Exchange-Traded Options: PHLX

### History

In **December 1982**, the **Philadelphia Stock Exchange (PHLX)** began trading options on foreign currency, becoming the first exchange to offer currency options.

In **2008**, the PHLX was acquired by the **NASDAQ OMX Group**.

### PHLX World Currency Options

Currently, the PHLX trades **World Currency Options** on seven currencies:

---

## Exhibit 7.5: PHLX World Currency Options Specifications

| Currency | Contract Size |
|----------|---------------|
| Australian dollar | AUD 10,000 |
| British pound | GBP 10,000 |
| Canadian dollar | CAD 10,000 |
| Euro | EUR 10,000 |
| Japanese yen | JPY 1,000,000 |
| New Zealand dollar | NZD 10,000 |
| Swiss franc | CHF 10,000 |

---

### PHLX Contract Specifications

| Feature | Specification |
|---------|--------------|
| **Settlement** | Cash settlement in U.S. dollars |
| **Expiration cycle** | March, June, September, December |
| **Additional expirations** | Two near-term months (6 expirations always trading) |
| **Option style** | European style |
| **Settlement date** | Saturday following the third Friday of expiration month |
| **Last trading day** | Third Friday of the expiration month |
| **Trading hours** | 9:30 A.M. to 4:00 P.M. Philadelphia time |

### Regulatory Status

As an **exchange-traded derivative**, PHLX options are **exempt** from regulation as "swaps" under the Dodd-Frank Act (similar to currency futures).

---

## Currency Futures Options (CME)

### Overview

The **CME Group** trades **European style options** on several of the currency futures contracts it offers.

### Key Feature

With futures options, the **underlying asset is a futures contract** on the foreign currency instead of the physical currency. **One futures contract underlies one options contract**.

### Contract Specifications

| Feature | Specification |
|---------|--------------|
| **Underlying** | Currency futures contract |
| **Option style** | European |
| **Exercise result (call buyer/put writer)** | Long futures position |
| **Exercise result (put buyer/call writer)** | Short futures position |

### Expiration Cycles

Most CME futures options trade with expirations in:
- **March, June, September, December** expiration cycle (matching underlying futures)
- **Three serial noncycle months**

### Trading Schedule Example

In January, the following options would trade:

| Options Expiring | Underlying Futures |
|------------------|-------------------|
| January, February, March | March futures contract |
| April, June | June futures contract |
| September | September futures contract |
| December | December futures contract |

### Important Dates

- **Options expire**: Second business day prior to the third Wednesday of the options contract month
- **Trading hours**: Sunday through Friday on GLOBEX system, 5:00 P.M. to 4:00 P.M. Chicago time the next day

### Exercise Outcomes

#### If Call Option is Exercised:
- **Call buyer** receives: Long futures position
- **Call writer** receives: Short futures position

#### If Put Option is Exercised:
- **Put buyer** receives: Short futures position
- **Put writer** receives: Long futures position

#### After Exercise

If the resulting futures position is **not offset prior to futures expiration date**:
- Long futures position: Receipt of underlying currency required
- Short futures position: Delivery of underlying currency required

### Why Futures Options Behave Like Physical Currency Options

Options on currency futures behave very similarly to options on the physical currency because the **futures price converges to the spot price** as the futures contract nears maturity.

---

## Exhibit 7.6: PHLX World Currency Options Quotations (March 25, 2019)

### Japanese Yen Options
**Contract**: JPY 1,000,000; 100ths of a cent per unit
**Spot rate**: 110.07 (cents per 100 yen)

| Strike | Expiration | Call Premium | Put Premium |
|--------|------------|--------------|-------------|
| 109 | Jun | 1.56 | 1.30 |
| 110 | Jun | 1.05 | 1.78 |
| 111 | Jun | 0.66 | 2.38 |
| 112 | Jun | 0.39 | 3.10 |
| 109 | Sep | 1.86 | 2.32 |
| 110 | Sep | 1.40 | 2.89 |
| 111 | Sep | 1.03 | 3.53 |
| 112 | Sep | 0.74 | 4.24 |

### Euro Options
**Contract**: EUR 10,000; cents per unit
**Spot rate**: 113.14 (cents per EUR)

| Strike | Expiration | Call Premium | Put Premium |
|--------|------------|--------------|-------------|
| 111 | Jun | 3.41 | 0.41 |
| 111.5 | Jun | 3.01 | 0.50 |
| 112 | Jun | 2.63 | 0.62 |
| 112.5 | Jun | 2.28 | 0.75 |
| 113 | Jun | 1.94 | 0.91 |
| 111 | Sep | 4.54 | 0.72 |
| 112 | Sep | 3.78 | 0.94 |
| 113 | Sep | 3.09 | 1.23 |
| 114 | Sep | 2.47 | 1.59 |
| 115 | Sep | 1.92 | 2.04 |

**Source**: Quotations obtained from Investing.com, www.investing.com, March 25, 2019.

---

## Reading Options Quotations

### Understanding the Quote Format

Each options quotation includes:
- **Strike price**: The exercise price (in cents per unit of foreign currency)
- **Expiration**: The contract month
- **Call premium**: Price to buy the call option (in cents per unit)
- **Put premium**: Price to buy the put option (in cents per unit)

### Example: 112 Sep EUR Call

From Exhibit 7.6:
- Strike price: 112 cents per EUR
- Expiration: September 2019
- Call premium: 3.78 cents per EUR

**Contract cost calculation**:
```
Premium = 3.78 cents/EUR x EUR 10,000 = $378.00
```

### Example: 112 Sep EUR Put

From Exhibit 7.6:
- Strike price: 112 cents per EUR
- Expiration: September 2019
- Put premium: 0.94 cents per EUR

**Contract cost calculation**:
```
Premium = 0.94 cents/EUR x EUR 10,000 = $94.00
```

---

## Comparing Options Markets

### OTC vs. Exchange-Traded Options

| Feature | OTC Options | Exchange-Traded (PHLX/CME) |
|---------|-------------|---------------------------|
| **Contract size** | Customized (min ~$1M) | Standardized |
| **Strike prices** | Customized | Fixed intervals |
| **Expiration dates** | Customized | Standardized |
| **Style** | Typically European | European (PHLX) or European (CME futures options) |
| **Counterparty risk** | Exists | Eliminated via clearinghouse |
| **Liquidity** | Depends on dealer | Generally higher for active contracts |
| **Regulatory status** | Subject to Dodd-Frank | Exempt from Dodd-Frank |
| **Volume** | ~$294B daily (2019) | Negligible by comparison |

### PHLX vs. CME Options

| Feature | PHLX | CME |
|---------|------|-----|
| **Underlying** | Physical currency | Currency futures |
| **Settlement** | Cash in USD | Futures position |
| **Contract sizes** | Smaller (10,000 units) | Larger (matches futures) |
| **Trading hours** | 9:30 AM - 4:00 PM Phila | Nearly 24-hour (GLOBEX) |

---

## Key Takeaways

1. **OTC market dominates** currency options trading by volume ($294B daily)
2. **PHLX** trades European-style options on physical currency for 7 currencies
3. **CME** trades European-style options on currency futures contracts
4. **Exchange-traded options** offer standardization and no counterparty risk
5. **Futures options** result in futures positions upon exercise
6. **Price convergence** makes futures options behave like physical currency options
7. **Dodd-Frank** exempts exchange-traded options but not OTC options
