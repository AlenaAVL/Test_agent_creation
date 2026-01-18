# Chapter 8: Management of Transaction Exposure

## Overview

This chapter covers the management of transaction exposure, which is the risk that the home-currency value of contractual foreign-currency cash flows changes between contract inception and settlement. The chapter provides a comprehensive framework for understanding, measuring, and hedging transaction exposure using various financial instruments and operational techniques.

## Learning Objectives

After studying this chapter, you should be able to:

1. Define and distinguish between transaction, economic, and translation exposure
2. Understand the arguments for and against corporate hedging
3. Apply forward market hedging techniques for receivables and payables
4. Construct money market hedges and understand their equivalence to forward hedges under IRP
5. Use currency options to create flexible hedges that preserve upside potential
6. Compare hedging strategies and calculate break-even exchange rates
7. Understand cross-hedging techniques for minor currency exposures
8. Apply operational hedging techniques including invoice currency choice, lead/lag strategy, and exposure netting
9. Manage contingent exposure using options contracts
10. Use swap contracts for recurrent exposure management

## Chapter Contents

| File | Topic | Description |
|------|-------|-------------|
| [01-introduction-and-types-of-exposure.md](01-introduction-and-types-of-exposure.md) | Introduction & Types of Exposure | Definition of transaction exposure, comparison with economic and translation exposure |
| [02-should-the-firm-hedge.md](02-should-the-firm-hedge.md) | Should the Firm Hedge? | Arguments for and against corporate hedging, market imperfections, tax benefits |
| [03-forward-market-hedge.md](03-forward-market-hedge.md) | Forward Market Hedge | Forward hedging mechanics, gain/loss analysis, decision scenarios |
| [04-money-market-hedge.md](04-money-market-hedge.md) | Money Market Hedge | Step-by-step money market hedging, cash flow analysis, IRP relationship |
| [05-options-market-hedge.md](05-options-market-hedge.md) | Options Market Hedge | Put/call options for hedging, flexible hedging, payoff analysis |
| [06-hedging-foreign-currency-payables.md](06-hedging-foreign-currency-payables.md) | Hedging Foreign Currency Payables | Complete worked example for payables hedging |
| [07-cross-hedging-and-contingent-exposure.md](07-cross-hedging-and-contingent-exposure.md) | Cross-Hedging & Contingent Exposure | Minor currency hedging, bidding situations, options for uncertain exposures |
| [08-operational-hedging-techniques.md](08-operational-hedging-techniques.md) | Operational Hedging Techniques | Invoice currency, lead/lag, exposure netting, swap contracts, reinvoice centers |
| [09-comparison-and-decision-framework.md](09-comparison-and-decision-framework.md) | Comparison & Decision Framework | Side-by-side comparison of methods, break-even analysis, industry usage data |
| [10-practice-problems-and-case-studies.md](10-practice-problems-and-case-studies.md) | Practice Problems & Case Studies | End-of-chapter problems, mini case, Richard May's Options case |

## Key Concepts

### Types of Exposure
- **Transaction Exposure**: Sensitivity of realized domestic currency values of contractual cash flows to exchange rate changes
- **Economic Exposure**: Effect of unanticipated exchange rate changes on firm value
- **Translation Exposure**: Impact on consolidated financial statements from currency translation

### Hedging Instruments
- **Financial Contracts**: Forward contracts, money market instruments, options contracts, swap contracts
- **Operational Techniques**: Invoice currency choice, lead/lag strategy, exposure netting

### Key Formulas

**Forward Hedge Gain/Loss:**
```
Gain = (F - S_T) x Foreign Currency Amount
```

**Money Market Hedge - Amount to Borrow:**
```
Borrow Amount = Foreign Currency Receivable / (1 + i_foreign)
```

**Break-Even Spot Rate (Options vs Forward):**
```
(FC Amount x S_T) - Option Cost = Forward Proceeds
Solve for S_T*
```

## Key Exhibits Reference

| Exhibit | Description |
|---------|-------------|
| 8.1 | Tax Savings from Hedging Exchange Risk Exposure |
| 8.2 | Dollar Proceeds from British Sale: Forward Hedge vs Unhedged Position |
| 8.3 | Gains/Losses from Forward Hedge |
| 8.4 | Illustration of Gains and Losses from Forward Hedging |
| 8.5 | Cash Flow Analysis of a Money Market Hedge |
| 8.6 | Dollar Proceeds from Options Hedge |
| 8.7 | Dollar Proceeds from British Sale: Alternative Hedging Strategies |
| 8.8 | Boeing's Alternative Hedging Strategies for Foreign Currency Receivable |
| 8.9 | Boeing's Alternative Hedging Strategies for Foreign Currency Payable |
| 8.10 | Dollar Costs of Securing the Pound Payable: Alternative Hedging Strategies |
| 8.11 | Contingent Exposure Management: GE Bidding for Quebec Project |
| 8.12 | Currency Derivative Contracts Usage by Asian, U.K., and U.S. Multinational Firms |

## Key Terms

- Contingent exposure
- Cross-hedging
- Economic exposure
- Exposure netting
- Forward market hedge
- Hedging through invoice currency
- Lead/lag strategy
- Money market hedge
- Options market hedge
- Reinvoice center
- Transaction exposure
- Translation exposure

## Primary Example Used Throughout Chapter

**Boeing Corporation Example:**
- Exported landing gear to British Airways
- Invoiced: GBP 10 million payable in one year
- U.S. interest rate: 6.10% per annum
- U.K. interest rate: 9.00% per annum
- Spot exchange rate: $1.50/GBP
- Forward exchange rate: $1.46/GBP (1-year maturity)

This example is used to demonstrate forward, money market, and options hedging techniques throughout the chapter.

## Connections to Other Chapters

### Backward Links (Part 2 Foundation)
- **Chapter 5 (FX Market)**: Forward contracts used for forward hedging are introduced in Ch5. Swap transactions for rolling hedges also originate from Ch5.
- **Chapter 6 (Parity Conditions)**: Interest Rate Parity (IRP) explains why money market hedge yields equivalent results to forward hedge. The forward premium/discount reflects interest differentials.
- **Chapter 7 (Futures & Options)**: Currency options fundamentals for options hedging. Put-call parity and option pricing concepts apply directly.

### Forward Links (Part 3 Continuation)
- **Chapter 9 (Economic Exposure)**: Economic exposure extends beyond contractual cash flows to firm value and competitive position. Transaction exposure is contract-level; economic exposure is enterprise-level.
- **Chapter 10 (Translation Exposure)**: Translation exposure affects reported financials, not cash flows. Important: Transaction hedges may affect translation exposure and vice versa—coordination is critical.

### Key Conceptual Bridges
| This Chapter | Links To | Concept |
|--------------|----------|---------|
| Forward hedge | Ch5, Ch6 IRP | Forward rate reflects interest differential |
| Money market hedge | Ch6 IRP | Synthetic forward via borrowing/lending |
| Options hedge | Ch7 Options | Put on receivables, call on payables |
| Three exposures | Ch9, Ch10 | Transaction → Economic → Translation |

---

*Note: This chapter is part of Part 3: Foreign Exchange Exposure Management (Chapters 8-10).*
