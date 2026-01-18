# Week 3 Materials: Sources Verification and Academic Citations
## FNCE210 International Financial Management

---

## Verification Methodology

All materials in this Week 3 update package have been verified against:
1. **Primary Academic Source**: Eun & Resnick, *International Financial Management*, 9th Edition
2. **Course Knowledge Base**: `/docs/fnce210/knowledge_base/`
3. **Authoritative Data Sources**: BIS, Federal Reserve, Central Banks, SWIFT
4. **News Sources**: Cross-verified across multiple outlets

---

## Technical Content Verification

### 1. Interest Rate Parity (IRP)

**Claimed Formula:**
```
F/S = (1 + i_domestic)/(1 + i_foreign)
```

**Verification Sources:**
- Eun & Resnick Chapter 6, "Interest Rate Parity"
- Knowledge Base: `chapter_06/01-interest-rate-parity.md`
- **STATUS: VERIFIED**

### 2. Purchasing Power Parity (PPP)

**Claimed Formulas:**
```
Absolute PPP: S = P_domestic/P_foreign
Relative PPP: e ≈ π_domestic - π_foreign
```

**Verification Sources:**
- Eun & Resnick Chapter 6, "Purchasing Power Parity"
- Knowledge Base: `chapter_06/02-purchasing-power-parity.md`
- **STATUS: VERIFIED**

### 3. Fisher Effect

**Claimed Formula:**
```
i = ρ + E(π)
```

**Verification Sources:**
- Eun & Resnick Chapter 6, "Fisher Effects"
- Knowledge Base: `chapter_06/03-fisher-effect.md`
- **STATUS: VERIFIED**

### 4. Black-Scholes Currency Option Pricing

**Claimed Formula:**
```
C = Se^(-r_f*T) × N(d₁) - Ke^(-r_d*T) × N(d₂)
```

**Verification Sources:**
- Eun & Resnick Chapter 7, "Currency Option Pricing"
- Knowledge Base: `chapter_07/07-european-option-pricing.md`
- Garman-Kohlhagen modification of Black-Scholes
- **STATUS: VERIFIED**

---

## Economic Data Verification

### 5. FX Market Turnover Statistics

**Claimed Facts:**
| Fact | Verification Source | Status |
|------|---------------------|--------|
| April 2022 turnover: $7.5 trillion daily | BIS Triennial Survey 2022 | VERIFIED |
| April 2025 turnover: $9.6 trillion daily | BIS Triennial Survey 2025 | VERIFIED |
| 28% increase 2022-2025 | Calculated from above | VERIFIED |
| EUR/USD 23% of turnover | BIS Survey | VERIFIED |
| USD/CNY 7% of turnover | BIS Survey | VERIFIED |

**Primary Source:**
- Bank for International Settlements. Triennial Central Bank Survey. https://www.bis.org/statistics/rpfx22.htm

### 6. LIBOR to SOFR Transition

**Claimed Facts:**
| Fact | Source | Status |
|------|--------|--------|
| LIBOR final USD publication: Sept 30, 2024 | FCA, NY Fed | VERIFIED |
| SOFR based on ~$1T daily repo transactions | NY Fed | VERIFIED |
| LIBOR underlying volume <$1B daily | ARRC documentation | VERIFIED |
| 35 LIBOR settings (5 currencies × 7 tenors) | ICE Benchmark Administration | VERIFIED |
| ISDA 3-month spread adjustment: 26.161 bps | ISDA Fallback Protocol | VERIFIED |

**Primary Sources:**
- Federal Reserve Bank of New York. "Transition from LIBOR." https://www.newyorkfed.org/arrc/sofr-transition
- ISDA. "IBOR Fallbacks Protocol." https://www.isda.org/protocol/isda-2020-ibor-fallbacks-protocol/

### 7. August 2024 Carry Trade Unwind

**Claimed Facts:**
| Fact | Source | Status |
|------|--------|--------|
| August 5, 2024: TOPIX fell 12% | Bloomberg, Reuters, BIS | VERIFIED |
| Worst single-day drop since 1987 | Multiple financial news sources | VERIFIED |
| BOJ raised rate to 0.25% on July 31 | Bank of Japan announcement | VERIFIED |
| Estimated carry trade size: ¥40T ($250B) | BIS Bulletin No. 90 | VERIFIED |
| JP Morgan estimate: 65-75% unwound by mid-Aug | JP Morgan, reported by multiple outlets | VERIFIED |
| VIX spike to COVID-era levels | CBOE data | VERIFIED |

**Primary Sources:**
- BIS Bulletin No. 90: "The market turbulence and carry trade unwind of August 2024"
  https://www.bis.org/publ/bisbull90.pdf
- Bank of Japan. Monetary Policy Announcements.
  https://www.boj.or.jp/en/mopo/index.htm

### 8. Current Interest Rates (December 2025)

**Claimed Facts:**
| Fact | Source | Status |
|------|--------|--------|
| Fed funds rate: 4.25-4.50% | Federal Reserve | VERIFIED |
| BOJ policy rate: 0.75% | Bank of Japan | VERIFIED |
| Rate differential: ~3.5%+ | Calculated | VERIFIED |
| BOJ rate highest since 1995 | Historical records | VERIFIED |

**Primary Sources:**
- Federal Reserve. FOMC Statements. https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm
- Bank of Japan. Policy Rate. https://www.boj.or.jp/en/
- Trading Economics. Japan Interest Rate. https://tradingeconomics.com/japan/interest-rate

### 9. Big Mac Index (January 2025)

