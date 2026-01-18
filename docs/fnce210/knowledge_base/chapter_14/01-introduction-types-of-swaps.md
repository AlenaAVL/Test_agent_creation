# Introduction and Types of Swaps

## Overview

This section introduces the fundamental concepts of swap financing, distinguishing between the two main types of interest rate swaps and explaining their basic mechanics. Swaps are essential tools for managing long-term interest rate and foreign exchange risk, extending hedging capabilities beyond the typical horizons of forwards, futures, and options.

---

## What is a Swap?

In **interest rate swap financing**, two parties, called **counterparties**, make a contractual agreement to exchange cash flows at periodic intervals. The payments are typically based on a **notional principal** amount, which serves as a reference for calculating interest payments.

### Key Characteristics
- **Contractual agreement** between two counterparties
- **Periodic exchange** of cash flows (typically annually or semi-annually)
- **Notional principal** used as reference for calculating payments
- **Over-the-counter (OTC)** instruments (not exchange-traded)
- **Customizable** terms to meet specific hedging needs

---

## Types of Interest Rate Swaps

There are two fundamental types of interest rate swaps:

### 1. Single-Currency Interest Rate Swap (Interest Rate Swap)

**Definition**: A swap where both debt obligations are denominated in the **same currency**, and counterparties exchange interest payments of different types.

#### The Basic "Plain Vanilla" Interest Rate Swap

The most common form is the **fixed-for-floating rate interest rate swap**:

```
Counterparty A ----[Fixed-rate payments]----> Counterparty B
Counterparty A <---[Floating-rate payments]--- Counterparty B
```

**Key Features**:
- One counterparty exchanges **fixed-rate** interest payments
- Other counterparty exchanges **floating-rate** interest payments (typically tied to LIBOR)
- Both debt obligations denominated in the **same currency**
- **No exchange of principal** (only interest payments)
- Only the **net difference** is typically exchanged in practice

#### Reasons for Using Interest Rate Swaps

1. **Match cash inflows and outflows**
   - A bank with floating-rate assets may want floating-rate liabilities
   - A corporation with stable revenues may prefer fixed-rate debt

2. **Obtain cost savings**
   - Exploit comparative advantages in different debt markets
   - Reduce all-in borrowing costs

3. **Manage interest rate risk**
   - Convert existing debt obligations to preferred type
   - Hedge against interest rate movements

---

### 2. Cross-Currency Interest Rate Swap (Currency Swap)

**Definition**: A swap where counterparties exchange debt service obligations of bonds denominated in **different currencies**.

#### The Basic Currency Swap

The basic currency swap involves the exchange of **fixed-for-fixed rate** debt service:

```
                    At Inception:
Counterparty A ----[Currency A Principal]----> Counterparty B
Counterparty A <---[Currency B Principal]---- Counterparty B

                    During Term:
Counterparty A ----[Currency A Interest]-----> Counterparty B
Counterparty A <---[Currency B Interest]----- Counterparty B

                    At Maturity:
Counterparty A ----[Currency A Principal]----> Counterparty B
Counterparty A <---[Currency B Principal]---- Counterparty B
```

**Key Features**:
- Debt obligations denominated in **different currencies**
- **Principal sums ARE exchanged** (at inception and maturity)
- Interest payments exchanged periodically throughout the term
- **Locks in exchange rates** for future debt service

#### Reasons for Using Currency Swaps

1. **Obtain debt financing at cost savings**
   - Borrow in the swapped currency at lower rates than directly available
   - Exploit comparative advantage in home market

2. **Hedge long-term foreign exchange rate risk**
   - Lock in exchange rates for debt service over multiple years
   - Eliminate transaction exposure on foreign currency obligations

3. **Access foreign capital markets indirectly**
   - Overcome borrowing limitations in certain markets
   - Avoid unfavorable rates due to lack of name recognition

---

## Comparison: Interest Rate Swaps vs. Currency Swaps

| Feature | Interest Rate Swap | Currency Swap |
|---------|-------------------|---------------|
| **Currencies involved** | Single currency | Two different currencies |
| **Principal exchange** | No (notional only) | Yes (at inception and maturity) |
| **Interest type (basic)** | Fixed-for-floating | Fixed-for-fixed |
| **Primary risk hedged** | Interest rate risk | FX risk + interest rate risk |
| **Net settlement** | Yes (only net exchanged) | No (gross amounts exchanged) |

---

## Historical Context: The First Currency Swap

