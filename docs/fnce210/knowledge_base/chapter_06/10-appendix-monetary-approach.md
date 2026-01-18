# Appendix 6A: Purchasing Power Parity and Exchange Rate Determination

## Overview

Although PPP itself can be viewed as a theory of exchange rate determination, it also serves as a foundation for a more complete theory: the **monetary approach**.

The **monetary approach**, associated with the **Chicago School of Economics**, is based on two basic tenets:
1. **Purchasing Power Parity (PPP)**
2. **Quantity Theory of Money**

---

## The Quantity Theory of Money

### Basic Concept

The quantity theory of money describes the relationship between the money supply and the price level in an economy.

### The Quantity Equation

For any country:

$$M \times V = P \times Y$$

Where:
- $M$ = Money supply
- $V$ = Velocity of money (speed at which money circulates)
- $P$ = General price level
- $Y$ = Real output (real GDP)

### Deriving the Price Level

Rearranging for the price level:

$$P = \frac{M \times V}{Y}$$

### For Two Countries

**United States (Equation 6A.1A):**
$$\boxed{P_\$ = \frac{M_\$ \times V_\$}{y_\$}}$$

**United Kingdom (Equation 6A.1B):**
$$\boxed{P_£ = \frac{M_£ \times V_£}{y_£}}$$

Where:
- $M$ = Money supply
- $V$ = Velocity of money
- $y$ = National aggregate output
- $P$ = General price level
- Subscripts denote countries

---

## Deriving the Monetary Approach

### Step 1: Start with PPP

From absolute PPP (Equation 6.13):
$$S = \frac{P_\$}{P_£}$$

### Step 2: Substitute Price Level Equations

Substituting Equations 6A.1A and 6A.1B into PPP:

$$S = \frac{M_\$ V_\$ / y_\$}{M_£ V_£ / y_£}$$

### Step 3: Simplify

$$\boxed{S = \frac{M_\$}{M_£} \times \frac{V_\$}{V_£} \times \frac{y_£}{y_\$}}$$

**(Equation 6A.2)**

---

## Interpreting the Monetary Approach

### Three Determinants of Exchange Rate

According to the monetary approach, exchange rates are determined by:

| Factor | Ratio | Effect of Increase in U.S. Variable |
|--------|-------|-------------------------------------|
| **Relative Money Supplies** | $M_\$/M_£$ | Dollar depreciates (S↑) |
| **Relative Velocities** | $V_\$/V_£$ | Dollar depreciates (S↑) |
| **Relative Outputs** | $y_£/y_\$$ | Dollar appreciates (S↓) |

### Detailed Interpretations

#### 1. Relative Money Supplies ($M_\$/M_£$)

**All else equal, an increase in the U.S. money supply will result in a proportionate depreciation of the dollar against the pound.**

- More dollars → each dollar worth less
- S increases (more dollars per pound)
- Effect is **proportionate** to money supply change

**Example:**
If U.S. money supply doubles while U.K. money supply unchanged:
- Exchange rate doubles
- $1.50/£ becomes $3.00/£

#### 2. Relative Velocities ($V_\$/V_£$)

**An increase in the velocity of the dollar has the same effect as an increased supply of dollars.**

- Higher velocity → dollars circulate faster
- More "effective" dollars in economy
- Puts downward pressure on dollar

**Intuition:**
Velocity measures how actively money is used. Higher velocity has similar inflationary effect as more money.

#### 3. Relative Outputs ($y_£/y_\$$)

**An increase in U.S. output will result in a proportionate appreciation of the dollar.**

- More goods produced → more demand for money
- Absorbs money supply without inflation
- Dollar strengthens

**Note:** Output appears in the ratio as $y_£/y_\$$ (foreign/domestic), so:
- U.S. output ↑ → $y_£/y_\$$ ↓ → S↓ → Dollar appreciates
- U.K. output ↑ → $y_£/y_\$$ ↑ → S↑ → Dollar depreciates

---

## Empirical Implementation

### Logarithmic Form (Equation 6.19)

For empirical testing, the monetary approach is often written in logarithmic form:

$$s = \alpha + \beta_1(m - m^*) + \beta_2(v - v^*) + \beta_3(y^* - y) + u$$

Where lowercase letters denote natural logarithms:
- $s$ = ln(S)
- $m$ = ln(M)
- $v$ = ln(V)
- $y$ = ln(Y)
- * denotes foreign country
- $u$ = error term

### Expected Coefficient Signs

If the monetary approach holds strictly:
- $\alpha$ = 0
- $\beta_1$ = 1 (money supply)
- $\beta_2$ = 1 (velocity)
- $\beta_3$ = 1 (output)

### Practical Challenges

| Challenge | Description |
|-----------|-------------|
| Measuring velocity | V not directly observable; must be estimated |
| Parameter stability | β's may change over time |
| Additional factors | Many other variables affect exchange rates |
| Short-run dynamics | Model describes long-run equilibrium |

---

## The Monetary Approach as Long-Run Theory

### Key Assumption: Price Flexibility

The monetary approach assumes that **prices adjust fully and completely**. This is critical because:

$$P = \frac{M \times V}{Y}$$

requires that price level responds proportionately to money supply changes.

### Why This is a Long-Run Theory

**In reality, prices are often "sticky" in the short run:**

