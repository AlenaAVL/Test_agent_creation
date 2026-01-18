# 03 - Cross-Exchange Rates and Triangular Arbitrage

## Cross-Exchange Rate Definition

A **cross-exchange rate** is an exchange rate between a currency pair where **neither currency is the U.S. dollar**.

### Why Cross-Rates Matter

- Most interbank trading goes through the U.S. dollar
- But many business transactions require direct conversion between non-USD currencies
- Cross-rates allow us to calculate implied rates from USD-based quotes
- Cross-rates provide no-arbitrage boundaries for currency markets

---

## Cross-Rate Calculation Formulas

### Using American Term Quotations

**Equation 5.3:** Cross-rate as a quotient of two American term rates

$$S(j/k) = \frac{S(\$/k)}{S(\$/j)}$$

Where:
- S(j/k) = Price of currency k in terms of currency j
- S($/k) = American term quote for currency k
- S($/j) = American term quote for currency j

### Using European Term Quotations

**Equation 5.4:** Cross-rate as a quotient of two European term rates

$$S(j/k) = \frac{S(j/\$)}{S(k/\$)}$$

Where:
- S(j/$) = European term quote for currency j
- S(k/$) = European term quote for currency k

### Using Product Form (Mixed Terms)

**Equation 5.7:** Cross-rate as a product (preferred form)

$$S(j/k) = S(\$/k) \times S(j/\$)$$

**Equation 5.8:** General form

$$S(j/k) = S(\$/k) \times S(j/\$)$$

**Equation 5.9:** Reciprocal form

$$S(k/j) = S(k/\$) \times S(\$/j)$$

**Note:** In Equations 5.8 and 5.9, the $ signs cancel out mathematically.

---

## Cross-Rate Calculation Examples

### Example 1: EUR/GBP Cross-Rate (American Terms)

**Given (from Exhibit 5.7):**
- S($/GBP) = 1.3158
- S($/EUR) = 1.1233

**Calculate S(EUR/GBP):**

Using Equation 5.3:
$$S(€/£) = \frac{S(\$/£)}{S(\$/€)} = \frac{1.3158}{1.1233} = 1.1714$$

**Interpretation:** If GBP1.00 costs $1.3158 and EUR1.00 costs $1.1233, then the cost of GBP1.00 in euros is EUR1.1714.

### Example 2: EUR/GBP Cross-Rate (European Terms)

**Given:**
- S(EUR/$) = 0.8903
- S(GBP/$) = 0.7600

**Calculate S(EUR/GBP):**

Using Equation 5.4:
$$S(€/£) = \frac{S(€/\$)}{S(£/\$)} = \frac{0.8903}{0.7600} = 1.1714$$

**Interpretation:** If $1 costs EUR0.8903 and $1 costs GBP0.7600, then the cost of GBP1.00 in euros is EUR1.1714.

### Example 3: EUR/GBP Cross-Rate (Product Form)

**Calculate S(EUR/GBP) using Equation 5.7:**

$$S(€/£) = S(\$/£) \times S(€/\$) = 1.3158 \times 0.8903 = 1.1715$$

**Note:** Small difference from 1.1714 is due to rounding.

### Example 4: GBP/EUR Cross-Rate (Reciprocal)

**Calculate S(GBP/EUR):**

Using Equation 5.5:
$$S(£/€) = \frac{S(\$/€)}{S(\$/£)} = \frac{1.1233}{1.3158} = 0.8537$$

Using Equation 5.6:
$$S(£/€) = \frac{S(£/\$)}{S(€/\$)} = \frac{0.7600}{0.8903} = 0.8536$$

**Note:** Small difference is due to rounding.

---

## Cross-Rate Matrix

### Exhibit 5.8: Key Cross-Currency Rates (April 3, 2019)

Given N currencies, one can calculate a triangular matrix of **(N x (N-1))/2** cross-exchange rates.

