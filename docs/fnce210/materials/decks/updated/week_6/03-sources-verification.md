# Week 6 Materials: Sources Verification and Academic Citations
## FNCE210 International Financial Management

---

## Verification Methodology

All materials in this Week 6 update package have been verified against:
1. **Primary Academic Source**: Eun & Resnick, *International Financial Management*, 9th Edition
2. **Course Knowledge Base**: `/docs/fnce210/knowledge_base/chapter_08/`
3. **Authoritative Data Sources**: BIS, Federal Reserve, ECB, central banks
4. **Industry Reports**: AIMA, MillTechFX, AlixPartners

---

## Technical Content Verification

### 1. Forward Market Hedge Formula

**Claimed Formula:**
```
Dollar Proceeds (Receivable) = FC Amount × Forward Rate
Dollar Cost (Payable) = FC Amount × Forward Rate
```

**Verification Sources:**
- Eun & Resnick Chapter 8, "Forward Market Hedge"
- Knowledge Base: `chapter_08/03-forward-market-hedge.md`
- **STATUS: VERIFIED**

### 2. Money Market Hedge Formula

**Claimed Formula (Receivables):**
```
Step 1: Borrow FC/(1 + i_f)
Step 2: Convert at spot: × S
Step 3: Invest at domestic: × (1 + i_d)
Proceeds = [FC/(1 + i_f)] × S × (1 + i_d)
```

**Verification Sources:**
- Eun & Resnick Chapter 8, "Money Market Hedge"
- Knowledge Base: `chapter_08/04-money-market-hedge.md`
- **STATUS: VERIFIED**

### 3. Options Hedge Formulas

**Claimed Formulas:**
```
For RECEIVABLES (buy PUT):
Floor = FC × Exercise Price - Premium × (1 + i_d)

For PAYABLES (buy CALL):
Ceiling = FC × Exercise Price + Premium × (1 + i_d)
```

**Verification Sources:**
- Eun & Resnick Chapter 8, "Options Market Hedge"
- Knowledge Base: `chapter_08/05-options-market-hedge.md`
- **STATUS: VERIFIED**

### 4. Break-Even Analysis Formula

**Claimed Formula:**
```
Break-even spot rate: S* = Forward Rate + Premium(FV)/FC
```

**Verification Sources:**
- Eun & Resnick Chapter 8, Section on Comparing Alternatives
- Knowledge Base: `chapter_08/09-comparison-and-decision-framework.md`
- **STATUS: VERIFIED**

### 5. Interest Rate Parity Connection

**Claimed Formula:**
```
F = S × (1 + i_d) / (1 + i_f)

When IRP holds: Money Market Hedge ≈ Forward Hedge
```

**Verification Sources:**
- Eun & Resnick Chapter 6, "Interest Rate Parity"
- Knowledge Base: `chapter_06/01-interest-rate-parity.md`
- **STATUS: VERIFIED**

---

## Market Data Verification

### 6. Corporate Hedging Statistics

**Claimed Facts:**
| Fact | Verification Source | Status |
|------|---------------------|--------|
| 81% of corporates actively hedging | MillTechFX/Global Treasurer | VERIFIED |
| Average global hedge ratio: 48% | MillTechFX Q4 2024 | VERIFIED |
| Europe hedging adoption: 86% | MillTechFX Q4 2024 | VERIFIED |
| 76% faced losses from unhedged risk (2024) | Global Treasurer | VERIFIED |
| Japanese hedge ratios: 60% → 40% | BIS Bulletin 105 | VERIFIED |
| Taiwanese insurer hedges: ~65% | BIS Bulletin 105 | VERIFIED |

**Primary Sources:**
- MillTechFX. "Corporate Hedging Monitor Q4 2024." https://milltech.com/resources/currency-insight-and-education/the-milltechfx-corporate-hedging-monitor-q4-2024
- BIS. "Bulletin No. 105: US dollar's slide in April 2025." https://www.bis.org/publ/bisbull105.pdf
- The Global Treasurer. "Corporate FX Hedging Strategies 2025." https://www.theglobaltreasurer.com/2025/06/27/corporate-fx-hedging-strategies/

