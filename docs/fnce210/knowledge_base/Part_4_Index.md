# Part 4: World Financial Markets and Institutions

## Overview

Part 4 covers the structure and operation of international financial markets and institutions. It progresses from **banking and money markets** (where short-term funds are intermediated), through **securities markets** (bonds and equities), to **derivative instruments** (swaps) and **portfolio applications** (international diversification).

## Learning Pathway

```
Ch11 (BANKING)  →  Ch12 (BONDS)  →  Ch13 (EQUITIES)  →  Ch14 (SWAPS)  →  Ch15 (PORTFOLIO)
       │                │                 │                  │                 │
       ▼                ▼                 ▼                  ▼                 ▼
  International    International    International      Interest Rate &   International
    Banking        Bond Market     Equity Markets     Currency Swaps    Portfolio Inv.
```

## The Financial Markets Framework

| Market Type | Chapter | Instruments | Participants | Time Horizon |
|-------------|---------|-------------|--------------|--------------|
| **Money Markets** | Ch11 | Eurodollars, NCDs, FRAs, Euronotes | Banks, MNCs, Sovereigns | Short-term |
| **Bond Markets** | Ch12 | Eurobonds, Foreign bonds, FRNs | Corporates, Sovereigns, Investors | Medium/Long-term |
| **Equity Markets** | Ch13 | Cross-listings, ADRs, ETFs | Corporates, Investors | Long-term |
| **Derivatives** | Ch14 | Interest rate swaps, Currency swaps | Banks, MNCs, Investors | Variable |
| **Portfolio** | Ch15 | Diversified holdings | Institutional/Individual Investors | Long-term |

## Chapters

| Chapter | Title | Files | Key Focus |
|---------|-------|-------|-----------|
| [Chapter 11](./chapter_11/README.md) | International Banking and Money Market | 11 | Eurobanking, LIBOR/SOFR, FRAs, Basel accords, debt crises |
| [Chapter 12](./chapter_12/README.md) | International Bond Market | 11 | Eurobonds, foreign bonds, credit ratings, clearing systems |
| [Chapter 13](./chapter_13/README.md) | International Equity Markets | 7 | Cross-listing, ADRs, market structure, benchmarks |
| [Chapter 14](./chapter_14/README.md) | Interest Rate and Currency Swaps | 9 | Swap mechanics, QSD, currency swaps, pricing |
| [Chapter 15](./chapter_15/README.md) | International Portfolio Investment | 8 | Diversification, correlation, ICAPM, home bias |

## Inter-Chapter Concept Map

```mermaid
mindmap
  root((World Financial Markets — Part 4))
    Banking Ch11
      Eurocurrency Market
        LIBOR/SOFR/EURIBOR
        Eurobanks
      Money Market Instruments
        FRAs
        Eurodollar Futures
      Basel Capital Standards
      Financial Crises
    Bonds Ch12
      Market Segments
        Eurobonds
        Foreign Bonds
      Instruments
        Straight Fixed-Rate
        FRNs
        Dual-Currency
      Credit Ratings
      Clearing Systems
    Equities Ch13
      Market Structure
        Dealer vs Agency
        Automated Trading
      Cross-Listing
        Bonding Theory
        ADRs/GDRs
      Benchmarks
        MSCI Indexes
    Swaps Ch14
      Interest Rate Swaps
        Plain Vanilla
        QSD Motivation
      Currency Swaps
        Principal Exchange
        Cash Flow Matching
      Variations
        Basis Swaps
        Swaptions
    Portfolio Ch15
      Diversification Benefits
        Correlation Structure
        Risk Reduction
      Exchange Rate Effects
        Return Decomposition
        Hedging Decision
      Access Vehicles
        Mutual Funds
        ADRs/ETFs
      Home Bias Puzzle
```

## Key Relationships Between Chapters

### Thread 1: Interest Rate Benchmarks
```
Ch11 LIBOR/SOFR/EURIBOR  →  Ch12 FRN Pricing  →  Ch14 Swap Floating Legs
     (Reference rates)        (Coupon resets)      (Payment calculations)
```

### Thread 2: Cross-Border Access
```
Ch12 Eurobonds/Foreign Bonds  →  Ch13 Cross-Listing/ADRs  →  Ch15 Diversification Vehicles
    (Debt access)                   (Equity access)             (Portfolio construction)
```

### Thread 3: Risk Management
```
Ch11 FRAs & Futures  →  Ch14 Interest Rate Swaps  →  Ch15 Currency Hedging Decision
   (Short-term hedge)      (Long-term hedge)           (Portfolio FX management)
```

### Thread 4: Market Infrastructure
```
Ch11 Eurobanks/IBFs  →  Ch12 Euroclear/Clearstream  →  Ch13 Exchange Consolidation
   (Banking network)       (Bond settlement)              (Equity trading)
```

## Key Formulas Across Part 4

### Chapter 11: International Banking

| Formula | Description |
|---------|-------------|
| FRA Settlement = [N × (SR - AR) × days/360] / [1 + (SR × days/360)] | Forward Rate Agreement payoff |
| Interest = P × (LIBOR + Margin) × days/360 | Eurocredit interest calculation |
| RWA = Σ(Asset × Risk Weight) | Basel risk-weighted assets |

### Chapter 12: International Bond Market

| Formula | Description |
|---------|-------------|
| FRN Coupon = Reference Rate + Spread | Floating-rate note pricing |
| Clean Price + Accrued Interest = Dirty Price | Bond settlement calculation |

