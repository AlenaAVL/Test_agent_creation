# Chapter 7: Futures and Options on Foreign Exchange

## Overview

This chapter introduces exchange-traded currency futures contracts, options contracts, and options on currency futures that are useful for both speculating on foreign exchange price movements and hedging exchange rate uncertainty. These derivative instruments are essential tools for multinational corporations managing foreign exchange risk.

## Learning Objectives

After studying this chapter, you should be able to:

1. Understand the differences between forward and futures contracts
2. Explain how currency futures markets operate, including marking-to-market
3. Calculate performance bond (margin) account changes from daily settlement
4. Understand option terminology: calls, puts, exercise price, premium, intrinsic value, time value
5. Distinguish between American and European options
6. Apply basic option-pricing boundary relationships
7. Use the binomial option-pricing model
8. Apply the European (Black-Scholes-Merton) option-pricing formula
9. Understand how speculators and hedgers use these instruments

## Chapter Contents

| File | Topic | Key Concepts |
|------|-------|--------------|
| [01-futures-contracts-preliminaries.md](01-futures-contracts-preliminaries.md) | Futures Contracts: Preliminaries | Derivatives, standardization, performance bonds, marking-to-market, clearinghouse |
| [02-currency-futures-markets.md](02-currency-futures-markets.md) | Currency Futures Markets | CME Group, contract specifications, GLOBEX trading |
| [03-basic-currency-futures-relationships.md](03-basic-currency-futures-relationships.md) | Basic Currency Futures Relationships | Price quotations, open interest, IRP pricing, speculation and hedging examples |
| [04-options-contracts-preliminaries.md](04-options-contracts-preliminaries.md) | Options Contracts: Preliminaries | Calls, puts, exercise price, premium, American vs European options |
| [05-currency-options-markets.md](05-currency-options-markets.md) | Currency Options Markets | PHLX, OTC options, currency futures options, CME options |
| [06-option-pricing-relationships.md](06-option-pricing-relationships.md) | Option-Pricing Relationships | Expiration values, intrinsic value, time value, boundary conditions |
| [07-binomial-option-pricing-model.md](07-binomial-option-pricing-model.md) | Binomial Option-Pricing Model | One-step model, risk-neutral probabilities, hedge ratio |
| [08-european-option-pricing-formula.md](08-european-option-pricing-formula.md) | European Option-Pricing Formula | Black-Scholes-Merton for FX, d1, d2, N(d), volatility |
| [09-empirical-tests-problems.md](09-empirical-tests-problems.md) | Empirical Tests, Summary & Problems | Research findings, practice problems, mini case |

## Key Formulas Reference

### Futures Pricing (Interest Rate Parity)
```
F_T($/f) = S_0($/f) x [(1 + i_$)^T / (1 + i_f)^T]
```

### Option Expiration Values
- **Call**: C_T = Max[S_T - E, 0]
- **Put**: P_T = Max[E - S_T, 0]

### European Option Lower Bounds
- **Call**: C_e >= Max[S_t/(1+i_f) - E/(1+i_$), 0]
- **Put**: P_e >= Max[E/(1+i_$) - S_t/(1+i_f), 0]

### Black-Scholes-Merton (European FX Options)
```
C_e = [F_T x N(d_1) - E x N(d_2)] x e^(-i_$ x T)
P_e = [E x N(-d_2) - F_T x N(-d_1)] x e^(-i_$ x T)

where:
d_1 = [ln(F_T/E) + 0.5 x sigma^2 x T] / [sigma x sqrt(T)]
d_2 = d_1 - sigma x sqrt(T)
```

## Key Exhibits in This Chapter

| Exhibit | Description |
|---------|-------------|
| 7.1 | Differences between Futures and Forward Contracts |
| 7.2 | CME Group Currency Futures Specifications |
| 7.3 | CME Group Currency Futures Contract Quotations |
| 7.4 | Graph of Long and Short Positions in Euro Futures |
| 7.5 | PHLX World Currency Options Specifications |
| 7.6 | PHLX World Currency Options Quotations |
| 7.7A/B | Graph of Call Option (Buyer's/Writer's Perspective) |
| 7.8A/B | Graph of Put Option (Buyer's/Writer's Perspective) |
| 7.9 | Market Value, Time Value, and Intrinsic Value of American Call |
| 7.10 | Equation for European Call Option Lower Boundary |
| 7.11 | Schematic of Binomial Option-Pricing Example |
| 7.12 | European FX Option Pricing Model Output (FXOPM.xls) |

## Key Terms

- **Derivative/Contingent Claim Security**: Value derived from underlying asset
- **Futures Contract**: Standardized, exchange-traded contract for future delivery
- **Performance Bond (Margin)**: Collateral deposited to establish futures position
- **Marking-to-Market**: Daily settlement of gains/losses
- **Clearinghouse**: Third party to all futures transactions
- **Option**: Right (not obligation) to buy or sell at specified price
- **Call Option**: Right to buy the underlying asset
- **Put Option**: Right to sell the underlying asset
- **Strike/Exercise Price**: Price at which option can be exercised
- **Premium**: Price paid for the option
- **Intrinsic Value**: Immediate exercise value
- **Time Value**: Premium minus intrinsic value
- **In-the-Money**: Option has positive intrinsic value
- **At-the-Money**: Spot price equals exercise price
- **Out-of-the-Money**: Option has no intrinsic value

## Historical Context

The chapter opens with notable examples of derivatives-related losses:

1. **Societe Generale (2008)**: Rogue trader took unauthorized positions in European stock index futures totaling $73 billion, resulting in $7.2 billion in losses when markets moved against positions.

2. **Barings PLC (1995)**: Trader lost $1.3 billion from an unhedged $27 billion position in various futures and options contracts, primarily Nikkei 225 stock index futures. This led to the collapse of the 233-year-old bank.

These cases illustrate both the risk management importance and speculative dangers of derivatives instruments.

## Connections to Other Chapters

### Backward Links (Part 2 Foundation)
- **Chapter 5**: Introduced spot and forward exchange rates; forwards are the OTC counterpart to exchange-traded futures
- **Chapter 6**: Developed Interest Rate Parity (IRP) which determines futures pricing; covered interest arbitrage ensures futures ≈ forwards

### Forward Links (Part 3 Hedging Applications)
- **Chapter 8 (Transaction Exposure)**: Options provide asymmetric hedging for receivables (puts) and payables (calls); contingent exposure requires options
- **Chapter 9 (Economic Exposure)**: Options can provide financial overlay for long-term operating exposure
- **Chapter 10 (Translation Exposure)**: Derivatives can hedge translation exposure on foreign subsidiary net assets

### Forward Links (Part 4 Markets)
- **Chapter 11 (International Banking)**: Eurodollar futures pricing uses same IRP framework
- **Chapter 14 (Swaps)**: Swaptions combine swap and option concepts; options on swaps

### Forward Links (Part 5 Applications)
- **Chapter 18 (Capital Budgeting)**: Real options analysis uses option pricing concepts for investment decisions

### Key Conceptual Bridges
| This Chapter | Links To | Concept |
|--------------|----------|---------|
| IRP futures pricing | Ch 6 Interest Rate Parity | Same formula, exchange vs. OTC |
| Call/put options | Ch 8 Transaction Hedge | Put on receivables, call on payables |
| Option asymmetry | Ch 8 Contingent Exposure | Options preserve upside potential |
| Black-Scholes formula | Ch 18 Real Options | Valuing managerial flexibility |
| Futures mark-to-market | Ch 11 Eurodollar Futures | Same settlement mechanism |

---

*Source: International Financial Management, Chapter 7*