| Currency | USD | EUR | JPY | GBP | CHF | CAD | AUD | NZD | HKD | NOK | SEK |
|----------|------|------|-------|-------|-------|-------|-------|------|------|-------|------|
| Swedish krona | 9.2695 | 10.412 | .08314 | 12.197 | 9.2859 | 6.9459 | 6.5930 | 6.2833 | 1.1809 | 1.0813 | — |
| Norwegian krone | 8.5728 | 9.6296 | .07689 | 11.281 | 8.5880 | 6.4238 | 6.0974 | 5.8110 | 1.0922 | — | .92484 |
| Hong Kong dollar | 7.8494 | 8.8169 | .07040 | 10.329 | 7.8632 | 5.8817 | 5.5829 | 5.3206 | — | .91561 | .84679 |
| New Zealand dollar | 1.4753 | 1.6571 | .01323 | 1.9412 | 1.4779 | 1.1055 | 1.0493 | — | .18795 | .17209 | .15915 |
| Australian dollar | 1.4060 | 1.5793 | .01261 | 1.8501 | 1.4085 | 1.0535 | — | .95303 | .17912 | .16400 | .15168 |
| Canadian dollar | 1.3345 | 1.4990 | .01197 | 1.7560 | 1.3369 | — | .94918 | .90460 | .17002 | .15567 | .14397 |
| Swiss franc | .99823 | 1.1213 | .00895 | 1.3135 | — | .74800 | .70999 | .67665 | .12717 | .11644 | .10769 |
| British pound | .75997 | .85365 | .00682 | — | .76131 | .56946 | .54053 | .51514 | .09682 | .08865 | .08199 |
| Japanese yen | 111.49 | 125.23 | — | 146.70 | 111.69 | 83.542 | 79.297 | 75.572 | 14.204 | 13.005 | 12.028 |
| Euro | .89026 | — | .00799 | 1.1714 | .89183 | .66709 | .63320 | .60345 | .11342 | .10385 | .09604 |
| U.S. dollar | — | 1.1233 | .00897 | 1.3158 | 1.0018 | .74933 | .71125 | .67784 | .12740 | .11665 | .10788 |

*Source: Bloomberg, late afternoon ET values from April 3, 2019.*

**Reading the Matrix:**
- Find the row for the currency you want to price
- Find the column for the currency you are pricing it in
- The intersection gives you the cross-rate

---

## Why Trading Goes Through the Dollar

### The Cross-Rate Trading Desk

When a bank customer wants to trade between two non-dollar currencies (e.g., British pounds to Swiss francs), this is called a **"currency against currency"** trade.

### Process for Non-Dollar Trades

The bank will typically handle this trade by:
1. Selling British pounds for U.S. dollars
2. Selling U.S. dollars for Swiss francs

### Efficiency Rationale

**With dollar as vehicle currency:**
- A bank with 11 currencies needs only 10 trading desks (each currency vs. USD)
- Each dealer focuses on one non-dollar currency against the dollar

**Without dollar as vehicle currency:**
- A bank with 11 currencies would need 55 trading desks
- (11 x 10) / 2 = 55 unique currency pairs
- Dealers would need to track multiple currency relationships

### Result

Even when banks make direct markets between non-dollar currencies, the trade effectively goes through the dollar because:
- The "currency against currency" rate must be consistent with the cross-exchange rate
- Otherwise, arbitrage opportunities would exist

---

## Triangular Arbitrage

### Definition

**Arbitrage** is a zero-risk, zero-investment strategy from which a profit is guaranteed.

**Triangular arbitrage** is earning an arbitrage profit by trading among three currencies when the direct cross-exchange rate is not in alignment with the implied cross-exchange rate.

### Conditions for Triangular Arbitrage

Triangular arbitrage opportunities exist when:
$$\text{Quoted cross-rate} \neq \text{Implied cross-rate}$$

The implied cross-rate is calculated from the dollar exchange rates of the two currencies.

### General Process (for U.S. dollar-based investor)

1. Trade out of U.S. dollars into a second currency
2. Trade the second currency for a third currency
3. Trade the third currency back to U.S. dollars
4. If final USD > initial USD, arbitrage profit exists

---

## Example 5.3: Triangular Arbitrage Opportunity

### Scenario

**Date:** April 3, 2019
**Starting capital:** $1,000,000
**Assumption:** Ignoring bid-ask spread and transaction costs

### Exchange Rate Quotes

| Bank | Quote |
|------|-------|
| Credit Suisse | S($/SFr) = $1.0018/SFr |
| JPMorgan | S(JPY/$) = JPY111.49/$ |
| Mizuho Bank | S(JPY/SFr) = JPY112.20/SFr |

