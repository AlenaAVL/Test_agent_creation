# Translation Methods

## Overview

Four methods of foreign currency translation have been used in recent years:

1. **Current/Noncurrent Method**
2. **Monetary/Nonmonetary Method**
3. **Temporal Method**
4. **Current Rate Method**

Each method has a distinct underlying philosophy and produces different translation results. Understanding these methods is essential because:
- Different countries may use different methods
- FASB 52 uses BOTH the temporal method and current rate method depending on circumstances
- Historical context helps understand why current standards evolved

---

## 1. Current/Noncurrent Method

### Historical Context
The current/noncurrent method of foreign currency translation was **generally accepted in the United States from the 1930s until 1975**, when FASB 8 became effective.

### Underlying Philosophy
Assets and liabilities should be translated based on their **maturity**.

### Translation Rules

| Item Type | Exchange Rate Used |
|-----------|-------------------|
| **Current Assets** (maturity <= 1 year) | Current exchange rate |
| **Current Liabilities** (maturity <= 1 year) | Current exchange rate |
| **Noncurrent Assets** (maturity > 1 year) | Historical exchange rate |
| **Noncurrent Liabilities** (maturity > 1 year) | Historical exchange rate |

### Income Statement Translation

| Item Type | Exchange Rate Used |
|-----------|-------------------|
| Most revenue and expense items | Average exchange rate for the period |
| Items associated with noncurrent assets/liabilities (e.g., depreciation) | Historical rate applicable to the related balance sheet item |

### Translation Gain/Loss Effect

- A foreign subsidiary with **current assets > current liabilities** (positive net working capital):
  - **Local currency appreciates** --> Translation GAIN
  - **Local currency depreciates** --> Translation LOSS

- A foreign subsidiary with **current assets < current liabilities** (negative net working capital):
  - **Local currency appreciates** --> Translation LOSS
  - **Local currency depreciates** --> Translation GAIN

### Key Characteristics
- Simple conceptual basis (maturity)
- Long-term debt translated at historical rates (may not reflect economic reality)
- Long-term receivables translated at historical rates
- Inventory translated at current rate (as a current asset)

---

## 2. Monetary/Nonmonetary Method

### Underlying Philosophy
Accounts should be classified based on **similarity of attributes** rather than similarity of maturities. Monetary accounts share a common characteristic: their value represents a **sum of money whose currency equivalent after translation changes each time the exchange rate changes**.

### What are Monetary vs. Nonmonetary Items?

**Monetary Items**: Items that represent a fixed amount of money
- Cash
- Marketable securities
- Accounts receivable
- Notes payable (current AND long-term)
- Accounts payable
- Long-term debt

**Nonmonetary Items**: Items that do not represent a fixed monetary claim
- Inventory
- Prepaid expenses
- Fixed assets (property, plant, equipment)
- Intangible assets
- Stockholders' equity

### Translation Rules

| Item Type | Exchange Rate Used |
|-----------|-------------------|
| **All Monetary Assets** | Current exchange rate |
| **All Monetary Liabilities** | Current exchange rate |
| **All Nonmonetary Assets** | Historical exchange rate |
| **All Nonmonetary Liabilities** | Historical exchange rate |
| **Stockholders' Equity** | Historical exchange rate |

### Income Statement Translation

| Item Type | Exchange Rate Used |
|-----------|-------------------|
| Most revenue and expense items | Average exchange rate for the period |
| Items associated with nonmonetary accounts (COGS, depreciation) | Historical rate associated with the balance sheet account |

### Key Differences from Current/Noncurrent Method

| Account | Current/Noncurrent | Monetary/Nonmonetary |
|---------|-------------------|---------------------|
| Inventory | Current rate | Historical rate |
| Long-term receivables | Historical rate | Current rate |
| Long-term debt | Historical rate | Current rate |

---

## 3. Temporal Method

### Underlying Philosophy
The exchange rate used for translation should depend on **how the item is valued on the books** (i.e., the measurement basis).

### Translation Rules

| Measurement Basis | Exchange Rate Used |
|-------------------|-------------------|
| Items carried at **current value** | Current exchange rate |
| Items carried at **historical cost** | Historical exchange rate |
| Monetary items (always current value by definition) | Current exchange rate |

### Specific Applications

