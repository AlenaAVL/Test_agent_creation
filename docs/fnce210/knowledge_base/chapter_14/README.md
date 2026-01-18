# Chapter 14: Interest Rate and Currency Swaps

## Chapter Overview

This chapter examines interest rate swaps and currency swaps, which are essential techniques for hedging long-term interest rate risk and foreign exchange risk. While forward contracts, futures, and options (covered in earlier chapters) typically have terms of only a few years, swaps provide a mechanism for managing financial risks over extended periods, often five years or more.

The chapter covers the mechanics of both single-currency interest rate swaps and cross-currency swaps, explains how comparative advantage drives swap transactions, and details how swaps are priced and valued. It also examines the risks faced by swap dealers and the efficiency of the swap market.

---

## Learning Objectives

After studying this chapter, you should be able to:

1. **Define and distinguish** between interest rate swaps and currency swaps
2. **Explain the role** of swap banks as brokers and dealers in facilitating swap transactions
3. **Calculate the Quality Spread Differential (QSD)** and understand why it is necessary for swaps to be feasible
4. **Construct and analyze** basic fixed-for-floating interest rate swaps
5. **Price interest rate swaps** after inception using present value techniques
6. **Design and evaluate** currency swaps between counterparties
7. **Demonstrate the equivalency** of currency swap debt service obligations using international parity relationships
8. **Price currency swaps** after inception in both currencies
9. **Identify and explain** variations of basic interest rate and currency swaps
10. **Assess the risks** confronting swap dealers (interest rate risk, basis risk, exchange rate risk, credit risk, mismatch risk, sovereign risk)
11. **Evaluate the efficiency** of the swap market and explain the concept of market completeness

---

## Table of Contents

| File | Topic | Key Concepts |
|------|-------|--------------|
| [01-introduction-types-of-swaps.md](./01-introduction-types-of-swaps.md) | Introduction and Types of Swaps | Counterparties, single-currency vs. cross-currency swaps, plain vanilla swaps |
| [02-swap-market-size-and-structure.md](./02-swap-market-size-and-structure.md) | Swap Market Size and Structure | Notional principal, swap banks, brokers vs. dealers, market quotations, regulation |
| [03-interest-rate-swaps.md](./03-interest-rate-swaps.md) | Interest Rate Swaps | QSD calculation, fixed-for-floating swaps, swap pricing, all-in cost |
| [04-currency-swaps.md](./04-currency-swaps.md) | Currency Swaps | Basic currency swap structure, comparative advantage, debt service equivalency, pricing |
| [05-swap-variations.md](./05-swap-variations.md) | Variations of Basic Swaps | Zero-coupon swaps, floating-for-floating, amortizing swaps |
| [06-swap-risks.md](./06-swap-risks.md) | Risks of Interest Rate and Currency Swaps | Interest rate risk, basis risk, credit risk, exchange rate risk, mismatch risk, sovereign risk |
| [07-swap-market-efficiency.md](./07-swap-market-efficiency.md) | Swap Market Efficiency | Market completeness, arbitrage arguments, reasons for swap market growth |
| [08-problems-and-exercises.md](./08-problems-and-exercises.md) | Practice Problems and Exercises | End-of-chapter problems, CFA-style questions, mini case |

---

## Key Exhibits Reference

| Exhibit | Description | Location |
|---------|-------------|----------|
| **Exhibit 14.1** | Size of OTC Interest Rate and Currency Swap Markets (2009-2018) | [02-swap-market-size-and-structure.md](./02-swap-market-size-and-structure.md) |
| **Exhibit 14.2** | Interest Rate Swap Quotations (Bloomberg data) | [02-swap-market-size-and-structure.md](./02-swap-market-size-and-structure.md) |
| **Exhibit 14.3** | Calculation of Quality Spread Differential | [03-interest-rate-swaps.md](./03-interest-rate-swaps.md) |
| **Exhibit 14.4** | Fixed-for-Floating Interest Rate Swap Diagram | [03-interest-rate-swaps.md](./03-interest-rate-swaps.md) |
| **Exhibit 14.5** | Interest Savings from Comparative Advantage | [04-currency-swaps.md](./04-currency-swaps.md) |
| **Exhibit 14.6** | $/EUR Currency Swap Diagram | [04-currency-swaps.md](./04-currency-swaps.md) |
| **Exhibit 14.7** | Equivalency of Currency Swap Cash Flows | [04-currency-swaps.md](./04-currency-swaps.md) |
| **Exhibit 14.8** | $/EUR Currency Swap with Bid-Ask Spreads | [04-currency-swaps.md](./04-currency-swaps.md) |
| **Exhibit 14.9** | Cross-Currency Swap Analyzer (CURSWAP.xls Output) | [04-currency-swaps.md](./04-currency-swaps.md) |

---

## Key Terms and Definitions