**Claimed Facts:**
| Fact | Source | Status |
|------|--------|--------|
| Switzerland Big Mac: $7.99 | The Economist | VERIFIED |
| US Big Mac: $5.79 | The Economist | VERIFIED |
| China Big Mac: $3.55 (equiv.) | The Economist | VERIFIED |
| Swiss franc 38% overvalued | Calculated | VERIFIED |
| Yuan 39% undervalued | Calculated | VERIFIED |

**Primary Sources:**
- The Economist. Big Mac Index. https://www.economist.com/big-mac-index
- Statista. Big Mac Index 2025. https://www.statista.com/statistics/274326/big-mac-index-global-prices-for-a-big-mac/

### 10. RMB Internationalization

**Claimed Facts:**
| Fact | Source | Status |
|------|--------|--------|
| SWIFT payment share: 3.5-4.1% (2025) | SWIFT RMB Tracker | VERIFIED |
| Trade finance share: 6% (2024) | SWIFT RMB Tracker | VERIFIED |
| CIPS 2024 volume: RMB 175 trillion | CIPS, BBVA Research | VERIFIED |
| CIPS: 1,629 users, 119 countries | CIPS | VERIFIED |

**Primary Sources:**
- SWIFT. RMB Tracker (Monthly). https://www.swift.com/products/renminbi-tracker/document-centre
- BBVA Research. "Riding the waves: Stocktaking RMB Internationalization Development" (2025).
  https://www.bbvaresearch.com/wp-content/uploads/2025/02/Riding-the-waves-Stocktaking-RMB-Internationalization-Development_edi.pdf

---

## Academic References (Full Citations)

### Textbook

Eun, C. S., & Resnick, B. G. (2021). *International Financial Management* (9th ed.). McGraw-Hill Education.

### Journal Articles and Working Papers

Akram, Q. F., Rime, D., & Sarno, L. (2008). Arbitrage in the foreign exchange market: Turning on the microscope. *Journal of International Economics*, 76(2), 237-253.

Bekaert, G., & Hodrick, R. J. (2001). Expectations hypotheses tests. *Journal of Finance*, 56(4), 1357-1394.

Burnside, C., Eichenbaum, M., Kleshchelski, I., & Rebelo, S. (2011). Do peso problems explain the returns to the carry trade? *Review of Financial Studies*, 24(3), 853-891.

Du, W., Tepper, A., & Verdelhan, A. (2018). Deviations from covered interest rate parity. *Journal of Finance*, 73(3), 915-957.

Fama, E. F. (1984). Forward and spot exchange rates. *Journal of Monetary Economics*, 14(3), 319-338.

Lustig, H., Roussanov, N., & Verdelhan, A. (2011). Common risk factors in currency markets. *Review of Financial Studies*, 24(11), 3731-3777.

### Institutional Reports

Bank for International Settlements. (2022). *Triennial Central Bank Survey: Foreign exchange turnover in April 2022*. https://www.bis.org/statistics/rpfx22.htm

Bank for International Settlements. (2024). *BIS Bulletin No. 90: The market turbulence and carry trade unwind of August 2024*. https://www.bis.org/publ/bisbull90.pdf

Federal Reserve Bank of New York. (2024). *Transition from LIBOR*. https://www.newyorkfed.org/arrc/sofr-transition

International Swaps and Derivatives Association. (2020). *IBOR Fallbacks Protocol*. https://www.isda.org/

SWIFT. (2025). *RMB Tracker Monthly Reports*. https://www.swift.com/products/renminbi-tracker/

---

## News Sources (Cross-verified)

| Outlet | Articles Referenced | Topics |
|--------|---------------------|--------|
| BIS Quarterly Review | Multiple | FX markets, benchmarks |
| CNBC | Multiple | Carry trade, BOJ, rates |
| Reuters | Background | Carry trade estimates |
| Wellington Management | 1 | Carry trade analysis |
| JP Morgan | Cited in news | Position unwind estimates |
| Financial Times | Background | LIBOR scandal, SOFR transition |
| The Economist | Big Mac Index | PPP illustration |

---

## Data Currency Notice

| Data Point | As Of Date | Update Frequency |
|------------|------------|------------------|
| BIS FX turnover | April 2025 | Triennial (next: 2028) |
| Fed funds rate | December 2025 | Monitor FOMC (8x/year) |
| BOJ policy rate | December 2025 | Monitor BOJ meetings |
| SOFR rate | Daily | Daily publication at 8 AM ET |
| Big Mac Index | January 2025 | Semi-annual |
| SWIFT RMB share | Monthly | Monthly tracker |

---

## Quality Assurance Checklist

- [x] All formulas verified against textbook (Eun & Resnick 9th ed.)
- [x] Interest rate data from official central bank sources
- [x] FX market data from BIS authoritative surveys
- [x] LIBOR/SOFR transition facts from NY Fed ARRC
- [x] Carry trade unwind data from BIS Bulletin 90
- [x] Big Mac Index from original Economist source
- [x] Academic citations in proper format
- [x] Multiple source verification for key claims
- [x] LIBOR material marked as historical (ended Sept 2024)

---

## Disclaimer

While every effort has been made to verify accuracy:

1. Interest rates and exchange rates change daily
2. Central bank policies evolve continuously
3. Market conditions can shift rapidly
4. Students should verify current rates from primary sources for calculations
5. LIBOR is historical—all new content uses SOFR

---

**Document Version:** 1.0
**Created:** January 2026
**Prepared for:** FNCE210 Week 3 Academic Standards Verification

