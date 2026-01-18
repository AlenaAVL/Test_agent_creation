# Chapter 9: Management of Economic Exposure

## Overview

This chapter provides comprehensive coverage of economic exposure to exchange rate risk, including how to measure and manage it. Unlike transaction exposure which deals with contractual cash flows, economic exposure addresses how exchange rate changes affect a firm's competitive position and future operating cash flows.

## Learning Objectives

After studying this chapter, you should be able to:

1. Define economic exposure and distinguish it from transaction and translation exposure
2. Understand the two channels of economic exposure: asset exposure and operating exposure
3. Measure asset exposure using regression analysis
4. Calculate and interpret the exposure coefficient (beta)
5. Understand how hedging reduces exposure-related variance
6. Identify the determinants of operating exposure
7. Explain the competitive effect and conversion effect of exchange rate changes
8. Understand exchange rate pass-through and its implications
9. Apply operational hedging strategies to manage economic exposure
10. Implement financial hedging strategies as a complement to operational hedging

## Chapter Contents

| File | Topic | Key Concepts |
|------|-------|--------------|
| [01-introduction-economic-exposure.md](01-introduction-economic-exposure.md) | Introduction to Economic Exposure | Definition, types of exposure, currency risk vs. exposure, empirical evidence |
| [02-measuring-asset-exposure.md](02-measuring-asset-exposure.md) | Measuring Asset Exposure | Regression approach, exposure coefficient, variance decomposition, hedging with forwards |
| [03-operating-exposure.md](03-operating-exposure.md) | Operating Exposure | Definition, Albion Computers illustration, competitive and conversion effects, scenario analysis |
| [04-determinants-operating-exposure.md](04-determinants-operating-exposure.md) | Determinants of Operating Exposure | Market structure, price elasticity, exchange rate pass-through, PPP implications |
| [05-managing-operating-exposure.md](05-managing-operating-exposure.md) | Managing Operating Exposure | Operational hedging strategies, financial hedging, strategic considerations |
| [06-case-study-merck.md](06-case-study-merck.md) | Case Study: Merck & Co. | Five-step hedging framework, currency options, implementation strategy |
| [07-problems-exercises.md](07-problems-exercises.md) | Problems and Exercises | Practice problems, mini case, solutions framework |

## Key Exhibits Reference

| Exhibit | Description | Location |
|---------|-------------|----------|
| Exhibit 9.1 | Exchange Rate Exposure of U.S. Industry Portfolios | [01-introduction](01-introduction-economic-exposure.md) |
| Exhibit 9.2 | Channels of Economic Exposure | [01-introduction](01-introduction-economic-exposure.md) |
| Exhibit 9.3 | Measurement of Currency Exposure (Three Cases) | [02-measuring-asset-exposure](02-measuring-asset-exposure.md) |
| Exhibit 9.4 | Computations of Regression Parameters: Case 1 | [02-measuring-asset-exposure](02-measuring-asset-exposure.md) |
| Exhibit 9.5 | Consequences of Hedging Currency Exposure | [02-measuring-asset-exposure](02-measuring-asset-exposure.md) |
| Exhibit 9.6 | Projected Operations for Albion Computers: Benchmark | [03-operating-exposure](03-operating-exposure.md) |
| Exhibit 9.7 | Projected Operations for Albion Computers: Case 1 | [03-operating-exposure](03-operating-exposure.md) |
| Exhibit 9.8 | Projected Operations for Albion Computers: Case 2 | [03-operating-exposure](03-operating-exposure.md) |
| Exhibit 9.9 | Projected Operations for Albion Computers: Case 3 | [03-operating-exposure](03-operating-exposure.md) |
| Exhibit 9.10 | Summary of Operating Exposure Effect | [03-operating-exposure](03-operating-exposure.md) |
| Exhibit 9.11 | Exchange Rate Pass-Through Coefficients | [04-determinants](04-determinants-operating-exposure.md) |
| Exhibit 9.12 | Cash Flows Unhedged vs. Hedged | [06-case-study-merck](06-case-study-merck.md) |

## Key Formulas

