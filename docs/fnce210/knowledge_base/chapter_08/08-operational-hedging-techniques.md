# Operational Hedging Techniques

## Overview

In addition to financial contracts (forwards, money market, options, swaps), firms can use **operational techniques** to manage transaction exposure. These techniques involve business decisions and structural approaches rather than financial derivatives.

This section covers:
1. Hedging Recurrent Exposure with Swap Contracts
2. Hedging through Invoice Currency
3. Hedging via Lead and Lag
4. Exposure Netting

---

## Part 1: Hedging Recurrent Exposure with Swap Contracts

### The Problem: Sequence of Exposures

Firms often have to deal with a **sequence** of accounts payable or receivable in terms of a foreign currency.

**Example scenarios**:
- Annual payments for a multi-year supply contract
- Quarterly dividend receipts from a foreign subsidiary
- Monthly royalty payments from foreign licensees

### The Solution: Currency Swap Contracts

**Currency swap contract**: An agreement to exchange one currency for another at a **predetermined exchange rate** (the swap rate) on a **sequence of future dates**.

### Key Characteristic

A swap contract is like a **portfolio of forward contracts with different maturities**.

### Swap Flexibility

| Feature | Description |
|---------|-------------|
| Amount | Flexible (not standardized) |
| Maturity | Can range from a few months to 20 years |
| Payment frequency | Customizable |

---

### Example: Boeing and British Airways

**Scenario**:
Boeing is scheduled to deliver an aircraft to British Airways at the **beginning of each year for the next five years**, starting in 2020.

British Airways is scheduled to pay **GBP 100,000,000** to Boeing on **December 1 of each year** for five years, starting in 2020.

**The Problem**:
Boeing faces a **sequence of exchange risk exposures** over five years.

### Swap Solution

Boeing can enter a swap agreement where:
- Boeing **delivers GBP 100,000,000** to the counterparty on December 1 each year for five years
- Boeing **receives a predetermined dollar amount** each year

**Example**: If the agreed swap exchange rate is $1.50/GBP, Boeing will receive **$150 million each year**, regardless of the future spot and forward rates.

### Why Swaps vs. Multiple Forwards?

| Issue | Swaps | Multiple Forwards |
|-------|-------|-------------------|
| Pricing | Single uniform rate ($1.50/GBP) | Different forward rates for each maturity |
| Availability | Available for long maturities | Longer-term forwards may not be readily available |
| Administration | Single contract | Multiple contracts to manage |

---

## Part 2: Hedging through Invoice Currency

### Overview

While financial hedging instruments are well known, hedging through the **choice of invoice currency** is an operational technique that has not received as much attention.

### Three Strategies

The firm can **shift, share, or diversify** exchange risk by appropriately choosing the currency of invoice.

---

### Strategy 1: Risk Shifting

**Approach**: Invoice in the home currency to completely shift exchange risk to the counterparty.

**Example**:
If Boeing invoices **$150 million** rather than **GBP 100 million** for the sale of the aircraft:
- Boeing does **not** face exchange exposure
- British Airways now has an account payable denominated in U.S. dollars
- The exchange exposure has shifted to the British importer

---

### Strategy 2: Risk Sharing

**Approach**: Invoice part in each currency to share the exposure.

**Example**:
Instead of shifting exposure entirely to British Airways, Boeing can share the exposure by invoicing:
- **$75 million** (half in U.S. dollars)
- **GBP 50 million** (half in British pounds)

**Result**: The magnitude of Boeing's exchange exposure is **reduced by half**.

---

### Strategy 3: Risk Diversification (Currency Baskets)

**Approach**: Use currency basket units such as the **SDR** (Special Drawing Rights) as the invoice currency.

**Why Currency Baskets?**
- The SDR is a **portfolio of currencies**
- Its value should be **substantially more stable** than any individual constituent currency
- Provides diversification benefits

**Current SDR Composition**:
| Currency | |
|----------|---|
| U.S. dollar | |
| Euro | |
| Japanese yen | |
| Chinese yuan | |
| British pound | |

**Real-World Example**: The Egyptian government charges for the use of the **Suez Canal** using the SDR.

**Application**: Currency basket units can be especially useful for **long-term exposure** for which no forward or options contracts are readily available.

---

### Practical Limitations of Invoice Currency Strategies

1. **Market power required**: The firm may not be able to use risk shifting or sharing as much as it wishes for fear of **losing sales to competitors**
   - Only an exporter with **substantial market power** can dictate the invoice currency

2. **Currency suitability**: If neither the exporter's nor the importer's currency is suitable for settling international trade, neither party can resort to risk shifting/sharing

---

## Part 3: Hedging via Lead and Lag

### Definitions

| Term | Meaning |
|------|---------|
| **Lead** | To pay or collect **early** |
| **Lag** | To pay or collect **late** |

### The Strategy

The firm can reduce transaction exposure by adjusting the **timing** of foreign currency receipts and payments.

### General Rules

