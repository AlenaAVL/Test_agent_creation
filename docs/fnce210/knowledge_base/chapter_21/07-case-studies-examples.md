# Case Studies and Numerical Examples

## Overview

This section provides detailed worked examples and case studies from Chapter 21, including:

1. **VAT Calculation Example** (Example 21.1)
2. **Foreign Tax Credit Calculations** (Example 21.2 / Exhibit 21.4)
3. **Mintel Products Transfer Pricing Case** (Exhibits 21.5-21.8)
4. **Mini Case 1**: Sigma Corp.'s Location Decision
5. **Mini Case 2**: Eastern Trading Company's Transfer Pricing Strategy
6. **End-of-Chapter Problems**

These examples demonstrate the practical application of international tax concepts.

---

## Example 21.1: Value-Added Tax Calculation

### Problem Setup

A consumption good goes through **three stages of production** with a **15% VAT rate**.

| Stage | Activity | Selling Price |
|-------|----------|---------------|
| 1 | Raw materials to manufacturer | EUR 100 |
| 2 | Finished good to retailers | EUR 300 |
| 3 | Retail sale to consumer | EUR 380 |

### Solution: Subtraction Method

**Formula**: VAT Due = (VAT Rate x Selling Price) - VAT Credit from Previous Stage

| Stage | Selling Price | Value Added | VAT Calculation | Incremental VAT |
|-------|---------------|-------------|-----------------|-----------------|
| 1 | EUR 100 | EUR 100 | 15% x EUR 100 | **EUR 15** |
| 2 | EUR 300 | EUR 200 | (15% x EUR 300) - EUR 15 = EUR 45 - EUR 15 | **EUR 30** |
| 3 | EUR 380 | EUR 80 | (15% x EUR 380) - EUR 45 = EUR 57 - EUR 45 | **EUR 12** |
| **Total** | | | | **EUR 57** |

### Verification

Total VAT = EUR 57 = 15% x EUR 380 (final consumer price)

### Key Insight

The final consumer effectively pays the full VAT of EUR 57, which equals 15% of the EUR 380 retail price. **VAT is economically equivalent to a national sales tax.**

---

## Example 21.2: Foreign Tax Credit Calculations (Exhibit 21.4)

### Problem Setup

Calculate foreign tax credits for a U.S. MNC with wholly owned subsidiaries in:
- **Finland**: 20% income tax rate, 0% withholding rate
- **Pakistan**: 30% income tax rate, 8.75% withholding rate

U.S. corporate tax rate: 21%

### Solution: Finland Subsidiary

| Item | Amount |
|------|--------|
| Taxable income | $100.00 |
| Foreign income tax (20%) | -$20.00 |
| **Net available for remittance** | **$80.00** |
| Withholding tax (0%) | -$0.00 |
| **Net cash to U.S. parent** | **$80.00** |

**U.S. Tax Calculation**:

| Item | Amount |
|------|--------|
| Net cash received | $80.00 |
| Gross-up: Income tax | +$20.00 |
| Gross-up: Withholding tax | +$0.00 |
| **U.S. taxable income** | **$100.00** |
| U.S. income tax at 21% | $21.00 |
| Less foreign tax credit: Income tax | -$20.00 |
| Less foreign tax credit: Withholding | -$0.00 |
| **Net U.S. tax** | **$1.00** |

**Total Tax**: $20 (Finland) + $1 (U.S.) = **$21** (21% effective rate)

### Solution: Pakistan Subsidiary

| Item | Amount |
|------|--------|
| Taxable income | $100.00 |
| Foreign income tax (30%) | -$30.00 |
| **Net available for remittance** | **$70.00** |
| Withholding tax (8.75% x $70) | -$6.13* |
| **Net cash to U.S. parent** | **$63.87** |

*Rounded to $6 in textbook example

**U.S. Tax Calculation**:

| Item | Amount |
|------|--------|
| Net cash received | $64.00 |
| Gross-up: Income tax | +$30.00 |
| Gross-up: Withholding tax | +$6.00 |
| **U.S. taxable income** | **$100.00** |
| U.S. income tax at 21% | $21.00 |
| Less foreign tax credit: Income tax | -$30.00 |
| Less foreign tax credit: Withholding | -$6.00 |
| **Net U.S. tax (Excess credit)** | **($15.00)** |

**Total Tax Analysis**:
- If excess credit **used**: $21.00 (same as Finland)
- If excess credit **not used**: $30 + $6 = **$36.00** (36% effective rate)

### Combined Tax Rate Formula

When excess credits go unused:
```
Combined Rate = Foreign Rate + Withholding Rate - (Foreign Rate x Withholding Rate)

Pakistan: 0.30 + 0.0875 - (0.30 x 0.0875) = 0.3613 = 36.13%
```

---

## Mintel Products Transfer Pricing Case

### Background

**Mintel Products Inc.** manufactures goods in the U.S. and transfers them to a wholly owned sales affiliate overseas for retail sale.

**Given Information**:
- Variable production cost: $1,500 per unit
- Final retail price: $3,000 per unit
- Operating expenses: $200 per division (each)
- Transfer price options: Low ($2,000) or High ($2,400)

### Case A: Same Tax Rates (Exhibit 21.5)

**Assumption**: Both affiliates have 40% income tax rate

**Low Markup Policy ($2,000 transfer price)**:

| Item | Manufacturing | Sales | Consolidated |
|------|---------------|-------|--------------|
| Sales revenue | $2,000 | $3,000 | $3,000 |
| Cost of goods sold | $1,500 | $2,000 | $1,500 |
| Gross profit | $500 | $1,000 | $1,500 |
| Operating expenses | $200 | $200 | $400 |
| Taxable income | $300 | $800 | $1,100 |
| Income taxes (40%) | $120 | $320 | $440 |
| **Net income** | **$180** | **$480** | **$660** |

**High Markup Policy ($2,400 transfer price)**:

| Item | Manufacturing | Sales | Consolidated |
|------|---------------|-------|--------------|
| Sales revenue | $2,400 | $3,000 | $3,000 |
| Cost of goods sold | $1,500 | $2,400 | $1,500 |
| Gross profit | $900 | $600 | $1,500 |
| Operating expenses | $200 | $200 | $400 |
| Taxable income | $700 | $400 | $1,100 |
| Income taxes (40%) | $280 | $160 | $440 |
| **Net income** | **$420** | **$240** | **$660** |

**Conclusion**: When tax rates are equal, **consolidated net income is identical** ($660) regardless of transfer pricing policy.

---

### Case B: Differential Tax Rates (Exhibit 21.6)

**Assumption**: Manufacturing 25%, Sales affiliate 40%

**Low Markup Policy ($2,000 transfer price)**:

| Item | Manufacturing | Sales | Consolidated |
|------|---------------|-------|--------------|
| Taxable income | $300 | $800 | $1,100 |
| Income taxes (25%/40%) | $75 | $320 | $395 |
| **Net income** | **$225** | **$480** | **$705** |

**High Markup Policy ($2,400 transfer price)**:

| Item | Manufacturing | Sales | Consolidated |
|------|---------------|-------|--------------|
| Taxable income | $700 | $400 | $1,100 |
| Income taxes (25%/40%) | $175 | $160 | $335 |
| **Net income** | **$525** | **$240** | **$765** |

**Tax Savings Calculation**:
```
Savings = ($2,400 - $2,000) x (40% - 25%) = $400 x 15% = $60 per unit
```

**Conclusion**: High markup policy **saves $60 per unit** by shifting income to the lower-tax jurisdiction.

---

### Case C: With 5% Import Duty (Exhibit 21.7)

**Assumption**: Same as Case B plus 5% ad valorem import duty

**Low Markup Policy ($2,000 transfer price)**:

| Item | Manufacturing | Sales | Consolidated |
|------|---------------|-------|--------------|
| Sales revenue | $2,000 | $3,000 | $3,000 |
| Cost of goods sold | $1,500 | $2,000 | $1,500 |
| Import duty (5%) | - | $100 | $100 |
| Gross profit | $500 | $900 | $1,400 |
| Operating expenses | $200 | $200 | $400 |
| Taxable income | $300 | $700 | $1,000 |
| Income taxes (25%/40%) | $75 | $280 | $355 |
| **Net income** | **$225** | **$420** | **$645** |

**High Markup Policy ($2,400 transfer price)**:

| Item | Manufacturing | Sales | Consolidated |
|------|---------------|-------|--------------|
| Sales revenue | $2,400 | $3,000 | $3,000 |
| Cost of goods sold | $1,500 | $2,400 | $1,500 |
| Import duty (5%) | - | $120 | $120 |
| Gross profit | $900 | $480 | $1,380 |
| Operating expenses | $200 | $200 | $400 |
| Taxable income | $700 | $280 | $980 |
| Income taxes (25%/40%) | $175 | $112 | $287 |
| **Net income** | **$525** | **$168** | **$693** |

**Analysis**:
- Without duty: High markup saves $60 vs. low markup
- With duty: High markup saves $48 ($693 - $645) vs. low markup
- Import duty **reduces the advantage** of high markup by $12

**Additional Duty Cost**:
```
Additional duty = $2,400 x 5% - $2,000 x 5% = $120 - $100 = $20
After-tax cost = $20 x (1 - 40%) = $12
```

---

### Case D: Low Markup Plus Royalty (Exhibit 21.8)

**Strategy**: Instead of high transfer price, use low price plus separate royalty charge

**Low Markup ($2,000) Plus $400 Royalty**:

| Item | Manufacturing | Sales | Consolidated |
|------|---------------|-------|--------------|
| Sales revenue | $2,000 | $3,000 | $3,000 |
| Royalty and fee income | $400 | - | - |
| Cost of goods sold | $1,500 | $2,400 | $1,500 |
| Gross profit | $900 | $600 | $1,500 |
| Operating expenses | $200 | $200 | $400 |
| Taxable income | $700 | $400 | $1,100 |
| Income taxes (25%/40%) | $175 | $160 | $335 |
| **Net income** | **$525** | **$240** | **$765** |

**Conclusion**: Same result as high markup policy ($765), but unbundled charges may be **more acceptable** to host country tax authorities.

---

## Mini Case 1: Sigma Corp.'s Location Decision

### Problem

Sigma Corporation of Boston is establishing a wholly owned subsidiary in the Mediterranean. Options:

| Factor | Spain | Cyprus |
|--------|-------|--------|
| Corporate tax rate | 25% | 12.5% |
| Withholding on dividends to U.S. | 10% | 0% |

U.S. corporate tax rate: 21%

All after-tax foreign-source income will be repatriated to the United States.

### Solution

**Spain Analysis** (per $100 taxable income):

| Item | Amount |
|------|--------|
| Taxable income | $100.00 |
| Spanish income tax (25%) | -$25.00 |
| Net available for remittance | $75.00 |
| Withholding tax (10%) | -$7.50 |
| Net cash to U.S. parent | $67.50 |

Under TCJA (territorial system), dividends from 10%+ owned foreign corporations are 100% exempt. Therefore:

**Total tax in Spain**: $25.00 + $7.50 = **$32.50** (32.5% effective rate)

**Cyprus Analysis** (per $100 taxable income):

| Item | Amount |
|------|--------|
| Taxable income | $100.00 |
| Cyprus income tax (12.5%) | -$12.50 |
| Net available for remittance | $87.50 |
| Withholding tax (0%) | -$0.00 |
| Net cash to U.S. parent | $87.50 |

**Total tax in Cyprus**: $12.50 + $0 = **$12.50** (12.5% effective rate)

### Recommendation

**Cyprus** has the lower total tax liability ($12.50 vs. $32.50 per $100 of income).

**Note**: Under the pre-TCJA worldwide system, the analysis would need to consider U.S. taxes and foreign tax credits, potentially changing the conclusion.

