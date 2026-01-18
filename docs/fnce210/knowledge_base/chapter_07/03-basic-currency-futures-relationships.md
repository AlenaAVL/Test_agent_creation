# Basic Currency Futures Relationships

## Reading Futures Quotations

### Understanding the Quote Format

For each delivery month for each currency, futures quotations show:
- **Opening price** quotation
- **High** and **low** quotes for the trading day
- **Settlement price** (closing price)
- **Open interest**

Each price is presented in **American terms**, i.e., F($/f) - dollars per unit of foreign currency.

**Note**: We use the same symbol **F** for futures prices as for forward prices because they are priced similarly using Interest Rate Parity.

---

## Exhibit 7.3: CME Group Currency Futures Contract Quotations (April 3, 2019)

### Japanese Yen (CME) - JPY 12,500,000; $ per 100 JPY

| Month | Open | High | Low | Settle | Change | Open Interest |
|-------|------|------|-----|--------|--------|---------------|
| June | 0.90320 | 0.90440 | 0.90135 | 0.90230 | -0.00070 | 153,601 |
| Sept | 0.91005 | 0.91005 | 0.90840 | 0.90875 | -0.00070 | 292 |

### Canadian Dollar (CME) - CAD 100,000; $ per CAD

| Month | Open | High | Low | Settle | Change | Open Interest |
|-------|------|------|-----|--------|--------|---------------|
| June | 0.75125 | 0.75350 | 0.75030 | 0.75110 | 0.00045 | 144,458 |
| Sept | 0.75500 | 0.75500 | 0.75260 | 0.75265 | 0.00045 | 3,190 |

### British Pound (CME) - GBP 62,500; $ per GBP

| Month | Open | High | Low | Settle | Change | Open Interest |
|-------|------|------|-----|--------|--------|---------------|
| June | 1.3182 | 1.3245 | 1.3169 | 1.3206 | 0.0043 | 144,222 |
| Sept | 1.3243 | 1.3298 | 1.3238 | 1.3263 | 0.0043 | 671 |

### Swiss Franc (CME) - CHF 125,000; $ per CHF

| Month | Open | High | Low | Settle | Change | Open Interest |
|-------|------|------|-----|--------|--------|---------------|
| June | 1.0090 | 1.0118 | 1.0083 | 1.0093 | 0.0006 | 73,541 |
| Sept | 1.0169 | 1.0181 | 1.0159 | 1.0179 | 0.0006 | 42 |

### Australian Dollar (CME) - AUD 100,000; $ per AUD

| Month | Open | High | Low | Settle | Change | Open Interest |
|-------|------|------|-----|--------|--------|---------------|
| June | 0.7080 | 0.7141 | 0.7065 | 0.7128 | 0.0054 | 148,024 |
| Sept | 0.7094 | 0.7149 | 0.7083 | 0.7141 | 0.0054 | 322 |

### Mexican Peso (CME) - MXN 500,000; $ per MXN

| Month | Open | High | Low | Settle | Change | Open Interest |
|-------|------|------|-----|--------|--------|---------------|
| June | 0.05142 | 0.05171 | 0.05134 | 0.05143 | 0.0000 | 227,270 |

### Euro (CME) - EUR 125,000; $ per EUR

| Month | Open | High | Low | Settle | Change | Open Interest |
|-------|------|------|-----|--------|--------|---------------|
| June | 1.12720 | 1.13260 | 1.12720 | 1.13100 | 0.00405 | 480,009 |
| Sept | 1.13610 | 1.14100 | 1.13610 | 1.13955 | 0.00405 | 8,844 |

### Cross-Rate Futures

| Contract | Month | Open | High | Low | Settle | Change | Open Interest |
|----------|-------|------|------|-----|--------|--------|---------------|
| EUR/JPY (ICE-US) EUR 125,000; JPY per EUR | June | 124.80 | 125.52 | 124.68 | 125.35 | 0.55 | 24,228 |
| EUR/GBP (ICE-US) EUR 125,000; GBP per EUR | June | 0.85485 | 0.85800 | 0.85245 | 0.85645 | 0.00030 | 27,741 |
| EUR/GBP (ICE-US) EUR 125,000; GBP per EUR | Sept | - | 0.85940 | 0.85740 | 0.85920 | 0.00025 | 5 |
| EUR/CHF (ICE-US) EUR 125,000; CHF per EUR | June | 1.1174 | 1.1208 | 1.1173 | 1.1206 | 0.0034 | 10,623 |