| Item | Typical Measurement | Exchange Rate |
|------|---------------------|---------------|
| Cash | Current value | Current |
| Receivables | Current value | Current |
| Payables | Current value | Current |
| Inventory at historical cost | Historical cost | Historical |
| Inventory at market value | Current value | Current |
| Fixed assets at historical cost | Historical cost | Historical |
| Fixed assets at fair value | Current value | Current |

### Income Statement Translation

| Item Type | Exchange Rate Used |
|-----------|-------------------|
| Most revenue and expense items | Average exchange rate for the period |
| Depreciation (if asset at historical cost) | Historical rate |
| Cost of goods sold (if inventory at historical cost) | Historical rate |

### Relationship to Monetary/Nonmonetary Method

> Since fixed assets and inventory are **usually** carried at historical costs, the temporal method and the monetary/nonmonetary method will **typically** provide the same translation.

**However**, the underlying philosophies are entirely different:
- **Monetary/Nonmonetary**: Based on the nature of the item (monetary vs. nonmonetary)
- **Temporal**: Based on the measurement basis (historical vs. current value)

### When They Differ

If a company carries inventory at **current market value** instead of historical cost:
- **Monetary/Nonmonetary**: Would still use historical rate (nonmonetary item)
- **Temporal**: Would use current rate (item valued at current value)

---

## 4. Current Rate Method

### Underlying Philosophy
The simplest approach: translate virtually everything at the **current exchange rate**.

### Translation Rules

| Item Type | Exchange Rate Used |
|-----------|-------------------|
| **All Assets** | Current exchange rate |
| **All Liabilities** | Current exchange rate |
| **Common Stock** | Historical rate (at date of issuance) |
| **Additional Paid-in Capital** | Historical rate (at date of issuance) |
| **Retained Earnings** | Calculated amount (beginning balance + additions for year) |

### The Cumulative Translation Adjustment (CTA)

A key feature of the current rate method is the **Cumulative Translation Adjustment (CTA)** account.

**Purpose**: The CTA is a "plug" equity account used to make the balance sheet balance.

**Why is it needed?**
- Under the current rate method, translation gains or losses do **NOT** go through the income statement
- Instead, they are accumulated in the CTA account on the balance sheet
- This keeps translation adjustments from affecting reported earnings

### Income Statement Translation

| Item Type | Exchange Rate Used |
|-----------|-------------------|
| Revenue and expenses | Exchange rate at the dates items are recognized |
| **Practical application** | Weighted average exchange rate for the period |

### Key Characteristics
- Simplest method to apply
- All balance sheet items (except equity) at current rate
- No impact on reported earnings from translation
- Translation effects captured in CTA equity account

---

## Comparison of Translation Methods

### Summary Table: Exchange Rates Used

| Balance Sheet Item | Current/Noncurrent | Monetary/Nonmonetary | Temporal | Current Rate |
|--------------------|-------------------|---------------------|----------|--------------|
| Cash | Current | Current | Current | Current |
| Accounts Receivable | Current | Current | Current | Current |
| Inventory (at cost) | Current | Historical | Historical | Current |
| Fixed Assets | Historical | Historical | Historical | Current |
| Accounts Payable | Current | Current | Current | Current |
| Notes Payable (current) | Current | Current | Current | Current |
| Long-term Debt | Historical | Current | Current | Current |
| Common Stock | Historical | Historical | Historical | Historical |
| Retained Earnings | Calculated | Calculated | Calculated | Calculated |

### Treatment of FX Gains/Losses

| Method | FX Gain/Loss Treatment |
|--------|----------------------|
| Current/Noncurrent | Through income statement |
| Monetary/Nonmonetary | Through income statement |
| Temporal | Through income statement |
| Current Rate | To CTA account (equity), NOT income statement |

---

## Example 10.1: Comparison of Translation Methods

### Scenario Setup

A **Swiss subsidiary** keeps its books in Swiss francs (SF). The statements are translated into **U.S. dollars** (the reporting currency of the MNC).

**Key Assumptions:**
- The subsidiary is at the end of its **first year of operation**
- **Historical exchange rate**: SF3.00/$1.00
- Both additions to retained earnings and accumulated retained earnings are SF900,000

### Scenario A: Swiss Franc APPRECIATION

The Swiss franc **appreciates** from SF3.00/$1.00 to **SF2.00/$1.00**

