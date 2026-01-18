# Managing Translation Exposure

## Overview

This section addresses the practical aspects of managing translation exposure, including:
- The relationship between translation and transaction exposure
- Hedging techniques: balance sheet hedge and derivatives hedge
- The relationship between translation and operating exposure
- Practical considerations for exposure management

---

## Translation Exposure versus Transaction Exposure

### Key Relationship

Some items that are a source of **transaction exposure** are also a source of **translation exposure**, and some are not.

### What Creates Transaction Exposure?

Transaction exposure arises from:
- Receivables denominated in a currency **other than** the entity's functional currency
- Payables denominated in a currency **other than** the entity's functional currency
- Cash holdings denominated in a foreign currency

---

## Exhibit 10.8: Transaction Exposure Report

### Centralia Corporation and Its Mexican and Spanish Affiliates
**December 31, 2019**

| Affiliate | Amount | Account | Translation Exposure? |
|-----------|--------|---------|:--------------------:|
| Parent | CD200,000 | Cash | **Yes** |
| Parent | Ps3,000,000 | Accounts Receivable | **No** |
| Spanish | SF375,000 | Notes Payable | **Yes** |

### Analysis of Each Item

#### 1. CD200,000 Cash Deposit (Parent)

| Type | Analysis |
|------|----------|
| **Transaction Exposure** | Yes - if the Canadian dollar depreciates, the deposit will be worth less once converted to U.S. dollars |
| **Translation Exposure** | Yes - for the **same reason** it is a transaction exposure |

#### 2. Ps3,000,000 Accounts Receivable (Parent from Mexican Affiliate)

| Type | Analysis |
|------|----------|
| **Transaction Exposure** | Yes - the parent will receive pesos that must be converted to dollars |
| **Translation Exposure** | **No** - because of the **netting of intracompany payables and receivables** in consolidation |

#### 3. SF375,000 Notes Payable (Spanish Affiliate to Swiss Bank)

| Type | Analysis |
|------|----------|
| **Transaction Exposure** | Yes - the Spanish affiliate must pay Swiss francs |
| **Translation Exposure** | Yes - the SF-denominated liability appears in the translation exposure report |

---

## The Fundamental Conflict

### Cannot Eliminate Both Exposures

> It is, generally, **not possible to eliminate both translation and transaction exposure**.

### Possible Outcomes

| Scenario | Translation | Transaction |
|----------|-------------|-------------|
| Eliminate translation exposure | Eliminated | May be created |
| Eliminate transaction exposure | May be created | Eliminated |
| Eliminate both | Sometimes possible, often not |

### Which Exposure is More Important?

> Since **transaction exposure involves real cash flows**, we believe it should be considered the **more important** of the two.

**Rationale**:
- Transaction exposure affects actual cash flows that will be realized
- Translation exposure has no direct effect on reporting currency cash flows
- Translation will only have a realizable effect on net investment upon sale or liquidation of assets

### Practitioner Evidence

Marshall (2000) surveyed exchange risk management practices of U.K., U.S., and Asia Pacific multinational firms:

| Exposure Type | % Placing "Significant" or "Most" Emphasis |
|---------------|:------------------------------------------:|
| Transaction Exposure | **83%** |
| Translation Exposure | **37%** |

---

## Reducing Both Exposures: Centralia Example

### Steps to Reduce Transaction Exposure

Centralia Corporation and its affiliates can take measures to reduce transaction exposure that **simultaneously** reduce translation exposure:

| Step | Action | Transaction Effect | Translation Effect |
|------|--------|-------------------|-------------------|
| 1 | Parent converts CD deposits to USD | Eliminates CD transaction exposure | Eliminates CD translation exposure |
| 2 | Parent requests payment of Ps3,000,000 from Mexican affiliate | Eliminates Ps transaction exposure | Reduces Ps net exposure |
| 3 | Spanish affiliate pays off SF375,000 loan | Eliminates SF transaction exposure | Eliminates SF translation exposure |