**Source**: All quotations are April 3, 2019, values from the CME Group website, www.cmegroup.com/trading/fx/

---

## Open Interest

### Definition

**Open interest** is the total number of short or long contracts outstanding for the particular delivery month.

### Key Observations

1. **Open interest is greatest in the nearby contract** (the contract closest to expiration)
   - In the April 3, 2019 data, the June 2019 contract has the highest open interest for each currency

2. **Open interest decreases as expiration approaches**
   - Result of reversing trades as traders close positions
   - Example: June 2019 Euro contracts had 480,009 open interest vs. only 8,844 for September

3. **Open interest increases in soon-to-be nearby contracts**
   - Trading interest picks up in the next contract as current nearby approaches expiration

4. **Open interest typically decreases with term-to-maturity**
   - Loosely an indicator of demand/liquidity for that contract month

---

## Example 7.1: Reading Futures Quotations

### The September 2019 Swiss Franc Contract

**Contract specifications**:
- Contract size: CHF 125,000

**From Exhibit 7.3 (April 3, 2019)**:
- **Opening price**: $1.0169/CHF
- **Trading range**: Low $1.0159/CHF to High $1.0181/CHF
- **Settlement ("closing") price**: $1.0179/CHF
- **Open interest**: 42 contracts outstanding

### Contract Value Calculation

At the settlement price of $1.0179/CHF:

```
Contract Value = CHF 125,000 x $1.0179/CHF = $127,237.50
```

The holder of a long position in one contract is committing to paying **$127,237.50** for CHF 125,000 on the delivery day (September 18, 2019) if they actually take delivery.

### Daily Settlement (Marking-to-Market) Example

The settlement price **increased $0.0006** from the previous day:
- Previous settlement: $1.0173/CHF
- Current settlement: $1.0179/CHF

**Daily settlement amount**:
```
Settlement = $0.0006 x CHF 125,000 = $75.00
```

**Impact on positions**:
- **Long position**: $75.00 **added** to performance bond account
  - This offsets the higher price they must now pay at delivery
- **Short position**: $75.00 **subtracted** from performance bond account
  - This offsets the lower price they will receive at delivery

---

## Futures Pricing: Interest Rate Parity

### The Pricing Relationship

Futures are priced very similarly to forward contracts. The **Interest Rate Parity (IRP) model** developed in Chapter 6 states:

$$F_T(\$/f) = S_0(\$/f) \times \frac{(1 + i_\$)^T}{(1 + i_f)^T}$$

**Equation 7.1**

Where:
- $F_T$ = Futures (or forward) price for delivery at time T
- $S_0$ = Current spot exchange rate
- $i_\$$ = U.S. dollar interest rate
- $i_f$ = Foreign currency interest rate
- $T$ = Time to maturity (in years)

### Why Forward and Futures Prices Are Similar

The similarities between the forward and the futures markets allow **arbitrage opportunities** if the prices between the markets are not roughly in accord.

**Theoretical note**: Cox, Ingersoll, and Ross (1981) show that forward and futures prices should not be equal unless interest rates are constant or can be predicted with certainty. For practical purposes, however, we treat them as equivalent.

---

## Price Discovery

### Forward and Futures Markets as Forecasts

Both the forward market and the futures market are useful for **price discovery** - obtaining the market's forecast of the spot exchange rate at different future dates.

### Example: Swiss Franc Price Pattern

**Forward prices** (from Exhibit 5.4):
| Maturity | Price ($/CHF) |
|----------|---------------|
| Spot | 1.0018 |
| 1-month | 1.0047 |
| 3-month | 1.0104 |
| 6-month | 1.0193 |

**Futures prices** (settlement prices):
| Contract | Price ($/CHF) |
|----------|---------------|
| June | 1.0093 |
| September | 1.0179 |

**Interpretation**: Both markets show a consistent pattern of U.S. dollar depreciation (Swiss franc appreciation) over time. If forward prices are an unbiased predictor of future spot exchange rates, the market is anticipating the U.S. dollar to depreciate over the next six months relative to the Swiss franc.

---

## Example 7.2: Speculating and Hedging with Currency Futures

