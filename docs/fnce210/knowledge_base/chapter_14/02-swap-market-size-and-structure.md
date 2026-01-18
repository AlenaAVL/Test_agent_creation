# Swap Market Size and Structure

## Overview

This section examines the size and structure of the global swap market, including the role of swap banks as intermediaries, how swap quotations are structured, and the regulatory framework that governs swap trading. Understanding the institutional infrastructure of the swap market is essential for practitioners and students alike.

---

## Size of the Swap Market

### Exhibit 14.1: Size of OTC Interest Rate and Currency Swap Markets

Total Notional Principal Outstanding (Billions of U.S. Dollars)

| Year | Interest Rate Swaps | Currency Swaps |
|------|--------------------:|---------------:|
| 2009 | $349,236 | $16,509 |
| 2010 | $364,377 | $19,271 |
| 2011 | $402,611 | $22,791 |
| 2012 | $370,002 | $25,420 |
| 2013 | $456,725 | $25,448 |
| 2014 | $381,129 | $24,042 |
| 2015 | $288,634 | $22,750 |
| 2016 | $289,103 | $22,971 |
| 2017 | $318,870 | $25,535 |
| 2018 | $326,690 | $24,858 |

*Source: Bank for International Settlements*

### Key Observations

#### Interest Rate Swaps
- **Peak**: $456.7 trillion in 2013
- **2009-2018 change**: Decreased 6% (from $349T to $327T)
- **Trend**: Contracted from peak due to:
  - New tighter regulation post-financial crisis
  - Competition from exchange-traded interest rate futures

#### Currency Swaps
- **Growth**: Increased 51% from 2009 to 2018
- **2018 value**: $24.9 trillion
- **Trend**: More stable growth pattern

#### Market Size Comparison
- Interest rate swaps: ~13x larger than currency swaps
- Combined notional value: Over $350 trillion in 2018

### Understanding Notional Principal

**Important**: Notional principal is used **only as a reference measure** to determine interest payments. It does NOT represent:
- Actual money at risk
- Capital deployed
- Total market exposure

The actual credit exposure in swaps is typically only **2-4%** of notional principal, representing the potential change in swap value due to interest rate movements.

### Most Common Currencies

The five most common currencies used to denominate swaps:
1. **U.S. Dollar (USD)**
2. **Euro (EUR)**
3. **Japanese Yen (JPY)**
4. **British Pound Sterling (GBP)**
5. **Canadian Dollar (CAD)**

---

## The Swap Bank

### Definition

A **swap bank** is a generic term describing a financial institution that facilitates swaps between counterparties. Swap banks can be:
- International commercial banks
- Investment banks
- Merchant banks
- Independent operators

### Two Roles of Swap Banks

#### 1. Swap Broker

As a **broker**, the swap bank:
- **Matches counterparties** with complementary needs
- **Does NOT assume** any risk of the swap
- **Receives a commission** for matching services
- Acts as an intermediary only

```
Counterparty A <--[Commission]--> Swap Broker <--[Commission]--> Counterparty B
                  [Matching Services]            [Matching Services]
```

#### 2. Swap Dealer (Market Maker)

As a **dealer** or **market maker**, the swap bank:
- **Stands willing to accept either side** of a swap
- **Assumes a position** in the swap
- **Bears certain risks** (interest rate, credit, etc.)
- May **lay off** the position later with another counterparty
- **Receives a portion of cash flows** as compensation for risk

```
Counterparty A <-----> Swap Dealer <-----> Counterparty B
                     [Assumes Position]
                     [Bears Risk]
                     [Earns Spread]
```

**Note**: Today, **most swap banks serve as dealers**, providing liquidity and taking positions.

---

## Regulatory Framework

### Background: Post-Financial Crisis Reform

Problems encountered in the OTC derivatives markets during the 2008 global financial crisis led to significant regulatory reform. Key issues included:
- Lack of transparency
- Counterparty credit risk
- Systemic risk from interconnected positions

### United States: Dodd-Frank Act

The **Commodity Futures Trading Commission (CFTC)** has new authority under the Commodities Exchange Act, as amended by the **Dodd-Frank Act**, to prescribe standards for:
- **Swap dealers** and **major swap participants**
- Timely and accurate **confirmation** of swaps
- **Reconciliation** of positions
- **Compression** of swap portfolios
- Proper **documentation** of swaps

### European Union: EMIR

The **European Securities and Markets Authority (ESMA)** adopted the **European Market Infrastructure Regulation (EMIR)**, specifying requirements for:
- **Central counterparties (CCPs)**
- **Trade repositories**
- Counterparties must have procedures to **measure, monitor, and mitigate**:
  - Operational risk
  - Counterparty credit risk

### Key Regulatory Features

