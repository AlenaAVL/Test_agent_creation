# 04 - The Bid-Ask Spread

## Introduction to Bid-Ask Spreads

In the foreign exchange market, dealers make money by buying currencies at one price (the bid) and selling at a higher price (the ask or offer). The difference between these prices is the **bid-ask spread**, which represents the dealer's profit margin on each transaction.

---

## Definitions

### Bid Price

The **bid price** is the price at which the bank dealer **buys** (bids for) currency.
- The dealer is bidding to acquire currency
- Customers sell at the bid price
- Lower of the two quoted prices

### Ask Price (Offer Price)

The **ask price** (also called **offer price**) is the price at which the bank dealer **sells** currency.
- The dealer is asking/offering to sell currency
- Customers buy at the ask price
- Higher of the two quoted prices

### The Relationship

$$\text{Bid Price} < \text{Ask Price}$$

Always! The dealer must buy low and sell high to make a profit.

---

## Bid-Ask Spread Notation

### Standard Format

Quotes are typically shown as: **Bid - Ask**

**Example:** $/GBP: 1.3153 - 1.3158

| Component | Value | Meaning |
|-----------|-------|---------|
| Bid | 1.3153 | Dealer buys GBP for $1.3153 |
| Ask | 1.3158 | Dealer sells GBP for $1.3158 |
| Spread | 0.0005 | Dealer's profit margin per GBP |

### Superscript Notation

- **S^b** = Bid price
- **S^a** = Ask price

Example:
- S^b($/GBP) = 1.3153
- S^a($/GBP) = 1.3158

---

## Understanding Bid-Ask from Different Perspectives

### Key Insight: What Currency is Being Quoted?

The bid and ask prices refer to buying or selling **one unit of the denominator currency** (the currency after the slash).

### Example: $/GBP Quotes

| Quote | S^b($/GBP) = 1.3153 | S^a($/GBP) = 1.3158 |
|-------|---------------------|---------------------|
| Dealer's action | Buys GBP | Sells GBP |
| Dealer pays/receives | Pays $1.3153 per GBP | Receives $1.3158 per GBP |
| Customer's action | Sells GBP | Buys GBP |
| Customer receives/pays | Receives $1.3153 per GBP | Pays $1.3158 per GBP |

### Example: GBP/$ Quotes

| Quote | S^b(GBP/$) = 0.7600 | S^a(GBP/$) = 0.7603 |
|-------|---------------------|---------------------|
| Dealer's action | Buys USD | Sells USD |
| Dealer pays/receives | Pays GBP0.7600 per $ | Receives GBP0.7603 per $ |
| Customer's action | Sells USD | Buys USD |
| Customer receives/pays | Receives GBP0.7600 per $ | Pays GBP0.7603 per $ |

---

## Reciprocal Relationships with Bid-Ask Spreads

### The Key Insight

When the dealer is **buying dollars for British pounds**, they are simultaneously **selling British pounds for dollars**.

This means:
- The bid price in one quotation format equals the reciprocal of the ask price in the other format
- The ask price in one quotation format equals the reciprocal of the bid price in the other format

### Formulas

**Equation 5.10:**
$$S^a(\$/£) = \frac{1}{S^b(£/\$)}$$

**Equation 5.11:**
$$S^a(£/\$) = \frac{1}{S^b(\$/£)}$$

### General Form

$$S^a(j/k) = \frac{1}{S^b(k/j)}$$

$$S^b(j/k) = \frac{1}{S^a(k/j)}$$

### Example Calculation

**Given:**
- S^b($/GBP) = 1.3153
- S^a($/GBP) = 1.3158

**Calculate European term quotes:**

Using Equation 5.10:
$$S^b(£/\$) = \frac{1}{S^a(\$/£)} = \frac{1}{1.3158} = 0.7600$$

Using Equation 5.11:
$$S^a(£/\$) = \frac{1}{S^b(\$/£)} = \frac{1}{1.3153} = 0.7603$$

### Summary Table

| | Bid | Ask |
|--|-----|-----|
| **S($/GBP)** | 1.3153 | 1.3158 |
| | (reciprocal equals) ↘ | ↙ (reciprocal equals) |
| **S(GBP/$)** | 0.7600 | 0.7603 |

