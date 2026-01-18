# Chapter 18: International Capital Budgeting

## Overview

This chapter presents a comprehensive framework for analyzing capital expenditures by multinational corporations (MNCs) in foreign countries. The chapter extends the traditional Net Present Value (NPV) methodology into the Adjusted Present Value (APV) model, which is specifically designed to handle the unique cash flows and complexities encountered in international capital budgeting.

The fundamental goal of financial management is shareholder wealth maximization, which is achieved when a firm makes investments that return more in present value terms than their costs. Capital budgeting decisions are among the most important decisions facing financial managers, as they determine the firm's productive capacity, profitability, competitive position, and long-term survival.

---

## Learning Objectives

After studying this chapter, you should be able to:

1. **Understand** the basic NPV capital budgeting framework and its application to domestic projects
2. **Explain** the components of incremental cash flow in capital budgeting analysis
3. **Derive** the Adjusted Present Value (APV) model from the Modigliani-Miller framework
4. **Apply** the APV model to analyze foreign capital expenditures from the parent firm's perspective
5. **Estimate** future expected exchange rates using Purchasing Power Parity (PPP)
6. **Calculate** the present value of various cash flow components including:
   - Operating cash flows
   - Depreciation tax shields
   - Interest tax shields
   - Concessionary loan benefits
   - Restricted fund releases
7. **Evaluate** risk in international capital budgeting using risk-adjusted discount rates
8. **Perform** sensitivity analysis on international capital projects
9. **Apply** real options theory to international investment decisions
10. **Analyze** comprehensive case studies involving foreign direct investment

---

## Table of Contents

| File | Topic | Description |
|------|-------|-------------|
| [01-domestic-capital-budgeting.md](01-domestic-capital-budgeting.md) | Review of Domestic Capital Budgeting | NPV framework, incremental cash flows, decision rules |
| [02-adjusted-present-value-model.md](02-adjusted-present-value-model.md) | The Adjusted Present Value Model | APV derivation, Modigliani-Miller theory, value additivity |
| [03-parent-firm-perspective.md](03-parent-firm-perspective.md) | Capital Budgeting from Parent's Perspective | Lessard's APV model, special cash flows, blocked funds |
| [04-exchange-rate-estimation.md](04-exchange-rate-estimation.md) | Estimating Future Exchange Rates | PPP-based forecasting, alternative methods |
| [05-centralia-case-study.md](05-centralia-case-study.md) | Case Application: Centralia Corporation | Complete worked example with all calculations |
| [06-risk-adjustment.md](06-risk-adjustment.md) | Risk Adjustment Methods | Risk-adjusted discount rates, certainty equivalent method |
| [07-sensitivity-analysis.md](07-sensitivity-analysis.md) | Sensitivity Analysis | Scenario analysis, Monte Carlo simulation |
| [08-real-options.md](08-real-options.md) | Real Options in International Capital Budgeting | Timing, growth, abandonment options |
| [09-problems-and-cases.md](09-problems-and-cases.md) | Problems and Mini Cases | Practice problems, Dorchester Ltd., Strik-it-Rich |

---

## Key Exhibits Reference

| Exhibit | Description | Location |
|---------|-------------|----------|
| Exhibit 18.1 | Comparison of Cash Flows Available to Investors (Levered vs. Unlevered) | [02-adjusted-present-value-model.md](02-adjusted-present-value-model.md) |
| Exhibit 18.2 | Calculation of Present Value of After-Tax Operating Cash Flows | [05-centralia-case-study.md](05-centralia-case-study.md) |
| Exhibit 18.3 | Calculation of Present Value of Depreciation Tax Shields | [05-centralia-case-study.md](05-centralia-case-study.md) |
| Exhibit 18.4 | Calculation of Present Value of Concessionary Loan Payments | [05-centralia-case-study.md](05-centralia-case-study.md) |
| Exhibit 18.5 | Calculation of Present Value of Benefit from Concessionary Loan | [05-centralia-case-study.md](05-centralia-case-study.md) |
| Exhibit 18.6 | Calculation of Present Value of Interest Tax Shields | [05-centralia-case-study.md](05-centralia-case-study.md) |

---

## Key Formulas Summary

### Basic NPV Formula (Equation 18.1)
$$NPV = \sum_{t=1}^{T} \frac{CF_t}{(1+K)^t} + \frac{TV_T}{(1+K)^T} - C_0$$

### Incremental Cash Flow (Equation 18.2f)
$$CF_t = OCF_t(1-\tau) + \tau D_t$$

### APV Model for Domestic Projects (Equation 18.6)
$$APV = \sum_{t=1}^{T} \frac{OCF_t(1-\tau)}{(1+K_u)^t} + \sum_{t=1}^{T} \frac{\tau D_t}{(1+i)^t} + \sum_{t=1}^{T} \frac{\tau I_t}{(1+i)^t} + \frac{TV_T}{(1+K_u)^T} - C_0$$

