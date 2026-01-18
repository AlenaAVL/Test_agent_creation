# 05 - Banker's Acceptance (B/A)

## Definition

A **banker's acceptance (B/A)** is a negotiable money market instrument created when an importer's bank accepts a time draft. It represents the bank's unconditional promise to pay the face value at maturity.

### Key Characteristics
- **Negotiable**: Can be bought and sold in secondary market
- **Money market instrument**: Short-term (typically 30-180 days)
- **Bank obligation**: The accepting bank is primarily liable
- **Credit quality**: B/As trade at rates similar to negotiable CDs

---

## Creation of a Banker's Acceptance

### The Transformation Process

```
TIME DRAFT (Exporter's order to pay)
            |
            v
Presented to importer's bank with L/C documents
            |
            v
Bank examines documents against L/C
            |
            v
If compliant, bank "ACCEPTS" the draft:
- Writes "ACCEPTED" across the face
- Adds acceptance date
- Authorized officer signs
            |
            v
BANKER'S ACCEPTANCE (Bank's promise to pay)
```

### Before vs. After Acceptance

| Aspect | Time Draft | Banker's Acceptance |
|--------|------------|---------------------|
| **Obligor** | Importer | Accepting bank |
| **Credit quality** | Unknown buyer | Known bank |
| **Negotiability** | Limited | Active secondary market |
| **Pricing** | N/A | Based on money market rates |

---

## Payment Options for the Exporter

After a B/A is created, the exporter has several options:

### Option 1: Hold to Maturity
- Wait until maturity date
- Present B/A to accepting bank for payment
- Receive face value minus acceptance commission
- **Best if**: Exporter has sufficient liquidity and low opportunity cost

### Option 2: Discount with Importer's Bank
- Sell B/A immediately to the accepting bank
- Receive discounted amount (face value minus commission minus discount)
- **Best if**: Exporter needs immediate funds

### Option 3: Sell in Money Market
- Sell B/A to money market investor
- Price based on current B/A market rates
- May sell immediately or later before maturity
- **Best if**: Market rate is favorable

### Option 4: Exporter's Bank Holds as Investment
- Exporter's bank keeps B/A
- Pays exporter discounted equivalent immediately
- Bank earns spread at maturity

---

## Pricing and Calculations

### Key Variables

| Variable | Description | Typical Value |
|----------|-------------|---------------|
| **Face Value** | Amount stated on B/A | Transaction amount |
| **Days to Maturity** | Time until payment due | 30-180 days |
| **Acceptance Commission** | Bank's fee for accepting | 0.5% - 2.0% annually |
| **B/A Discount Rate** | Market rate for B/As | Similar to CD rates |