---

## Exhibit 10.9: Revised Translation Exposure Report

### After Taking Steps to Reduce Transaction Exposure
**December 31, 2019** (in 000 currency units)

| Account | Canadian Dollar (CD) | Mexican Peso (Ps) | Euro (EUR) | Swiss Franc (SF) |
|---------|--------------------:|------------------:|-----------:|-----------------:|
| **ASSETS** | | | | |
| Cash | CD 0 | Ps 3,000 | EUR 550 | SF 0 |
| Accounts Receivable | 0 | 9,000 | 1,045 | 0 |
| Inventory | 0 | 15,000 | 1,650 | 0 |
| Net Fixed Assets | 0 | 46,000 | 4,400 | 0 |
| **Exposed Assets** | **CD 0** | **Ps 73,000** | **EUR 7,645** | **SF 0** |
| | | | | |
| **LIABILITIES** | | | | |
| Accounts Payable | CD 0 | Ps 7,000 | EUR 1,364 | SF 0 |
| Notes Payable | 0 | 17,000 | 935 | 0 |
| Long-term Debt | 0 | 27,000 | 3,520 | 0 |
| **Exposed Liabilities** | **CD 0** | **Ps 51,000** | **EUR 5,819** | **SF 0** |
| | | | | |
| **NET EXPOSURE** | **CD 0** | **Ps 22,000** | **EUR 1,826** | **SF 0** |

### Comparison: Before and After

| Currency | Net Exposure Before | Net Exposure After | Change |
|----------|-------------------:|------------------:|-------:|
| Canadian Dollar | CD 200 | CD 0 | Eliminated |
| Mexican Peso | Ps 25,000 | Ps 22,000 | Reduced |
| Euro | EUR 2,101 | EUR 1,826 | Reduced |
| Swiss Franc | (SF 375) | SF 0 | Eliminated |

---

## Hedging Translation Exposure

After taking the steps above, there is still considerable translation exposure with respect to:
- Mexican peso (Ps22,000,000)
- Euro (EUR1,826,000)

### Two Methods for Hedging Remaining Exposure

If one desires to attempt to control accounting changes in the historical value of net investment:

1. **Balance Sheet Hedge**
2. **Derivatives Hedge**

---

## Balance Sheet Hedge

### Fundamental Concept

> Translation exposure is **not entity specific**; rather, it is **currency specific**.

The source of translation exposure is a **mismatch** of net assets and net liabilities denominated in the same currency.

### How It Works

A **balance sheet hedge** eliminates the mismatch by matching exposed assets with exposed liabilities in the same currency.

### Euro Example

From Exhibit 10.9:
- Net euro exposure = EUR1,826,000 (more exposed assets than liabilities)

**To Create a Perfect Hedge**:
- The Spanish affiliate, **OR**
- The parent firm, **OR**
- The Mexican affiliate

...would need to have **EUR1,826,000 more liabilities** (or less assets) denominated in euros.

### Result of Perfect Balance Sheet Hedge

- Net exposure = 0
- A change in the EUR/$ exchange rate would have **no effect** on the consolidated balance sheet
- The change in value of euro-denominated assets would **completely offset** the change in value of euro-denominated liabilities

### Practical Implementation

| Method | Example |
|--------|---------|
| Increase euro liabilities | Borrow in euros |
| Decrease euro assets | Convert euro cash to another currency |
| Restructure financing | Replace non-euro debt with euro debt |

### Critical Warning

> If the parent firm or the Mexican affiliate increased its liabilities through euro-denominated borrowings to affect the balance sheet hedge, it would **simultaneously be creating transaction exposure** in the euro, if the new liability could not be covered from euro cash flows generated by the Spanish affiliate.

---

## Derivatives Hedge

### The Challenge

From Exhibit 10.6, a depreciation from EUR1.1000/$1.00 to EUR1.1786/$1.00 would create a paper loss of stockholders' equity equal to **$127,377**.