### Step 1: Calculate the Implied Cross-Rate

Using Equation 5.8:
$$S(¥/SFr) = S(\$/SFr) \times S(¥/\$) = 1.0018 \times 111.49 = ¥111.69/SFr$$

### Step 2: Compare Quoted vs. Implied

| Quoted Cross-Rate | Implied Cross-Rate |
|-------------------|-------------------|
| JPY112.20/SFr | JPY111.69/SFr |

**The rates are NOT aligned!**

Mizuho is quoting a higher rate for Swiss francs (112.20) than the implied rate (111.69).

### Step 3: Determine Arbitrage Strategy

Since Mizuho offers more yen per Swiss franc than implied:
- **Strategy:** Sell Swiss francs to Mizuho for Japanese yen

Since we start with U.S. dollars:
1. Convert USD to SFr (at Credit Suisse)
2. Sell SFr for JPY (at Mizuho - the mispriced rate)
3. Convert JPY back to USD (at JPMorgan)

### Step 4: Execute the Arbitrage

**Transaction 1:** Sell $1,000,000 and buy Swiss francs from Credit Suisse
$$\$1,000,000 \div \$1.0018/SFr = SFr998,203.23$$

**Transaction 2:** Sell Swiss francs and buy Japanese yen from Mizuho
$$SFr998,203.23 \times ¥112.20/SFr = ¥111,998,402.40$$

**Transaction 3:** Sell Japanese yen and buy U.S. dollars from JPMorgan
$$¥111,998,402.40 \div ¥111.49/\$ = \$1,004,560.07$$

### Step 5: Calculate Profit

$$\text{Arbitrage Profit} = \$1,004,560.07 - \$1,000,000 = \$4,560.07$$

### Visual Representation (Exhibit 5.10)

```
                    Trader sells $1,000,000
                    to Credit Suisse
                           |
                           v
    [$] <---------------- $ ----------------> [SFr]
     ^                                          |
     |    Trader receives                       | Trader receives
     |    $1,004,560.07                        | SFr 998,203.23
     |                                          |
     |                                          v
JPMorgan                                    Mizuho
S(JPY/$) = 111.49                     S(JPY/SFr) = 112.20
     ^                                          |
     |                                          |
     |    Trader sells                          | Trader sells
     |    JPY111,998,402.40                    | SFr 998,203.23
     |    to JPMorgan                          | to Mizuho
     |                                          |
    [JPY] <----- Trader receives --------- [SFr]
                 JPY111,998,402.40
```

### Key Insight: Currency of Origin Doesn't Matter

The **direction** of transactions remains the same regardless of starting currency.

**If starting with SFr 1,000,000:**

1. Sell SFr1,000,000 for JPY at Mizuho:
   $$SFr1,000,000 \times ¥112.20/SFr = ¥112,200,000$$

2. Sell JPY for USD at JPMorgan:
   $$¥112,200,000 \div ¥111.49/\$ = \$1,006,368.28$$

3. Sell USD for SFr at Credit Suisse:
   $$\$1,006,368.28 \div \$1.0018/SFr = SFr1,004,560.07$$

**Profit:** SFr4,560.07 = SFr1,004,560.07 - SFr1,000,000

---

## Triangular Arbitrage with Bid-Ask Spreads

### Example 5.4: Triangular Arbitrage with Transaction Costs

### Scenario

A cross-rate trader at Deutsche Bank observes:

| Bank | Quote |
|------|-------|
| BNP Paribas | S^b(EUR/$) = 0.8903 |
| Barclays | S^b($/GBP) = 1.3153 |
| Credit Agricole | S^a(EUR/GBP) = 1.17000 |

### Step 1: Calculate Implied Cross-Rate Bid

Using Equation 5.12:
$$S^b(€/£) = S^b(\$/£) \times S^b(€/\$) = 1.3153 \times 0.8903 = 1.17101$$

### Step 2: Compare with Credit Agricole's Ask

| Credit Agricole Ask | Implied Bid |
|--------------------|-------------|
| EUR1.17000/GBP | EUR1.17101/GBP |

**Credit Agricole's ask price (1.17000) is LESS than the implied bid (1.17101)!**

