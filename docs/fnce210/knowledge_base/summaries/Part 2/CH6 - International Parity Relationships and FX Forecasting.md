# Chapter 6 — International Parity Relationships & FX Forecasting (Distilled)

**Goal:** Build the economic logic tying spot/forward rates to interest and inflation; then understand what, if anything, helps forecast exchange rates.

## 1) Parity Conditions: The Core “No‑Free‑Lunch” Links
### Covered Interest Parity (IRP)
With hedged FX risk,
\[
\frac{F_{t,T}}{S_t} = \frac{(1+i_d\,\Delta t)}{(1+i_f\,\Delta t)} \quad \Rightarrow \quad F_{t,T} \approx S_t\left(1 + (i_d-i_f)\Delta t\right).
\]
**Implication:** Forward points are mainly carry from interest differentials.

### Uncovered Interest Parity (UIP)
Without a hedge,
\[
\mathbb{E}_t\left[\frac{S_{t+T}-S_t}{S_t}\right] \approx i_d - i_f.
\]
**Empirics:** UIP frequently **fails** at short horizons (carry trade premia).

### Purchasing Power Parity (PPP)
- **Absolute:** \(S = P_d/P_f\) for a common basket.
- **Relative:** Expected currency change ≈ inflation differential,
\[
\mathbb{E}_t[\Delta s] \approx \pi_d - \pi_f.
\]
**Real exchange rate:** \(q=\frac{S P_f}{P_d}\); deviations from PPP show up as \(q\neq 1\).

### Fisher / International Fisher Effects (IFE)
Nominal rate \(i \approx r + \pi^e\); cross‑country differences in \(i\) reflect expected inflation if real rates align.

## 2) Why Deviations Occur
- **Risk premia & limits to arbitrage** (funding/liquidity constraints, capital controls).  
- **Transaction costs, taxes, balance-sheet frictions.**  
- **Price stickiness, non‑tradables, and distribution costs** (PPP).  
- **Expectations errors** and heterogeneous information.

## 3) Forecasting FX
- **Efficient‑market approach:** “best” forecast is today’s spot; forwards are (at most) biased predictors.
- **Fundamental models:** macro identities (money, output), Taylor rules, terms of trade, productivity, external balances.  
- **Technical approach:** trends, momentum, patterns; often short‑horizon and regime‑dependent.
- **Performance:** mixed; out‑of‑sample gains are fragile and time‑varying. Combine signals, manage risk.

## 4) Worked Micro‑Examples
- **IRP check:** \(S=1.2000, i_d=5\%, i_f=2\%\) for 6m ⇒ \(F \approx 1.2000\times(1+0.03/2)=1.2360\).  
- **PPP drift:** If \(\pi_d=4\%\) and \(\pi_f=1\%\), expected annual depreciation of domestic vs foreign ≈ 3% (relative PPP).

## 5) Managerial Use-Cases
- **Set transfer prices / budgets** using PPP-consistent long‑run drifts.  
- **Choose hedging tenor** mindful of IRP and basis risk.  
- **Risk‑take vs. carry**: decide policy boundaries for unhedged carry exposure.

## 6) Concept Links (Knowledge Trace)
- Uses \(S, F\) and rate data from **Ch. 5**.  
- Provides pricing backbone for futures vs. forwards in **Ch. 7**.  
- Guides hedge design in **Ch. 8–10** (what moves to hedge and why).

## 7) Quick Glossary
IRP, CIA (covered interest arbitrage), UIP, PPP (absolute/relative), Fisher effect, International Fisher Effect, real exchange rate, carry trade, risk premium.
