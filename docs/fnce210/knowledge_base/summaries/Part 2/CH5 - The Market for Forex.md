# Chapter 5 — The Market for Foreign Exchange (Distilled)

**Goal:** Understand how the global FX market is organized and how spot/forward prices are quoted, traded, and arbitraged. This is the plumbing that every subsequent chapter relies on.

## 1) Market Structure & Participants
- **Two-tier market:** interdealer (wholesale) and dealer–customer (retail/wholesale).
- **Participants:** global banks & dealers, non-bank financials (funds, corporates), central banks, ECNs, brokers.
- **Venues & microstructure:** electronic limit-order books, request-for-quote (RFQ), voice; inventory risk and order flow drive short-horizon quotes.
- **Correspondent banking** links regional banks to money-center banks for settlement access.
- **Instruments in Ch. 5 scope:** spot, forward, swaps (spot+forward), non‑deliverable forwards (NDFs).

## 2) FX Quotation Basics
- **Terms:** American ($/f) vs European (f/$) terms; *direct* vs *indirect* quote depends on home currency.
- **Bid–ask:** dealers quote two-way prices; spread compensates for inventory risk, processing, and adverse selection.
- **Pips & ticks:** the minimum price increment (varies by pair).

### Cross Rates & Triangular Arbitrage
Given quotes for A/USD and B/USD, derive A/B; consistent books imply **no‑arbitrage**. If observed cross deviates, do *triangular arbitrage* by cycling through the three currencies (paying spreads & fees).

## 3) The Spot Market
- **T+2** conventional settlement (some pairs T+1); holidays matter.
- **Marketable orders vs. limit orders:** execution certainty vs. price certainty.
- **Microstructure insight:** order flow conveys information; short-run exchange-rate changes often track signed order flow.

## 4) The Forward Market
- **Definition:** Contract today to exchange currencies on a future date at the **forward rate** \(F_{t,T}\).
- **Long vs. short** forward positions map to buying vs. selling the base currency at \(T\).  
- **Premium/discount:** annualized \((F_{t,T}-S_t)/S_t\) (scaled to per‑year).  
- **Swap:** spot leg + forward leg; used to roll or fund positions.  
- **NDFs:** cash‑settled forwards used for inconvertible/controlled currencies; settle to the fixing spot vs. forward price.

## 5) No‑Arbitrage Links You Must Know (preview to Ch. 6)
- **Covered Interest Parity (IRP):**
  \[ \frac{F_{t,T}}{S_t} \approx \frac{1+i_d\,\Delta t}{1+i_f\,\Delta t} \]
  Forward points are (mainly) the interest-rate differential for the maturity.
- **Cross‑rate consistency** ensures triangle no‑arbitrage across quote conventions.

## 6) Worked Micro‑Examples
- **Cross‑rate:** If \(S(\$ / €)=1.2000\) and \(S(\$ / ¥)=0.0090\), then quoted \(€/¥ = 0.0090/1.2000 = 0.0075\).  
- **Forward premium:** \(S=1.2000, F_{3m}=1.2120\Rightarrow\) premium \(= (0.0120/1.2000)\times 4 = 4.0\%\) p.a.

## 7) Managerial Use-Cases
- Pricing and budgeting (choose **invoice currency**, embed forward points).  
- Funding and liquidity via FX swaps.  
- Policy for **quote sourcing** (bank panel vs. ECN), and **execution** (time‑weighted vs. order‑slicing vs. RFQ).

## 8) Pitfalls & Reality Checks
- Day‑count & holiday calendars; broken‑date forwards.  
- **Bid–ask and fixing risk** in NDFs and swaps.  
- **Market impact** and last‑look/requote practices on RFQ platforms.

## 9) Concept Links (Knowledge Trace)
- Feeds **Ch. 6** (parity conditions) with \(S, F, i\).  
- Supplies **Ch. 7** underlyings/settlements for futures/options.  
- Enables **Part 3** (Ch. 8–10) hedging tactics (forwards, swaps, NDFs).

## 10) Quick Glossary
Spot, forward, swap, NDF, bid–ask, pips, American/European terms, cross rate, triangular arbitrage, long/short forward, forward premium/discount, ECN, order flow, fixing.