### Chapter 13: International Equity Markets

| Formula | Description |
|---------|-------------|
| ADR Price ≈ (Foreign Price × Spot Rate) / Ratio | ADR pricing relationship |
| Turnover Ratio = Trading Volume / Market Cap | Market liquidity measure |

### Chapter 14: Interest Rate and Currency Swaps

| Formula | Description |
|---------|-------------|
| QSD = (Fixed Spread) - (Floating Spread) | Quality Spread Differential |
| Swap Value = PV(Receive) - PV(Pay) | Mark-to-market valuation |
| Currency Swap Settlement = Net of two currency payments | Periodic exchange |

### Chapter 15: International Portfolio Investment

| Formula | Description |
|---------|-------------|
| R($) = R(local) + e + R(local) × e | Dollar return from foreign investment |
| Sharpe Ratio = (R_p - R_f) / σ_p | Risk-adjusted performance |
| Var(R$) = Var(R) + Var(e) + 2Cov(R,e) | Return variance decomposition |
| OIP: max Sharpe Ratio subject to constraints | Optimal international portfolio |

## Connection to Part 2 (Foundation)

| Part 4 Application | Part 2 Foundation |
|-------------------|-------------------|
| Ch11 FRA/Futures hedging | Ch7 Futures and options mechanics |
| Ch12 Eurobond FX exposure | Ch5 Forward market for hedging |
| Ch14 Currency swap pricing | Ch6 IRP determines swap exchange rate |
| Ch14 Swap variations | Ch7 Options enable swaptions |
| Ch15 Hedging decision | Ch5-7 All hedging instruments |

## Connection to Part 3 (Exposure)

| Part 4 Focus | Part 3 Application |
|--------------|-------------------|
| Ch11 Eurobank FX services | Ch8 Transaction exposure hedging |
| Ch12 Dual-currency bonds | Ch8-10 Multiple exposure types |
| Ch14 Currency swaps | Ch8 Long-term transaction hedge; Ch10 Translation hedge |
| Ch15 Portfolio FX exposure | Ch8 Need to hedge international holdings |

## Case Studies Across Part 4

| Chapter | Case Study | Key Lessons |
|---------|-----------|-------------|
| Ch11 | International Debt Crisis | Petrodollar recycling, sovereign default, Brady bonds |
| Ch11 | Global Financial Crisis | Subprime crisis propagation, systemic risk |
| Ch12 | Eurobond Issue Process | Underwriting syndicate structure, Grey market |
| Ch13 | Daimler-Chrysler Cross-Listing | SEC requirements, bonding benefits |
| Ch14 | Bank A / Company B Swap | QSD arbitrage, all-in cost calculation |
| Ch14 | US MNC / German MNC Currency Swap | Principal exchange, debt service matching |
| Ch15 | Nestlé Investment Analysis | Dollar return calculation, hedging decision |

## Practice Problem Types by Chapter

| Chapter | Problem Types |
|---------|--------------|
| Ch11 | FRA settlement calculations, Eurocredit pricing, Basel capital ratios |
| Ch12 | FRN coupon calculations, yield comparisons, credit spread analysis |
| Ch13 | ADR pricing, cross-listing cost-benefit, market cap comparisons |
| Ch14 | QSD calculations, swap cash flows, mark-to-market valuation |
| Ch15 | Portfolio optimization, Sharpe ratios, correlation analysis, dollar returns |

## Key Exhibits Reference

| Exhibit | Chapter | Description |
|---------|---------|-------------|
| 11.1 | Ch11 | World's Largest Banks |
| 11.3 | Ch11 | Eurocurrency Interest Rate Quotations |
| 11.6 | Ch11 | FRA Payoff Profile |
| 12.1 | Ch12 | World Bond Market Statistics |
| 12.4 | Ch12 | Currency Distribution of International Bonds |
| 13.1 | Ch13 | Market Capitalization by Exchange |
| 13.6 | Ch13 | Types of ADRs |
| 14.1 | Ch14 | Notional Principal Outstanding |
| 14.4 | Ch14 | Interest Rate Swap Cash Flows |
| 14.5-14.6 | Ch14 | Currency Swap Cash Flows |
| 15.4 | Ch15 | Optimal International Portfolio |
| 15.9 | Ch15 | Dollar Return vs. Local Return |

## File Count Summary

| Chapter | Content Files | Key Topics |
|---------|--------------|------------|
| Chapter 11 | 11 files | Banking, money market, crises |
| Chapter 12 | 11 files | Bond instruments, structure |
| Chapter 13 | 7 files | Equity markets, ADRs |
| Chapter 14 | 9 files | Swap types, pricing |
| Chapter 15 | 8 files | Diversification, ICAPM |
| **Part 4 Total** | **46 files** | |

## Key Takeaways

1. **International banking provides the infrastructure** for all cross-border financial activity (Ch11)
2. **Eurobond and foreign bond markets** offer MNCs alternative debt funding sources with different regulatory requirements (Ch12)
3. **Cross-listing and ADRs** expand investor access and provide corporate benefits through bonding (Ch13)
4. **Swaps transform obligations** using comparative advantage and enable sophisticated risk management (Ch14)
5. **International diversification reduces risk** but home bias persists due to information asymmetry and familiarity (Ch15)
6. **Part 2 instruments (Ch5-7) underpin Part 4 applications** - forwards, futures, options used throughout
7. **Part 3 exposure concepts (Ch8-10) motivate Part 4 hedging strategies**

---

*Last Updated: Part 4 Complete with Cross-References*
