%% FNCE 210 — Part 2 Concept Map (Ch.5–7)
flowchart LR
  %% Nodes
  subgraph CH5["Ch. 5 — FX Market (Spot & Forward)"]
    CH5a["Dealers, ECNs, NDFs, swaps"]
    CH5b["Quotes: direct/indirect, bid–ask"]
    CH5c["Cross-rates, triangular arbitrage"]
    CH5d["Forward rates, premiums/discounts"]
  end

  subgraph CH6["Ch. 6 — Parity & FX Forecasting"]
    CH6a["Covered IRP:  F/S ≈ (1+i_d)/(1+i_f)"]
    CH6b["UIP: E[ΔS/S] ≈ i_d - i_f (often fails short-run)"]
    CH6c["PPP: E[Δs] ≈ π_d - π_f;  Real rate q = S P_f / P_d"]
    CH6d["Fisher & IFE: i ≈ r + π^e"]
    CH6e["Forecasting: efficient vs. fundamentals vs. technicals"]
  end

  subgraph CH7["Ch. 7 — Futures & Options on FX"]
    CH7a["Futures vs Forwards: standardization, clearing, MTM"]
    CH7b["Exchanges, specs, OI vs. volume"]
    CH7c["Options: calls/puts; parity bounds"]
    CH7d["Valuation: Binomial, BSM; inputs S, K, T, r_d/r_f, σ"]
    CH7e["Use-cases: hedge (downside cap), speculate"]
  end

  subgraph PART3["Part 3 — Exposure Management (Ch.8–10)"]
    P3a["Transaction, Economic, Translation exposures"]
    P3b["Hedging with forwards/futures/options"]
  end

  %% Knowledge-flow edges
  CH5d -->|IRP links F,S,i| CH6a
  CH5b -->|S & quoting conventions| CH6e
  CH5c -->|No-arb intuition| CH6a
  CH6a -->|Pricing backbone| CH7a
  CH6d -->|Cost of carry / discounting| CH7d
  CH7d -.->|Inputs: S, σ, r| CH6e
  CH5a -->|Instruments & venues| CH7a
  CH5d -->|Forwards as underlyings| CH7c
  CH7a -->|Hedging mechanics| PART3
  CH7c -->|Options for asymmetric risk| PART3
  CH5a -->|Swaps/NDFs as hedges| PART3

  %% Legend
  classDef tag fill:#eef5ff,stroke:#4b5563,stroke-width:1px;
  class CH5a,CH5b,CH5c,CH5d,CH6a,CH6b,CH6c,CH6d,CH6e,CH7a,CH7b,CH7c,CH7d,CH7e,P3a,P3b tag;