| Feature | Interest Rate Swaps | Currency Swaps |
|---------|:------------------:|:--------------:|
| Central clearing required | Yes | No (currently) |
| Initial margin required | Yes | Yes |
| Trade reporting | Yes | Yes |
| Position limits | Varies | Varies |

### Impact on Market Operations

With these regulatory changes, swap markets now operate **more similarly to futures markets** (as described in Chapter 7):
- Central clearing parties stand between counterparties
- Margin (collateral) requirements
- Mark-to-market settlement
- Standardized documentation (ISDA Master Agreement)

---

## Swap Market Quotations

### How Swap Banks Quote Rates

Swap banks tailor terms to customers' needs but also make markets in generic "plain vanilla" swaps. Quotations are typically for counterparties with **Aa or Aaa credit ratings**.

### Interest Rate Swap Quotations

For a basic U.S. dollar fixed-for-floating interest rate swap indexed to dollar LIBOR:

**Quote Structure**: Fixed-rate bid-ask spread vs. LIBOR flat

**Example**: Five-year swap with semiannual payments
```
Quote: 8.50 - 8.60 percent against six-month LIBOR flat
```

**Interpretation**:
- **Bid (8.50%)**: Swap bank will **PAY** 8.50% fixed and **RECEIVE** LIBOR
- **Ask (8.60%)**: Swap bank will **RECEIVE** 8.60% fixed and **PAY** LIBOR

**"LIBOR flat"** means LIBOR with no credit premium added.

### Currency Swap Quotations

Currency swap rates are quoted **against dollar LIBOR**.

**Example**: Five-year Swiss franc swap with semiannual payments
```
Quote: 6.60 - 6.70 percent against six-month LIBOR flat
```

**Interpretation for Interest Rate Swap (same currency)**:
- Swap bank pays 6.60% SFr fixed, receives SFr LIBOR
- OR receives 6.70% SFr fixed, pays SFr LIBOR

**Interpretation for Currency Swap (vs. USD)**:
- Swap bank pays 6.60% SFr fixed, receives USD LIBOR
- OR receives 6.70% SFr fixed, pays USD LIBOR

### Combined Currency Swap Quote Example

If the swap bank quotes:
- **Dollars**: 8.50 - 8.60% against six-month dollar LIBOR
- **Swiss francs**: 6.60 - 6.70% against six-month dollar LIBOR

**The swap bank will enter a $/SFr currency swap where it**:
- **Pays** $8.50% and **receives** SFr 6.70%, OR
- **Receives** $8.60% and **pays** SFr 6.60%

---

## Exhibit 14.2: Interest Rate Swap Quotations

### Sample Swap Quotations (as of May 17, 2016)

| Tenor | Euro-EUR |  | GBP Sterling |  | Swiss Franc |  | US Dollar |  | Yen |  |
|-------|-------:|-------:|-------:|-------:|-------:|-------:|-------:|-------:|-------:|-------:|
|  | Bid | Ask | Bid | Ask | Bid | Ask | Bid | Ask | Bid | Ask |
| 1 year | -0.16 | -0.13 | 0.72 | 0.74 | -0.73 | -0.65 | 0.801 | 0.805 | -0.08 | -0.06 |
| 2 year | -0.16 | -0.14 | 0.76 | 0.77 | -0.73 | -0.70 | 0.943 | 0.948 | -0.14 | -0.13 |
| 3 year | -0.14 | -0.10 | 0.82 | 0.84 | -0.72 | -0.68 | 1.052 | 1.054 | -0.16 | -0.14 |
| 4 year | -0.08 | -0.04 | 0.89 | 0.91 | -0.67 | -0.64 | 1.146 | 1.149 | -0.14 | -0.12 |
| 5 year | -0.01 | 0.03 | 0.97 | 0.99 | -0.60 | -0.57 | 1.236 | 1.238 | -0.11 | -0.09 |
| 6 year | 0.09 | 0.12 | 1.06 | 1.08 | -0.52 | -0.49 | 1.326 | 1.331 | -0.08 | -0.04 |
| 7 year | 0.20 | 0.23 | 1.16 | 1.17 | -0.43 | -0.40 | 1.410 | 1.415 | -0.04 | 0.00 |
| 8 year | 0.32 | 0.35 | 1.24 | 1.26 | -0.35 | -0.31 | 1.489 | 1.449 | 0.00 | 0.04 |
| 9 year | 0.43 | 0.46 | 1.32 | 1.34 | -0.25 | -0.23 | 1.558 | 1.563 | 0.04 | 0.08 |
| 10 year | 0.53 | 0.55 | 1.39 | 1.40 | -0.17 | -0.14 | 1.625 | 1.626 | 0.07 | 0.11 |
| 12 year | 0.70 | 0.73 | 1.50 | 1.52 | -0.07 | -0.02 | NA | NA | 0.15 | 0.17 |
| 15 year | 0.88 | 0.92 | 1.61 | 1.63 | 0.06 | 0.11 | 1.870 | 1.870 | 0.28 | 0.31 |
| 20 year | 1.04 | 1.06 | 1.67 | 1.68 | 0.18 | 0.23 | 2.002 | 2.004 | 0.42 | 0.45 |
| 25 year | 1.06 | 1.10 | 1.66 | 1.67 | NA | NA | 2.067 | 2.070 | NA | NA |
| 30 year | 1.08 | 1.09 | 1.65 | 1.66 | 0.29 | 0.34 | 2.104 | 2.106 | 0.48 | 0.50 |

