# 06 - Swap Transactions and Exchange-Traded Currency Funds

## Forward Trade Classifications

Forward trades can be classified into two categories:

### 1. Outright Forward Transactions

An **outright forward transaction** is an uncovered speculative position in a currency from the bank's standpoint.

**Characteristics:**
- Bank takes on currency exposure
- No offsetting position
- May be part of a hedging strategy for the bank customer
- Represents about **15% of FX trading**

### 2. Swap Transactions

**Swap transactions** provide a means for the bank to mitigate the currency exposure in a forward trade.

**Characteristics:**
- Combines spot and forward transactions
- Minimizes currency exposure for the bank
- Represents approximately **50% of FX trading** (see Exhibit 5.6)

---

## Swap Transactions Defined

### Definition

A **forward swap transaction** is the simultaneous:
- **Sale (or purchase)** of spot foreign exchange
- **Against a forward purchase (or sale)** of approximately an equal amount of the foreign currency

### Two Types of Swaps

**Buy-Sell Swap:**
1. Buy foreign currency **spot**
2. Sell foreign currency **forward**

**Sell-Buy Swap:**
1. Sell foreign currency **spot**
2. Buy foreign currency **forward**

### Market Size

| Transaction Type | Percentage of FX Trading |
|-----------------|-------------------------|
| Swap transactions | ~50% |
| Outright forwards | ~15% |
| Spot transactions | ~32% |
| Other | ~3% |

---

## Why Banks Use Swap Transactions

### Practical Example

**Scenario:** A bank customer wants to sell dollars three months forward against Swiss francs.

**Bank's challenge:** Accommodate customer while neutralizing exchange rate risk.

### Bank's Strategy (Sell-Buy Swap)

1. **Sell borrowed dollars spot** against Swiss francs
2. **Lend francs** for three months (until needed for delivery)
3. **Receive dollars forward** when customer delivers
4. **Use received dollars** to liquidate the dollar loan

### The Economics

**Implicit in this transaction:**
- The interest rate differential between dollar borrowing rate and Swiss franc lending rate
- This differential is captured by the forward premium or discount

---

## Forward Points

### Definition

**Forward points** are the difference between the forward rate and the spot rate, expressed in the smallest quotation unit (points or pips).

### Why Use Forward Points?

Because swap transactions are the most common type of interbank forward trade, dealers use forward points as shorthand notation for two reasons:

1. **Stability:** Forward points may remain constant for long periods even if spot rates fluctuate frequently

2. **Relevance to swaps:** In swap transactions where traders minimize currency exposure, the actual spot and outright forward rates are often of no consequence. What matters is the **premium or discount differential** measured in forward points.

---

## Example 5.7: Forward Point Quotations

### Given Spot Rates

**SFr/$ bid-ask rates:** SFr0.9982 - SFr0.9985

### Forward Point Display

| Maturity | Forward Points |
|----------|---------------|
| Spot | 0.9982 - 0.9985 |
| One-Month | 29 - 27 |
| Three-Month | 85 - 81 |
| Six-Month | 171 - 165 |

### Interpreting Forward Points

**Key Rule:** When the **second number is smaller than the first**, the forward points are **subtracted** from the spot bid and ask prices.

### Calculating Outright Forward Rates

**One-Month Forward:**
- Bid: 0.9982 - 0.0029 = **0.9953**
- Ask: 0.9985 - 0.0027 = **0.9958**

**Three-Month Forward:**
- Bid: 0.9982 - 0.0085 = **0.9897**
- Ask: 0.9985 - 0.0081 = **0.9904**

**Six-Month Forward:**
- Bid: 0.9982 - 0.0171 = **0.9811**
- Ask: 0.9985 - 0.0165 = **0.9820**

### Summary Table

| Maturity | Forward Points | Outright Forward Quotes |
|----------|---------------|------------------------|
| Spot | - | 0.9982 - 0.9985 |
| One-Month | 29 - 27 | 0.9953 - 0.9958 |
| Three-Month | 85 - 81 | 0.9897 - 0.9904 |
| Six-Month | 171 - 165 | 0.9811 - 0.9820 |

---

## Analyzing the Outright Prices

### Three Key Observations

**1. Dollar Trading at Forward Discount:**
- All forward rates are **lower** than spot
- Dollar costs **fewer Swiss francs** forward than spot
- In European terms: F < S means dollar discount

**2. Bid Prices Less Than Ask Prices:**
- All bid prices are less than corresponding ask prices
- Essential for dealers to be willing to make a market
- Example: 0.9953 < 0.9958 (one-month)

**3. Bid-Ask Spread Increases with Maturity:**

| Maturity | Spread (points) |
|----------|----------------|
| Spot | 3 points |
| One-Month | 5 points |
| Three-Month | 7 points |
| Six-Month | 9 points |

**Important:** These three conditions prevail **only because** the forward points were subtracted.

---

## Forward Points When Currency at Premium

### Rule for Adding Points

When forward prices trade at a **premium** to spot:
- The second number in the forward point pair is **larger** than the first
- **Add** the points to spot bid and ask prices