---

## Mini Case 2: Eastern Trading Company's Transfer Pricing

### Problem

Eastern Trading Company of Singapore ships prepackaged spices to Hong Kong for resale.

**Current Transfer Pricing Policy**:

| Item | Singapore Parent | Hong Kong Affiliate | Consolidated |
|------|-----------------|---------------------|--------------|
| Sales revenue | S$300 | S$500 | S$500 |
| Cost of goods sold | S$200 | S$300 | S$200 |
| Gross profit | S$100 | S$200 | S$300 |
| Operating expenses | S$50 | S$50 | S$100 |
| Taxable income | S$50 | S$150 | S$200 |
| Income taxes (20%/17.5%) | S$10 | S$26.25 | S$36.25 |
| **Net income** | **S$40** | **S$123.75** | **S$163.75** |

Tax rates: Singapore 20%, Hong Kong 17.5% (note: lower than Singapore)

### Analysis

Since Hong Kong's tax rate (17.5%) is **lower** than Singapore's (20%), the company should consider a **low markup policy** to shift income to Hong Kong.

**If Transfer Price Reduced to S$250**:

| Item | Singapore Parent | Hong Kong Affiliate | Consolidated |
|------|-----------------|---------------------|--------------|
| Sales revenue | S$250 | S$500 | S$500 |
| Cost of goods sold | S$200 | S$250 | S$200 |
| Gross profit | S$50 | S$250 | S$300 |
| Operating expenses | S$50 | S$50 | S$100 |
| Taxable income | S$0 | S$200 | S$200 |
| Income taxes (20%/17.5%) | S$0 | S$35 | S$35 |
| **Net income** | **S$0** | **S$165** | **S$165** |

**Tax Savings**: S$36.25 - S$35 = **S$1.25 per unit**

### Recommendation

**Lower the transfer price** to shift income to Hong Kong (lower tax jurisdiction).

**However**, consider:
1. Hong Kong political uncertainty (as mentioned in problem)
2. Arm's-length pricing requirements
3. Whether funds can be easily repatriated from Hong Kong to Singapore

---

## End-of-Chapter Problems

### Problem 1: VAT Calculation

**Given**: Three production stages for skis, Norwegian VAT 25%, final retail NOK2,300

| Stage | Selling Price |
|-------|---------------|
| 1 | NOK 450 |
| 2 | NOK 1,900 |
| 3 | NOK 2,300 |

**Solution**:

| Stage | Selling Price | Value Added | Incremental VAT |
|-------|---------------|-------------|-----------------|
| 1 | NOK 450 | NOK 450 | NOK 112.50 |
| 2 | NOK 1,900 | NOK 1,450 | NOK 362.50 |
| 3 | NOK 2,300 | NOK 400 | NOK 100.00 |
| **Total** | | | **NOK 575.00** |

**Verification**: NOK 575 = 25% x NOK 2,300

---

### Problem 2: Branch vs. Subsidiary (Docket Company)

**Given**:
- New Zealand corporate tax: 28%
- New Zealand withholding on dividends: 5% (10%+ ownership), 0% (80%+ ownership)
- New Zealand withholding on branch profits: 0%
- U.S. corporate tax: 21%
- U.S. allows foreign tax credits

**Analysis**:

**Branch Operation** (per $100 income):
- NZ tax: $28
- No withholding on branch profits
- Consolidated with U.S. income
- U.S. tax: $21
- Foreign tax credit: $28 (limited to $21)
- Net U.S. tax: $0 (excess credit $7)
- **Total tax: $28**

**Wholly Owned Subsidiary** (per $100 income):
- NZ tax: $28
- Net available: $72
- Withholding (0% for 80%+ ownership meeting criteria): $0
- Under TCJA: 100% dividend exemption
- **Total tax: $28**

**Recommendation**: Under TCJA, both structures result in approximately the same tax ($28). The subsidiary structure provides:
- Limited liability protection
- Flexibility in dividend timing
- Potential for local borrowing

---