From the revised exposure (Exhibit 10.9), the same depreciation would result in an equity loss of **$110,704**.

### Using Forward Contracts

A derivative product, such as a **forward contract**, can be used to **attempt** to hedge this potential loss.

### Important Caveat

> We use the word "attempt" because as the following example demonstrates, using a derivatives hedge to control translation exposure really involves **speculation** about foreign exchange rate changes.

---

## Example 10.2: Hedging Translation Exposure with a Forward Contract

### Setup

| Parameter | Value |
|-----------|-------|
| Potential translation loss | $110,704 |
| Forward rate (coinciding with consolidation date) | EUR1.1393/$1.00 |
| Expected spot rate on consolidation date | EUR1.1786/$1.00 |

### Calculating the Forward Position

**Formula**:
```
                    Potential translation loss
Forward contract position = ─────────────────────────────────────────────────────────────
                           F(reporting/functional) - Expected[S(reporting/functional)]
```

**Calculation**:
```
                         $110,704
Forward position = ────────────────────────────────────── = EUR3,782,468
                   1/(EUR1.1393/$1.00) - 1/(EUR1.1786/$1.00)
```

**Detailed Calculation**:
```
1/1.1393 = $0.87775/EUR (forward rate in $/EUR)
1/1.1786 = $0.84847/EUR (expected spot rate in $/EUR)
Difference = $0.02928/EUR

$110,704 / $0.02928 = EUR3,782,468
```

### How the Hedge Works

| Step | Action | Amount |
|------|--------|--------|
| 1 | **Sell** EUR3,782,468 forward | At F = EUR1.1393/$1.00 |
| 2 | On settlement date, **buy** EUR3,782,468 spot | At expected S = EUR1.1786/$1.00 |
| 3 | **Deliver** EUR3,782,468 under forward contract | Receive dollars |

### Profit Calculation

| Item | Calculation | Amount |
|------|-------------|-------:|
| Cost of purchasing EUR at expected spot | EUR3,782,468 / EUR1.1786/$1.00 | $3,209,289 |
| Proceeds from forward delivery | EUR3,782,468 / EUR1.1393/$1.00 | $3,319,993 |
| **Profit from hedge** | $3,319,993 - $3,209,289 | **$110,704** |

### The Offset

If everything goes as expected:
- Translation loss from euro depreciation: -$110,704
- Profit from forward hedge: +$110,704
- **Net effect on equity: $0**

---

## The Speculation Problem

### Why This is Speculation

> Note, however, that the hedge will **not provide a certain outcome** because the size of the forward position is based on the **expected future spot rate**.

### Consequences

1. The forward position taken in euros is actually a **speculative position**
2. If the realized spot rate turns out to be **less than EUR1.1393/$1.00**, a **loss** from the forward position will result
3. The hedging procedure **violates** the hypothesis of the forward rate being the market's unbiased predictor of the future spot rate

### Scenario Analysis

| Realized Spot Rate | Forward Position Result | Translation Result | Net Effect |
|-------------------|------------------------|-------------------|------------|
| EUR1.1786 (as expected) | Profit | Loss | Offset |
| < EUR1.1393 | **Loss** | Loss (smaller) | **Double loss** |
| > EUR1.1786 | Profit (larger) | Gain | **Double gain** |
| EUR1.1393 | Zero | Loss (smaller) | Net loss |

---

## FASB 133: Accounting for Derivatives and Hedging

### Overview

In 1998, **FASB 133** was issued, establishing accounting and reporting standards for:
- Derivative instruments
- Hedging activities

### Key Requirements

| Requirement | Description |
|-------------|-------------|
| Clear link | Company must identify a clear link between an exposure and a derivative instrument |
| Acceptable hedge | Clarifies which transactions qualify as an acceptable hedge |
| Unexpected gains/losses | Specifies how to treat unexpected gain or loss if hedge is not effective |
| Documentation | Firm must document the **effectiveness** of its hedge transactions |

### Treatment of Gains and Losses

