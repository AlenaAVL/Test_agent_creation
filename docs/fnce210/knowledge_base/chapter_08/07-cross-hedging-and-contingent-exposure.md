# Cross-Hedging Minor Currency Exposure and Hedging Contingent Exposure

## Part 1: Cross-Hedging Minor Currency Exposure

### The Problem

If a firm has receivables or payables in **major currencies** such as:
- British pound (GBP)
- Euro (EUR)
- Japanese yen (JPY)

...it can easily use forward, money market, or options contracts to manage exchange risk exposure.

However, if the firm has positions in **less liquid currencies** such as:
- Indonesian rupiah
- Thai baht
- Czech koruna

...it may be either **very costly or impossible** to use financial contracts in these currencies.

### Why Minor Currency Hedging is Difficult

Financial markets of developing countries are:
- Relatively **underdeveloped**
- Often **highly regulated**
- Lacking in **liquidity** for derivative instruments

---

## The Cross-Hedging Solution

### Definition

**Cross-hedging** involves hedging a position in one asset by taking a position in **another asset**.

### Application to Currency

When direct hedging instruments are unavailable for a minor currency, the firm may use derivatives on a **correlated major currency** to create an indirect hedge.

### Resource

www.florin.com/v4/valore4.html - Discusses issues related to currency risk management

---

## Example: Hedging Korean Won Exposure

### Situation

A U.S. firm has an **account receivable in Korean won** and would like to hedge its won position.

### The Problem

If there were a well-functioning forward market in won, the firm would simply sell the won receivable forward. But the firm finds it **costly** to do so directly.

### The Cross-Hedge Solution

Since the **won/dollar exchange rate is highly correlated with the yen/dollar exchange rate**, the U.S. firm may:

1. Calculate the yen equivalent of the won receivable
2. Sell that yen amount forward against the dollar

This creates a **cross-hedge** of the won exposure using yen derivatives.

---

## Effectiveness of Cross-Hedging

### Key Factor

The effectiveness of cross-hedging depends on the **stability and strength** of the correlation between the two currencies.

### Research Evidence: Aggarwal and Demaskey (1997)

This study indicates that **Japanese yen derivative contracts** are fairly effective in cross-hedging exposure to minor Asian currencies such as:

| Minor Currency | Country |
|----------------|---------|
| Indonesian rupiah | Indonesia |
| Korean won | South Korea |
| Philippine peso | Philippines |
| Thai baht | Thailand |

### Research Evidence: Euro Derivatives

**Euro derivatives** can be effective in cross-hedging exposures in some Central and East European currencies such as:

| Minor Currency | Country |
|----------------|---------|
| Czech koruna | Czech Republic |
| Hungarian forint | Hungary |
| Romanian leu | Romania |

---

## Commodity Futures for Cross-Hedging

### Research Evidence: Benet (1990)

This study suggests that **commodity futures contracts** may be used effectively to cross-hedge some minor currency exposures.

### Example: Mexican Peso

**Observation**: The dollar price of the Mexican peso is **positively correlated** to the world oil price.

**Reason**: Mexico is a major exporter of oil, accounting for roughly **5 percent** of the world market share.

**Cross-Hedging Strategy**:
| Exposure Type | Commodity Position |
|--------------|-------------------|
| Peso receivables | Sell oil futures |
| Peso payables | Buy oil futures |

### Example: Brazilian Real

Soybean and coffee futures contracts may be used to cross-hedge a **Brazilian real** exposure (Brazil is a major producer of both commodities).

### Key Caveat

The effectiveness of commodity-based cross-hedging depends on the **strength and stability** of the relationship between:
- The exchange rate, AND
- The commodity futures prices

---

## Cross-Hedging Summary

| Currency Type | Hedging Approach |
|---------------|------------------|
| Major currencies (USD, EUR, GBP, JPY) | Direct hedging with forwards, options, money market |
| Minor Asian currencies | Cross-hedge using JPY derivatives |
| Minor European currencies | Cross-hedge using EUR derivatives |
| Commodity-linked currencies | Cross-hedge using commodity futures |

---

## Part 2: Hedging Contingent Exposure

### Definition

**Contingent exposure** refers to a situation in which the firm **may or may not** be subject to exchange exposure.

### When Does Contingent Exposure Arise?

Contingent exposure commonly arises in **bidding situations** where:
- The firm submits a bid denominated in foreign currency
- The outcome of the bid is uncertain
- If the bid is accepted, the firm will have foreign currency exposure
- If the bid is rejected, the firm will have no exposure

---

## Example: General Electric Bidding Situation

### Scenario

General Electric (GE) is **bidding on a hydroelectric project** in Quebec Province, Canada.

**Details**:
- If the bid is accepted (known in three months), GE will receive **C$100 million** to initiate the project
- GE **may or may not** face exchange exposure depending on whether the bid is accepted

This is a **typical contingent exposure situation**.

---

## Why Traditional Hedging Fails for Contingent Exposure

### Problem with Forward Contracts

Suppose GE sold C$100 million forward to hedge the contingent exposure.

| Bid Outcome | GE's Position |
|-------------|---------------|
| **Bid Accepted** | No problem - GE has C$100 million to fulfill the forward contract |
| **Bid Rejected** | Problem! GE now has an **unhedged short position** in Canadian dollars |

**Conclusion**: A forward contract does **not** provide a satisfactory hedge against contingent exposure.

### Problem with Do-Nothing Approach

A "do-nothing" policy doesn't work either:

| Bid Outcome | GE's Position |
|-------------|---------------|
| **Bid Accepted** | Problem! GE has an **unhedged long position** in Canadian dollars |
| **Bid Rejected** | No problem - no exposure to worry about |