This creates an arbitrage opportunity.

### Step 3: Determine Strategy

Since Credit Agricole is selling pounds too cheaply:
- **Strategy:** Buy pounds from Credit Agricole (sell euros)
- This requires first selling dollars for euros

### Step 4: Execute the Arbitrage

**Starting capital:** $5,000,000

**Transaction 1:** Sell USD and buy EUR from BNP Paribas
$$\$5,000,000 \times €0.8903/\$ = €4,451,500$$

**Transaction 2:** Sell EUR and buy GBP from Credit Agricole
$$€4,451,500 \div €1.17000/£ = £3,804,700.86$$

**Transaction 3:** Sell GBP and buy USD from Barclays
$$£3,804,700.86 \times \$1.3153/£ = \$5,004,323.04$$

### Step 5: Calculate Profit

$$\text{Arbitrage Profit} = \$5,004,323.04 - \$5,000,000 = \$4,323.04$$

### Visual Representation (Exhibit 5.11)

```
                    Trader sells $5,000,000
                    to BNP Paribas
                           |
                           v
    [$] <---------------- $ ----------------> [EUR]
     ^                                          |
     |    Trader receives                       | Trader receives
     |    $5,004,323.04                        | EUR4,451,500
     |                                          |
     |                                          v
Barclays                                   Credit Agricole
S^b($/GBP) = 1.3153                    S^a(EUR/GBP) = 1.17000
     ^                                          |
     |                                          |
     |    Trader sells                          | Trader sells
     |    GBP3,804,700.86                      | EUR4,451,500
     |    to Barclays                          | to Credit Agricole
     |                                          |
    [GBP] <--- Trader receives ----------- [EUR]
                 GBP3,804,700.86
```

### What Price Eliminates the Arbitrage?

Credit Agricole must raise its asking price above EUR1.17100/GBP.

**Acceptable range:** Credit Agricole can sell pounds for less than EUR1.17185 but not less than EUR1.17101.

**Test with S^a(EUR/GBP) = 1.17150:**

- EUR4,451,500 / EUR1.17150/GBP = GBP3,799,829.28
- GBP3,799,829.28 x $1.3153/GBP = $4,997,915.45
- **Loss:** $4,997,915.45 - $5,000,000 = -$2,084.55

At EUR1.17150/GBP, no arbitrage profit exists.

---

## Cross-Rate Bid-Ask Spread Formulas

### Bid Price for Cross-Rate

**Equation 5.12:**
$$S^b(SFr/£) = S^b(\$/£) \times S^b(SFr/\$)$$

The bank quotes a **buying (bid) price** for pounds in terms of Swiss francs by multiplying:
- Its American term bid price for pounds (in USD)
- Its European term bid price for USD (in SFr)

### Ask Price for Cross-Rate

**Equation 5.13:**
$$S^a(£/SFr) = S^a(£/\$) \times S^a(\$/SFr)$$

The bank quotes a **selling (ask) price** for Swiss francs in terms of pounds by multiplying:
- Its European term ask price for USD (in GBP)
- Its American term ask price for Swiss francs (in USD)

---

## Example 5.2: Calculating Cross-Rate Bid-Ask Spread

### Given Data

| Quote | American Terms | European Terms |
|-------|---------------|----------------|
| $/GBP | Bid: 1.3153, Ask: 1.3158 | Bid: 0.7600, Ask: 0.7603 |
| $/EUR | Bid: 1.1228, Ask: 1.1233 | Bid: 0.8903, Ask: 0.8906 |

### Calculate EUR/GBP Bid-Ask

**EUR/GBP Bid:**
$$S^b(€/£) = S^b(\$/£) \times S^b(€/\$) = 1.3153 \times 0.8903 = 1.17101$$

**EUR/GBP Ask:**
$$S^a(€/£) = S^a(\$/£) \times S^a(€/\$) = 1.3158 \times 0.8906 = 1.17185$$

### Calculate GBP/EUR Bid-Ask (Reciprocals)

**GBP/EUR Ask:**
$$S^a(£/€) = \frac{1}{S^b(€/£)} = \frac{1}{1.17101} = 0.8540$$

**GBP/EUR Bid:**
$$S^b(£/€) = \frac{1}{S^a(€/£)} = \frac{1}{1.17185} = 0.8534$$

