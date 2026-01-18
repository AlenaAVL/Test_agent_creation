## Concept Map (Mermaid)

```mermaid
graph TD
  A[Part 4: World Financial Markets & Institutions]:::hub

  A --> B[Ch.11 International Banking & Money Market]
  A --> C[Ch.12 International Bond Market]
  A --> D[Ch.13 International Equity Markets]
  A --> E[Ch.14 Interest Rate & Currency Swaps]
  A --> F[Ch.15 International Portfolio Investment]

  %% Ch.11 links
  B --> B1[Eurocurrency & Eurocredit]
  B --> B2[Money market instruments (FRAs, Euronotes, ECP, Eurodollar futures)]
  B --> B3[Bank structures (branches, subs, IBF, Edge, offshore)]
  B --> B4[Basel capital adequacy]
  B --> B5[Debt crises (1980s), GFC]

  %% Ch.12 links
  C --> C1[Foreign bonds vs Eurobonds]
  C --> C2[Instruments: straight, FRN, EMTN, convertibles, warrants, dual-currency]
  C --> C3[Market microstructure: underwriting syndicates, OTC secondary, clearing]
  C --> C4[Ratings & indexes (JPM, FT, WSJ)]

  %% Ch.13 links
  D --> D1[Market size, liquidity, concentration]
  D --> D2[Structures: dealer vs agency, continuous vs call]
  D --> D3[Cross-listing, ADRs, Yankee offerings, GRS]
  D --> D4[Benchmarks (MSCI, national indexes)]
  D --> D5[Return drivers: macro, FX, industry]

  %% Ch.14 links
  E --> E1[Swap bank (broker/dealer)]
  E --> E2[Interest rate swap (fixed↔floating)]
  E --> E3[Currency swap (XCCY) fixed↔fixed / variants]
  E --> E4[Pricing on PV legs; notional principal]
  E --> E5[Quality Spread Differential, risks]

  %% Ch.15 links
  F --> F1[International correlations & diversification]
  F --> F2[Optimal portfolio selection]
  F --> F3[FX effects & hedging overlays]
  F --> F4[Access vehicles: mutuals, country funds, ETFs, ADRs, hedge/industry/style/factor funds]
  F --> F5[Home bias: frictions & behavior]

  %% Cross‑chapter knowledge trace
  B1 --- C2:::linknote
  B2 --- E2:::linknote
  C1 --- E3:::linknote
  C2 --- E4:::linknote
  D3 --- F4:::linknote
  D4 --- F2:::linknote
  E5 --- F3:::linknote
  B4 --- C4:::linknote
  B5 --- D1:::linknote

classDef hub fill:#111,color:#fff,stroke:#666,stroke-width:2px;
classDef linknote fill:#eef,stroke:#99f;
```