### Exposure Regression Model
$$P = a + b \times S + e$$

Where:
- P = Dollar value of foreign asset
- S = Exchange rate ($/FC)
- b = Exposure coefficient
- a = Regression constant
- e = Random error term

### Exposure Coefficient
$$b = \frac{Cov(P, S)}{Var(S)}$$

### Variance Decomposition
$$Var(P) = b^2 \times Var(S) + Var(e)$$

### Forward Hedge Proceeds
$$\text{Hedge Proceeds} = b \times (F - S)$$

Where F = Forward exchange rate, S = Spot rate at maturity

## Key Terms

- **Economic Exposure**: The extent to which the value of the firm and its cash flows are affected by unexpected exchange rate changes
- **Asset Exposure**: Sensitivity of foreign-currency-denominated assets/liabilities to exchange rate changes
- **Operating Exposure**: Sensitivity of operating cash flows to exchange rate changes through competitive effects
- **Exposure Coefficient (b)**: The regression coefficient measuring sensitivity to exchange rate changes
- **Competitive Effect**: Impact of exchange rate changes on firm's competitive position
- **Conversion Effect**: Impact of translating foreign currency cash flows at changed exchange rates
- **Exchange Rate Pass-Through**: Degree to which exchange rate changes are reflected in prices
- **Operational Hedging**: Using business operations (sourcing, location, markets) to reduce exposure
- **Financial Hedging**: Using financial instruments (forwards, options) to reduce exposure

## Study Tips

1. **Understand the distinction**: Economic exposure is broader than transaction exposure and includes competitive effects
2. **Master the regression framework**: The exposure coefficient is fundamental to measurement
3. **Work through the Albion Computers example**: This illustrates all key concepts numerically
4. **Compare hedging strategies**: Understand when operational vs. financial hedging is appropriate
5. **Apply the Merck framework**: Use it as a template for real-world hedging decisions

## References

- Adler, Michael, and Bernard Dumas. "Exposure to Currency Risk: Definition and Measurement." Financial Management, Spring 1984.
- Jorion, Philippe. "The Exchange-Rate Exposure of U.S. Multinationals." Journal of Business 63 (1990).
- Lewent, J., and J. Kearney. "Identifying, Measuring, and Hedging Currency Risk at Merck." Journal of Applied Corporate Finance, Winter 1990.
- Yang, Jiawen. "Exchange Rate Pass-Through in U.S. Manufacturing Industries." Review of Economics and Statistics 79 (1997).

## Connections to Other Chapters

### Backward Links (Part 2 Foundation)
- **Chapter 6 (Parity Conditions)**: Purchasing Power Parity (PPP) explains long-run exchange rate movements and affects operating exposure through competitive effects. Pass-through coefficients relate to PPP deviations.

### Backward Links (Part 3)
- **Chapter 8 (Transaction Exposure)**: While transaction exposure focuses on contract-level cash flows, economic exposure encompasses broader enterprise-value effects. Transaction exposure is a subset of economic exposure.

### Forward Links (Part 3)
- **Chapter 10 (Translation Exposure)**: Economic exposure affects real cash flows and firm value; translation exposure affects reported financials only. The two require coordinated management.

### Key Conceptual Bridges
| This Chapter | Links To | Concept |
|--------------|----------|---------|
| Operating exposure | Ch8 Transaction | Economic is enterprise-level; transaction is contract-level |
| PPP and pass-through | Ch6 PPP | Long-run FX determined by inflation differentials |
| Operational hedging | Ch8 Forwards | Operational hedges reduce need for financial hedges |
| Regression measurement | Ch10 Translation | Both use systematic frameworks to quantify exposure |

### The Three-Exposure Framework
| Exposure Type | Chapter | Focus | Time Horizon |
|---------------|---------|-------|--------------|
| Transaction | Ch8 | Contractual cash flows | Short-term |
| Economic/Operating | Ch9 | Firm value & competitive position | Long-term |
| Translation | Ch10 | Accounting/consolidation | Periodic |

---

*Note: This chapter is part of Part 3: Foreign Exchange Exposure Management (Chapters 8-10).*
