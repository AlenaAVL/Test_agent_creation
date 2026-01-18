# Chapter 8 — Management of Transaction Exposure

> International Financial Management — Part 3 distilled notes (curated 2025-10-13).

## Learning objectives
- Define **transaction exposure** and when it arises.
- Choose and compare hedges: **forward**, **money market**, **options**, **natural hedges**.
- Apply **exposure netting**, **invoicing currency**, **leads & lags**, **swaps**.
- Decide **whether to hedge** and how to evaluate hedge performance.

## Core concepts
**Transaction exposure** is the risk that the *home-currency* value of **contracted** foreign-currency cash flows (A/R, A/P, coupons, dividends) changes between contract inception and settlement.

### Hedge design space
- **Forward hedge**: lock a rate for future delivery/receipt. *Zero upfront; locks both upside and downside.*
- **Money market hedge**: synthetically fix the settlement value using borrowing/lending and spot conversion. *Replicates a forward via covered interest parity.*
- **Options hedge**: buy a **put** on foreign-currency receivables or a **call** on payables. *Protects downside, preserves upside; premium cost.*
- **Natural/operational**: match currency of costs and revenues; shift **invoice currency**; use **leads/lags** to time settlements; execute **exposure netting** across subsidiaries; **currency swaps** for recurring flows.

## Decision framework (receivable example)
1. **Characterize exposure**: currency, sign (inflow/outflow), timing, certainty.
2. **Market inputs**: \(S_0\), \(F_{T}\), domestic/foreign rates (\(r_d,r_f\)), option vol and strikes.
3. **Compare strategies** (evaluate home-currency proceeds):
   - Forward: \(\text{Proceeds}=Q\cdot F_T\).
   - Money market: borrow foreign \( \frac{Q}{1+r_f T} \), convert at \(S_0\), invest domestically: proceeds \(= \frac{Q}{1+r_f T} S_0 (1+r_d T)\).
   - Option: expected proceeds using payoff distribution; breakeven = strike ± premium.
4. **Choose** based on risk tolerance, view (bullish/bearish on FX), liquidity, accounting, and costs.
5. **Net at portfolio level** across currencies/affiliates before transacting.

## Pros & cons (at a glance)
- **Forward**: + simple, no premium; − no upside.
- **Money market**: + flexible when forwards illiquid; − balance-sheet usage and ops complexity.
- **Options**: + asymmetric protection; − premium, hedge ratio selection (delta). 
- **Operational (invoice / leads-lags / netting)**: + structural and recurring savings; − negotiation and process changes.
- **Swaps**: + efficient for recurrent series; − credit/ISDA setup.

## Why hedge?
Common rationales: reduce cash-flow volatility, avoid distress costs, align with budgeting/quoting, ensure covenant compliance, and support pricing strategy. Firms also **hedge selectively** when costs < expected downside or when internal incentives value earnings stability.

## Worked mini‑template
Given: 3‑month €1,000,000 receivable; \(S_0=1.10\) USD/EUR; \(F_{0,0.25}=1.098\); \(r_{USD}=5.0\%\ p.a.\), \(r_{EUR}=3.0\%\); 25‑delta put 1.095 costs 1.2% notional.
- Forward proceeds: \(1{,}000{,}000\times1.098=\$1{,}098{,}000\).
- Money‑market proceeds: \(\frac{1{,}000{,}000}{1+0.03\times0.25}\times1.10\times(1+0.05\times0.25)=\$1{,}097{,}743\) (≈ forward).
- Option floor at 1.095 less premium: floor \(=1{,}095{,}000-12{,}000=\$1{,}083{,}000\); upside if EUR strengthens.

## Knowledge trace – how Ch.8 connects
- Uses **FX market mechanics & parity** (Ch.5‑7) to price hedges and explain parity‑based equivalence (forward ≈ money‑market).
- Provides short‑run, **contract‑level** control that feeds into **operational policies** in Ch.9 and contrasts with **accounting exposure** in Ch.10.
