# Part 3: Foreign Exchange Exposure Management

## Overview

Part 3 covers the three types of foreign exchange exposure and their management. It progresses from **contract-level** transaction exposure, through **enterprise-level** economic exposure, to **accounting-level** translation exposure.

## Learning Pathway

```
Ch8 (CONTRACT-LEVEL)  →  Ch9 (ENTERPRISE-LEVEL)  →  Ch10 (ACCOUNTING-LEVEL)
         │                        │                         │
         ▼                        ▼                         ▼
   Transaction              Economic/Operating          Translation
    Exposure                   Exposure                  Exposure
```

## The Three-Exposure Framework

| Exposure Type | Chapter | Definition | Cash Flow Impact | Time Horizon |
|---------------|---------|------------|------------------|--------------|
| **Transaction** | Ch8 | Risk from contracted FX cash flows | Direct | Short-term |
| **Economic/Operating** | Ch9 | Sensitivity of firm value to FX changes | Indirect (competitive) | Long-term |
| **Translation** | Ch10 | Effect of FX on consolidated financials | None (paper) | Periodic |

## Chapters

| Chapter | Title | Files | Key Focus |
|---------|-------|-------|-----------|
| [Chapter 8](./chapter_08/README.md) | Management of Transaction Exposure | 11 | Forward hedge, money market hedge, options hedge, operational techniques |
| [Chapter 9](./chapter_09/README.md) | Management of Economic Exposure | 8 | Measuring operating exposure, determinants, operational hedging, financial overlays |
| [Chapter 10](./chapter_10/README.md) | Management of Translation Exposure | 7 | Translation methods, FASB 52/ASC 830, balance sheet hedge, derivatives hedge |

## Inter-Chapter Concept Map

```mermaid
mindmap
  root((FX Exposure Management — Part 3))
    Transaction Ch8
      Forward Hedge
      Money Market Hedge
      Options Hedge
      Operational
        Invoice Currency
        Leads/Lags
        Netting
        Swaps
    Economic Ch9
      Asset Exposure
      Operating Exposure
        Determinants
          Cost mix
          Pass-through
          Competition
        Management
          Flexible sourcing
          Market diversification
          R&D differentiation
    Translation Ch10
      Methods
        Current Rate
        Temporal
      ASC 830
        Functional currency
        Two-stage process
      Hedging
        Balance sheet
        Derivatives
        COORDINATE with Ch8/Ch9
```

## Key Relationships Between Exposures

### Scope Progression
```
Transaction ⊂ Economic ⊂ Translation (accounting)
(contract)   (enterprise)   (reporting)
```

### Critical Coordination Issues
1. **Cannot eliminate both transaction and translation simultaneously**
2. **Translation hedges may create transaction exposure**
3. **Transaction exposure takes priority** (real cash flows vs. paper gains/losses)
4. **Economic exposure requires operational solutions** (financial hedges are temporary)

## Key Hedging Methods by Exposure Type

### Chapter 8: Transaction Exposure Hedges

| Method | Mechanism | Pros | Cons |
|--------|-----------|------|------|
| **Forward** | Lock in future rate | Simple, no premium | No upside |
| **Money Market** | Borrow/lend to match | Flexible | Balance sheet usage |
| **Options** | Put on receivables, call on payables | Asymmetric protection | Premium cost |
| **Netting** | Offset intra-company flows | Reduces gross exposure | Coordination needed |
| **Leads/Lags** | Accelerate/delay payments | No direct cost | Credit implications |

### Chapter 9: Economic Exposure Management

| Strategy | Approach | Time Horizon |
|----------|----------|--------------|
| **Flexible Sourcing** | Multiple supplier locations | Long-term |
| **Market Diversification** | Revenue across currency zones | Long-term |
| **R&D/Differentiation** | Reduce price sensitivity | Long-term |
| **Financial Overlay** | Forwards, options on forecasts | Medium-term |

### Chapter 10: Translation Exposure Hedges

| Method | Approach | Consideration |
|--------|----------|---------------|
| **Balance Sheet Hedge** | Match exposed assets with liabilities | May create transaction exposure |
| **Derivatives Hedge** | Forwards/options on net asset position | Assess cost vs. benefit |
| **Do Nothing** | Accept CTA volatility | Often appropriate if no covenants |

