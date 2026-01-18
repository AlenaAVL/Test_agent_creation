# Interest Rate Parity (IRP)

## Definition

**Interest Rate Parity (IRP)** is an arbitrage condition that must hold when international financial markets are in equilibrium. It is a manifestation of the Law of One Price applied to international money market instruments and provides a linkage between interest rates in two different countries.

## Historical Background

The IRP relationship has been known among currency traders since the late 19th century. However, it was only during the 1920s that the relationship became widely known to the public from the writings of **John M. Keynes** and other economists.

## Derivation of Interest Rate Parity

### Setup: Two Investment Alternatives

Suppose you have $1 to invest over a one-year period. Consider two alternative ways of investing your fund:

1. **Domestic Investment**: Invest domestically at the U.S. interest rate
2. **Foreign Investment**: Invest in a foreign country (e.g., U.K.) at the foreign interest rate and hedge the exchange risk by selling the maturity value forward

### Alternative 1: Domestic Investment

If you invest $1 domestically at the U.S. interest rate ($i_\$$), the maturity value in one year will be:

$$\text{Maturity Value} = \$1 \times (1 + i_\$)$$

Because you are assumed to invest in a default-free instrument (like a U.S. Treasury note), there is no uncertainty about the future maturity value of your investment in dollar terms.

### Alternative 2: Foreign Investment with Forward Hedge

To invest in the U.K., you carry out the following sequence of transactions:

| Step | Action | Amount |
|------|--------|--------|
| 1 | Exchange $1 for pounds at spot rate S | £(1/S) |
| 2 | Invest pound amount at U.K. interest rate ($i_£$) | Maturity: £(1/S)(1 + $i_£$) |
| 3 | Sell maturity value forward at rate F | $[(1/S)(1 + $i_£$)]F |

**Notation:**
- $S$ = Spot exchange rate ($/£) - American terms
- $F$ = Forward exchange rate ($/£) - American terms
- $i_\$$ = U.S. interest rate
- $i_£$ = U.K. interest rate

### Why the Forward Hedge Eliminates Exchange Risk

When your British investment matures in one year:
- You receive the full maturity value: £(1/S)(1 + $i_£$)
- You deliver this exact amount to the forward contract counterparty
- Your net pound position is reduced to **zero**
- Exchange risk is **completely hedged**

### The Effective Dollar Interest Rate from Foreign Investment

Because you've hedged the exchange risk by a forward contract, you've effectively **redenominated** the U.K. investment in dollar terms.

The "effective" dollar interest rate from the U.K. investment alternative is:

$$\text{Effective Rate} = \frac{F}{S}(1 + i_£) - 1$$

## The IRP Equilibrium Condition

### Why Returns Must Be Equal

The domestic (U.S.) and foreign (U.K.) investments are **equivalent investments** because:
- Same initial investment ($1)
- Same amount of risk (zero)
- Same investment period (one year)

**Arbitrage equilibrium dictates that the future dollar proceeds from both investments must be the same.**

### Formal Statement of IRP (Equation 6.1)

$$\boxed{(1 + i_\$) = \frac{F}{S}(1 + i_£)}$$

Or alternatively:

$$\boxed{F = S \left[\frac{1 + i_\$}{1 + i_£}\right]}$$

### General Version of IRP (Equation 6.3)

Using $i^*$ to represent any foreign interest rate:

$$(1 + i_\$) = \frac{F}{S}(1 + i^*)$$

$$F = S \left[\frac{1 + i_\$}{1 + i^*}\right]$$

### IRP in European Terms

If exchange rates are expressed as amount of foreign currency per dollar:

$$(1 + i_\$) = \frac{S}{F}(1 + i_£)$$

## Alternative Derivation: Arbitrage Portfolio Approach

IRP can also be derived by constructing an **arbitrage portfolio** that involves:
- No net investment
- No risk

Then requiring that such a portfolio should not generate any net cash flow in equilibrium.

### Constructing the Arbitrage Portfolio

| Position | Action |
|----------|--------|
| 1 | Borrow $S in the United States (enough to buy £1 spot) |
| 2 | Lend £1 in the U.K. at the U.K. interest rate |
| 3 | Sell the maturity value of the U.K. investment forward |

### Cash Flow Analysis

**At Time 0 (Today):**
| Transaction | Dollar Cash Flow | Pound Cash Flow |
|-------------|-----------------|-----------------|
| Borrow $S | +$S | - |
| Buy £1 spot | -$S | +£1 |
| Lend £1 | - | -£1 |
| **Net** | **$0** | **£0** |

The portfolio is **self-financing** - it costs nothing to establish.