| Hedge Effectiveness | Treatment |
|--------------------|-----------|
| **Large gains/losses** from ineffective hedging | Recorded in **current income** |
| **Small gains/losses** from lack of perfect (but effective) hedging | Posted to **Other Comprehensive Income (OCI)** (an equity account) |

### Before vs. After FASB 133

| Aspect | Before FASB 133 (under FASB 52) | After FASB 133 |
|--------|--------------------------------|----------------|
| Imprecise hedge gains/losses | Might be posted to CTA account | Modified treatment |
| Effective hedge results | To CTA | Consolidated with CTA in OCI |
| Ineffective hedge results | Might be in CTA | Flow through current earnings on income statement |

### Application to Example 10.2

If everything goes as expected (i.e., the "hedge" produces effective results):
- The gain from the derivatives hedge will **fully offset** the translation loss
- Result: Cumulative translation adjustment of **zero**

---

## Translation Exposure versus Operating Exposure

### The Paper Loss Reality

An unhedged depreciation in the euro will result in an **equity loss**. However:

> Such a loss would only be a **paper loss**. It would not have any direct effect on reporting currency cash flows.

### When It Becomes Real

It would only have a **realizable effect** on net investment in the MNC if:
- The affiliate's assets were **sold**, OR
- The affiliate's assets were **liquidated**

### Operating Effects May Be Favorable

As discussed in Chapter 9 (Operating Exposure), a currency depreciation may have **favorable operating effects**:

| Potential Benefit | Explanation |
|------------------|-------------|
| Higher sales prices | Prices of imported competitive goods are now relatively higher |
| Stable costs | If costs do not rise proportionately |
| Stable demand | If unit demand remains the same |
| **Result** | Operating profit from currency depreciation |

### The Substantive vs. Cosmetic Distinction

> It is **substantive** issues such as these, which result in realizable changes in operating profit, that management should concern itself with.

---

## Practical Guidance: Prioritizing Exposure Management

### The Trade-off

Since it is generally not possible to eliminate both translation and transaction exposure:

> It is more logical to **effectively manage transaction exposure**, even at the expense of translation exposure.

### Rationale

| Factor | Transaction Exposure | Translation Exposure |
|--------|---------------------|---------------------|
| Cash flow impact | Direct and immediate | No direct impact |
| Realizability | Upon settlement of transaction | Only upon sale/liquidation |
| Certainty | Contractual amounts known | Uncertain paper amounts |
| Management priority | **Higher** | **Lower** |

### Key Insight

> The financial manager would not want to **legitimately create transaction exposure** at the expense of minimizing or eliminating translation exposure.

---

## Summary: Managing Translation Exposure

### Decision Framework

```
Step 1: Identify all sources of transaction and translation exposure
        |
        v
Step 2: Recognize overlap and conflicts between exposures
        |
        v
Step 3: Prioritize transaction exposure management
        |
        v
Step 4: Evaluate remaining translation exposure
        |
        v
Step 5: If significant, consider:
        |
        +---> Balance Sheet Hedge
        |     (Match exposed assets with liabilities)
        |     Warning: May create transaction exposure
        |
        +---> Derivatives Hedge
              (Use forwards/options)
              Warning: Involves speculation
```

### Key Takeaways

1. **Transaction exposure is more important** than translation exposure
2. **Balance sheet hedges** eliminate currency mismatch but may create transaction exposure
3. **Derivatives hedges** involve speculation about future exchange rates
4. **FASB 133** requires documentation and specifies treatment of hedge effectiveness
5. **Operating exposure** may offset translation exposure effects
6. **Paper losses** from translation may not reflect economic reality
7. **Management should focus** on substantive cash flow effects, not cosmetic accounting effects

---

*Previous: [04 - FASB 52 Mechanics and Case Application](04-fasb52-mechanics-and-case.md)*

*Next: [06 - Empirical Analysis and Chapter Summary](06-empirical-analysis-and-summary.md)*
