# Eurocredits and LIBOR

## Introduction

This section covers two critical components of the international money market:
1. **ICE LIBOR** - The benchmark rate for Eurocurrency transactions
2. **Eurocredits** - Loans made in the Eurocurrency market

---

## ICE LIBOR

### Overview

> **Website**: [www.theice.com/iba/libor](https://www.theice.com/iba/libor) - ICE Benchmark Administration, administrator of LIBOR. Historic LIBOR rates available.

### What is LIBOR?

**LIBOR** = **L**ondon **I**nter**b**ank **O**ffered **R**ate

LIBOR is the primary daily benchmark used by banks, securities houses, and investors to set payments on financial instruments worldwide.

### ICE Benchmark Administration

At **11:00 A.M. every trading day** in London, the **ICE Benchmark Administration (IBA)** fixes LIBOR:

| Element | Details |
|---------|---------|
| **Administrator** | ICE Benchmark Administration (IBA) |
| **Parent Organization** | Intercontinental Exchange (ICE) |
| **Structure** | Independently capitalized unit |
| **Timing** | 11:00 AM London time daily |

### LIBOR Coverage

| Currencies Covered | Maturities |
|-------------------|------------|
| USD (U.S. Dollar) | Overnight |
| GBP (British Pound) | 1 week |
| EUR (Euro) | 1 month |
| CHF (Swiss Franc) | 2 months |
| JPY (Japanese Yen) | 3 months |
| | 6 months |
| | 12 months |

**Total**: 5 currencies × 7 maturities = **35 LIBOR rates** published daily

### Market Significance

ICE LIBOR serves as the primary daily benchmark for setting payments on at least **$350 trillion** in international money, derivatives, and capital markets.

### How LIBOR is Determined

The IBA fixes LIBOR for each Eurocurrency by:

1. **Panel banks** active in the London Eurocurrency market submit rates
2. Rates represent what they could obtain for **wholesale, unsecured funding**
3. **Top four and bottom four estimates are discarded**
4. LIBOR = **Average of the middle two quartiles**

> **Note**: Panel banks are estimating their **LIBID** (London Interbank Bid Rate), which equals the lending banks' LIBOR.

### Significance of Small Changes

One basis point of the $350 trillion worth of financial instruments fixed by ICE LIBOR represents:

```
$350 trillion × 0.0001 = $35 billion (annual basis)
```

**Consequence**: A small manipulation of LIBOR could have serious consequences and implications.

### Administrative History

| Period | Administrator |
|--------|---------------|
| Until 2012 | British Bankers Association (BBA) |
| 2012-2013 | NYSE Euronext |
| November 2013 | ICE acquired NYSE Euronext |
| 2014-Present | ICE Benchmark Administration (IBA) |

---

## The LIBOR Scandals

### Two Types of Rate Manipulation

The International Finance in Practice box "The Rotten Heart of Finance" discusses two LIBOR scandals:

#### Scandal 1: Crisis-Era Underreporting

**During**: Global Financial Crisis (2007-2008)

**What Happened**: BBA LIBOR panel banks **understated the rates** at which they could borrow

**Why**: To avoid signaling financial weakness implied by the true rate they would have to pay

**Context**:
- Eurobanks did not trust each other's financial strength
- Fear of unknown toxic assets on counterparty balance sheets
- Little actual trading in the Eurocurrency market
- Banks submitted hypothetical rates, not actual transaction rates

#### Scandal 2: Trader Manipulation

**When Discovered**: 2012

**What Happened**: Massive **collusion among panel banks** to manipulate the daily rate fixing in their favor

**Why**: To earn excess profit from financial positions indexed to BBA LIBOR

### Barclays Case Study

- **First international bank** to admit wrongdoing
- **June 2012**: Paid fine of £250 million ($450 million)
- **July 2012**: Chairman and CEO dismissed by the board

### Total Penalties and Consequences

| Measure | Impact |
|---------|--------|
| Banks Investigated | At least 18 of the world's largest financial institutions |
| Traders/Brokers Investigated | Dozens |
| Total Penalties | More than **$6 billion** on eight banks |
| Criminal Convictions | Five traders jailed for conspiracy (2015-2016) |
| Longest Sentence | 14 years |

---

## Eurocredits

### Definition

**Eurocredits** are short- to medium-term loans of Eurocurrency extended by Eurobanks to:
- Corporations
- Sovereign governments
- Nonprime banks
- International organizations

### Key Characteristics

| Feature | Description |
|---------|-------------|
| **Currency** | Denominated in currencies **other than** the home currency of the Eurobank |
| **Term** | Short- to medium-term |
| **Size** | Often too large for a single bank to handle |

### Syndicated Loans

Because Eurocredits are frequently too large for a single bank:
- Eurobanks band together to form a **bank lending syndicate**
- Risk is shared among participating banks
- A lead bank typically arranges and administers the loan

### Credit Risk Premium

The credit risk on Eurocredits is **greater than** on loans to other banks in the interbank market.

**Result**: Interest rate must compensate the bank or syndicate for added credit risk.

### Pricing Formula

For Eurocredits originating in London:

```
Lending Rate = LIBOR + X%
```

Where **X** = lending margin (depends on creditworthiness of borrower)

### Typical Lending Margins

| Borrower Quality | Margin Range |
|------------------|--------------|
| High Quality | 0.25% - 0.50% |
| **Median** | **0.50% - 1.50%** |
| Lower Quality | 1.50% - 3.00% |

---

## Rollover Pricing

### The Problem

Eurobanks face a maturity mismatch risk:
- Eurocurrency deposits have varying maturities
- Eurocredits may have longer terms

**Risk**: If deposit rates rise, the bank could end up paying more on deposits than it earns on loans.

### The Solution: Rollover Pricing

**Concept**: A Eurocredit is viewed as a **series of shorter-term loans**

**Mechanism**:
- At the end of each time period (typically 3 or 6 months)
- The loan is "rolled over"
- The base lending rate is **repriced to current LIBOR**
- The margin remains constant

### Example 11.1: Rollover Pricing of a Eurocredit

**Scenario**:
- Teltrex International borrows $3,000,000
- Rate: LIBOR plus lending margin of 0.75% per annum
- Rollover basis: Three-month
- Lender: Barclays in London

**Given**:
- Initial three-month LIBOR: 5.53%
- Second period three-month LIBOR: 5.12%

**Question**: How much will Teltrex pay in interest over the six-month period?

**Solution**:

First three months:
```
Interest₁ = $3,000,000 × (0.0553 + 0.0075) × (3/12)
         = $3,000,000 × 0.0628 × 0.25
         = $47,100
```

Second three months (at new LIBOR):
```
Interest₂ = $3,000,000 × (0.0512 + 0.0075) × (3/12)
         = $3,000,000 × 0.0587 × 0.25
         = $44,025
```

**Total Interest**:
```
Total = $47,100 + $44,025 = $91,125
```

---

## Exhibit 11.5: U.S. vs. Eurodollar Rate Comparison (April 3, 2019)

### Rate Comparison Diagram

```
Rate of Interest
       │
  5.50%┤  ← U.S. Prime Rate
       │  ← LIBOR + X%
       │
  2.73%┤  ← LIBOR (6-month)
  2.60%┤  ← LIBID (6-month)
  2.35%┤  ← U.S. Negotiable CD Rate (6-month)
       │
  0.00%┤
       └────────────────────────────────────
```

### Rate Analysis

| Rate | Value | Description |
|------|-------|-------------|
| U.S. Prime Rate | 5.50% | Base rate for most creditworthy U.S. corporate clients |
| U.S. NCD Rate (6-month) | 2.35% | Rate U.S. banks pay for 6-month NCDs |
| 6-month LIBOR | 2.73% | Eurodollar offered rate |
| 6-month LIBID | 2.60% | Eurodollar bid rate |

### Spread Analysis

**U.S. Domestic Banking**:
```
Spread = Prime Rate - NCD Rate
       = 5.50% - 2.35%
       = 3.15%
```
This spread covers operating costs and profit.

**Eurodollar Market**:
```
Eurocredit Rate = LIBOR + Margin
For competitive advantage vs. Prime:
  Maximum Margin = Prime - LIBOR
                 = 5.50% - 2.73%
                 = 2.77%
```

### Implications

Since lending margins typically range from **0.25% to 3%** (median 0.50% to 1.50%):

1. **Eurodollar loans are often cheaper** than domestic U.S. prime rate loans
2. The narrow spreads show **competitive efficiency** of Eurodollar credit market
3. However, international competition has forced U.S. commercial banks to lend domestically at **rates below prime**

---

## Why Eurocredit Spreads are Narrower

### Cost Structure Advantages

| Factor | Domestic U.S. Bank | Eurobank |
|--------|-------------------|----------|
| Reserve Requirements | Yes (Regulation D) | No |
| Deposit Insurance | Yes (FDIC premiums) | No |
| Operating Overhead | Higher (branch networks) | Lower |

### Result

The reduced cost structure allows:
- Higher deposit rates (attracting funds)
- Lower lending margins (attracting borrowers)
- Still maintaining profitability

---

## Key Takeaways

1. **LIBOR is critical** - serving as the benchmark for $350 trillion in financial instruments.

2. **LIBOR scandals** revealed vulnerabilities in rate-setting mechanisms based on estimates rather than actual transactions.

3. **Eurocredits** are priced as LIBOR + margin, with margins ranging from 0.25% to 3%.

4. **Rollover pricing** protects Eurobanks from interest rate risk on longer-term loans.

5. **Cost advantages** allow Eurobanks to operate with narrower spreads than domestic banks.

6. **Syndication** allows multiple banks to share the risk of large Eurocredit facilities.

---

## Practice Questions

1. What is LIBOR and how is it calculated daily?

2. A company borrows $5 million at LIBOR + 1.25% on a six-month rollover basis. If LIBOR is 4.0% for the first six months and 4.5% for the second six months, what is the total interest paid over one year?

3. Explain why the LIBOR manipulation scandal was significant given the scale of financial instruments tied to the rate.

4. What is rollover pricing and why is it important for Eurobanks?

5. Using Exhibit 11.5, calculate the maximum lending margin at which a Eurodollar loan would be cheaper than a U.S. prime rate loan.

6. Why can Eurobanks operate with narrower deposit-loan spreads than U.S. domestic banks?

---

## Calculation Practice

### Problem
A corporation arranges a $10 million Eurocredit at LIBOR + 0.875% on a quarterly rollover basis. Calculate total interest for one year given the following LIBOR rates:

| Quarter | 3-Month LIBOR |
|---------|---------------|
| Q1 | 3.50% |
| Q2 | 3.75% |
| Q3 | 4.00% |
| Q4 | 3.875% |

### Solution

```
Q1: $10,000,000 × (0.0350 + 0.00875) × (90/360) = $109,375
Q2: $10,000,000 × (0.0375 + 0.00875) × (90/360) = $115,625
Q3: $10,000,000 × (0.0400 + 0.00875) × (90/360) = $121,875
Q4: $10,000,000 × (0.03875 + 0.00875) × (90/360) = $118,750

Total Annual Interest = $465,625
```

---

*Previous: [04-eurocurrency-market.md](04-eurocurrency-market.md)*
*Next: [06-forward-rate-agreements.md](06-forward-rate-agreements.md)*