**At Time 1 (Maturity):**
| Transaction | Dollar Cash Flow | Pound Cash Flow |
|-------------|-----------------|-----------------|
| Repay U.S. loan | -$S(1 + $i_\$$) | - |
| Receive U.K. investment | - | +£(1 + $i_£$) |
| Deliver pounds forward | +$F(1 + $i_£$) | -£(1 + $i_£$) |
| **Net** | **$F(1 + $i_£$) - S(1 + $i_\$$)** | **£0** |

### Equilibrium Requirement (Equation 6.2)

Because no one should make certain profits from holding this arbitrage portfolio:

$$(1 + i_£)F - (1 + i_\$)S = 0$$

Rearranging yields the same IRP condition as Equation 6.1.

## IRP Approximation (Equation 6.4)

The IRP relationship is sometimes approximated as:

$$\boxed{(i_\$ - i^*) = \left[\frac{F - S}{S}\right](1 + i^*) \approx \frac{F - S}{S}}$$

Where $(F - S)/S$ is the **forward premium (or discount)**.

### Interpretation

The interest rate differential approximately equals the forward premium or discount:

$$i_\$ - i^* \approx \frac{F - S}{S}$$

## Forward Premium and Discount

### Definitions

| Condition | Forward Rate vs. Spot | Dollar Status | Interpretation |
|-----------|----------------------|---------------|----------------|
| F > S | Forward > Spot | Dollar at **discount** | Dollar expected to depreciate |
| F < S | Forward < Spot | Dollar at **premium** | Dollar expected to appreciate |
| F = S | Forward = Spot | Flat | No expected change |

### Relationship to Interest Rates

From IRP:

| Condition | Interest Rate Relationship | Forward Status |
|-----------|---------------------------|----------------|
| $i_\$ > i_£$ | U.S. rate higher | Dollar at forward discount (F > S) |
| $i_\$ < i_£$ | U.S. rate lower | Dollar at forward premium (F < S) |
| $i_\$ = i_£$ | Rates equal | F = S |

### Economic Intuition

- If U.S. interest rate is **higher**: Dollar must be at a **forward discount** to compensate foreign investors for expected dollar depreciation
- If U.S. interest rate is **lower**: Dollar must be at a **forward premium** to compensate U.S. investors for expected dollar appreciation

**Otherwise, nobody would hold securities denominated in the currency expected to depreciate.**

## Numerical Example: Checking IRP

**Given:**
- U.S. interest rate: $i_\$$ = 5% per annum
- U.K. interest rate: $i_£$ = 8% per annum
- Spot rate: S = $1.80/£
- Forward rate (1-year): F = $1.78/£

**Calculate IRP-implied forward rate:**

$$F_{IRP} = S \times \frac{1 + i_\$}{1 + i_£} = \$1.80 \times \frac{1.05}{1.08} = \$1.75/£$$

**Compare:**
- IRP-implied forward rate: $1.75/£
- Actual forward rate: $1.78/£

Since $1.78 ≠ $1.75, **IRP is not holding** - arbitrage opportunity exists.

## Interest Rate Parity and Exchange Rate Determination

### Reformulating IRP for Spot Rate (Equation 6.6)

Being an arbitrage equilibrium condition, IRP has immediate implications for exchange rate determination:

$$\boxed{S = \left[\frac{1 + i_£}{1 + i_\$}\right]F}$$

### Determinants of the Spot Rate

Given the forward exchange rate, the spot exchange rate depends on **relative interest rates**:

| Change | Effect on Dollar |
|--------|------------------|
| U.S. interest rate increases ($i_\$$ ↑) | Dollar appreciates (S ↓) |
| U.S. interest rate decreases ($i_\$$ ↓) | Dollar depreciates (S ↑) |
| U.K. interest rate increases ($i_£$ ↑) | Dollar depreciates (S ↑) |
| U.K. interest rate decreases ($i_£$ ↓) | Dollar appreciates (S ↓) |

### Why Higher Interest Rates Strengthen the Currency

A higher U.S. interest rate will:
1. Attract capital to the United States
2. Increase the demand for dollars
3. Lead to appreciation of the dollar (lower S)

## The Role of Expectations

### Forward Rate as Expected Future Spot Rate (Equation 6.7)

Under certain conditions, the forward exchange rate can be viewed as the market's **consensus forecast** of the future spot exchange rate:

$$F = E(S_{t+1}|I_t)$$

Where:
- $S_{t+1}$ = Future spot rate when forward contract matures
- $I_t$ = Set of information currently available
- $E(\cdot|I_t)$ = Expected value conditional on current information

### Combining with IRP (Equation 6.8)

When Equations 6.6 and 6.7 are combined:

