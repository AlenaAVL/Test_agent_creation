# Chapter 6: International Parity Relationships and Forecasting Foreign Exchange Rates

## Overview

This chapter provides a systematic discussion of the key international parity relationships and two related issues: exchange rate determination and prediction. These parity relationships are manifestations of the **law of one price** that must hold in arbitrage equilibrium. A thorough understanding of parity relationships is essential for astute financial management.

## Learning Objectives

After studying this chapter, you should be able to:

1. Understand and apply Interest Rate Parity (IRP) and its implications for exchange rate determination
2. Execute covered interest arbitrage calculations when IRP is violated
3. Understand currency carry trade strategies and their risks
4. Apply Purchasing Power Parity (PPP) in both absolute and relative forms
5. Calculate and interpret real exchange rates
6. Understand the Fisher Effect and International Fisher Effect
7. Compare different approaches to forecasting exchange rates
8. Evaluate the empirical evidence on parity conditions

## Chapter Contents

### Core Parity Conditions

| File | Topic | Key Concepts |
|------|-------|--------------|
| [01-introduction-and-law-of-one-price.md](01-introduction-and-law-of-one-price.md) | Introduction & Law of One Price | Arbitrage, LOP, equilibrium conditions |
| [02-interest-rate-parity.md](02-interest-rate-parity.md) | Interest Rate Parity (IRP) | IRP derivation, forward premiums/discounts, exchange rate determination |
| [03-covered-interest-arbitrage.md](03-covered-interest-arbitrage.md) | Covered Interest Arbitrage | CIA mechanics, worked examples, arbitrage profits |
| [04-currency-carry-trade-and-irp-deviations.md](04-currency-carry-trade-and-irp-deviations.md) | Carry Trade & IRP Deviations | Uncovered IRP, carry trade, transaction costs, capital controls |
| [05-purchasing-power-parity.md](05-purchasing-power-parity.md) | Purchasing Power Parity (PPP) | Absolute PPP, relative PPP, Big Mac Index |
| [06-ppp-evidence-and-real-exchange-rates.md](06-ppp-evidence-and-real-exchange-rates.md) | PPP Evidence & Real Exchange Rates | Real exchange rate calculation, PPP deviations, competitiveness |
| [07-fisher-effects.md](07-fisher-effects.md) | Fisher Effects | Fisher Effect, International Fisher Effect, Forward Expectations Parity |
| [08-forecasting-exchange-rates.md](08-forecasting-exchange-rates.md) | Forecasting Exchange Rates | Efficient market, fundamental, technical approaches |
| [09-problems-and-applications.md](09-problems-and-applications.md) | Problems & Applications | Worked examples, practice problems, mini case |
| [10-appendix-monetary-approach.md](10-appendix-monetary-approach.md) | Appendix: Monetary Approach | Quantity theory of money, monetary approach to exchange rates |

## Key Formulas Quick Reference

### Interest Rate Parity (IRP)
```
F/S = (1 + i_$)/(1 + i_*)

Where:
- F = Forward exchange rate (domestic/foreign)
- S = Spot exchange rate (domestic/foreign)
- i_$ = Domestic interest rate
- i_* = Foreign interest rate
```

### Purchasing Power Parity (PPP)

**Absolute PPP:**
```
S = P_$/P_*
```

**Relative PPP:**
```
e = (pi_$ - pi_*)/(1 + pi_*) ≈ pi_$ - pi_*

Where:
- e = Rate of change in exchange rate
- pi = Inflation rate
```

### Real Exchange Rate
```
q = (1 + pi_$)/[(1 + e)(1 + pi_*)]

Where:
- q = 1: PPP holds, competitiveness unchanged
- q < 1: Domestic competitiveness improves
- q > 1: Domestic competitiveness deteriorates
```

### Fisher Effect
```
i = rho + E(pi) + rho*E(pi) ≈ rho + E(pi)

Where:
- i = Nominal interest rate
- rho = Real interest rate
- E(pi) = Expected inflation rate
```

