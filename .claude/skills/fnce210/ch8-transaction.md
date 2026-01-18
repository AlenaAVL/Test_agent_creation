# Chapter 8: Management of Transaction Exposure

## Knowledge Base Location

**Primary Files** (read these for detailed content):
```
docs/fnce210/knowledge_base/chapter_08/
├── README.md                              # Overview, learning objectives, Boeing example setup
├── 01-introduction-and-types-of-exposure.md   # Transaction vs. economic vs. translation
├── 02-should-the-firm-hedge.md            # Arguments for/against hedging
├── 03-forward-market-hedge.md             # Forward hedge mechanics, gain/loss analysis
├── 04-money-market-hedge.md               # Borrow/lend to match, IRP relationship
├── 05-options-market-hedge.md             # Put/call options, flexible hedging
├── 06-hedging-foreign-currency-payables.md    # Complete payables hedging example
├── 07-cross-hedging-and-contingent-exposure.md  # Minor currencies, bidding situations
├── 08-operational-hedging-techniques.md   # Invoice currency, lead/lag, netting, swaps
├── 09-comparison-and-decision-framework.md    # Side-by-side comparison, break-even analysis
└── 10-practice-problems-and-case-studies.md   # End-of-chapter problems, Richard May case
```

**Part Index**: `docs/fnce210/knowledge_base/Part_3_Index.md`

## Quick Reference

### Transaction Exposure Definition
Sensitivity of realized domestic currency values of **contractual** cash flows to exchange rate changes between contract inception and settlement.

### Boeing Example (Used Throughout Chapter)
- Receivable: GBP 10,000,000 payable in one year
- U.S. interest rate: 6.10% p.a.
- U.K. interest rate: 9.00% p.a.
- Spot rate: $1.50/GBP
- Forward rate: $1.46/GBP (1-year)

### Key Formulas

**Forward Hedge Proceeds**:
```
Proceeds = Foreign Currency Amount × Forward Rate
= GBP 10,000,000 × $1.46/GBP = $14,600,000
```

**Money Market Hedge Proceeds**:
```
Step 1: Borrow Amount = FC Receivable / (1 + i_foreign)
       = GBP 10,000,000 / 1.09 = GBP 9,174,312

Step 2: Convert to Domestic = GBP 9,174,312 × $1.50/GBP = $13,761,468

Step 3: Invest at Domestic Rate
       Proceeds = $13,761,468 × 1.061 = $14,600,918
```

**Options Hedge Floor**:
```
Minimum Proceeds = FC Amount × (Strike - Premium FV)
```

### Why Forward ≈ Money Market Hedge?
Interest Rate Parity (IRP) holds: F/S = (1 + i_$)/(1 + i_f)
When IRP holds, both methods yield identical results.

## When to Read Full Knowledge Base

Read detailed files when you need:
- Complete hedge comparison with all scenarios → `09-comparison-and-decision-framework.md`
- Options payoff diagrams and break-even analysis → `05-options-market-hedge.md`
- GE Quebec contingent exposure case → `07-cross-hedging-and-contingent-exposure.md`
- All operational hedging techniques explained → `08-operational-hedging-techniques.md`
- Practice problems with solutions → `10-practice-problems-and-case-studies.md`

## Cross-References

- **← Chapter 5**: Forward contract mechanics
- **← Chapter 6**: IRP explains why forward ≈ money market
- **← Chapter 7**: Options pricing fundamentals
- **→ Chapter 9**: Economic exposure (enterprise-level)
- **→ Chapter 10**: Translation exposure (accounting)
- **→ Chapter 14**: Swaps for recurrent exposure