$$\boxed{S = \left[\frac{1 + i_£}{1 + i_\$}\right]E(S_{t+1}|I_t)}$$

### Two Important Implications

#### 1. Self-Fulfilling Expectations

> **When people "expect" the exchange rate to go up in the future, it goes up now.**

The expected future exchange rate is a major determinant of the current exchange rate. People's expectations become self-fulfilling.

#### 2. News-Driven Exchange Rate Behavior

- People form expectations based on available information ($I_t$)
- As they receive news continuously, they update expectations
- Exchange rate exhibits **dynamic and volatile** short-term behavior
- Since news is unpredictable, forecasting future exchange rates is difficult

## Uncovered Interest Rate Parity (Equation 6.9)

When the forward rate F is replaced by the expected future spot rate $E(S_{t+1})$:

$$\boxed{(i_\$ - i_£) \approx E(e)}$$

Where $E(e)$ is the expected rate of change in the exchange rate:

$$E(e) = \frac{E(S_{t+1}) - S_t}{S_t}$$

### Interpretation

The interest rate differential between two countries approximately equals the expected rate of change in the exchange rate.

### Example

If:
- U.S. interest rate: 5% per annum
- U.K. interest rate: 8% per annum

Then uncovered IRP suggests the pound is expected to **depreciate** against the dollar by about 3%:

$$E(e) \approx 5\% - 8\% = -3\%$$

### Covered vs. Uncovered IRP

| Feature | Covered IRP | Uncovered IRP |
|---------|-------------|---------------|
| Forward hedge | Yes | No |
| Risk | Zero | Exchange rate risk |
| Empirical validity | Strong | Weak |
| Arbitrage possible | Yes (if violated) | No (speculative) |

## Decision Rules When IRP is Violated

### For Investing

| Condition | Decision |
|-----------|----------|
| $(1 + i_\$) > \frac{F}{S}(1 + i_£)$ | Invest in the United States |
| $(1 + i_\$) < \frac{F}{S}(1 + i_£)$ | Invest in the U.K. (with forward hedge) |
| $(1 + i_\$) = \frac{F}{S}(1 + i_£)$ | Indifferent |

### For Borrowing

Choose to borrow where the effective dollar interest cost is lower.

## Summary Table: Key IRP Formulas

| Formula | Equation Number | Description |
|---------|-----------------|-------------|
| $(1 + i_\$) = \frac{F}{S}(1 + i_£)$ | 6.1 | Basic IRP condition |
| $(1 + i_£)F - (1 + i_\$)S = 0$ | 6.2 | Arbitrage portfolio equilibrium |
| $F = S\left[\frac{1 + i_\$}{1 + i^*}\right]$ | 6.3 | General IRP (forward rate) |
| $(i_\$ - i^*) \approx \frac{F - S}{S}$ | 6.4 | IRP approximation |
| $S = \left[\frac{1 + i_£}{1 + i_\$}\right]F$ | 6.6 | Spot rate determination |
| $F = E(S_{t+1}\|I_t)$ | 6.7 | Forward as expected spot |
| $S = \left[\frac{1 + i_£}{1 + i_\$}\right]E(S_{t+1}\|I_t)$ | 6.8 | Spot with expectations |
| $(i_\$ - i_£) \approx E(e)$ | 6.9 | Uncovered IRP |

## Key Takeaways

1. **IRP is an arbitrage condition** that links interest rates in two countries with their spot and forward exchange rates

2. **When IRP holds**, investors are indifferent between domestic and foreign investments with forward hedging

3. **The forward premium/discount** reflects the interest rate differential between countries

4. **Higher interest rates** attract capital and strengthen the currency (all else equal)

5. **Expectations matter**: The forward rate reflects market expectations about future spot rates

6. **Uncovered IRP** relates interest differentials to expected exchange rate changes but often fails empirically

7. **IRP violations** create covered interest arbitrage opportunities

> **Cross-Reference**: IRP (Equation 6.3) serves as the pricing foundation for currency futures in **Chapter 7**. The same no-arbitrage logic ensures that futures prices equal forward prices, and the IRP relationship determines the cost-of-carry in derivative pricing models.

---

## Practice Problems

1. The U.S. interest rate is 4% and the euro interest rate is 2%. The spot rate is $1.10/euro. Calculate the IRP-implied one-year forward rate.

2. If the forward rate is $1.12/euro (using the data above), determine whether IRP holds. Which currency is at a forward premium?

3. Explain why a country with higher interest rates should have its currency at a forward discount.

---

*Previous: [Introduction and Law of One Price](01-introduction-and-law-of-one-price.md)*

*Next: [Covered Interest Arbitrage](03-covered-interest-arbitrage.md)*