### International Fisher Effect (IFE)
```
E(e) ≈ i_$ - i_*
```

### Forward Expectations Parity (FEP)
```
(F - S)/S = E(e)
```

## Summary of Parity Relationships

| Parity Condition | Relationship | Empirical Support |
|------------------|--------------|-------------------|
| Interest Rate Parity (IRP) | Forward premium = Interest differential | Strong (holds well) |
| Uncovered Interest Parity (UIP) | Expected exchange rate change = Interest differential | Weak (often violated) |
| Purchasing Power Parity (PPP) | Exchange rate = Price level ratio | Mixed (better long-term) |
| Fisher Effect | Nominal rate = Real rate + Expected inflation | Moderate |
| International Fisher Effect (IFE) | Exchange rate change = Nominal interest differential | Weak |
| Forward Expectations Parity (FEP) | Forward premium = Expected exchange rate change | Weak |

## Key Terms

- **Arbitrage**: Simultaneously buying and selling equivalent assets to make risk-free profit
- **Covered Interest Arbitrage**: Exploiting interest rate differentials with forward hedging
- **Currency Carry Trade**: Borrowing in low-yield currency, investing in high-yield currency
- **Nontradables**: Goods/services that cannot be traded internationally (e.g., haircuts, housing)
- **Real Exchange Rate**: Exchange rate adjusted for relative price levels
- **Forward Premium/Discount**: Difference between forward and spot rates

## Historical Context

- **Interest Rate Parity**: Known among currency traders since late 19th century; formalized by John M. Keynes in the 1920s
- **Purchasing Power Parity**: Originated with scholars at University of Salamanca (16th century); popularized by Gustav Cassel in the 1920s
- **Fisher Effect**: Named after Irving Fisher, American economist

## Practical Applications for MNCs

1. **Hedging decisions**: Understanding when forward contracts are fairly priced
2. **Investment allocation**: Comparing returns across different currency zones
3. **Transfer pricing**: Setting prices for intra-company transactions
4. **Competitive analysis**: Assessing how exchange rate movements affect market position
5. **Forecasting**: Developing expectations for future exchange rates

## Connections to Other Chapters

### Backward Links (Part 1 Foundation)
- **Chapter 1 (Globalization and the MNC)**: Parity conditions help MNCs understand the relationship between interest rates, inflation, and exchange rates across countries.
- **Chapter 3 (Balance of Payments)**: Capital flows recorded in the financial account respond to interest rate differentials (IRP logic). Current account imbalances relate to PPP deviations.

### Backward Links (Part 2 Foundation)
- **Chapter 5 (FX Market)**: This chapter builds directly on the spot and forward rate mechanics from Ch5. The forward premium calculation (Ch5 Equation 5.14) is explained by IRP (Equation 6.1 here).

### Forward Links (Part 2 Continuation)
- **Chapter 7 (Futures and Options)**: IRP (Equation 6.1) is used directly for futures pricing (Ch7 Equation 7.1). The Fisher Effect's cost-of-carry interpretation applies to option valuation.

### Forward Links (Part 3 Application)
- **Chapters 8-10 (Exposure Management)**: Understanding parity conditions helps managers:
  - Decide when to hedge (IRP determines forward pricing fairness)
  - Set budgets using PPP-consistent long-run forecasts
  - Evaluate carry trade risks in unhedged positions

### Key Conceptual Bridges
| This Chapter | Links To | Concept |
|--------------|----------|---------|
| IRP (Eq 6.1) | Ch5 Forward premium | Forward points = interest differential |
| IRP (Eq 6.1) | Ch7 Futures pricing | Futures price determined by same no-arbitrage logic |
| Fisher Effect | Ch7 Option pricing | Interest rates in BSM formula reflect inflation expectations |
| Forecasting approaches | Ch8-10 | Hedging strategy depends on FX forecast confidence |

---

*Source: Eun & Resnick, International Financial Management, Chapter 6*