**Note:** In each row, quotations refer to buying or selling one unit of the **denominator currency**.

---

## Big Figure and Small Figure

### Trader Shorthand Notation

In conversation, interbank FX traders use shorthand to express quotations quickly.

### Definitions

| Term | Definition | Example |
|------|------------|---------|
| **Big figure** | The portion of the quote assumed known by all traders | For 1.3153-1.3158, big figure is "1.31" |
| **Small figure** | The last two digits to the right of the decimal place | For 1.3153-1.3158, small figures are "53" and "58" |

### How Traders Quote

**Full quote:** $1.3153 - $1.3158

**Shorthand response:** "53 to 58"

**Why it works:**
- All traders know the current big figure from market screens
- Spreads for major currencies are typically around 5 points
- Saying "53 to 58" is unambiguous given market context

### Points (Pips)

A **point** (or **pip**) is the smallest quoted price increment.
- For most currencies: 0.0001 (1/10,000th)
- For JPY: 0.01 (1/100th)

Example: A spread of "53 to 58" means 5 points or 5 pips.

---

## Factors Affecting Bid-Ask Spreads

### 1. Trading Volume and Liquidity

- **Higher volume** = Narrower spreads
- **Lower volume** = Wider spreads
- Major currency pairs (EUR/USD, USD/JPY) have tightest spreads

### 2. Volatility

- **Higher volatility** = Wider spreads (more risk for dealers)
- **Lower volatility** = Narrower spreads
- Spreads widen during news announcements

### 3. Time of Day

- **Overlap periods** (London + New York) = Narrowest spreads
- **Low activity periods** = Wider spreads
- U-shaped pattern during trading day

### 4. Dealer Competition

- **More dealers** = Narrower spreads
- **Fewer dealers** = Wider spreads
- Research confirms dealer competition is a fundamental determinant (Huang and Masulis, 1999)

### 5. Transaction Size

- **Standard interbank size** ($10 million) = Tightest spreads
- **Smaller retail trades** = Wider spreads
- **Very large trades** = May widen spreads (market impact)

### 6. Dealer Inventory Position

- Dealers adjust spreads to manage inventory
- See "Using the Spread for Inventory Management" below

---

## Interbank vs. Retail Spreads

### Key Difference

The **retail bid-ask spread is wider** than the interbank spread.

### Reasons for Wider Retail Spreads

1. **Fixed costs** - Transactions have fixed costs regardless of size
2. **Smaller transaction amounts** - Must be covered over fewer units
3. **Advisory services** - Banks provide advice and other services
4. **Credit risk** - Retail customers may have higher default risk

### Typical Spread Comparisons

| Currency Pair | Interbank Spread | Retail Spread |
|--------------|------------------|---------------|
| EUR/USD | 1-2 pips | 10-30 pips |
| USD/JPY | 1-2 pips | 10-30 pips |
| GBP/USD | 2-3 pips | 15-40 pips |
| Exotic pairs | 10-20 pips | 50-200+ pips |

*Note: Actual spreads vary by broker, time, and market conditions.*

---

## Using the Spread for Inventory Management

### Dealer Strategy

Dealers adjust their bid-ask quotes to manage their currency inventory positions.

### Scenario 1: Dealer Wants to INCREASE Inventory (Expects Appreciation)

**Strategy:** Quote higher than market prices

| Typical Market | Dealer's Quote | Effect |
|----------------|----------------|--------|
| 53-58 | "54-59" | |

**Effects:**
- **Higher bid (54)** - Encourages others to sell to the dealer
- **Higher ask (59)** - Discourages others from buying from the dealer
- **Result:** Net inflow of currency to dealer's inventory

### Scenario 2: Dealer Wants to DECREASE Inventory (Expects Depreciation)

**Strategy:** Quote lower than market prices

| Typical Market | Dealer's Quote | Effect |
|----------------|----------------|--------|
| 53-58 | "52-57" | |

**Effects:**
- **Lower bid (52)** - Discourages others from selling to the dealer
- **Lower ask (57)** - Encourages others to buy from the dealer
- **Result:** Net outflow of currency from dealer's inventory

### Key Insight

By adjusting quotes relative to the market, dealers can control the direction of their inventory changes while still maintaining a profitable spread.

---

## Cross-Rate Bid-Ask Spreads

