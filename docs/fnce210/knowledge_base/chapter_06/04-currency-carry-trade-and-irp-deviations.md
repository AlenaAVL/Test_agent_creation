# Currency Carry Trade and Reasons for Deviations from Interest Rate Parity

## Currency Carry Trade

### Definition

**Currency carry trade** involves:
- **Buying** (investing in) a high-yielding currency
- **Funding** (borrowing in) a low-yielding currency
- **Without any hedging** of exchange rate risk

This is essentially **uncovered interest arbitrage** - exploiting interest rate differentials without forward cover.

### Difference from Covered Interest Arbitrage

| Feature | Covered Interest Arbitrage | Currency Carry Trade |
|---------|---------------------------|---------------------|
| Forward hedge | Yes | No |
| Exchange rate risk | Eliminated | Fully exposed |
| Risk level | Zero (risk-free) | High (risky) |
| Based on | IRP violations | UIP violations |
| Profit certainty | Guaranteed | Uncertain |

### Popular Funding Currencies

**Low-interest-rate currencies commonly used for funding:**

| Currency | Reason |
|----------|--------|
| **Japanese Yen (JPY)** | Near-zero interest rates since mid-1990s; most popular funding currency |
| **Swiss Franc (CHF)** | Historically low interest rates |
| **U.S. Dollar (USD)** | Low rates following Federal Reserve's response to Great Recession |
| **Euro (EUR)** | Low rates due to ECB policy |

### Popular Investment Currencies

**High-interest-rate currencies for investment:**

| Currency | Typical Interest Advantage |
|----------|---------------------------|
| **Australian Dollar (AUD)** | Higher commodity-linked rates |
| **New Zealand Dollar (NZD)** | Higher rates in stable economy |
| **British Pound (GBP)** | Often higher than major currencies |
| **Emerging Market Currencies** | Higher rates (but higher risk) |

### Carry Trade Profitability Condition

A carry trade borrowing in yen and investing in Australian dollars is profitable when:

$$\boxed{i_{A\$} - i_¥ > e_{A\$,¥}}$$

Where:
- $i_{A\$}$ = Australian dollar interest rate
- $i_¥$ = Japanese yen interest rate
- $e_{A\$,¥}$ = Rate of appreciation of the yen against the Australian dollar

### Scenario Analysis

| Scenario | Yen Movement | Effect on Carry Trade |
|----------|--------------|----------------------|
| Yen depreciates | $e_{A\$,¥} < 0$ | **Very profitable** - negative funding cost |
| Yen stable | $e_{A\$,¥} = 0$ | Profitable - earn interest differential |
| Yen appreciates modestly | $0 < e_{A\$,¥} < (i_{A\$} - i_¥)$ | Still profitable |
| Yen appreciates significantly | $e_{A\$,¥} > (i_{A\$} - i_¥)$ | **Unprofitable** - loss |

### Example: Carry Trade Calculation

**Given:**
- Japanese yen interest rate: 0.50% per annum
- Australian dollar interest rate: 4.50% per annum
- Interest rate spread: 4.00%

**Scenario 1: Yen depreciates by 1.25%**
- Effective funding cost: 0.50% - 1.25% = **-0.75%** (negative cost = gain!)
- Total return: 4.50% + 0.75% = **5.25%**

**Scenario 2: Yen appreciates by 5%**
- Loss from currency movement: 5%
- Interest earned: 4.50%
- Interest paid: 0.50%
- Net result: 4.50% - 0.50% - 5% = **-1.00%** (loss)

### Why Carry Trade Violates Uncovered Interest Parity

According to uncovered IRP:
$$(i_\$ - i_£) \approx E(e)$$

If UIP held, the **expected** depreciation of the high-yield currency would exactly offset the interest rate advantage, making carry trades **unprofitable on average**.

**However, empirically, UIP often fails:**
- High-yield currencies often **don't depreciate** as much as UIP predicts
- Sometimes they even **appreciate** in the short run
- This creates persistent carry trade profits

### Historical Evidence: Exhibit 6.3

The textbook's Exhibit 6.3 shows six-month carry trade results for the Australian Dollar-Japanese Yen pair:

**Profitable Periods:**
- 2000-2007: Yen often depreciated against AUD
- 2009-2014: Similar pattern

**Unprofitable Periods:**
- Second half of 2008: **Sharp yen appreciation** during global financial crisis
- Yen surged as a "safe-haven" asset
- Generated significant losses for carry traders

### Risks of Carry Trade

| Risk | Description |
|------|-------------|
| **Currency risk** | Funding currency may appreciate sharply |
| **Volatility risk** | Exchange rate swings can exceed interest differential |
| **Liquidity risk** | Difficult to unwind positions in crisis |
| **Leverage risk** | Many carry trades use borrowed money |
| **Crowded trade risk** | When everyone exits, losses compound |