| Source of Price Stickiness | Example |
|---------------------------|---------|
| **Labor contracts** | Wage rates fixed for contract duration |
| **Menu costs** | Cost of changing prices (catalogs, menus) |
| **Long-term contracts** | Pre-agreed prices in business contracts |
| **Implicit contracts** | Firms reluctant to raise prices on regular customers |

### Implications

- Short-run: Prices sticky → PPP doesn't hold → monetary approach less accurate
- Long-run: Prices adjust → PPP approximated → monetary approach more relevant

---

## Summary of Monetary Approach

### Core Relationships

```
Money Supply (M) ──────┐
                       │
Velocity (V) ──────────┼──→ Price Level (P) ──→ Exchange Rate (S)
                       │         ↑
Output (Y) ────────────┘         │
                                 │
                         (via PPP)
```

### Key Equation

$$S = \frac{M_\$}{M_£} \times \frac{V_\$}{V_£} \times \frac{y_£}{y_\$}$$

### Predictions

| If This Increases | Exchange Rate Effect | Reason |
|-------------------|---------------------|--------|
| Domestic money supply | Domestic currency depreciates | More money → higher prices → weaker currency |
| Domestic velocity | Domestic currency depreciates | Same effect as more money |
| Domestic output | Domestic currency appreciates | More goods absorb money → lower prices |
| Foreign money supply | Domestic currency appreciates | Mirror of domestic effects |
| Foreign velocity | Domestic currency appreciates | Mirror of domestic effects |
| Foreign output | Domestic currency depreciates | Mirror of domestic effects |

---

## Limitations and Extensions

### Limitations

1. **Assumes prices are perfectly flexible** (unrealistic in short run)
2. **Ignores capital flows** (financial markets affect exchange rates)
3. **Assumes PPP holds continuously** (empirically weak)
4. **Doesn't capture risk and uncertainty** (risk premia matter)
5. **Simplified view of money demand** (other factors affect velocity)

### Extensions

More sophisticated models extend the monetary approach by incorporating:
- **Interest rate differentials** (portfolio balance models)
- **Price stickiness** (Dornbusch overshooting model)
- **Current account dynamics** (intertemporal models)
- **Expectations** (forward-looking models)

---

## Relevance for International Finance

### Despite Limitations, Monetary Approach is Valuable Because:

1. **Provides intuition** about fundamental drivers of exchange rates
2. **Long-run benchmark** for exchange rate expectations
3. **Policy analysis** framework for understanding currency movements
4. **Foundation** for more complex models
5. **Historical explanation** of exchange rate behavior during hyperinflations

### Practical Applications

| Application | How Monetary Approach Helps |
|-------------|----------------------------|
| Currency crisis analysis | Explains depreciation due to money printing |
| Inflation targeting | Shows link between monetary policy and currency |
| Long-term forecasting | Provides fundamental equilibrium level |
| Central bank policy | Guides understanding of monetary transmission |

---

## Key Takeaways

1. The **monetary approach** combines PPP with the quantity theory of money
2. Exchange rate depends on **relative money supplies, velocities, and outputs**
3. Model is best viewed as **long-run equilibrium** theory
4. **Price stickiness** limits short-run applicability
5. Remains an influential **benchmark** despite empirical limitations
6. Forms the **foundation** for more sophisticated exchange rate models

---

## Formula Summary

| Formula | Description |
|---------|-------------|
| $P = MV/Y$ | Quantity theory (price level) |
| $S = (M_\$/M_£)(V_\$/V_£)(y_£/y_\$)$ | Monetary approach to exchange rates |
| $s = \alpha + \beta_1(m-m^*) + \beta_2(v-v^*) + \beta_3(y^*-y) + u$ | Empirical form |

---

## Review Questions

1. What are the two basic tenets underlying the monetary approach to exchange rate determination?
2. Derive the monetary approach equation from PPP and the quantity theory of money.
3. According to the monetary approach, what happens to the exchange rate if the domestic money supply increases?
4. Why is the monetary approach considered a long-run theory?
5. What is price stickiness and how does it affect the short-run validity of the monetary approach?
6. List three limitations of the monetary approach.

---

## References & Suggested Readings

The textbook provides an extensive list of references including:

- **Abuaf, N., and P. Jorion (1990):** "Purchasing Power Parity in the Long Run," *Journal of Finance*
- **Akram, Rime, and Sarno (2008):** "Arbitrage in the Foreign Exchange Market," *Journal of International Economics*
- **Crucini and Shintani (2008):** "Persistence in Law of One Price Deviations," *Journal of Monetary Economics*
- **Du, Tepper, and Verdelhan (2018):** "Deviations from Covered Interest Rate Parity," *Journal of Finance*
- **Eun and Sabherwal (2002):** "Forecasting Exchange Rates: Do Banks Know Better?" *Global Finance Journal*
- **Fisher, Irving (1980):** *The Theory of Interest* (reprint edition)
- **Frankel and Rose (1996):** "A Panel Project on Purchasing Power Parity," *Journal of International Economics*
- **Meese and Rogoff (1983):** "Empirical Exchange Rate Models of the Seventies," *Journal of International Economics*
- **Rogoff (1996):** "The Purchasing Power Parity Puzzle," *Journal of Economic Literature*
- **Rossi (2013):** "Exchange Rate Predictability," *Journal of Economic Literature*

---

*Previous: [Problems and Applications](09-problems-and-applications.md)*

*Return to: [Chapter 6 README](README.md)*