### Summary of Results

| Cross-Rate | Bid | Ask | Spread |
|------------|-----|-----|--------|
| EUR/GBP | 1.17101 | 1.17185 | 0.00084 |
| GBP/EUR | 0.8534 | 0.8540 | 0.0006 |

### Comparison to Direct Spreads

| Rate | Spread |
|------|--------|
| EUR/$ | EUR0.0003 |
| $/EUR | $0.0005 |
| **EUR/GBP** | **EUR0.0008** |
| **GBP/EUR** | **GBP0.0006** |

**Key Insight:** Cross-rate bid-ask spreads are **larger** than the underlying dollar-based spreads because they implicitly incorporate the bid-ask spreads of **two transactions**.

---

## Algorithmic Trading and Arbitrage

### Modern Technology Impact

- FX trading rooms have developed in-house software to search for triangular arbitrage
- Software receives digital feeds of real-time FX prices from electronic broking systems
- Research findings (Chaboud et al., 2014):
  - Algorithmic trading reduces the number of triangular arbitrage opportunities
  - Algorithms speed up discovery of pricing inefficiencies

### Market Efficiency

- Even before computerized dealing systems, the FX market was considered too efficient for triangular arbitrage
- Any triangular arbitrage opportunities that appear are **short-lived**
- Opportunities disappear within seconds or milliseconds

---

## No-Arbitrage Conditions

### General Condition

For no triangular arbitrage to exist:
$$S_{quoted}(j/k) = S_{implied}(j/k)$$

Or equivalently:
$$S(j/k) = S(\$/k) \times S(j/\$)$$

### With Bid-Ask Spreads

The quoted cross-rate must satisfy:
$$S^b_{implied}(j/k) \leq S^a_{quoted}(j/k)$$

and
$$S^a_{implied}(j/k) \geq S^b_{quoted}(j/k)$$

---

## Summary: Cross-Rate Formulas

| Equation | Formula | Use |
|----------|---------|-----|
| 5.3 | S(j/k) = S($/k) / S($/j) | American terms quotient |
| 5.4 | S(j/k) = S(j/$) / S(k/$) | European terms quotient |
| 5.7 | S(j/k) = S($/k) x S(j/$) | Product form |
| 5.8 | S(j/k) = S($/k) x S(j/$) | General form |
| 5.9 | S(k/j) = S(k/$) x S($/j) | Reciprocal form |
| 5.12 | S^b(j/k) = S^b($/k) x S^b(j/$) | Cross-rate bid |
| 5.13 | S^a(k/j) = S^a(k/$) x S^a($/j) | Cross-rate ask |

> **Cross-Reference**: The no-arbitrage principle demonstrated here through triangular arbitrage extends to international money markets in **Chapter 6: Interest Rate Parity**. Just as cross-rates must be consistent to prevent currency arbitrage, forward rates must equal spot rates adjusted for interest differentials to prevent covered interest arbitrage.

---

## Practice Problems

### Problem 1
Given S($/EUR) = 1.1233 and S($/JPY) = 0.00897, calculate S(EUR/JPY) and S(JPY/EUR).

### Problem 2
A bank quotes:
- S($/GBP) = 1.3158
- S($/CHF) = 1.0018

Calculate the CHF/GBP cross-rate.

### Problem 3
You observe:
- Bank A: S($/EUR) = 1.1230
- Bank B: S($/GBP) = 1.3155
- Bank C: S(EUR/GBP) = 1.1800

Is there a triangular arbitrage opportunity? If so, show the trades and calculate the profit starting with $1,000,000.

---

## Key Takeaways

1. Cross-rates are exchange rates between non-USD currency pairs
2. Cross-rates can be calculated from USD-based quotes using several formulas
3. The product form S(j/k) = S($/k) x S(j/$) is often most intuitive
4. Most currency trading goes through the dollar for efficiency
5. Triangular arbitrage profits exist when quoted cross-rates differ from implied cross-rates
6. Cross-rate bid-ask spreads are wider than direct spreads (incorporate two transactions)
7. Modern algorithmic trading has made arbitrage opportunities extremely short-lived
8. The direction of profitable arbitrage trades remains the same regardless of starting currency