### The "Carry Trade Unwind"

When market conditions deteriorate:
1. Risk aversion increases
2. Investors flee to safe-haven currencies (JPY, CHF, USD)
3. Funding currencies appreciate sharply
4. Carry trade losses accelerate
5. More investors exit → further appreciation → **self-reinforcing spiral**

---

## Reasons for Deviations from Interest Rate Parity

Although IRP tends to hold quite well, it may not hold precisely all the time.

### Empirical Evidence on IRP Deviations

#### High-Frequency Studies

**Akram, Rime, and Sarno (2008):**
- Examined deviations from covered IRP using high-frequency data
- Currency pairs: USD vs. EUR, GBP, JPY
- Period: Seven months in 2004
- **Findings:**
  - No profitable arbitrage opportunities **on average**
  - Numerous **short-lived** deviations that were profitable
  - Deviations long enough for traders to exploit

#### Ultra-Long-Term Studies

**Lothian and Wu (2011):**
- Tested uncovered IRP using data spanning **two centuries**
- Currency pairs: French franc/sterling, U.S. dollar/sterling
- **Findings:**
  - Uncovered IRP holds over the **very long haul**
  - Can be deviated from for **long periods of time**

#### Post-Financial Crisis Evidence

**Du, Tepper, and Verdelhan (2018):**
- Found covered IRP conditions violated among **ten major currencies** since 2008 crisis
- **Causes:**
  - Regulatory constraints on financial intermediaries
  - Persistent international imbalances in funding supply
  - Investment demand differences across currencies

**Bank for International Settlements:**
- Deviations due to newly imposed constraints on arbitrage activity
- Growing demand for dollar hedges

### Two Main Reasons for IRP Deviations

## 1. Transaction Costs

### The Reality of Bid-Ask Spreads

In the covered interest arbitrage examples, we implicitly assumed **no transaction costs**. In reality:

| Market | Transaction Cost |
|--------|-----------------|
| Interest rates | Borrowing rate > Lending rate |
| Spot exchange | Ask price > Bid price |
| Forward exchange | Ask price > Bid price |

### Impact on Arbitrage Profit

Without transaction costs (Equation 6.10):
$$\text{Profit} = (F/S)(1 + i_£) - (1 + i_\$) > 0$$

With transaction costs (Equation 6.11):
$$\boxed{(F^b/S^a)(1 + i_£^b) - (1 + i_\$^a) \leq 0}$$

Where superscripts:
- $a$ = ask price (price at which you buy/borrow)
- $b$ = bid price (price at which you sell/lend)

### Why Transaction Costs Reduce Profit

| Variable | Without Costs | With Costs |
|----------|--------------|------------|
| Forward rate received | F | $F^b$ (lower) |
| Spot rate paid | S | $S^a$ (higher) |
| Foreign interest earned | $i_£$ | $i_£^b$ (lower) |
| Domestic interest paid | $i_\$$ | $i_\$^a$ (higher) |

**Result:**
$$F^b/S^a < F/S$$
$$(1 + i_£^b) < (1 + i_£)$$
$$(1 + i_\$^a) > (1 + i_\$)$$

### The "No-Arbitrage Band"

Transaction costs create a **band around the IRP line** where deviations do not represent profitable arbitrage opportunities.

```
        (F-S)/S (%)
            ↑
          4 │         //// IRP band
          3 │       ////
          2 │     •C////
          1 │    ////
            │  ////
    ←───────┼───────→ (i$ - i£) (%)
       -4 -3 -2/-1  1  2  3  4
          /////│
         /////•D│
        ////  │
       ////   │
              ↓
```

**Point C:** Outside the band → **Profitable arbitrage**
**Point D:** Inside the band → **Unprofitable arbitrage** (transaction costs exceed gain)

### Band Width

The width of the band depends on:
- Size of bid-ask spreads
- Differences between borrowing and lending rates
- Other transaction costs

Narrower bands in:
- Major currency pairs (USD/EUR, USD/JPY)
- Normal market conditions

Wider bands in:
- Emerging market currencies
- Crisis periods

---

## 2. Capital Controls

### Definition

**Capital controls** are government-imposed restrictions on cross-border capital flows, including:

| Type | Method |
|------|--------|
| **Jawboning** | Government pressure on institutions |
| **Taxes** | Levies on foreign exchange transactions |
| **Quantity limits** | Quotas on capital movements |
| **Outright bans** | Prohibition of certain transactions |

### Why Governments Impose Capital Controls

1. **Balance of payments management**
2. **Exchange rate stabilization**
3. **Prevent capital flight**
4. **Financial stability**
5. **Monetary policy independence**

### Impact on Arbitrage