## Key Formulas Across Part 3

### Chapter 8: Transaction Exposure

| Formula | Description |
|---------|-------------|
| Forward Proceeds = Q × F | Locked-in proceeds from forward hedge |
| MM Proceeds = (Q/(1+r_f)) × S × (1+r_d) | Money market hedge proceeds |
| Option Floor = Q × (Strike - Premium) | Minimum proceeds with put option |

### Chapter 9: Economic Exposure

| Formula | Description |
|---------|-------------|
| V = α + βS + ε | Regression model for exposure measurement |
| β = Cov(V,S)/Var(S) | Exposure coefficient |
| Operating CF = f(S, competition, costs) | Operating exposure framework |

### Chapter 10: Translation Exposure

| Formula | Description |
|---------|-------------|
| Exposed Assets - Exposed Liabilities = Net Exposure | Balance sheet exposure calculation |
| CTA = Net Assets × ΔS | Cumulative Translation Adjustment |

## Connection to Part 2 (Foundation)

| Part 3 Application | Part 2 Foundation |
|-------------------|-------------------|
| Ch8 Forward hedge | Ch5 Forward market mechanics |
| Ch8 Money market hedge | Ch6 IRP (forward ≈ money market) |
| Ch8 Options hedge | Ch7 Currency options pricing |
| Ch9 PPP and pass-through | Ch6 Purchasing Power Parity |
| Ch10 Derivatives hedge | Ch5-7 All derivative instruments |

## Connection to Part 1 (Context)

| Part 3 Focus | Part 1 Context |
|--------------|----------------|
| All exposures | Ch1 introduced FX risk as distinguishing feature of international finance |
| Hedge rationale | Ch1 shareholder wealth maximization requires risk management |
| Reporting effects | Ch4 Corporate governance affects disclosure and hedging policy |

## Case Studies Across Part 3

| Chapter | Case Study | Key Lessons |
|---------|-----------|-------------|
| Ch8 | Boeing/British Airways | Compare forward, money market, options hedges |
| Ch8 | GE Quebec Bidding | Contingent exposure requires options |
| Ch9 | Albion Computers | Operating exposure measurement and scenarios |
| Ch9 | Merck & Co. | Five-step hedging procedure for economic exposure |
| Ch10 | Centralia Corporation | Two-stage translation under FASB 52 |
| Ch10 | Sundance Sporting Goods | Balance sheet hedge mechanics |

## Practice Problem Types by Chapter

| Chapter | Problem Types |
|---------|--------------|
| Ch8 | Calculate hedge proceeds (forward, MM, options), compare strategies, contingent exposure |
| Ch9 | Measure exposure coefficient, scenario analysis, operational hedging evaluation |
| Ch10 | Apply translation methods, calculate CTA, evaluate balance sheet hedge |

## Key Exhibits Reference

| Exhibit | Chapter | Description |
|---------|---------|-------------|
| 8.1-8.3 | Ch8 | Boeing example calculations |
| 8.8-8.9 | Ch8 | Contingent exposure (GE Quebec) |
| 8.12 | Ch8 | Derivative usage by MNCs |
| 9.1 | Ch9 | Industry forex betas |
| 9.6-9.10 | Ch9 | Albion Computers illustration |
| 9.12 | Ch9 | Merck hedged vs. unhedged cash flows |
| 10.1A-B | Ch10 | Translation method comparison |
| 10.2 | Ch10 | Functional currency indicators |
| 10.4-10.7 | Ch10 | Centralia Corporation case |

## File Count Summary

| Chapter | Content Files | Total Size |
|---------|--------------|------------|
| Chapter 8 | 11 files | ~117 KB |
| Chapter 9 | 8 files | ~115 KB |
| Chapter 10 | 7 files | ~105 KB |
| **Part 3 Total** | **26 files** | **~337 KB** |

## Key Takeaways

1. **Transaction exposure is most immediate** and well-defined—hedge with financial instruments
2. **Economic exposure is most strategic**—requires operational solutions
3. **Translation exposure is accounting-only**—hedge only with clear policy rationale
4. **Coordination is critical**—avoid creating one exposure while hedging another
5. **Part 2 tools (Ch5-7) enable Part 3 hedging strategies**

---

*Last Updated: Part 3 Complete with Cross-References*