### Important Note: 360-Day Year Convention
Bank discount calculations use a **360-day year** (banker's year), while bond equivalent yield uses a **365-day year**.

---

## Formulas

### 1. Acceptance Commission

```
Commission = Face Value × Commission Rate × (Days / 360)
```

### 2. Amount Received if Holding to Maturity

```
Amount = Face Value × [1 - (Commission Rate × Days / 360)]
```

### 3. Amount Received if Discounting B/A

```
Amount = Face Value × [1 - ((B/A Rate + Commission Rate) × Days / 360)]
```

### 4. Bond Equivalent Yield (BEY)

```
BEY = (Face Value / Purchase Price - 1) × (365 / Days)
```

---

## Example 20.1: Cost Analysis of a Banker's Acceptance

### Given Information
- **Face amount**: $1,000,000
- **Term**: 60 days
- **Acceptance commission**: 1.5% (annual rate)
- **B/A market rate**: 5.25% (discount rate)

---

### Scenario A: Exporter Holds B/A to Maturity

**Step 1**: Calculate the acceptance commission
```
Commission = $1,000,000 × 0.015 × (60/360)
Commission = $1,000,000 × 0.015 × 0.1667
Commission = $2,500
```

**Step 2**: Calculate amount received at maturity
```
Amount = $1,000,000 × [1 - (0.015 × 60/360)]
Amount = $1,000,000 × [1 - 0.0025]
Amount = $1,000,000 × 0.9975
Amount = $997,500
```

**Result**: Exporter receives **$997,500** at maturity.

---

### Scenario B: Exporter Discounts B/A with Importer's Bank

**Step 1**: Calculate combined discount rate
```
Total Rate = B/A Rate + Commission Rate
Total Rate = 5.25% + 1.50% = 6.75%
```

**Step 2**: Calculate amount received
```
Amount = $1,000,000 × [1 - (0.0675 × 60/360)]
Amount = $1,000,000 × [1 - 0.01125]
Amount = $1,000,000 × 0.98875
Amount = $988,750
```

**Result**: Exporter receives **$988,750** immediately.

---

### Analysis for the Bank

**Bank's investment**: $988,750 (paid to exporter)
**Bank's return**: $1,000,000 (collected at maturity)

**Bond Equivalent Yield for Bank**:
```
BEY = ($1,000,000 / $988,750 - 1) × (365/60)
BEY = (1.01138 - 1) × 6.0833
BEY = 0.01138 × 6.0833
BEY = 6.92%
```

**Result**: Bank earns **6.92%** bond equivalent yield.

---

### Analysis for the Exporter

**Key insight**: The acceptance commission is paid regardless of whether the exporter holds or discounts. Therefore, it is **not marginal** to the discount decision.

**Relevant comparison**:
- Receive $988,750 now, OR
- Receive $997,500 in 60 days

**Bond Equivalent Yield from Discounting**:
```
BEY = ($997,500 / $988,750 - 1) × (365/60)
BEY = (1.00885 - 1) × 6.0833
BEY = 0.00885 × 6.0833
BEY = 5.38%
```

**Effective Annual Rate**:
```
EAR = (1 + 0.0538 × 60/365)^(365/60) - 1
EAR ≈ 5.5%
```

---

### Decision Rule

**Should the exporter discount the B/A?**

| Exporter's Opportunity Cost | Decision | Rationale |
|---------------------------|----------|-----------|
| **> 5.38%** (or 5.5% EAR) | **Discount now** | Better return elsewhere |
| **< 5.38%** (or 5.5% EAR) | **Hold to maturity** | B/A provides better return |

---

## Complete Calculation Summary

| Scenario | Amount Received | When | Effective Return |
|----------|----------------|------|-----------------|
| Hold to maturity | $997,500 | Day 60 | Commission cost only |
| Discount with bank | $988,750 | Day 0 | 5.38% BEY to wait |
| Sell in money market | Market price | Any day | Depends on rates |

---

## B/A Market Characteristics

### Why B/As are Attractive Investments

| Feature | Benefit |
|---------|---------|
| **Bank guarantee** | Low default risk |
| **Short maturity** | High liquidity |
| **Secondary market** | Easy to buy/sell |
| **Competitive yields** | Similar to CDs |
| **Trade-related** | Self-liquidating |

### Typical B/A Maturities

| Maturity | Common Use |
|----------|------------|
| 30 days | Quick turnaround trades |
| 60 days | Standard credit period |
| 90 days | Common for imports |
| 120 days | Longer production cycles |
| 180 days | Maximum typical term |

**Note**: B/As are only short-term financing instruments (max ~180 days). For longer terms, forfaiting is used.

---

## Comparing B/A Rates with Other Money Market Instruments

| Instrument | Typical Spread vs. T-Bills | Reason |
|------------|---------------------------|--------|
| **T-Bills** | Base rate | Risk-free |
| **Commercial Paper** | +10-50 bps | Corporate credit |
| **Banker's Acceptances** | +10-30 bps | Bank credit (low risk) |
| **Negotiable CDs** | +10-30 bps | Bank credit |

---

## Who Bears What Risk?

### After B/A Creation

| Party | Risk Exposure |
|-------|--------------|
| **Accepting Bank** | Primary obligor - must pay at maturity |
| **Importer** | Must reimburse bank via promissory note |
| **Exporter** | Minimal - holds bank's promise to pay |
| **Money Market Investor** | Bank credit risk only |

### In Case of Importer Default

1. Bank **still must pay** B/A holder at maturity
2. Bank seeks recourse against importer
3. Importer's credit line is affected
4. Bank may have security interest in goods

---

## Advantages and Disadvantages

### For Exporters

| Advantage | Disadvantage |
|-----------|-------------|
| Payment assured by bank | Commission cost |
| Liquidity option (can discount) | Discount if need early funds |
| Eliminates buyer credit risk | Documentation requirements |

### For Importers

| Advantage | Disadvantage |
|-----------|-------------|
| Deferred payment (credit period) | Must qualify for bank credit |
| Known financing cost | Ties up credit line |
| Facilitates trade relationships | Promissory note obligation |

### For Banks

| Advantage | Disadvantage |
|-----------|-------------|
| Fee income (commission) | Credit exposure to importer |
| Relationship building | Capital requirements |
| May earn spread if holds B/A | Processing costs |

---

## Connection to Chapter 11: International Banking

B/As are an important component of the money market discussed in Chapter 11:

- **Short-term financing**: B/As complement other money market instruments
- **Bank operations**: Creating and dealing in B/As is core banking activity
- **Correspondent banking**: B/As flow through international bank networks
- **Liquidity management**: Banks use B/As for portfolio management

---

## Practical Considerations

### When B/As Are Most Useful

1. **Importer needs credit**: Cannot pay cash immediately
2. **Parties don't know each other**: Bank intermediation needed
3. **Short-term trade**: Maturity matches goods' turnover
4. **Exporter wants liquidity**: Option to discount

### When B/As Are Less Suitable

1. **Long credit periods**: Over 180 days (use forfaiting)
2. **Very small transactions**: Fixed costs disproportionate
3. **Established relationships**: Open account may suffice
4. **High-frequency trades**: Revolving L/C more efficient

---

## Key Takeaways

1. **B/A is created** when bank accepts a time draft
2. **Bank's credit** replaces importer's credit
3. **Exporter has options**: Hold, discount, or sell
4. **Commission is fixed**: Paid regardless of discount decision
5. **Discount decision**: Based on opportunity cost comparison
6. **Maturity limit**: 30-180 days (short-term only)
7. **Money market instrument**: Active secondary market exists

---

## Quick Reference: Key Formulas

| Formula | Purpose |
|---------|---------|
| `Commission = FV × Rate × (Days/360)` | Calculate acceptance fee |
| `Maturity Amount = FV × [1 - (Comm Rate × Days/360)]` | If holding to maturity |
| `Discount Amount = FV × [1 - ((BA Rate + Comm) × Days/360)]` | If discounting |
| `BEY = (FV/Price - 1) × (365/Days)` | Bond equivalent yield |

---

*Previous: [04-time-draft-bill-of-lading.md](04-time-draft-bill-of-lading.md)*

*Next: [06-forfaiting.md](06-forfaiting.md) - Medium-Term Trade Financing*