- Average exchange rate for period: SF2.50/$1.00
- Under temporal method: Inventory carried at current market value of SF1,800,000 (not historical value of SF1,500,000)

---

### Exhibit 10.1A: Translation After Appreciation (SF3.00 to SF2.00 = $1.00)
*All figures in 000 currency units*

#### Balance Sheet

| Account | Local Currency (SF) | Current/Noncurrent ($) | Monetary/Nonmonetary ($) | Temporal ($) | Current Rate ($) |
|---------|--------------------|-----------------------|-------------------------|--------------|-----------------|
| **Cash** | SF 2,100 | $1,050 | $1,050 | $1,050 | $1,050 |
| **Inventory** | 1,500 | 750 | 500 | 900* | 750 |
| (Current value = SF1,800) | | | | | |
| **Net Fixed Assets** | 3,000 | 1,000 | 1,000 | 1,000 | 1,500 |
| **Total Assets** | SF 6,600 | $2,800 | $2,550 | $2,950 | $3,300 |
| | | | | | |
| **Current Liabilities** | SF 1,200 | $600 | $600 | $600 | $600 |
| **Long-term Debt** | 1,800 | 600 | 900 | 900 | 900 |
| **Common Stock** | 2,700 | 900 | 900 | 900 | 900 |
| **Retained Earnings** | 900 | 700 | 150 | 550 | 360 |
| **CTA** | -- | -- | -- | -- | 540 |
| **Total Liabilities & Equity** | SF 6,600 | $2,800 | $2,550 | $2,950 | $3,300 |

*Under temporal method, inventory at market value SF1,800,000 / SF2.00 = $900,000

#### Income Statement

| Account | Local Currency (SF) | Current/Noncurrent ($) | Monetary/Nonmonetary ($) | Temporal ($) | Current Rate ($) |
|---------|--------------------|-----------------------|-------------------------|--------------|-----------------|
| **Sales Revenue** | SF 10,000 | $4,000 | $4,000 | $4,000 | $4,000 |
| **COGS** | 7,500 | 3,000 | 2,500 | 3,000 | 3,000 |
| **Depreciation** | 1,000 | 333 | 333 | 333 | 400 |
| **Net Operating Income** | 1,500 | 667 | 1,167 | 667 | 600 |
| **Income Tax (40%)** | 600 | 267 | 467 | 267 | 240 |
| **Profit After Tax** | 900 | 400 | 700 | 400 | 360 |
| **FX Gain (Loss)** | -- | 300 | (550) | 150 | -- |
| **Net Income** | 900 | 700 | 150 | 550 | 360 |
| **Dividends** | 0 | 0 | 0 | 0 | 0 |
| **Addition to Retained Earnings** | SF 900 | $700 | $150 | $550 | $360 |

#### Key Observations - Appreciation Scenario

| Method | Total Assets | FX Gain/(Loss) | Treatment |
|--------|-------------|----------------|-----------|
| Current/Noncurrent | $2,800 | $300 gain | Through income |
| Monetary/Nonmonetary | $2,550 | $(550) loss | Through income |
| Temporal | $2,950 | $150 gain | Through income |
| Current Rate | $3,300 | $540 effective gain | To CTA (equity) |

---

### Scenario B: Swiss Franc DEPRECIATION

The Swiss franc **depreciates** from SF3.00/$1.00 to **SF4.00/$1.00**

- Average exchange rate for period: SF3.50/$1.00

---

### Exhibit 10.1B: Translation After Depreciation (SF3.00 to SF4.00 = $1.00)
*All figures in 000 currency units*

#### Balance Sheet

| Account | Local Currency (SF) | Current/Noncurrent ($) | Monetary/Nonmonetary ($) | Temporal ($) | Current Rate ($) |
|---------|--------------------|-----------------------|-------------------------|--------------|-----------------|
| **Cash** | SF 2,100 | $525 | $525 | $525 | $525 |
| **Inventory** | 1,500 | 375 | 500 | 450* | 375 |
| (Current value = SF1,800) | | | | | |
| **Net Fixed Assets** | 3,000 | 1,000 | 1,000 | 1,000 | 750 |
| **Total Assets** | SF 6,600 | $1,900 | $2,025 | $1,975 | $1,650 |
| | | | | | |
| **Current Liabilities** | SF 1,200 | $300 | $300 | $300 | $300 |
| **Long-term Debt** | 1,800 | 600 | 450 | 450 | 450 |
| **Common Stock** | 2,700 | 900 | 900 | 900 | 900 |
| **Retained Earnings** | 900 | 100 | 375 | 325 | 257 |
| **CTA** | -- | -- | -- | -- | (257) |
| **Total Liabilities & Equity** | SF 6,600 | $1,900 | $2,025 | $1,975 | $1,650 |

