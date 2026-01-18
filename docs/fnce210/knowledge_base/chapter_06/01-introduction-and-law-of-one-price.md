# Introduction and the Law of One Price

## Chapter Overview

For companies and investors alike, it is important to have a firm understanding of the forces driving exchange rate changes as these changes would affect investment and financing opportunities. This chapter examines several key international parity relationships, such as interest rate parity and purchasing power parity, that have profound implications for international financial management.

An understanding of these parity relationships provides insights into:
1. **How foreign exchange rates are determined**
2. **How to forecast foreign exchange rates**

## The Law of One Price (LOP)

### Definition

The **Law of One Price (LOP)** prevails when the same or equivalent things are trading at the same price across different locations or markets, precluding profitable arbitrage opportunities.

### Fundamental Principle

Many equilibrium pricing relationships in finance are obtained from imposing the law of one price:

> **Two things that are equal to each other must be selling for the same price.**

### Mathematical Expression

If good X is identical in two markets (A and B), then:

$$P_A^X = S \times P_B^X$$

Where:
- $P_A^X$ = Price of good X in market A (in currency A)
- $P_B^X$ = Price of good X in market B (in currency B)
- $S$ = Exchange rate (units of currency A per unit of currency B)

### Examples of LOP

**Example 1: Gold Markets**
If gold trades at $1,800 per ounce in New York and the exchange rate is $1.20/euro, then gold should trade at:
$$\text{Gold price in euros} = \frac{\$1,800}{\$1.20/€} = €1,500 \text{ per ounce}$$

**Example 2: Financial Securities**
If a stock trades on both the NYSE and London Stock Exchange, the dollar price in New York should equal the pound price in London multiplied by the $/£ exchange rate.

## Arbitrage

### Definition

**Arbitrage** can be defined as:

> *The act of simultaneously buying and selling the same or equivalent assets or commodities for the purpose of making certain, guaranteed profits.*

### Key Characteristics of Arbitrage

| Characteristic | Description |
|----------------|-------------|
| **Zero Investment** | No initial capital required (self-financing) |
| **Zero Risk** | Profit is guaranteed, not probabilistic |
| **Positive Profit** | Certain gain from the transaction |
| **Simultaneity** | Buying and selling occur at the same time |

### Arbitrage vs. Speculation

| Aspect | Arbitrage | Speculation |
|--------|-----------|-------------|
| Risk | Zero (risk-free) | Positive (risky) |
| Investment | Zero (self-financing) | Requires capital |
| Profit | Guaranteed | Uncertain |
| Time horizon | Instantaneous | Variable |

### Example: Triangular Arbitrage (Review from Chapter 5)

If exchange rates are:
- USD/EUR = 1.20
- USD/GBP = 1.35
- EUR/GBP = 1.15

Check for arbitrage:
- Implied EUR/GBP = (USD/GBP)/(USD/EUR) = 1.35/1.20 = 1.125

Since 1.125 ≠ 1.15, arbitrage opportunity exists.

## Market Equilibrium and Arbitrage

### Equilibrium Condition

> **The market can be said to be in equilibrium when no profitable arbitrage opportunities exist.**

### How Arbitrage Restores Equilibrium

1. **Detection**: Traders identify price discrepancies
2. **Execution**: Arbitrageurs simultaneously buy cheap and sell expensive
3. **Price Adjustment**:
   - Buying pressure raises the lower price
   - Selling pressure lowers the higher price
4. **Equilibrium**: Prices converge until arbitrage profit = 0

### Speed of Adjustment

In modern financial markets with electronic trading:
- Arbitrage opportunities are detected within milliseconds
- High-frequency trading algorithms exploit tiny discrepancies
- Equilibrium is typically restored very quickly

## Parity Relationships as Arbitrage Equilibrium Conditions

The international parity relationships examined in this chapter represent **arbitrage equilibrium conditions**:

| Parity Condition | What It Ensures |
|------------------|-----------------|
| **Interest Rate Parity (IRP)** | No arbitrage between domestic and foreign money markets |
| **Purchasing Power Parity (PPP)** | No arbitrage in goods markets across countries |

### Why Parity Conditions Matter

1. **Pricing Benchmarks**: Define "fair value" for exchange rates
2. **Arbitrage Signals**: Deviations indicate potential profit opportunities
3. **Forecasting Tools**: Provide theoretical basis for exchange rate predictions
4. **Risk Management**: Help identify hedging needs and opportunities

## The Arbitrage Process

### General Framework

```
Step 1: Identify two equivalent positions in different markets
Step 2: Compare the prices/returns of these positions
Step 3: If prices differ:
        - Buy in the cheaper market
        - Sell in the expensive market
        - Lock in risk-free profit
Step 4: Market forces eliminate the price discrepancy
```

### International Finance Applications

| Market | Arbitrage Type | Parity Condition |
|--------|---------------|------------------|
| Money Markets | Covered Interest Arbitrage | Interest Rate Parity |
| Goods Markets | Commodity Arbitrage | Purchasing Power Parity |
| Foreign Exchange | Triangular Arbitrage | Cross-rate consistency |

## Barriers to Arbitrage

While arbitrage should theoretically eliminate price discrepancies, real-world frictions can prevent perfect arbitrage:

### Transaction Costs
- Bid-ask spreads in FX markets
- Brokerage commissions
- Wire transfer fees

### Market Frictions
- Capital controls and regulations
- Taxes on cross-border transactions
- Legal restrictions on foreign investment

### Information Asymmetries
- Different market hours
- Delays in price dissemination
- Limited access to certain markets

### Execution Risk
- Prices may change before all legs are executed
- Counterparty risk
- Settlement risk

## Implications for Exchange Rate Theory

### Short-Run vs. Long-Run

- **Short-run**: Financial arbitrage (IRP) tends to dominate
- **Long-run**: Goods arbitrage (PPP) becomes more relevant

### Key Insight

> Exchange rates adjust to eliminate arbitrage opportunities across international financial and goods markets.

## Preview of Chapter Topics

The remainder of this chapter explores specific arbitrage equilibrium conditions:

1. **Interest Rate Parity (IRP)**: Links interest rates, spot rates, and forward rates
2. **Covered Interest Arbitrage**: Exploiting IRP violations
3. **Purchasing Power Parity (PPP)**: Links exchange rates and price levels
4. **Fisher Effects**: Links interest rates and inflation expectations
5. **Forecasting Approaches**: Methods to predict exchange rate movements

## Key Takeaways

1. The **Law of One Price** states that identical goods should sell for the same price in different markets when expressed in a common currency
2. **Arbitrage** is a risk-free, zero-investment strategy that generates guaranteed profits
3. Markets are in **equilibrium** when no arbitrage opportunities exist
4. **Parity conditions** (IRP, PPP) represent arbitrage equilibrium conditions
5. Real-world **frictions** can cause temporary deviations from parity conditions
6. Understanding these relationships is crucial for:
   - Exchange rate determination
   - Exchange rate forecasting
   - International investment decisions

---

## Review Questions

1. Define the Law of One Price and explain why it should hold in efficient markets.
2. What distinguishes arbitrage from speculation?
3. List three characteristics that define a true arbitrage opportunity.
4. Explain how arbitrage activity restores market equilibrium.
5. What barriers might prevent arbitrage from working perfectly?

---

*Next: [Interest Rate Parity](02-interest-rate-parity.md)*
