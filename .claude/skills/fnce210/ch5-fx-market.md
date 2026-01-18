# Chapter 5: The Market for Foreign Exchange

## Knowledge Base Location

**Primary Files**:
```
docs/fnce210/knowledge_base/chapter_05/
├── README.md                        # Overview, market statistics
├── 01-market-structure-participants.md  # OTC, interbank, participants
├── 02-spot-market-quotations.md     # Direct/indirect, American/European terms
├── 03-cross-rates.md                # Cross-rate calculation, triangular arbitrage
├── 04-bid-ask-spread.md             # Spreads, transaction costs
├── 05-forward-market.md             # Forward rates, premium/discount
├── 06-swap-transactions-etfs.md     # FX swaps, NDFs, currency ETFs
└── 07-worked-examples-problems.md   # Practice problems
```

## Quick Reference

### Quotation Conventions
- **Direct Quote**: Domestic/Foreign (e.g., $1.50/GBP for US)
- **Indirect Quote**: Foreign/Domestic (e.g., GBP 0.667/$)
- **American Terms**: $/FC
- **European Terms**: FC/$

### Cross-Rate Calculation
```
S(¥/€) = S(¥/$) × S($/€)
```

### Triangular Arbitrage
If cross-rate implied differs from quoted cross-rate, profit opportunity exists.

### Forward Premium/Discount
```
f = [(F - S) / S] × (360/days) × 100
```
Positive = premium (foreign currency appreciating)
Negative = discount (foreign currency depreciating)

### Bid-Ask Rules
```
Bid(j/k) < Ask(j/k)
Cross-bid: S^b(j/k) = S^b(j/$) × S^b($/k)
```

## Cross-References
- **→ Chapter 6**: IRP explains forward premium/discount
- **→ Chapter 7**: Futures as exchange-traded alternative to forwards
- **→ Chapter 8**: Forward contracts for hedging transaction exposure