### Why Cross-Rate Spreads Are Wider

Cross-exchange rate bid-ask spreads implicitly incorporate the bid-ask spreads of **two transactions**:
1. Converting from Currency A to USD
2. Converting from USD to Currency B

### Formulas for Cross-Rate Bid-Ask

**Equation 5.12:** Cross-rate bid
$$S^b(j/k) = S^b(\$/k) \times S^b(j/\$)$$

**Equation 5.13:** Cross-rate ask
$$S^a(k/j) = S^a(k/\$) \times S^a(\$/j)$$

### Example: EUR/GBP Bid-Ask Calculation

**Given:**

| Currency | American Terms | European Terms |
|----------|---------------|----------------|
| | Bid / Ask | Bid / Ask |
| British pound | 1.3153 / 1.3158 | 0.7600 / 0.7603 |
| Euro | 1.1228 / 1.1233 | 0.8903 / 0.8906 |

**Calculate EUR/GBP:**

**Bid:**
$$S^b(€/£) = S^b(\$/£) \times S^b(€/\$) = 1.3153 \times 0.8903 = 1.17101$$

**Ask:**
$$S^a(€/£) = S^a(\$/£) \times S^a(€/\$) = 1.3158 \times 0.8906 = 1.17185$$

**EUR/GBP Quote:** 1.17101 - 1.17185

**Calculate GBP/EUR (reciprocals):**

$$S^a(£/€) = \frac{1}{S^b(€/£)} = \frac{1}{1.17101} = 0.8540$$

$$S^b(£/€) = \frac{1}{S^a(€/£)} = \frac{1}{1.17185} = 0.8534$$

**GBP/EUR Quote:** 0.8534 - 0.8540

### Spread Comparison

| Rate | Bid | Ask | Spread (points) |
|------|-----|-----|-----------------|
| EUR/$ | 0.8903 | 0.8906 | 3 |
| $/GBP | 1.3153 | 1.3158 | 5 |
| **EUR/GBP** | **1.17101** | **1.17185** | **8** |
| GBP/EUR | 0.8534 | 0.8540 | 6 |

**Observation:** The EUR/GBP spread (8 points) is larger than either the EUR/$ spread (3 points) or the $/GBP spread (5 points).

---

## Exhibit 5.9: Cross-Rate Foreign Exchange Transactions

### Bank Quotations

| | American Terms | European Terms |
|--|---------------|----------------|
| | Bid / Ask | Bid / Ask |
| British pounds | 1.3153 / 1.3158 | 0.7600 / 0.7603 |
| Euros | 1.1228 / 1.1233 | 0.8903 / 0.8906 |

### Transaction (a): Customer Sells GBP1,000,000 for Euros

**Step 1:** Bank buys British pounds (sells U.S. dollars)
$$£1,000,000 \times \$1.3153/£ = \$1,315,300$$

**Step 2:** Bank buys dollars (sells euros)
$$\$1,315,300 \times €0.8903/\$ = €1,171,012$$

**Effective EUR/GBP rate:**
$$€1,171,012 \div £1,000,000 = €1.17101/£$$

This equals S^b(EUR/GBP) = 1.17101, confirming the cross-rate bid formula.

### Transaction (b): Customer Sells EUR1,000,000 for British Pounds

**Step 1:** Bank sells dollars (buys euros)
$$€1,000,000 \div €0.8906/\$ = \$1,122,838$$

**Step 2:** Bank sells British pounds (buys dollars)
$$\$1,122,838 \div \$1.3158/£ = £853,350$$

**Effective EUR/GBP rate:**
$$€1,000,000 \div £853,350 = €1.17185/£$$

This equals S^a(EUR/GBP) = 1.17185, confirming the cross-rate ask formula.

### Summary

From parts (a) and (b), the currency-against-currency bid-ask spread for British pounds is:
- **EUR1.17101 - EUR1.17185**

This is exactly what was calculated using the cross-rate formulas.

---

## Spot FX Market Microstructure Research

### Key Research Findings

#### Evans and Lyons (2002): Order Flow Impact
- Studied FX order flow (net of buyer-initiated and seller-initiated orders)
- Used DM/$ data from May-August 1996 (Reuters)
- Finding: **$1 billion of net dollar purchases increased DM/$ by 0.5%**
- Conclusion: Order flow conveys information and determines exchange rates

