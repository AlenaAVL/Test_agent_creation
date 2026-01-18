# Chapter 7 — Futures & Options on Foreign Exchange (Distilled)

**Goal:** Master how exchange‑traded currency derivatives are organized, priced, and used relative to forwards.

## 1) Futures vs. Forwards — What Changes?
- **Standardization & exchange trading (CME/ICE)** vs. OTC customization.
- **Clearinghouse novation** removes bilateral credit risk; **initial/maintenance performance bonds** (margin).
- **Daily marking‑to‑market (MTM)** → realized P&L path; futures price converges to spot at expiry.
- **Delivery is rare**; most positions are offset via reversing trades. Contract months and specs are standardized.

**Same economic price:** absent frictions, **futures price ≈ forward price** for the same maturity (IRP logic).

## 2) Key Market Details
- Contract size, tick value, trading hours, expiry cycle (Mar/Jun/Sep/Dec + serials).
- **Open interest vs. volume:** OI is outstanding positions; volume is turnover.
- **Hedgers vs. speculators:** risk transfer; a zero‑sum game on P&L (before costs).

## 3) Options on FX
- **Calls** (right to buy base currency), **Puts** (right to sell).  
- **American vs. European exercise**; early exercise only relevant for certain cases (deep‑in‑the‑money with carry).  
- **No‑arbitrage bounds & parity:**
  \[
  C - P = S - K e^{-rT} \quad \text{(European, non‑dividend analog)}
  \]
  Intrinsic value ≤ option price ≤ underlying (upper bound), etc.

## 4) Valuation
- **Binomial model** (replication/hedging argument) → handles early exercise logic.  
- **Black–Scholes–Merton (BSM)** (for European options under lognormal \(S\), constant \(r, \sigma\)).  
- **Determinants:** spot \(S\), strike \(K\), time \(T\), domestic/foreign rates (cost of carry), volatility \(σ\).

## 5) Using the Tools
- **Hedging:** choose futures vs. forwards (liquidity, basis/MTM tolerance); use options when you need **downside protection with upside participation**.  
- **Speculation:** directional (long call/put, long/short futures), spread strategies; convexity matters.  
- **Futures options:** option on the futures price; margining is via the futures account.

## 6) Worked Micro‑Examples
- **Mark‑to‑market:** Long 1 CHF futures (125,000 CHF). Settlement moves from 1.0173 to 1.0179 $/CHF ⇒ P&L = \(+0.0006×125{,}000=\$75\).  
- **Protective put:** USD-based importer owes € in 3 months; buy a € put (USD call) to cap worst‑case $ cost while keeping benefit if € falls.

## 7) Pitfalls & Practicalities
- **Contract-month mismatch** vs. exposure date ⇒ **basis risk**; use calendar rolls.  
- **Liquidity by tenor/strike**; beware execution costs and slippage.  
- **Volatility smiles/skews**; BSM is an approximation (use implied vol surfaces).

## 8) Concept Links (Knowledge Trace)
- Pricing anchored by **IRP** and **carry** from **Ch. 6**.  
- Underlyings and settlement conventions from **Ch. 5**.  
- Instruments applied directly in **Ch. 8–10** risk management.

## 9) Quick Glossary
Performance bond (margin), maintenance margin, MTM, clearinghouse, open interest, futures option, intrinsic value, time value, put–call parity, implied volatility, basis risk.
