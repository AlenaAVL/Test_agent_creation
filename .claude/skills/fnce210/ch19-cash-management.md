# Chapter 19: Multinational Cash Management

## Knowledge Base Location

**Primary Files**:
```
docs/fnce210/knowledge_base/chapter_19/
├── README.md                              # Overview, formulas
├── 01-introduction-cash-management.md     # Transaction vs. precautionary
├── 02-cash-budgeting-payments-matrix.md   # Teltrex case setup
├── 03-netting-systems.md                  # Bilateral, multilateral
├── 04-centralized-cash-depository.md      # Funds mobilization
├── 05-bilateral-netting-internal-external.md  # Combined netting
├── 06-precautionary-cash-balances.md      # Portfolio theory
├── 07-cash-management-practice.md         # Software, regulations
└── 08-case-studies-problems.md            # Eastern Trading cases
```

## Quick Reference

### Cash Balance Components
- **Transaction Balances**: Cover scheduled outflows
- **Precautionary Balances**: Buffer for uncertainty

### Netting Transaction Counts (N affiliates)
| System | Max Transactions | Example (N=4) |
|--------|-----------------|---------------|
| No netting | N(N-1) | 12 |
| Bilateral | N(N-1)/2 | 6 |
| Multilateral | N-1 | 3 |

### Precautionary Balance Reduction
```
Portfolio Std Dev = √(σ₁² + σ₂² + ... + σₙ²)

(assuming independent cash needs)
```
Centralized pool allows lower total precautionary balances.

### Cost Savings
```
Savings = (Transactions Without - Transactions With) × Average Amount × Cost %
```

## Cross-References
- **← Chapter 8**: Netting as operational hedging
- **← Chapter 11**: Banking for cash management
- **→ Chapter 21**: Transfer pricing affects interaffiliate flows
