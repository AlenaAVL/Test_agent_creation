# Appendix 11A: Eurocurrency Creation

## Introduction

This appendix provides a detailed illustration of how Eurocurrency (specifically Eurodollars) is created through the international banking system. Understanding this process is fundamental to grasping how the Eurocurrency market operates and why it has grown so substantially.

> **Key Insight**: A critical point demonstrated in this appendix is that **no dollars actually leave the U.S. banking system** in the creation of Eurodollars. Instead, ownership of dollar deposits is transferred between parties, while the underlying deposits remain in U.S. banks.

---

## The Mechanics of Eurodollar Creation

### T-Account Analysis

T-accounts are used to track banking transactions, where:
- **Left side** = Changes in assets
- **Right side** = Changes in liabilities

### Step 1: Initial International Trade Transaction

**Scenario**: A U.S. Importer purchases $100 of merchandise from a German Exporter and pays by drawing a $100 check on his U.S. checking account (demand deposit).

**Transaction**: The German Exporter deposits the $100 check in a demand deposit in the U.S. Bank.

```
                    U.S. COMMERCIAL BANK
    ─────────────────────────────────────────────────────
         Assets          │        Liabilities
                         │
                         │  Demand Deposits
                         │    U.S. Importer      -$100
                         │    German Exporter    +$100
```

**Analysis**: At this point, all that has changed in the U.S. banking system is that ownership of $100 of demand deposits has been transferred from **domestic to foreign control**. The total deposits in the U.S. banking system remain unchanged.

---

### Step 2: Creation of Eurodollars

**Scenario**: The German Exporter is not likely to leave his deposit in a demand deposit for long, as no interest is being earned. The German Exporter can earn a greater rate of interest by depositing the funds in a time deposit in a bank outside the United States.

**Transaction**: The German Exporter closes out his demand deposit in the U.S. Bank and redeposits the funds in a London Eurobank. The London Eurobank credits the German Exporter with a $100 time deposit and deposits the $100 into its correspondent bank account (demand deposit) with the U.S. Bank.

```
                    U.S. COMMERCIAL BANK
    ─────────────────────────────────────────────────────
         Assets          │        Liabilities
                         │
                         │  Demand Deposits
                         │    German Exporter   -$100
                         │    London Eurobank   +$100


                      LONDON EUROBANK
    ─────────────────────────────────────────────────────
         Assets          │        Liabilities
                         │
    Demand Deposits      │  Time Deposits
      U.S. Bank   +$100  │    German Exporter  +$100
```

### Key Points from Step 2

| Observation | Significance |
|-------------|--------------|
| **Ownership transferred again** | $100 of demand deposits transferred from German Exporter to London Eurobank |
| **Funds remain in U.S.** | The entire $100 still remains on deposit in the U.S. Bank |
| **Eurodollars created** | The $100 time deposit of the German Exporter in the London Eurobank represents the **creation of Eurodollars** |
| **Additional deposits** | This Eurodollar deposit exists **in addition to** the dollars deposited in the United States |

> **Important**: No dollars have flowed out of the U.S. banking system in the creation of Eurodollars!

---

### Step 3: Eurobank Lending

**Scenario**: The London Eurobank will soon lend out the dollars, as it cannot afford to pay interest on a time deposit on which it is not earning a return.

**Typical borrowers**:
- Parties needing dollars for dollar-denominated business transactions
- Investors desiring to invest in the United States

**Transaction**: A Dutch Importer borrows $100 from the London Eurobank to purchase merchandise from a U.S. Exporter for resale in the Netherlands.

```
                      LONDON EUROBANK
    ─────────────────────────────────────────────────────
         Assets          │        Liabilities
                         │
    Demand Deposits      │
      U.S. Bank   -$100  │
    Loans                │
      Dutch Importer     │
                  +$100  │


                    U.S. COMMERCIAL BANK
    ─────────────────────────────────────────────────────
         Assets          │        Liabilities
                         │
                         │  Demand Deposits
                         │    London Eurobank   -$100
                         │    Dutch Importer    +$100


                      DUTCH IMPORTER
    ─────────────────────────────────────────────────────
         Assets          │        Liabilities
                         │
    Demand Deposits      │  Loan from
      in U.S. Bank       │    London Eurobank
                  +$100  │                     +$100
```

**Analysis**: The London Eurobank transfers ownership of $100 of its demand deposits held in the U.S. Commercial Bank to the Dutch Importer in exchange for the $100 loan.

---

### Step 4: Completing the Trade Cycle

**Transaction**: The Dutch Importer draws a check on its demand deposit in the U.S. Bank to pay the U.S. Exporter for the merchandise shipment. The U.S. Exporter deposits the check in his U.S. Bank demand deposit.

```
                      DUTCH IMPORTER
    ─────────────────────────────────────────────────────
         Assets          │        Liabilities
                         │
    Demand Deposit       │
      in U.S. Bank       │
                  -$100  │
    Inventory     +$100  │


                       U.S. EXPORTER
    ─────────────────────────────────────────────────────
         Assets          │        Liabilities
                         │
    Inventory     -$100  │
    Demand Deposit       │
      in U.S. Bank       │
                  +$100  │


                    U.S. COMMERCIAL BANK
    ─────────────────────────────────────────────────────
         Assets          │        Liabilities
                         │
                         │  Demand Deposits
                         │    Dutch Importer    -$100
                         │    U.S. Exporter     +$100
```

**Final Analysis**: $100 of demand deposits in the U.S. Bank have changed ownership, going from the control of the Dutch Importer to the U.S. Exporter—or from **foreign to U.S. ownership**. However, the original $100 **never left the U.S. banking system**.

---

## Complete Transaction Flow Diagram