| Expected Currency Movement | Receivables | Payables |
|---------------------------|-------------|----------|
| Foreign currency expected to **depreciate** (soft currency) | **Lead** (collect early) | **Lag** (pay late) |
| Foreign currency expected to **appreciate** (hard currency) | **Lag** (collect late) | **Lead** (pay early) |

### Logic

- **Lead soft currency receivables**: Collect before the currency depreciates
- **Lag hard currency receivables**: Benefit from expected appreciation
- **Lead hard currency payables**: Pay before the currency appreciates further
- **Lag soft currency payables**: Pay after the currency depreciates

---

### Practical Challenges

**Example Scenario**:
Concerned with the likely depreciation of sterling, Boeing would like British Airways to **prepay GBP 100 million**.

**Obstacles**:

1. **Conflicting interests**: British Airways would like to **lag** this payment (denominated in the soft currency), and has **no incentive to prepay** unless Boeing offers a substantial discount

2. **Customer relations**: Pressing British Airways for prepayment can **hamper future sales efforts**

3. **Already priced in**: To the extent that the original invoice price already **incorporates the expected depreciation** of the pound, Boeing is already partially protected

---

### Intrafirm Lead/Lag Strategy

The lead/lag strategy can be employed **more effectively** for **intrafirm** payables and receivables:
- Material costs
- Rents
- Royalties
- Interest payments
- Dividends

**Why more effective?** Managements of various subsidiaries of the same firm are presumably working for the good of the **entire firm**, allowing more aggressive application of lead/lag strategies.

---

## Part 4: Exposure Netting

### The Lufthansa Case Study (1984)

**Background**:
- Lufthansa (German airline) signed a contract to buy **$3 billion worth of aircraft** from Boeing
- Lufthansa entered into a forward contract to purchase **$1.5 billion forward** to hedge against expected appreciation of the dollar against the German mark

**The Flaw**:
A significant portion of Lufthansa's cash flows were **also dollar-denominated** (e.g., ticket sales in U.S.).

**Result**: Lufthansa's **net exposure** to exchange risk might not have been significant - Lufthansa had a **"natural hedge"**.

**Outcome**:
In 1985, the dollar **depreciated substantially** against the mark, and Lufthansa experienced a **major foreign exchange loss** from settling the forward contract.

**Lesson**: When a firm has both receivables and payables in a given foreign currency, it should consider hedging only its **net exposure**.

---

### The Principle of Exposure Netting

**Definition**: Instead of hedging each currency position separately, hedge only the **residual (net) exposure** after offsetting payables against receivables.

### Example: Portfolio of Currency Positions

A U.S. firm may have:
- An account **payable** in euros
- An account **receivable** in Danish krones

**Observation**: The euro and krone often move against the dollar **nearly in lockstep**.

**Inefficient approach**:
- Buy euros forward
- Sell krones forward

**Efficient approach (netting)**:
Wait until accounts become due, then **buy euros spot with krones**.

---

### Reinvoice Centers

**Definition**: A **reinvoice center** is a financial subsidiary used as a mechanism for **centralizing exposure management** functions.

### How Reinvoice Centers Work

1. All invoices from **intrafirm transactions** are sent to the reinvoice center
2. Exposure is **netted** at the center
3. The **residual exposure** is determined
4. Foreign exchange experts determine **optimal hedging methods** and implement them

### Benefits of Centralization

| Benefit | Description |
|---------|-------------|
| Reduced transactions | Net fewer positions instead of many gross positions |
| Lower costs | Fewer hedging transactions mean lower transaction costs |
| Expertise | Centralized FX expertise |
| Consistency | Uniform hedging policies across the firm |

---

## Summary: Operational Hedging Techniques

| Technique | Description | Best Used When |
|-----------|-------------|----------------|
| **Swap contracts** | Exchange currencies on multiple future dates at predetermined rate | Recurrent exposures over time |
| **Invoice currency** | Choose currency to shift, share, or diversify risk | Firm has market power |
| **Lead/lag** | Accelerate or delay payments based on expected currency movements | Intrafirm transactions |
| **Exposure netting** | Hedge only net exposure across currencies | Firm has portfolio of currency positions |

---

## Combining Operational and Financial Hedging

**Best Practice**: Many multinational firms use a **combination** of operational techniques and financial contracts to deal with transaction exposure.

### Typical Approach

1. **First**: Apply operational techniques (netting, lead/lag, invoice currency)
2. **Then**: Hedge remaining residual exposure with financial instruments

This approach minimizes hedging costs while effectively managing risk.

---

## Key Takeaways

1. **Swap contracts** are ideal for hedging **recurring exposures** over multiple periods

2. **Invoice currency choice** can shift, share, or diversify exchange risk, but requires **market power**

3. **Lead/lag strategies** work best for **intrafirm transactions** where both parties share common objectives

4. **Exposure netting** reduces hedging costs by focusing only on **net exposure**

5. **Reinvoice centers** provide centralized expertise and enable efficient netting across the organization

6. **Natural hedges** (like Lufthansa's dollar revenues vs. dollar expenses) should be identified before hedging to avoid over-hedging

7. **Combination approaches** using both operational and financial techniques provide the most effective risk management