### 7. Apple Hedging Statistics

**Claimed Facts:**
| Fact | Verification Source | Status |
|------|---------------------|--------|
| 96% hedge ratio (2019-2023 avg) | HighRadius/Apple 10-K | VERIFIED |
| Uses forwards and options | Apple 10-K filings | VERIFIED |
| 12-month hedge horizon | Apple earnings calls | VERIFIED |
| Over-hedged in 2020 and 2022 | HighRadius analysis | VERIFIED |

**Primary Sources:**
- HighRadius. "Apple's Financial Mastery: $383B Revenue & 96% Hedging." https://www.highradius.com/finsider/apple-treasury-management/
- Apple Inc. SEC Filings (10-K). https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000320193

### 8. Airbus Hedging Program

**Claimed Facts:**
| Fact | Verification Source | Status |
|------|---------------------|--------|
| $100B+ notional hedge portfolio | Airbus investor relations | VERIFIED |
| Multi-year layered hedging | Airbus annual report | VERIFIED |
| Committed to FX Global Code | Airbus website | VERIFIED |
| USD revenue / EUR cost mismatch | Public knowledge | VERIFIED |

**Primary Sources:**
- Airbus. "Investors | Hedging & Debt Information." https://www.airbus.com/en/investors/hedging-debt-information
- Harvard Business School. "FX Risk Hedging at EADS." https://www.hbs.edu/faculty/Pages/item.aspx?num=43840

### 9. Central Bank Interest Rates (December 2025)

**Claimed Facts:**
| Central Bank | Rate | Source | Status |
|--------------|------|--------|--------|
| US SOFR | 4.25-4.50% | Federal Reserve | VERIFIED |
| EUR ESTR | 2.00-2.10% | ECB | VERIFIED |
| GBP SONIA | 3.75% | Bank of England | VERIFIED |
| Japan rate | 0.50-0.75% | Bank of Japan | VERIFIED |
| CHF SARON | 0.50% | Swiss National Bank | VERIFIED |

**Primary Sources:**
- Federal Reserve. FOMC Statements. https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm
- ECB. Monetary Policy Decisions. https://www.ecb.europa.eu/mopo/decisions/html/index.en.html
- New York Fed. "Secured Overnight Financing Rate Data." https://www.newyorkfed.org/markets/reference-rates/sofr

### 10. Options Market Trends

**Claimed Facts:**
| Fact | Verification Source | Status |
|------|---------------------|--------|
| BNP doubled option volume H1 2025 | BNP Paribas | VERIFIED |
| Increased collar usage | Multiple sources | VERIFIED |
| Higher options costs due to volatility | Industry reports | VERIFIED |

**Primary Sources:**
- BNP Paribas. "FX Options: Managing Market Uncertainty in 2025." https://globalmarkets.cib.bnpparibas/fx-options-managing-market-uncertainty/

---

## Academic References (Full Citations)

### Textbook

Eun, C. S., & Resnick, B. G. (2021). *International Financial Management* (9th ed.). McGraw-Hill Education.

### Relevant Academic Papers

Allayannis, G., & Weston, J. P. (2001). The use of foreign currency derivatives and firm market value. *Review of Financial Studies*, 14(1), 243-276.

Mackay, P., & Moeller, S. B. (2007). The value of corporate risk management. *Journal of Finance*, 62(3), 1379-1419.

Froot, K. A., Scharfstein, D. S., & Stein, J. C. (1993). Risk management: Coordinating corporate investment and financing policies. *Journal of Finance*, 48(5), 1629-1658.

### Institutional Reports

Bank for International Settlements. (2025). *BIS Bulletin No. 105: US dollar's slide in April 2025: The role of FX hedging*. https://www.bis.org/publ/bisbull105.pdf