### The World Bank - IBM Swap (1981)

The modern swap market began with a landmark transaction in 1981:

#### Background
- **The World Bank** frequently borrowed in national capital markets and the Eurobond market
- Preferred to borrow currencies with low nominal interest rates (Deutsche mark, Swiss franc)
- By 1981, was near official borrowing limits in these currencies

- **IBM** had substantial Deutsche mark and Swiss franc debt from earlier borrowings
- Had converted proceeds to dollars for corporate use
- Both entities were AAA credit risks

#### The Comparative Advantage
| Entity | Dollar Borrowing Advantage | DM/CHF Borrowing Advantage |
|--------|---------------------------|---------------------------|
| World Bank | 5 basis points | - |
| IBM | - | 20 basis points |

#### The Solution
**Salomon Brothers** arranged the swap:
1. World Bank issued Eurodollar debt with maturities matching IBM's existing debt
2. IBM agreed to pay debt service on World Bank's Eurodollar bonds
3. World Bank agreed to pay debt service on IBM's Swiss franc and Deutsche mark debt

#### The Results
| Party | Savings |
|-------|---------|
| IBM | 15 basis points on equivalent dollar debt |
| World Bank | 10 basis points on equivalent Swiss franc debt |

#### Additional Benefit
The World Bank developed an indirect way to obtain desired currencies without going directly to the German and Swiss capital markets, bypassing borrowing limits.

---

## Swaps vs. Other Hedging Instruments

### Comparison with Forwards, Futures, and Options

| Instrument | Typical Maturity | Standardization | Exchange Traded | Long-term Hedging |
|------------|-----------------|-----------------|-----------------|-------------------|
| **Forward Contracts** | Up to 2-3 years | Customizable | No | Limited |
| **Futures Contracts** | Up to 2-3 years | Standardized | Yes | Limited |
| **Options** | Up to 2-3 years | Varies | Varies | Limited |
| **Swaps** | 5-30 years | Customizable | No | Excellent |

### When to Use Swaps

Swaps are particularly valuable when:
1. **Long-term hedging** is required (beyond typical forward/futures horizons)
2. **Customization** is needed (specific amounts, dates, terms)
3. **Asset-liability matching** over extended periods is important
4. **Cost reduction** through comparative advantage is achievable
5. **Multiple cash flows** need to be hedged (not just a single payment)

---

## Key Terminology

| Term | Definition |
|------|------------|
| **Counterparties** | The two parties in a swap agreement |
| **Notional principal** | Reference amount for calculating interest payments |
| **Fixed-rate payer** | Party that pays fixed interest and receives floating |
| **Floating-rate payer** | Party that pays floating interest and receives fixed |
| **Swap tenor** | The term or maturity of the swap agreement |
| **Reset date** | Date when floating rate is reset to current market rate |
| **Plain vanilla** | Basic, standard form of a swap |

---

## Conceptual Framework

### Why Do Swaps Exist?

The fundamental economic rationale for swaps rests on two concepts:

1. **Comparative Advantage**
   - Different borrowers face different relative costs in different markets
   - By borrowing where each has an advantage and then swapping, both benefit

2. **Market Completeness**
   - Not all types of debt instruments are available to all borrowers
   - Swaps help "complete" the market by giving access to otherwise unavailable financing

### The Role of the Swap Bank

**Swap banks** (discussed in detail in the next section) facilitate transactions by:
- Matching counterparties with complementary needs
- Standing ready to take either side of a swap
- Providing liquidity to the swap market
- Managing the credit risk between counterparties

---

## Summary

- Swaps involve contractual exchange of cash flows between counterparties
- **Interest rate swaps** exchange fixed-for-floating payments in the same currency
- **Currency swaps** exchange debt service in different currencies
- Swaps extend hedging capabilities beyond typical forward/futures horizons
- The modern swap market began with the World Bank-IBM transaction in 1981
- Swaps exist due to comparative advantage and market completeness

---

## Cross-References

- **Chapter 5**: Forward contracts for comparison of hedging instruments
- **Chapter 7**: Futures and options for alternative short-term hedging tools
- **[02-swap-market-size-and-structure.md](./02-swap-market-size-and-structure.md)**: Details on swap market size, swap banks, and quotations
- **[03-interest-rate-swaps.md](./03-interest-rate-swaps.md)**: Detailed mechanics and pricing of interest rate swaps
- **[04-currency-swaps.md](./04-currency-swaps.md)**: Detailed mechanics and pricing of currency swaps