### Example

If three-month and six-month swap points were **5-9** and **13-19**:

**Three-Month:**
- Bid: 0.9982 + 0.0005 = **0.9987**
- Ask: 0.9985 + 0.0009 = **0.9994**
- Spread: 7 points

**Six-Month:**
- Bid: 0.9982 + 0.0013 = **0.9995**
- Ask: 0.9985 + 0.0019 = **1.0004**
- Spread: 9 points

---

## Forward Point Rule Summary

| If Second Point Is... | Action | Currency Status (in quoted terms) |
|----------------------|--------|----------------------------------|
| **Smaller** than first | **Subtract** from spot | Quoted currency at **discount** |
| **Larger** than first | **Add** to spot | Quoted currency at **premium** |
| **Equal** to first | Clarification needed | Ambiguous |

**Note:** If the forward points were, say, 29-29, further elaboration from the market maker would be needed. An electronic dealing system would state forward points as **-29-29** if they were to be subtracted.

---

## Exhibit 5.13: Spot and Forward Point Quotations for the Euro (May 7, 2019)

### American Terms ($/EUR)

| Maturity | Bid Points | Ask Points |
|----------|-----------|-----------|
| Spot | 1.1191 | 1.1196 |
| 1-week forward | 6.29 | 6.47 |
| 2-week forward | 12.76 | 12.86 |
| 3-week forward | 19.20 | 19.36 |
| 1-month forward | 29.57 | 29.77 |
| 2-month forward | 57.75 | 58.15 |
| 3-month forward | 86.63 | 86.93 |
| 4-month forward | 115.27 | 115.85 |
| 5-month forward | 143.24 | 144.12 |
| 6-month forward | 174.31 | 175.20 |
| 7-month forward | 199.12 | 199.63 |
| 8-month forward | 231.39 | 232.75 |
| 9-month forward | 259.70 | 261.25 |
| 10-month forward | 284.21 | 286.16 |
| 11-month forward | 311.36 | 314.18 |
| 1-year forward | 338.85 | 343.65 |
| 2-year forward | 643.87 | 648.71 |
| 5-year forward | 1482.50 | 1527.25 |
| 10-year forward | 2706.00 | 2826.00 |
| 15-year forward | 3139.00 | 3239.00 |
| 20-year forward | 3834.00 | 3984.00 |
| 30-year forward | 5259.40 | 5277.40 |

*Source: www.investing.com, May 7, 2019*

### Calculating Outright Forward Rates

Since ask points are **larger** than bid points for each pair, **add** the points to spot quotes.

**Example: Two-Year Forward**
- Forward points: Bid 643.87, Ask 648.71
- Spot quotes: 1.1191 - 1.1196

**Outright forward rates:**
- Bid: 1.1191 + 0.064387 = **1.18349**
- Ask: 1.1196 + 0.064871 = **1.18447**

---

## Interest Rate Relationship

### The Forward Premium/Discount and Interest Rates

The forward premium or discount measured in forward points captures the **interest rate differential** between two currencies.

### The Rule

**When the interest rate of the quoted (indirect) currency is LESS than the interest rate of the quoting (direct) currency:**
- Outright forward rate > Spot exchange rate
- Forward premium exists

**When the interest rate of the quoted currency is MORE than the interest rate of the quoting currency:**
- Outright forward rate < Spot exchange rate
- Forward discount exists

### Preview of Chapter 6 (Covered Interest Parity)

In American terms:
$$\frac{F - S}{S} \approx i_{\$} - i_f$$

Where:
- F = Forward rate
- S = Spot rate
- i_$ = U.S. dollar interest rate
- i_f = Foreign currency interest rate

---

## Retail Forward Market Considerations

### Wider Spreads

Like the spot market, the **bid-ask spread in the forward retail market is wider** than the interbank spread.

### Compensating Balances

In addition to the bid-ask spread, banks typically require retail clients to maintain a **compensating balance** to cover:
- Cost of bank's advisory services
- Assistance with forward FX transactions
- Other bank services

---

## Regulatory Considerations

### Dodd-Frank Act

Problems in OTC derivatives markets (generically "swaps") during the 2007-2008 global financial crisis led to new regulations designed to increase trading stability.

### Key Regulation Features

- Creation of central counterparty for guaranteeing both sides of trades
- Centralized clearing requirements
- Increased capital requirements

### FX Forward Exemption

**On November 16, 2012**, the Secretary of the U.S. Treasury Department **exempted** foreign exchange swaps and foreign exchange forward contracts from regulation as "swaps" under the Commodity Exchange Act (CEA), as amended by the Dodd-Frank Act.

### Rationale for Exemption

- Concern about implications of subjecting such a large market to CEA requirements
- Centralized clearing and trading requirements would require **massive capital backing**
- Much greater than for any other type of derivatives market

---

## Exchange-Traded Currency Funds (ETFs)

### Definition

An **exchange-traded fund (ETF)** is a portfolio of financial assets in which shares representing fractional ownership trade on an organized exchange.

### ETF Market Size