Capital controls can:
- Prevent arbitrage transactions entirely
- Increase costs of cross-border transactions
- Create delays in execution
- Limit borrowing capacity

**Result:** Deviations from IRP may persist even when profitable arbitrage would otherwise exist.

### Historical Example: Japan (1978-1981)

**Background:**
- Capital controls imposed on and off until December 1980
- Japanese government liberalized international capital flows in December 1980

**Study by Otani and Tiwari (1981):**

Computed deviations from IRP (DIRP) using Equation 6.12:

$$\text{DIRP} = \left[\frac{(1 + i_¥)S}{(1 + i_\$)F}\right] - 1$$

Where:
- $i_¥$ = Interest rate on three-month Gensaki bonds
- $i_\$$ = Interest rate on three-month Euro-dollar deposits
- $S$ = Yen/dollar spot rate in Tokyo
- $F$ = Yen/dollar three-month forward rate in Tokyo

### Exhibit 6.5: Japanese IRP Deviations (1978-1981)

**Key Observations:**

| Period | Deviation Level | Capital Control Status |
|--------|----------------|----------------------|
| 1978 | Very large (up to 2%) | Strong controls to prevent yen appreciation |
| 1979 | Reduced | Controls relaxed |
| 1980 | Increased again | New controls introduced |
| Q1 1981 | Near zero | New law liberalized FX transactions |

**The "No-Arbitrage Zone":**
- Zone bounded by +0.339% and -0.339%
- Represents average transaction cost band

**Interpretation:**
- Large deviations (especially 1978, 1980) reflect capital controls
- **Not unexploited profit opportunities** - barriers prevented arbitrage
- When controls lifted (1981), deviations disappeared

### Exhibit 6.4: IRP with Transaction Costs

```
        (F-S)/S (%)
            ↑
          4 │        ///  IRP line
          3 │      ///
          2 │    ///
          1 │  •D///
            │///
    ←───────┼───────→ (i$ - i£) (%)
       -4 -3/-2 -1  1  2  3  4
         ///│
       ///  │
     •C/    │
    ///     │ Unprofitable
            │ arbitrage zone
```

**Point C:** Outside band, negative differential → **Profitable** (borrow domestic, lend foreign)
**Point D:** Inside band → **Not profitable** after transaction costs

---

## Post-Crisis IRP Violations

### New Regulatory Environment

Since the 2008 global financial crisis:
- Basel III capital requirements
- Leverage ratio constraints
- Liquidity coverage ratios
- Volcker Rule restrictions

### Impact on Arbitrage

These regulations:
1. **Increase cost of balance sheet usage** for banks
2. **Limit banks' ability** to conduct arbitrage
3. **Create persistent deviations** from covered IRP

### The "Cross-Currency Basis"

The cross-currency basis measures the deviation from covered IRP:

$$\text{Basis} = \frac{F}{S}(1 + i^*) - (1 + i_\$)$$

**Pre-crisis:** Basis ≈ 0 (IRP held)
**Post-crisis:** Persistent non-zero basis in many currency pairs

### Demand for Dollar Hedges

Strong demand for dollar hedges by non-U.S. institutions:
- Japanese insurers hedging U.S. bond holdings
- European banks funding dollar assets
- Creates imbalance in FX swap market
- Results in persistent CIP deviations

---

## Summary: Why IRP May Not Hold Precisely

| Reason | Type | Duration of Deviation |
|--------|------|----------------------|
| Transaction costs | Structural | Permanent (within band) |
| Capital controls | Policy | While controls exist |
| Regulatory constraints | Structural | While regulations exist |
| Market stress | Temporary | During crisis periods |
| Counterparty risk | Temporary | During elevated risk |

---

## Key Takeaways

1. **Currency carry trade** exploits uncovered interest differentials without hedging
2. Carry trades can be **very profitable** but are **risky** due to currency exposure
3. **Uncovered IRP often fails** empirically, allowing carry trade profits
4. **Covered IRP holds well** but not perfectly due to:
   - Transaction costs (bid-ask spreads)
   - Capital controls
   - Regulatory constraints (post-2008)
5. **Transaction costs** create a band around IRP where small deviations are not arbitrageable
6. **Capital controls** can cause persistent, large deviations from IRP
7. **Post-crisis regulations** have created new sources of IRP deviations

---

## Review Questions

1. Explain the difference between covered interest arbitrage and currency carry trade.
2. Why is the Japanese yen a popular funding currency for carry trades?
3. Under what conditions is a carry trade profitable?
4. How do transaction costs affect interest rate parity?
5. Explain how capital controls can cause deviations from IRP.
6. Why have covered IRP violations persisted since the 2008 financial crisis?

---

*Previous: [Covered Interest Arbitrage](03-covered-interest-arbitrage.md)*

*Next: [Purchasing Power Parity](05-purchasing-power-parity.md)*