*Source: Bloomberg, May 17, 2016*

### Quotation Conventions

| Currency | Day Count Convention | Frequency | Reference Rate |
|----------|---------------------|-----------|----------------|
| GBP, Yen | Semiannual actual/365 | vs. 6-month LIBOR | (1-year GBP vs. 3M LIBOR) |
| Euro | Annual bond 30/360 | vs. 6-month Euribor | |
| Swiss Franc | Annual bond 30/360 | vs. 6-month LIBOR | |
| US Dollar | Annual bond 30/360 | vs. 6-month LIBOR | |

### Building the Swap Yield Curve

Swap banks typically build swap yield curves from the **90-day LIBOR rates implied in Eurodollar interest rate futures contracts** (discussed in Chapter 7). This provides:
- Market-based expectations of future short-term rates
- Consistent pricing across different tenors
- Daily marked-to-market valuations

---

## Clearing Houses and Central Counterparties

### The Role of Clearing Houses

After the 2009 G20 decision that simple derivatives should be centrally cleared, clearing houses have become central to the modern financial system.

### How Central Clearing Works

```
         Without Central Clearing:
         Bank A <---------> Bank B
         (Direct counterparty risk)

         With Central Clearing:
         Bank A <---> CCP <---> Bank B
         (CCP guarantees both sides)
```

### Major Clearing Houses

The "five big beasts" of clearing:
1. **London Stock Exchange Group (LSE)** - LCH.Clearnet
2. **Deutsche Borse** - Eurex Clearing
3. **CME Group**
4. **ICE (Intercontinental Exchange)**
5. **HKEX (Hong Kong Exchanges)**

### Margin and Collateral

**How it works**:
1. Clearing house signs offsetting contracts with both parties
2. Both parties post **collateral (margin)**
3. If one party defaults, clearing house uses margin to cover losses
4. Margin calculated using actuarial models
5. Riskier trades require more margin

**Cross-Margining/Portfolio Margining**:
- Clearing houses consider correlations between positions
- Gains on one position may offset losses on another
- Can reduce margin requirements by 54-80%
- Examples: CME's cross-margining, LCH's "Spider", Eurex's "Prisma"

### Concerns About Consolidation

**Benefits of consolidation**:
- Cross-margining across more products
- Lower costs for customers
- Operational efficiencies

**Risks of consolidation**:
- Less competition
- Reduced collateral in the system
- Correlations may break down during crises

**Historical example**: The Hong Kong Futures Exchange clearing house failure after the 1987 stock market crash forced closure of the city's capital markets when correlations broke down.

---

## Key Resources

### International Swaps and Derivatives Association (ISDA)
**Website**: www.isda.org

**Mission**: Foster safe and efficient derivatives markets to facilitate effective risk management for all users of derivative products.

**Resources**:
- Education webinars on derivative products
- Risk management techniques
- Trading practices guidance
- Master Agreement templates

### Bank for International Settlements (BIS)
**Website**: www.bis.org

**Resources**:
- OTC derivatives statistics
- Foreign exchange market data
- International banking data
- Research publications

---

## Summary

1. The swap market is massive: ~$350 trillion in notional principal outstanding
2. Interest rate swaps (~$327T) dwarf currency swaps (~$25T)
3. Swap banks serve as **brokers** (matching) or **dealers** (market making)
4. Post-crisis regulation requires central clearing for interest rate swaps
5. Quotations are fixed-rate bid-ask spreads against LIBOR flat
6. Swap yield curves are built from Eurodollar futures implied rates
7. Central clearing houses reduce counterparty risk but create concentration

---

## Cross-References

- **Chapter 7**: Eurodollar futures contracts used to build swap yield curves
- **Chapter 11**: Role of international banks in swap markets
- **[01-introduction-types-of-swaps.md](./01-introduction-types-of-swaps.md)**: Basic swap definitions
- **[03-interest-rate-swaps.md](./03-interest-rate-swaps.md)**: Detailed interest rate swap mechanics
- **[06-swap-risks.md](./06-swap-risks.md)**: Risks faced by swap dealers