### Scenario Setup

- **Position date**: April 3, 2019
- **Contract**: One September 2019 Euro futures contract
- **Entry price**: $1.13955/EUR
- **Position held until**: Last day of trading
- **Final spot price (= final settlement price due to convergence)**: $1.12405/EUR
- **Contract size**: EUR 125,000

### Scenario A: Long Position (Speculator)

**Cumulative profit/loss**:
```
Loss = ($1.12405 - $1.13955) x EUR 125,000 = -$1,937.50
```

This amount would be **subtracted** from the performance bond account through daily marking-to-market.

**If taking delivery**:
- Out-of-pocket payment: $140,506.25 (= EUR 125,000 x $1.12405)
- Plus cumulative loss from margin account: $1,937.50
- **Effective cost**: $142,443.75 (= $140,506.25 + $1,937.50)

**Hedger's perspective**: A hedger desiring to acquire EUR 125,000 on September 18 for $1.13955/EUR has locked in a purchase price of **$142,443.75** from a long position in the September EUR futures contract.

### Scenario B: Short Position (Speculator)

**Cumulative profit/loss**:
```
Profit = ($1.13955 - $1.12405) x EUR 125,000 = $1,937.50
```

This amount would be **added** to the performance bond account through daily marking-to-market.

**If making delivery**:
- Receives: $140,506.25 (= EUR 125,000 x $1.12405)
- Plus cumulative gain in margin account: $1,937.50
- **Effective amount received**: $142,443.75 (= $140,506.25 + $1,937.50)

**Hedger's perspective**: A hedger desiring to sell EUR 125,000 on September 18 for $1.13955/EUR has locked in a sales price of **$142,443.75** from a short position in the September EUR futures contract.

---

## Exhibit 7.4: Graph of Long and Short Positions in the September 2019 Euro Futures Contract

### Visual Representation

```
                     Profit ($)
                         +
                         |
    F_Sep($/EUR)         |                    Long
                    \    |                   position
                     \   |                  /
                      \  |                 /
               .0155   \ |                /
                        \|               /
              0 --------+---------------+---------> S_T($/EUR)
                        /|    1.12405
                       / |        ^
              -.0155  /  |        |
                     /   |   F_Sep($/EUR) = 1.13955
                    /    |
      -F_Sep($/EUR)/     |                   Short
                         |                  position
                         -
```

### Key Observations

1. **Long position profit**: Increases as spot rate rises above futures price
2. **Short position profit**: Increases as spot rate falls below futures price
3. **Breakeven**: Both positions break even when final spot rate equals entry futures price
4. **Zero-sum game**: Long position gains equal short position losses (and vice versa)
5. **Unlimited profit/loss potential**: Both directions have theoretically unlimited exposure

---

## Practical Applications

### For Hedgers

**Importers (need to buy foreign currency)**:
- Take **long futures position** to lock in purchase price
- Protects against foreign currency appreciation

**Exporters (need to sell foreign currency)**:
- Take **short futures position** to lock in sales price
- Protects against foreign currency depreciation

### For Speculators

**Bullish on foreign currency**:
- Take **long position**
- Profit if foreign currency appreciates ($/f increases)

**Bearish on foreign currency**:
- Take **short position**
- Profit if foreign currency depreciates ($/f decreases)

---

## Key Formulas Summary

### Daily Settlement Calculation
```
Daily Settlement = Change in Settlement Price x Contract Size
```

### Cumulative Profit/Loss (Long Position)
```
Profit/Loss = (Final Settlement Price - Entry Price) x Contract Size
```

### Cumulative Profit/Loss (Short Position)
```
Profit/Loss = (Entry Price - Final Settlement Price) x Contract Size
```

### Effective Price (Including Margin Account Changes)
```
Effective Price = Final Spot Price +/- Cumulative Margin Account Changes
```

---

## Key Takeaways

1. **Open interest** is highest in nearby contracts and indicates market liquidity
2. **Futures prices follow IRP** and are nearly identical to forward prices
3. **Price discovery** allows markets to reveal expectations of future spot rates
4. **Marking-to-market** means effective price equals original futures price when margin changes are included
5. **Price convergence** ensures futures price equals spot price at expiration
6. Both **hedging** and **speculation** strategies can be implemented with futures