### Problem 3: Transfer Pricing Tax Savings

**Given**:
- 10,000 units transferred annually
- Tax rates: X = 20%, Y = 30%
- Current transfer price: $1,000
- Maximum transfer price: $1,250

**Solution**:

Increase in taxable income at X: ($1,250 - $1,000) x 10,000 = $2,500,000
Decrease in taxable income at Y: ($1,250 - $1,000) x 10,000 = $2,500,000

Tax increase at X: $2,500,000 x 20% = $500,000
Tax decrease at Y: $2,500,000 x 30% = $750,000

**Net tax savings**: $750,000 - $500,000 = **$250,000 per year**

**Formula**:
```
Savings = (High Price - Low Price) x Units x (High Tax Rate - Low Tax Rate)
        = $250 x 10,000 x (30% - 20%)
        = $250,000
```

---

### Problem 4: Transfer Pricing Formula

**Given**:
- 5,000 units per year
- Tax rates: A = 25%, B = 40%
- Transfer price range: $2,000 to $2,400

**Derive formula for after-tax profit increase**:

```
After-Tax Profit Increase = Units x (High Price - Low Price) x (Tax Rate B - Tax Rate A)
                          = 5,000 x ($2,400 - $2,000) x (40% - 25%)
                          = 5,000 x $400 x 15%
                          = $300,000
```

**General Formula**:
```
Delta Profit = Q x (P_high - P_low) x (t_high - t_low)
```

Where:
- Q = Units transferred
- P_high, P_low = Transfer price range
- t_high, t_low = Tax rates in each jurisdiction

---

### Problem 5: Transfer Pricing with Import Duty

**Given**: Same as Problem 4 plus 5% tax-deductible tariff on imports

**Solution**:

**a) Effective marginal tax rate for Affiliate B**:

The tariff increases the cost basis, which then reduces taxable income. The effective tax burden:

```
Before tariff deduction effect:
Import cost increase = ($2,400 - $2,000) x 5% = $20 additional tariff
Tax savings from tariff deduction = $20 x 40% = $8

Net additional cost = $20 - $8 = $12

Effective import tax rate = 5% x (1 - 40%) = 3% (after tax)
```

**b) After-tax profit increase formula**:

```
Delta Profit = Q x (P_high - P_low) x [(t_B - t_A) - Tariff x (1 - t_B)]
             = 5,000 x $400 x [15% - 5% x 60%]
             = 5,000 x $400 x [15% - 3%]
             = 5,000 x $400 x 12%
             = $240,000
```

**Comparison**:
- Without tariff: $300,000 savings
- With tariff: $240,000 savings
- **Tariff reduces benefit by $60,000** (the after-tax cost of additional import duties)

---

## Summary of Key Formulas

| Concept | Formula |
|---------|---------|
| VAT at Stage n | VAT Rate x Selling Price - VAT Credit |
| Total VAT | VAT Rate x Final Price |
| Combined Foreign Tax Rate | t_foreign + t_withholding - (t_foreign x t_withholding) |
| Transfer Price Tax Savings | Units x Price Difference x Tax Rate Difference |
| With Import Duty | Units x Price Diff x [Tax Rate Diff - Tariff x (1 - t_receiving)] |
| Excess Foreign Tax Credit | Foreign Taxes - (Foreign Income x U.S. Rate) |

---

## Key Takeaways from Cases

1. **VAT calculation**: Each stage pays tax on value added; total equals tax rate x final price

2. **Foreign tax credits**: Excess credits arise when foreign rate exceeds U.S. rate

3. **Transfer pricing**: Shift income to lower-tax jurisdiction; save (rate difference x income shifted)

4. **Import duties**: Create countervailing effect to transfer pricing tax savings

5. **Unbundling**: Separate charges for services can achieve same result as high transfer prices

6. **Location decisions**: Consider both corporate tax rates and withholding tax rates

7. **Low vs. high markup**: Depends on relative tax rates and direction of income shift

---

*Return to: [README.md](README.md) - Chapter 21 Overview*
