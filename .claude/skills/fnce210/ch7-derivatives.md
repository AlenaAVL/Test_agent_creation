# Chapter 7: Futures and Options on Foreign Exchange

## Knowledge Base Location

**Primary Files**:
```
docs/fnce210/knowledge_base/chapter_07/
├── README.md                          # Overview, Societe Generale/Barings cases
├── 01-futures-contracts-preliminaries.md  # Standardization, margin, clearinghouse
├── 02-currency-futures-markets.md     # CME Group, contract specs
├── 03-basic-currency-futures-relationships.md  # Pricing, hedging, speculation
├── 04-options-contracts-preliminaries.md  # Calls, puts, American vs European
├── 05-currency-options-markets.md     # PHLX, OTC, futures options
├── 06-option-pricing-relationships.md # Expiration values, boundaries
├── 07-binomial-option-pricing-model.md    # One-step, risk-neutral pricing
├── 08-european-option-pricing-formula.md  # Black-Scholes-Merton for FX
└── 09-empirical-tests-problems.md     # Research findings, practice problems
```

## Quick Reference

### Futures vs. Forwards
| Feature | Futures | Forwards |
|---------|---------|----------|
| Standardized | Yes | No |
| Trading venue | Exchange | OTC |
| Counterparty | Clearinghouse | Bank |
| Settlement | Daily (MTM) | At maturity |
| Credit risk | Low | Higher |

### Options Terminology
- **Call**: Right to BUY foreign currency
- **Put**: Right to SELL foreign currency
- **Intrinsic Value**: Max[S-E, 0] for calls, Max[E-S, 0] for puts
- **Time Value**: Premium - Intrinsic Value

### Key Formulas
**Expiration Values**:
```
Call: C_T = Max[S_T - E, 0]
Put: P_T = Max[E - S_T, 0]
```

**Black-Scholes for FX Call**:
```
C_e = [F_T × N(d_1) - E × N(d_2)] × e^(-i_$ × T)
d_1 = [ln(F_T/E) + 0.5 × σ² × T] / (σ × √T)
d_2 = d_1 - σ × √T
```

## Cross-References
- **← Chapter 5**: Spot and forward market context
- **← Chapter 6**: IRP for futures pricing
- **→ Chapter 8**: Options for transaction exposure hedging
- **→ Chapter 14**: Swaptions (options on swaps)
- **→ Chapter 18**: Real options valuation