### APV Model for Foreign Projects (Equation 18.7)
$$APV = \sum_{t=1}^{T} \frac{\bar{S}_t OCF_t(1-\tau)}{(1+K_{ud})^t} + \sum_{t=1}^{T} \frac{\bar{S}_t \tau D_t}{(1+i_d)^t} + \sum_{t=1}^{T} \frac{\bar{S}_t \tau I_t}{(1+i_d)^t} + \frac{\bar{S}_T TV_T}{(1+K_{ud})^T} - S_0 C_0 + S_0 RF_0 + S_0 CL_0 - \sum_{t=1}^{T} \frac{\bar{S}_t LP_t}{(1+i_d)^t}$$

### PPP Exchange Rate Forecast (Equation 18.8)
$$\bar{S}_t = S_0 \frac{(1+\bar{\pi}_d)^t}{(1+\bar{\pi}_f)^t}$$

---

## Key Terms

| Term | Definition |
|------|------------|
| **Adjusted Present Value (APV)** | A capital budgeting method that separates and individually values each source of cash flow |
| **All-equity cost of capital** | The cost of capital for a firm financed entirely with equity (K_u) |
| **All-equity cost of equity** | Same as all-equity cost of capital; the required return for an unlevered firm |
| **Borrowing capacity** | The additional debt a firm can support in its capital structure due to a new project |
| **Concessionary loan** | Below-market-rate financing offered by host governments to attract foreign investment |
| **Incremental cash flow** | The change in a firm's total cash flows attributable to a capital project |
| **Lost sales** | Revenue cannibalized from existing operations due to a new project |
| **Net Present Value (NPV)** | The difference between the present value of cash inflows and outflows |
| **Real options** | Application of options pricing theory to evaluate investment opportunities in real projects |
| **Restricted funds** | Cash flows blocked by host country regulations from being repatriated |
| **Terminal value** | The expected value of an investment at the end of its economic life |
| **Value-additivity** | The principle that individual cash flow components can be valued separately and summed |

---

## Connections to Other Chapters

### Prerequisites (Chapters to Review Before This Chapter)

| Chapter | Topic | Relevance |
|---------|-------|-----------|
| **Chapter 6** | International Parity Relationships | PPP for exchange rate forecasting |
| **Chapter 7** | Currency Options | Real options valuation using binomial model |
| **Chapter 16** | Foreign Direct Investment | Motivations for international capital expenditures |
| **Chapter 17** | Cost of Capital for MNCs | Discount rates, WACC, international cost of capital |

### Related Topics (Chapters with Connected Material)

| Chapter | Topic | Connection |
|---------|-------|------------|
| **Chapters 8-10** | Foreign Exchange Exposure Management | Economic exposure affects project cash flows |
| **Chapter 15** | International Portfolio Investment | Portfolio diversification vs. FDI |
| **Chapter 19** | Multinational Cash Management | Transfer pricing, interaffiliate fund flows |
| **Chapter 21** | International Taxation | Tax shields, foreign tax credits, withholding taxes |

### Key Linkages

- **Exchange Rate Forecasting (Ch. 6)**: The APV model requires forecasting future exchange rates. PPP from Chapter 6 provides the primary methodology.

- **Options Theory (Ch. 7)**: Real options analysis uses the binomial options pricing model developed for currency options.

- **FDI Decisions (Ch. 16)**: This chapter provides the quantitative framework for evaluating FDI decisions discussed qualitatively in Chapter 16.

- **Cost of Capital (Ch. 17)**: The all-equity cost of capital (K_u) and borrowing rates used in APV come from Chapter 17's analysis.

- **Economic Exposure (Ch. 8-10)**: Exchange rate changes affect operating cash flows, connecting to economic exposure concepts.

- **Taxation (Ch. 21)**: Tax rates, depreciation rules, and foreign tax credits are critical inputs to the APV model.

---

## Summary

This chapter provides a rigorous analytical framework for MNCs to evaluate foreign capital expenditures:

1. **NPV Review**: The chapter begins with the basic NPV framework and develops detailed formulas for incremental cash flows.

2. **APV Development**: By analogy to Modigliani-Miller theory, the NPV model is extended to the APV model, which separates operating and financing cash flows.

3. **International Extension**: Lessard's APV model adapts the framework for foreign projects by:
   - Converting cash flows to parent currency
   - Using appropriate discount rates for each cash flow type
   - Including terms for restricted funds and concessionary loans

4. **Implementation**: The Centralia Corporation case demonstrates complete application of the APV methodology.

5. **Risk and Options**: The chapter addresses risk adjustment and introduces real options as a complementary valuation tool.

---

## Study Tips

1. **Master the Cash Flow Formulas**: Understand the progression from Equation 18.2a through 18.2f; each version provides different insights.

2. **Practice with Exhibits**: Work through Exhibits 18.2-18.6 independently before checking the solutions.

3. **Connect APV Components**: Understand why each cash flow is discounted at its specific rate (K_ud for risky operating flows, i_d for relatively certain tax shields).

4. **Think Parent vs. Subsidiary**: Always consider which perspective is relevant for the analysis.

5. **Apply Real Options Logic**: Recognize situations where waiting has value due to uncertainty.

---

*This knowledge base was created for FNCE210: International Financial Management*