According to ETFGI (a consultancy tracking ETF trends):
- Global ETF industry assets reached **$5.4 trillion** (end of March 2019)
- New record high

### Currency ETFs

Currency ETFs are a segment within the broader ETF industry, allowing investors to take positions in currencies.

---

## CurrencyShares ETF Products

### History

- **2005:** Guggenheim Investments first offered the CurrencyShares Euro Trust
- **April 2018:** Invesco Ltd. acquired Guggenheim Investments' ETF business
- CurrencyShares product line transitioned to Invesco

### How Currency ETFs Work

**Using Euro Trust as Example:**

1. Trust obtains dollars from investors
2. Trust purchases euros
3. Euros held in two deposit accounts (one earns interest)
4. Guggenheim issues baskets of **50,000 shares** for trading
5. Each share represents **100 euros**
6. Shares trade on New York Stock Exchange
7. Shares denominated in U.S. dollars

### Net Asset Value (NAV)

The NAV of one share at any point in time reflects:
- Spot dollar value of 100 euros
- Plus accumulated interest
- Minus expenses

---

## Available CurrencyShares Trusts

### Nine Currency Trusts (as of 2019)

| Trust | Currency | ISO Code |
|-------|----------|----------|
| CurrencyShares Euro Trust | Euro | EUR |
| CurrencyShares Australian Dollar Trust | Australian Dollar | AUD |
| CurrencyShares British Pound Trust | British Pound Sterling | GBP |
| CurrencyShares Canadian Dollar Trust | Canadian Dollar | CAD |
| CurrencyShares Chinese Yuan Trust | Chinese Yuan | CNY |
| CurrencyShares Japanese Yen Trust | Japanese Yen | JPY |
| CurrencyShares Singapore Dollar Trust | Singapore Dollar | SGD |
| CurrencyShares Swedish Krona Trust | Swedish Krona | SEK |
| CurrencyShares Swiss Franc Trust | Swiss Franc | CHF |

### Total Value

Total NAV of all nine currency trusts: **~$1 billion** (April 2019)

---

## Benefits of Currency ETFs

### For Institutional Investors

- Easy way to take currency positions
- No need for forward contracts or FX accounts
- Trade like stocks on exchanges
- Transparent pricing

### For Retail Investors

- Access to currency markets previously difficult
- Low minimum investment (buy single shares)
- No need to open FX brokerage accounts
- Regulated exchange trading

### Currency as an Asset Class

Currency is now recognized as a **distinct asset class**, like:
- Stocks
- Bonds
- Commodities
- Real estate

Invesco currency trusts facilitate investing in these nine currencies.

---

## Comparison: Forward Contracts vs. Currency ETFs

| Feature | Forward Contracts | Currency ETFs |
|---------|------------------|---------------|
| Market type | OTC | Exchange-traded |
| Customization | Highly customizable | Standardized |
| Minimum size | Often $1 million+ | One share (~$100-150) |
| Settlement | Physical delivery or NDF | Sell shares on exchange |
| Interest earned | Implicit in forward points | Explicit in NAV |
| Counterparty risk | Bank risk | Trust structure |
| Transparency | Less transparent | Highly transparent |
| Suitable for | Institutions, hedging | All investors |

---

## Summary: Key Concepts

### Swap Transactions

1. Combine spot and forward trades
2. Most common type of interbank forward trade (~50%)
3. Help banks neutralize currency exposure
4. Forward points capture interest rate differential

### Forward Points

1. Difference between forward and spot rates
2. Add if second point > first (premium)
3. Subtract if second point < first (discount)
4. Remain stable even when spot fluctuates

### Currency ETFs

1. Allow easy currency investment
2. Trade on exchanges like stocks
3. Available for major currencies
4. Suitable for both institutional and retail investors

---

## Key Formulas

### Outright Forward from Swap Points

**If second point < first (subtract):**
$$F_{bid} = S_{bid} - \text{Bid Points}$$
$$F_{ask} = S_{ask} - \text{Ask Points}$$

**If second point > first (add):**
$$F_{bid} = S_{bid} + \text{Bid Points}$$
$$F_{ask} = S_{ask} + \text{Ask Points}$$

---

## Self-Test Questions

1. What is the difference between an outright forward transaction and a swap transaction?

2. If swap points are quoted as 85-81, should you add or subtract them from the spot rate?

3. Given spot SFr/$ = 0.9982-0.9985 and 3-month swap points of 85-81, calculate the outright forward rates.

4. Why did the U.S. Treasury exempt FX forwards from Dodd-Frank regulation?

5. How does a CurrencyShares ETF generate returns for investors?

---

## Key Takeaways

1. **Swap transactions** combine spot and forward trades to minimize bank currency exposure
2. **Forward points** provide shorthand notation for forward quotes relative to spot
3. Subtract points when second number is smaller; add when larger
4. Forward points capture **interest rate differentials** between currencies
5. Retail spreads are wider than interbank spreads; compensating balances may be required
6. FX forwards and swaps are **exempt from Dodd-Frank** swap regulation
7. **Currency ETFs** allow easy currency investment for all investor types
8. Currency is now recognized as a **distinct asset class**
