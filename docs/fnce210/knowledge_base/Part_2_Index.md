# Part 2: Foreign Exchange Market and Derivatives

## Overview

Part 2 covers the mechanics and pricing of foreign exchange markets and derivatives. It progresses from **market structure** (how FX is traded), through **pricing theory** (parity relationships), to **derivative instruments** (futures and options).

## Learning Pathway

```
Ch5 (MECHANICS)  →  Ch6 (PRICING THEORY)  →  Ch7 (DERIVATIVES)
       │                    │                      │
       ▼                    ▼                      ▼
   FX Market           Parity              Futures &
   Structure        Relationships           Options
```

## Chapters

| Chapter | Title | Files | Key Focus |
|---------|-------|-------|-----------|
| [Chapter 5](./chapter_05/README.md) | The Market for Foreign Exchange | 8 | Market structure, spot/forward quotes, cross-rates, triangular arbitrage, bid-ask spreads |
| [Chapter 6](./chapter_06/README.md) | International Parity Relationships | 11 | IRP, PPP, Fisher Effects, FX forecasting, real exchange rates |
| [Chapter 7](./chapter_07/README.md) | Futures and Options on Foreign Exchange | 10 | Futures mechanics, MTM, options pricing, binomial model, Black-Scholes |

## Inter-Chapter Concept Map

```mermaid
flowchart LR
  subgraph CH5["Ch5 - FX Market"]
    CH5a["Spot quotes S(j/k)"]
    CH5b["Forward rates F"]
    CH5c["Cross-rates & arbitrage"]
    CH5d["Swaps & NDFs"]
  end

  subgraph CH6["Ch6 - Parity Conditions"]
    CH6a["IRP: F/S = (1+i_d)/(1+i_f)"]
    CH6b["PPP: S = P_d/P_f"]
    CH6c["Fisher Effect"]
    CH6d["FX Forecasting"]
  end

  subgraph CH7["Ch7 - Derivatives"]
    CH7a["Futures pricing"]
    CH7b["Options: C, P"]
    CH7c["BSM formula"]
  end

  CH5b -->|"Forward premium explained by"| CH6a
  CH5c -->|"No-arb extends to"| CH6a
  CH6a -->|"Pricing foundation"| CH7a
  CH6c -->|"Cost of carry"| CH7c
  CH5d -->|"Alternative to"| CH7a
```

## Key Formulas Across Part 2

### Chapter 5: FX Market Mechanics

| Formula | Description |
|---------|-------------|
| `S(j/k) = S($/k) / S($/j)` | Cross-rate calculation |
| `f = [(F-S)/S] × (360/days)` | Forward premium/discount |
| `S^b(j/k) = S^b($/k) × S^b(j/$)` | Cross-rate bid |

### Chapter 6: Parity Relationships

| Formula | Description |
|---------|-------------|
| `F/S = (1 + i_$)/(1 + i_*)` | Interest Rate Parity (IRP) |
| `S = P_$/P_*` | Absolute PPP |
| `e ≈ π_$ - π_*` | Relative PPP |
| `i ≈ ρ + E(π)` | Fisher Effect |
| `E(e) ≈ i_$ - i_*` | International Fisher Effect |

### Chapter 7: Derivatives Pricing

| Formula | Description |
|---------|-------------|
| `F_T = S_0[(1+i_$)^T / (1+i_f)^T]` | Futures pricing (from IRP) |
| `C - P = S - K×e^(-rT)` | Put-call parity |
| `C_e = [F_T×N(d1) - E×N(d2)]×e^(-i_$T)` | Black-Scholes call formula |

## Key Thematic Threads

### Thread 1: No-Arbitrage Pricing
- **Ch5**: Triangular arbitrage ensures cross-rate consistency
- **Ch6**: Covered Interest Parity ensures F/S reflects interest differential
- **Ch7**: Futures/forwards must price consistently; options have boundary conditions

### Thread 2: Interest Rate Differentials
- **Ch5**: Forward premium/discount observed in market
- **Ch6**: IRP explains why forward differs from spot
- **Ch7**: Cost-of-carry in derivative pricing uses same rates

### Thread 3: From OTC to Exchange-Traded
- **Ch5**: OTC forwards, swaps, NDFs with bilateral credit risk
- **Ch7**: Exchange-traded futures with clearinghouse, margin, MTM

### Thread 4: Building Toward Hedging (Part 3)
- **Ch5**: Forward contracts as primary hedging tool
- **Ch6**: Parity conditions determine hedge pricing fairness
- **Ch7**: Options provide asymmetric hedging (downside protection, upside participation)

## Connection to Part 1

| Part 2 Topic | Part 1 Foundation |
|--------------|-------------------|
| Ch5 FX market | Ch1 introduces FX risk; Ch2 explains exchange rate regimes |
| Ch6 Capital flows | Ch3 BoP records capital flows responding to interest differentials |
| Ch7 Risk management tools | Ch1 introduced need for FX risk management |

## Connection to Part 3 (Forward)

Part 2 provides the **instruments and pricing** that Part 3 applies to **exposure management**:

| Part 2 | Part 3 Application |
|--------|-------------------|
| Forwards (Ch5) | Primary hedging tool for transaction exposure (Ch8) |
| Swaps/NDFs (Ch5) | Rolling hedges, emerging market hedging |
| IRP (Ch6) | Determines cost of forward hedging |
| PPP (Ch6) | Long-run forecasts for economic exposure (Ch9) |
| Options (Ch7) | Asymmetric hedging when direction uncertain |
| Futures (Ch7) | Standardized hedging alternative |

## Practice Problem Types by Chapter

| Chapter | Problem Types |
|---------|--------------|
| Ch5 | Cross-rate calculations, triangular arbitrage profits, forward premium |
| Ch6 | IRP verification, covered interest arbitrage, PPP calculations, real exchange rate |
| Ch7 | MTM calculations, option payoffs, BSM pricing, hedge strategy selection |

## Key Exhibits Reference

| Exhibit | Chapter | Description |
|---------|---------|-------------|
| 5.3 | Ch5 | Cross-rate matrix |
| 6.2 | Ch6 | IRP graphical representation |
| 6.5 | Ch6 | Big Mac Index |
| 6.9 | Ch6 | Parity relationships diagram |
| 7.2 | Ch7 | CME futures contract specifications |
| 7.7-7.8 | Ch7 | Option payoff diagrams |
| 7.11 | Ch7 | Binomial model schematic |

## File Count Summary

| Chapter | Content Files | Total Size |
|---------|--------------|------------|
| Chapter 5 | 8 files | ~117 KB |
| Chapter 6 | 11 files | ~128 KB |
| Chapter 7 | 10 files | ~107 KB |
| **Part 2 Total** | **29 files** | **~352 KB** |

---

*Last Updated: Part 2 Complete with Cross-References*