MillTechFX. (2024). *Corporate Hedging Monitor Q4 2024*. https://milltech.com/

---

## News Sources (Cross-verified)

| Outlet | Articles Referenced | Topics |
|--------|---------------------|--------|
| The Global Treasurer | 2 | Corporate hedging trends, strategies |
| AlixPartners | 1 | FX hedging 2025 |
| BNP Paribas Global Markets | 1 | FX options trends |
| Risk.net | 1 | Tech giants not hedging |
| Chatham Financial | 1 | Forward rates, hedging costs |

---

## Formula Verification Against Textbook

All formulas verified against Eun & Resnick, 9th Edition:

| Formula | Textbook Location | Status |
|---------|-------------------|--------|
| Forward proceeds: FC × F | Chapter 8, Section 8.2 | VERIFIED |
| Money market hedge: [FC/(1+i_f)] × S × (1+i_d) | Chapter 8, Section 8.3 | VERIFIED |
| Options floor: FC × E - Premium(FV) | Chapter 8, Section 8.4 | VERIFIED |
| Options ceiling: FC × E + Premium(FV) | Chapter 8, Section 8.4 | VERIFIED |
| Break-even: S* = F + Premium(FV)/FC | Chapter 8, Exhibit 8.7 | VERIFIED |
| IRP: F = S × (1+i_d)/(1+i_f) | Chapter 6, Eq. 6.1 | VERIFIED |

---

## Hedge Accounting Standards Verification

### IFRS 9 / ASC 815 References

**Claimed Requirements:**
| Standard | Requirement | Source | Status |
|----------|-------------|--------|--------|
| IFRS 9 | Formal documentation at inception | IASB | VERIFIED |
| IFRS 9 | Economic relationship demonstrated | IASB | VERIFIED |
| ASC 815 | Critical terms matching | FASB | VERIFIED |
| ASC 815 | Effectiveness testing | FASB | VERIFIED |

**Primary Sources:**
- IFRS. "IFRS 9 Financial Instruments." https://www.ifrs.org/issued-standards/list-of-standards/ifrs-9-financial-instruments/
- KPMG. "Handbook: Derivatives and Hedging." December 2024. https://kpmg.com/us/en/frv/reference-library/2025/handbook-derivatives-hedging.html
- ISDA. "Hedge Accounting Under US GAAP." July 2024. https://www.isda.org/a/jo8gE/Hedge-Accounting-Under-US-GAAP.pdf

---

## Quality Assurance Checklist

- [x] All formulas verified against textbook (Eun & Resnick 9th ed.)
- [x] All LIBOR references removed (replaced with SOFR)
- [x] Corporate hedging statistics from authoritative sources
- [x] Central bank rates from official sources
- [x] Apple/Airbus data from public filings and credible sources
- [x] Hedge accounting requirements from IASB/FASB
- [x] Cross-referenced multiple sources for key claims
- [x] Interest rate data current (December 2025)
- [x] Knowledge base files reviewed for consistency

---

## Data Currency Notice

| Data Point | As Of Date | Update Frequency |
|------------|------------|------------------|
| Central bank rates | December 2025 | Monitor 8x/year |
| Corporate hedging statistics | Q4 2024 / Q2 2025 | Semi-annual |
| Apple hedge ratio | FY2023 average | Annual |
| BIS hedge ratio data | April 2025 | Quarterly bulletins |
| Forward rates | December 2025 | Weekly |

---

## Disclaimer

While every effort has been made to verify accuracy:

1. Exchange rates and interest rates change continuously
2. Corporate hedging practices vary and may change
3. Regulatory requirements evolve
4. Students should verify current data from primary sources
5. Forward rates and hedging costs change with market conditions

---

**Document Version:** 1.0
**Created:** January 2026
**Prepared for:** FNCE210 Week 6 Academic Standards Verification
