# Chapter 14: Interest Rate and Currency Swaps

## Knowledge Base Location

**Primary Files** (read these for detailed content):
```
docs/fnce210/knowledge_base/chapter_14/
├── README.md                              # Overview, learning objectives, key formulas
├── 01-introduction-types-of-swaps.md      # Definitions, World Bank-IBM swap history
├── 02-swap-market-size-and-structure.md   # Notional principal, swap banks, regulation
├── 03-interest-rate-swaps.md              # QSD calculation, Bank A/Company B example
├── 04-currency-swaps.md                   # Principal exchange, US/German MNC example
├── 05-swap-variations.md                  # Zero-coupon, basis, amortizing, swaptions
├── 06-swap-risks.md                       # Interest rate, credit, basis, exchange rate risk
├── 07-swap-market-efficiency.md           # Arbitrage vs. market completeness theories
└── 08-problems-and-exercises.md           # Practice problems, Centralia mini case
```

**Part Index**: `docs/fnce210/knowledge_base/Part_4_Index.md`

## Quick Reference

### Swap Types
1. **Interest Rate Swap**: Exchange fixed for floating payments in SAME currency
2. **Currency Swap**: Exchange payments in DIFFERENT currencies (principals exchanged)

### Quality Spread Differential (QSD)
```
QSD = (Fixed Rate Spread) - (Floating Rate Spread)
    = (Bank A Fixed - Company B Fixed) - (Bank A Floating - Company B Floating)
```
If QSD > 0, comparative advantage exists and both parties can benefit.

### Example: QSD Calculation
|           | Fixed Rate | Floating Rate |
|-----------|-----------|---------------|
| Bank A    | 8.0%      | LIBOR         |
| Company B | 10.0%     | LIBOR + 0.5%  |
| **Spread**| 2.0%      | 0.5%          |

QSD = 2.0% - 0.5% = 1.5% (savings to be shared)

### Currency Swap Cash Flows
1. **Initiation**: Exchange principals at spot rate
2. **Periodic**: Exchange interest payments
3. **Maturity**: Re-exchange principals at SAME rate as initiation (contractual rate)

### Swap Pricing After Inception
```
Value to Fixed-Rate Payer = PV(Floating Payments) - PV(Fixed Payments)
```
When interest rates change, swap has positive value to one party, negative to other.

## When to Read Full Knowledge Base

Read detailed files when you need:
- Complete Bank A/Company B swap example → `03-interest-rate-swaps.md`
- US MNC/German MNC currency swap details → `04-currency-swaps.md`
- All swap variations explained → `05-swap-variations.md`
- Risk management framework → `06-swap-risks.md`
- Practice problems with solutions → `08-problems-and-exercises.md`
- Centralia Corporation mini case → `08-problems-and-exercises.md`

## Cross-References

- **← Chapter 6**: IRP determines fair swap exchange rates
- **← Chapter 7**: Option concepts for swaptions
- **← Chapter 11**: LIBOR/SOFR as floating rate benchmark
- **← Chapter 12**: Bonds as underlying instruments
- **→ Chapter 8-10**: Swaps used for exposure management
- **→ Chapter 15**: Swaps for portfolio currency hedging