---

## The Solution: Put Options for Contingent Exposure

### Approach

Buy a **three-month put option** on C$100 million.

### Why Options Work

Options provide the **flexibility** to handle either outcome because they give the right, **but not the obligation**, to exercise.

---

## Exhibit 8.11: Contingent Exposure Management

### Four Possible Outcomes with Options Hedge

| Bid Outcome | Spot Rate vs. Exercise Price | Action | Result |
|-------------|------------------------------|--------|--------|
| **Accepted** | S_T < E | Exercise the put option | Convert C$100 million at the exercise rate |
| **Accepted** | S_T > E | Let option expire | Convert C$100 million at the favorable spot rate |
| **Rejected** | S_T < E | Exercise the put option | Make a profit (buy C$ cheap in spot market, sell at exercise price) |
| **Rejected** | S_T ≥ E | Let option expire | Simply let the option expire (loss limited to premium) |

### Complete Summary Table

| Alternative Strategies | Bid Accepted | Bid Rejected |
|----------------------|--------------|--------------|
| **Do nothing** | Unhedged long position in C$100 million | No exposure |
| **Sell C$ forward** | No exposure | Unhedged short position in C$100 million |
| **Buy a put option on C$** | See scenarios below | See scenarios below |

**If S_T < E (spot rate less than exercise rate):**
| Buy a put option on C$ | Convert C$100 million at the exercise price | Exercise the option and make a profit |

**If S_T > E (spot rate greater than exercise rate):**
| Buy a put option on C$ | Let option expire and convert C$100 million at the spot rate | Simply let the option expire |

---

## Key Advantage of Options for Contingent Exposure

When a put option is purchased, **each outcome is adequately covered**:
- The firm will **not be left** with an unhedged foreign currency position
- Maximum loss is limited to the **option premium**

### The Trade-off

The firm has to **pay the option premium upfront**, regardless of:
- Whether the bid is accepted
- Whether the option is exercised

---

## Detailed Analysis of GE's Options Hedge

### Scenario 1: Bid Accepted, Spot Rate Falls (S_T < E)

**Action**: Exercise the put option
**Result**: GE sells C$100 million at the exercise rate, receiving a guaranteed U.S. dollar amount

### Scenario 2: Bid Accepted, Spot Rate Rises (S_T > E)

**Action**: Let the option expire
**Result**: GE sells C$100 million at the favorable spot rate, receiving more U.S. dollars than the exercise price would provide

### Scenario 3: Bid Rejected, Spot Rate Falls (S_T < E)

**Action**: Exercise the put option
**Result**: Although GE doesn't have Canadian dollars from the project, it can:
1. Buy C$100 million in the spot market at the low spot rate
2. Exercise the put to sell at the higher exercise rate
3. **Make a profit** equal to (E - S_T) x C$100 million

### Scenario 4: Bid Rejected, Spot Rate Rises (S_T > E)

**Action**: Let the option expire
**Result**: GE simply lets the option expire. The only loss is the premium paid.

---

## Options vs. Forward for Contingent Exposure

| Criterion | Forward Contract | Options Contract |
|-----------|------------------|------------------|
| Bid Accepted + Currency Depreciates | Good outcome | Good outcome |
| Bid Accepted + Currency Appreciates | Bad outcome (opportunity cost) | Good outcome |
| Bid Rejected + Currency Depreciates | **Very bad** (unhedged short) | Good outcome (profit potential) |
| Bid Rejected + Currency Appreciates | **Very bad** (unhedged short with loss) | Limited loss (premium only) |

**Conclusion**: Options are **superior** to forwards for contingent exposure because they handle all scenarios appropriately.

---

## Free Option to Customer Example (Footnote)

### Scenario

Boeing may allow British Airways to pay **either $15 million or GBP 10 million** for an aircraft.

### Analysis

- Boeing does **not know in advance** which currency it will receive
- This creates a **contingent exposure**
- Given the future spot exchange rate, British Airways will choose to pay with the **cheaper currency**

### Implicit Option

Boeing has effectively given British Airways a **free option** to buy up to $15 million using pounds at the implicit exercise rate of:

```
Implicit Exercise Rate = $15,000,000 / GBP 10,000,000 = $1.50/GBP
```

This is equivalent to giving British Airways a put option on pounds (or a call option on dollars).

---

## Summary: Cross-Hedging and Contingent Exposure

### Cross-Hedging Key Points

1. Use derivatives on **correlated currencies** when direct hedging is unavailable
2. **JPY derivatives** work for minor Asian currencies
3. **EUR derivatives** work for minor European currencies
4. **Commodity futures** can hedge currencies of commodity-exporting countries
5. Effectiveness depends on **correlation stability**

### Contingent Exposure Key Points

1. Contingent exposure = **uncertain exposure** (may or may not materialize)
2. Forward contracts are **inappropriate** (create new exposure if bid rejected)
3. **Options are ideal** because they provide flexibility
4. Options handle all scenarios appropriately at the cost of the **premium**
5. Maximum loss is limited to the **option premium paid**

---

## Key Takeaways

1. **Cross-hedging** provides a solution when direct hedging instruments are unavailable for minor currencies

2. **Correlation is critical** - cross-hedging effectiveness depends on how closely the proxy currency moves with the target currency

3. **Options excel at handling contingent exposure** because they provide the right but not the obligation to transact

4. **Forward contracts create problems** in contingent situations by creating new exposures when the original exposure doesn't materialize

5. **The option premium is the price** of flexibility in contingent exposure situations