*Under temporal method, inventory at market value SF1,800,000 / SF4.00 = $450,000

#### Income Statement

| Account | Local Currency (SF) | Current/Noncurrent ($) | Monetary/Nonmonetary ($) | Temporal ($) | Current Rate ($) |
|---------|--------------------|-----------------------|-------------------------|--------------|-----------------|
| **Sales Revenue** | SF 10,000 | $2,857 | $2,857 | $2,857 | $2,857 |
| **COGS** | 7,500 | 2,143 | 2,500 | 2,143 | 2,143 |
| **Depreciation** | 1,000 | 333 | 333 | 333 | 286 |
| **Net Operating Income** | 1,500 | 381 | 24 | 381 | 428 |
| **Income Tax (40%)** | 600 | 152 | 10 | 152 | 171 |
| **Profit After Tax** | 900 | 229 | 14 | 229 | 257 |
| **FX Gain (Loss)** | -- | (129) | 361 | 96 | -- |
| **Net Income** | 900 | 100 | 375 | 325 | 257 |
| **Dividends** | 0 | 0 | 0 | 0 | 0 |
| **Addition to Retained Earnings** | SF 900 | $100 | $375 | $325 | $257 |

#### Key Observations - Depreciation Scenario

| Method | Total Assets | FX Gain/(Loss) | Treatment |
|--------|-------------|----------------|-----------|
| Current/Noncurrent | $1,900 | $(129) loss | Through income |
| Monetary/Nonmonetary | $2,025 | $361 gain | Through income |
| Temporal | $1,975 | $96 gain | Through income |
| Current Rate | $1,650 | $(257) effective loss | To CTA (equity) |

---

## Analysis of the Examples

### Why Different Methods Produce Different Results

The key differences arise from how each method treats:

1. **Inventory**:
   - Current/Noncurrent and Current Rate: Current rate
   - Monetary/Nonmonetary: Historical rate
   - Temporal: Depends on measurement basis

2. **Long-term Debt**:
   - Current/Noncurrent: Historical rate
   - All others: Current rate

3. **Fixed Assets**:
   - Current Rate: Current rate
   - All others: Historical rate

### The Temporal Method Note

In the example, the temporal method assumes inventory is carried at **current market value** (SF1,800,000) instead of **historical value** (SF1,500,000).

> If the subsidiary carried inventory at historical value under the temporal method, both the temporal method and the monetary/nonmonetary method would translate inventory to the same value of $500,000 (SF1,500,000 / SF3.00 = $500,000).

---

## Summary: Choosing Among Methods

| Criterion | Best Method |
|-----------|-------------|
| Simplicity | Current Rate |
| Maturity focus | Current/Noncurrent |
| Nature of item focus | Monetary/Nonmonetary |
| Measurement basis focus | Temporal |
| Minimizing earnings volatility | Current Rate (CTA absorbs FX effects) |

### Current Regulatory Status

| Jurisdiction | Primary Method Used |
|--------------|-------------------|
| United States (FASB 52) | Current Rate (most cases) or Temporal (remeasurement) |
| International (IAS 21) | Similar to Monetary/Nonmonetary |
| European Union | IAS 21 |

---

## Key Formulas and Calculations

### Exchange Rate Notation

Throughout this chapter:
- **Current Rate**: Exchange rate at the balance sheet date
- **Historical Rate**: Exchange rate when the item was first recorded
- **Average Rate**: Appropriately weighted average rate for the period

### Translation Calculation

```
Translated Amount = Foreign Currency Amount / Exchange Rate
```

Example: SF2,100,000 cash at SF2.00/$1.00 = $1,050,000

### FX Gain/Loss Under Current Rate Method

Under the current rate method, the CTA effectively captures the FX gain or loss:

```
CTA = Balancing amount needed to make Assets = Liabilities + Equity
```

---

*Previous: [01 - Introduction and Definition](01-introduction-and-definition.md)*

*Next: [03 - FASB Standards](03-fasb-standards.md)*