#### Huang and Masulis (1999): Spread Determinants
- Studied DM/$ trades from October 1992 to September 1993
- Findings:
  - Bid-ask spreads **increase** with exchange rate volatility
  - Bid-ask spreads **decrease** with dealer competition
  - Spreads **decrease** when large dealers' percentage increases
- Conclusion: Dealer competition is fundamental to spread determination

#### McGroarty, Gwilym, and Thomas (2009): Intraday Patterns
- Used EBS data from 1998-1999 for five exchange rates
- Findings:
  - Bid-ask spreads have **prolonged U-shape** during the day
  - Spreads **narrowest** when London and New York are open
  - Trading volume and volatility are **M-shaped** (peaks at London open and NY open)

#### Lyons (1998): Dealer Profitability
- Tracked DM/$ trader at large NY bank for five trading days
- Findings:
  - Average profit: **$100,000 per day** on $1 billion volume
  - Profits came primarily from **intermediary role**, not speculation
  - Half-life of nonspeculative position: **only 10 minutes**
- Conclusion: Dealers typically trade out of positions within 20 minutes

#### Mancini, Ranaldo, and Wrampelmeyer (2013): Liquidity Variation
- Used high-frequency EBS data for 9 currency pairs (2007-2009)
- Findings:
  - Significant variation in liquidity across exchange rates
  - EUR/USD confirmed as most liquid exchange rate
  - USD/CAD and AUD/USD were least liquid among major pairs

---

## Calculating the Bid-Ask Spread

### Absolute Spread

$$\text{Spread} = \text{Ask Price} - \text{Bid Price}$$

**Example:**
$$\text{Spread} = 1.3158 - 1.3153 = 0.0005 = 5 \text{ pips}$$

### Percentage Spread

$$\text{Percentage Spread} = \frac{\text{Ask} - \text{Bid}}{\text{Ask}} \times 100$$

or

$$\text{Percentage Spread} = \frac{\text{Ask} - \text{Bid}}{\text{Midpoint}} \times 100$$

where Midpoint = (Ask + Bid) / 2

**Example:**
$$\text{Percentage Spread} = \frac{1.3158 - 1.3153}{1.3158} \times 100 = 0.038\%$$

---

## Summary: Key Formulas

| Relationship | Formula |
|--------------|---------|
| Ask from Bid (European to American) | S^a($/j) = 1 / S^b(j/$) |
| Bid from Ask (European to American) | S^b($/j) = 1 / S^a(j/$) |
| Ask from Bid (American to European) | S^a(j/$) = 1 / S^b($/j) |
| Bid from Ask (American to European) | S^b(j/$) = 1 / S^a($/j) |
| Cross-rate Bid | S^b(j/k) = S^b($/k) x S^b(j/$) |
| Cross-rate Ask | S^a(j/k) = S^a($/k) x S^a(j/$) |
| Absolute Spread | Ask - Bid |
| Percentage Spread | (Ask - Bid) / Ask x 100 |

---

## Self-Test Questions

1. If S^b($/EUR) = 1.1228 and S^a($/EUR) = 1.1233, what are S^b(EUR/$) and S^a(EUR/$)?

2. Why are retail bid-ask spreads wider than interbank spreads?

3. A dealer wants to reduce their yen inventory. Should they raise or lower their $/JPY quotes relative to the market?

4. Why are cross-rate bid-ask spreads wider than direct rate spreads?

5. If the EUR/$ bid-ask is 0.8903-0.8906 and $/GBP bid-ask is 1.3153-1.3158, calculate the EUR/GBP bid-ask spread.

---

## Key Takeaways

1. **Bid price** = dealer buys, customer sells; **Ask price** = dealer sells, customer buys
2. Bid-ask quotes for American and European terms are **reciprocals** of each other (bid-to-ask and ask-to-bid)
3. **Big figure** (assumed known) and **small figure** (quoted) create trader shorthand
4. Retail spreads are wider than interbank spreads due to fixed costs and smaller transaction sizes
5. Dealers adjust quotes to manage inventory: higher quotes to increase inventory, lower quotes to decrease
6. Cross-rate spreads are wider because they incorporate two underlying transaction spreads
7. Research shows spreads vary with volatility, dealer competition, and time of day