| Term | Definition |
|------|------------|
| **All-in cost (AIC)** | The total cost of financing including interest expense, transaction costs, and service charges |
| **Comparative advantage** | The ability of one party to borrow at relatively lower rates in a particular market due to name recognition or other factors |
| **Counterparties** | The two parties that make a contractual agreement to exchange cash flows in a swap |
| **Cross-currency interest rate swap** | A swap involving the exchange of debt service obligations denominated in different currencies (also called currency swap) |
| **Currency swap** | An agreement to exchange debt service obligations of bonds denominated in different currencies |
| **Interest rate swap** | A single-currency swap where counterparties exchange fixed-rate for floating-rate interest payments |
| **Market completeness** | The idea that swap markets exist because not all types of debt instruments are available to all borrowers |
| **Notional principal** | A reference amount of principal used to determine interest payments in a swap (not actually exchanged in interest rate swaps) |
| **Quality spread differential (QSD)** | The difference between the default-risk premium differential on fixed-rate debt and floating-rate debt; must be positive for a swap to be feasible |
| **Single-currency interest rate swap** | A swap where both debt obligations are in the same currency and counterparties exchange fixed for floating payments |
| **Swap bank** | A financial institution that facilitates swaps between counterparties |
| **Swap broker** | A swap bank that matches counterparties but does not assume any risk of the swap |
| **Swap dealer** | A swap bank that stands willing to accept either side of a swap and assumes position risk |

---

## Key Formulas

### Quality Spread Differential (QSD)
```
QSD = (Fixed-rate differential) - (Floating-rate differential)
QSD = (r_fixed_B - r_fixed_A) - (r_floating_B - r_floating_A)
```
Where A is the higher-rated counterparty and B is the lower-rated counterparty.

### Pricing Interest Rate Swap (Value to Fixed-Rate Payer)
```
Swap Value = PV(Floating-rate payments received) - PV(Fixed-rate payments paid)
```
At any reset date, the present value of future floating-rate payments at LIBOR equals the notional principal.

### Implicit Forward Exchange Rate (Interest Rate Parity)
```
S_t($/FC) = S_0 × [(1 + r_$)/(1 + r_FC)]^t
```
Where S_0 is the spot rate and r is the interest rate in each currency.

### Currency Swap Valuation
```
Swap Value ($ terms) = PV($) - [PV(FC) × S_t]
Swap Value (FC terms) = PV(FC) - [PV($) / S_t]
```

---

## Connections to Other Chapters

### Prerequisites (Earlier Chapters)
- **Chapter 5: Forward Contracts** - Understanding forward contracts as hedging vehicles for exchange rate risk
- **Chapter 7: Futures and Options** - Eurodollar futures contracts for hedging short-term interest rate risk; understanding of options pricing concepts

### Related Topics
- **Chapters 8-10: Exposure Management** - Swaps as tools for managing long-term transaction exposure and economic exposure
- **Chapter 11: International Banking** - Role of international banks in the swap market; relationship to bank financing
- **Chapter 12: International Bonds** - Eurobonds and foreign bonds as the underlying instruments in many swap transactions; understanding bond pricing for swap valuation

### Key Connections
1. **Swaps vs. Forwards/Futures**: Swaps extend hedging capabilities beyond the typical 2-3 year horizon of forwards and futures
2. **Swaps and Bond Markets**: Currency swaps often involve Eurobonds or foreign bonds; understanding bond pricing is essential for swap valuation
3. **Swaps and Banking**: Swap banks are typically international commercial or investment banks; regulatory changes (Dodd-Frank, EMIR) affect swap market operations
4. **Interest Rate Parity**: IRP relationships explain why currency swap debt service obligations are economically equivalent

---

## Historical Context

### The World Bank-IBM Swap (1981)
The first major currency swap was arranged between the World Bank and IBM in 1981:
- **World Bank**: Had comparative advantage in borrowing dollars (5 bps) but wanted Swiss francs and Deutsche marks
- **IBM**: Had comparative advantage in borrowing Swiss francs and Deutsche marks (20 bps each)
- **Salomon Brothers**: Arranged the swap
- **Result**: World Bank saved 10 bps on equivalent Swiss franc debt; IBM saved 15 bps on equivalent dollar debt

This landmark transaction demonstrated the power of comparative advantage in reducing financing costs and launched the modern swap market.

---

## Regulatory Framework

### United States
- **Commodity Futures Trading Commission (CFTC)**: Authority under the Commodities Exchange Act, as amended by the Dodd-Frank Act
- Requirements for timely confirmation, reconciliation, compression, and documentation of swaps

### European Union
- **European Market Infrastructure Regulation (EMIR)**: Adopted by European Securities and Markets Authority
- Requirements for central counterparties and trade repositories
- Counterparties must measure, monitor, and mitigate operational risk and counterparty credit risk

### Key Regulatory Features
- Central clearing required for interest rate swaps (but not currently for currency swaps)
- Initial margin (collateral) must be deposited
- Swap markets now operate more similarly to futures markets

---

## Study Tips

1. **Master the QSD calculation first** - This is fundamental to understanding why swaps work
2. **Draw cash flow diagrams** - Visualizing the flows between counterparties and the swap bank clarifies the mechanics
3. **Practice pricing calculations** - Work through the present value calculations for both inception and post-inception valuation
4. **Understand equivalency** - The economic equivalence of currency swap cash flows is a key insight using IRP
5. **Compare to other derivatives** - Relate swaps to forwards, futures, and options covered in earlier chapters
6. **Focus on the "why"** - Understand the motivations (cost savings, hedging, market access) for entering swaps

---

## Quick Reference: Swap Mechanics Summary

### Interest Rate Swap (Fixed-for-Floating)
1. No exchange of principal (same currency)
2. Interest calculated on notional principal
3. Only net difference is exchanged in practice
4. Value changes with interest rate movements

### Currency Swap (Fixed-for-Fixed)
1. Principal exchanged at inception and maturity
2. Interest payments exchanged throughout term
3. Locks in exchange rates for debt service
4. Provides both interest rate and FX hedging