```
                    EURODOLLAR CREATION FLOW

    ┌──────────────┐                           ┌──────────────┐
    │ U.S. IMPORTER│─────────$100 check───────>│   GERMAN     │
    │              │       (payment for        │   EXPORTER   │
    │              │        merchandise)       │              │
    └──────────────┘                           └───────┬──────┘
                                                       │
                                                       │ Deposits $100
                                                       │ as time deposit
                                                       ▼
    ┌──────────────────────────────────────────────────────────────┐
    │                      LONDON EUROBANK                          │
    │  Assets: $100 demand deposit at U.S. Bank                    │
    │  Liabilities: $100 time deposit (EURODOLLARS CREATED!)       │
    └───────────────────────────┬──────────────────────────────────┘
                                │
                                │ Lends $100
                                ▼
    ┌──────────────┐                           ┌──────────────┐
    │    DUTCH     │─────────$100 check───────>│     U.S.     │
    │   IMPORTER   │       (payment for        │   EXPORTER   │
    │              │        merchandise)       │              │
    └──────────────┘                           └──────────────┘


    Throughout all transactions, $100 remains in U.S. COMMERCIAL BANK
    ═══════════════════════════════════════════════════════════════
    Only OWNERSHIP of the demand deposit changes:

    U.S. Importer → German Exporter → London Eurobank →
    Dutch Importer → U.S. Exporter
```

---

## Summary of Eurocurrency Creation

### What Happens

| Stage | Action | Result |
|-------|--------|--------|
| **1** | Foreign party receives dollars from trade | Ownership of U.S. bank deposit transfers to foreigner |
| **2** | Foreign party deposits in Eurobank | Eurodollars are **created** as time deposit |
| **3** | Eurobank lends dollars | Dollar ownership transfers to borrower |
| **4** | Borrower spends dollars | Ownership returns to U.S. party |

### Key Characteristics

1. **No physical movement**: Dollars never physically leave the U.S. banking system
2. **Deposit duplication**: Eurodollar deposits exist **in addition to** the underlying U.S. deposits
3. **Ownership transfer**: Only the ownership of demand deposits changes throughout the process
4. **Interest-bearing**: Eurodollar time deposits earn interest, unlike non-interest-bearing demand deposits
5. **Correspondent banking**: Eurobanks maintain demand deposits (correspondent accounts) at U.S. banks

---

## Implications for the International Money Market

### Why This Matters

1. **Money Multiplication**: The Eurocurrency system creates additional deposits on top of existing domestic deposits, effectively expanding the global money supply

2. **No Reserve Requirements**: Unlike U.S. domestic deposits, Eurodollar deposits are not subject to Federal Reserve reserve requirements, allowing more efficient use of funds

3. **Competitive Rates**: Because of lower regulatory costs, Eurobanks can offer:
   - Higher interest rates on deposits
   - Lower interest rates on loans

4. **Global Liquidity**: The Eurocurrency market provides liquidity for international trade and investment without requiring cross-border movement of physical currency

---

## Practice Problem

### Problem

Trace through the T-account entries for the following scenario:

A Japanese corporation receives $500,000 from a U.S. customer for an export sale. The Japanese corporation deposits these funds in a time deposit at a Singapore Eurobank (creating "Asian dollars"). The Singapore Eurobank then lends $500,000 to a Brazilian company to finance an import from the United States.

Show all T-account entries and identify:
1. When Eurodollars are created
2. Whether dollars ever leave the U.S. banking system

### Solution

**Step 1: U.S. Customer pays Japanese Corporation**
```
                    U.S. COMMERCIAL BANK
    ─────────────────────────────────────────────────────
                         │  Demand Deposits
                         │    U.S. Customer        -$500,000
                         │    Japanese Corp.       +$500,000
```

**Step 2: Japanese Corp. deposits in Singapore Eurobank**
```
                    U.S. COMMERCIAL BANK
    ─────────────────────────────────────────────────────
                         │  Demand Deposits
                         │    Japanese Corp.       -$500,000
                         │    Singapore Eurobank   +$500,000

                    SINGAPORE EUROBANK
    ─────────────────────────────────────────────────────
    Demand Deposits      │  Time Deposits
      U.S. Bank          │    Japanese Corp.
               +$500,000 │                        +$500,000

    >>> EURODOLLARS CREATED HERE <<<
```

**Step 3: Singapore Eurobank lends to Brazilian Company**
```
                    SINGAPORE EUROBANK
    ─────────────────────────────────────────────────────
    Demand Deposits      │
      U.S. Bank          │
               -$500,000 │
    Loans                │
      Brazilian Co.      │
               +$500,000 │

                    U.S. COMMERCIAL BANK
    ─────────────────────────────────────────────────────
                         │  Demand Deposits
                         │    Singapore Eurobank  -$500,000
                         │    Brazilian Company   +$500,000
```

**Answers**:
1. Eurodollars are created in **Step 2** when the Japanese Corporation converts its demand deposit into a time deposit at the Singapore Eurobank
2. **No**, dollars never leave the U.S. banking system—only ownership of the demand deposit changes

---

## Key Takeaways

1. **Eurocurrency creation** occurs when a party deposits foreign currency (e.g., dollars) in a time deposit at a bank outside the country that issued the currency.

2. The **underlying currency** (e.g., dollars) remains in the home country's banking system—only ownership is transferred.

3. **Eurocurrency deposits** exist in addition to domestic deposits, effectively creating an external layer of deposits.

4. The process demonstrates why the **Eurocurrency market** can operate efficiently without physical currency movement.

5. **Correspondent banking relationships** are essential—Eurobanks hold demand deposits at banks in the currency's home country.

---

*Previous: [09-global-financial-crisis.md](09-global-financial-crisis.md)*

