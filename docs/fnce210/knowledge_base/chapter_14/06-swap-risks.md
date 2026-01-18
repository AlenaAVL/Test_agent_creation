# Risks of Interest Rate and Currency Swaps

## Overview

While swaps are powerful tools for managing financial risk, swap dealers and counterparties face their own set of risks. This section examines the major categories of risk in the swap market: interest rate risk, basis risk, exchange rate risk, credit risk, mismatch risk, and sovereign risk. Understanding these risks is essential for both practitioners who manage swap portfolios and users who enter into swap transactions.

---

## Types of Swap Risk

### Summary of Major Risks

| Risk Type | Description | Primary Concern |
|-----------|-------------|-----------------|
| **Interest Rate Risk** | Unfavorable rate movements before hedging | Swap dealers |
| **Basis Risk** | Floating rates not perfectly correlated | Swap dealers, counterparties |
| **Exchange Rate Risk** | FX movements during position building | Swap dealers |
| **Credit Risk** | Counterparty default | All parties |
| **Mismatch Risk** | Difficulty finding exact offsetting swap | Swap dealers |
| **Sovereign Risk** | Government restrictions on currency | All parties |

---

## 1. Interest Rate Risk

### Definition

**Interest rate risk** refers to the risk of interest rates changing unfavorably **before** the swap bank can lay off (hedge) with an opposing counterparty the other side of a swap entered into with a counterparty.

### How It Arises

When a swap dealer enters into a swap:
1. Dealer takes a position with first counterparty
2. Seeks to find an offsetting counterparty
3. During this time, rates may move adversely

### Example

**Reference**: Interest rate swap from Exhibit 14.4

**Original Swap Bank Position**:
- Receives 10.50% from Company B
- Pays LIBOR to Company B
- **Net**: Long fixed rate, short floating rate

**Intended Offset with Bank A**:
- Pay 10.375% to Bank A
- Receive LIBOR from Bank A
- **Net**: Short fixed rate, long floating rate
- **Spread**: 0.125%

**What Could Go Wrong**:

| Scenario | Impact on Swap Bank |
|----------|-------------------|
| Fixed rates **rise** by 0.50% before finding Bank A | Bank A demands 10.875% instead of 10.375% |
| Spread becomes | 10.50% - 10.875% = **-0.375%** (loss) |

**Result**: The swap becomes **unprofitable** for the swap bank.

### Managing Interest Rate Risk

Swap dealers manage interest rate risk through:

| Method | Description |
|--------|-------------|
| **Hedging with futures** | Use Eurodollar or Treasury futures |
| **Dynamic hedging** | Continuously adjust hedge positions |
| **Portfolio management** | Offset positions across swap book |
| **Duration matching** | Match duration of assets and liabilities |
| **Position limits** | Cap unhedged exposure |

### Quantifying Interest Rate Risk

The potential loss from interest rate movements is typically:
- **2-4% of notional principal** for adverse rate moves
- Varies with swap tenor (longer = more sensitive)
- Depends on interest rate volatility

---

## 2. Basis Risk

### Definition

**Basis risk** refers to a situation where the floating rates of the two counterparties are **not pegged to the same index**. The difference between the indexes is called the **basis**.

### How It Arises

```
Swap Bank Position:
- Receives LIBOR from Counterparty A
- Pays T-bill rate to Counterparty B

If T-bill rate > LIBOR, swap bank loses money
```

### Example

**Scenario**:
- Counterparty A: FRNs pegged to **LIBOR**
- Counterparty B: FRNs pegged to **T-bill rate**
- Swap bank intermediates between them

**When Basis Risk Materializes**:

| LIBOR | T-bill Rate | Basis | Swap Bank Impact |
|-------|-------------|-------|------------------|
| 5.00% | 4.80% | -0.20% | Profits |
| 5.00% | 5.00% | 0.00% | Neutral |
| 5.00% | 5.30% | +0.30% | **Loses** |

When the T-bill rate substantially exceeds LIBOR:
- Swap bank receives LIBOR (5.00%)
- Pays T-bill rate (5.30%)
- **Net loss**: 0.30%

### Common Sources of Basis Risk

| Index 1 | Index 2 | Typical Basis Behavior |
|---------|---------|----------------------|
| LIBOR | T-bill rate | Variable; T-bills often lower |
| 3-month LIBOR | 6-month LIBOR | Usually positive yield curve spread |
| Prime rate | LIBOR | Prime typically above LIBOR |
| SOFR | LIBOR | Transition basis during LIBOR phase-out |

### Managing Basis Risk

| Method | Description |
|--------|-------------|
| **Exact matching** | Use same index for both sides |
| **Basis swaps** | Hedge residual basis exposure |
| **Spread limits** | Monitor and limit basis exposure |
| **Historical analysis** | Understand typical basis behavior |

---

## 3. Exchange Rate Risk

### Definition

**Exchange rate risk** refers to the risk the swap bank faces from **fluctuating exchange rates** during the time it takes to lay off a currency swap with an opposing counterparty.

### How It Arises

In a currency swap:
1. Dealer agrees to swap with first counterparty at current FX rate
2. Seeks offsetting counterparty
3. Exchange rate may move before offset is found

### Example

**Initial Position**:
- Swap bank agrees to receive EUR 40,000,000
- Pay $52,000,000 at rate $1.30/EUR

**Before Finding Offset**:
- Euro depreciates to $1.25/EUR
- EUR 40,000,000 now worth only $50,000,000
- Swap bank locked into paying $52,000,000

**Loss**: $2,000,000 on principal exchange

### Managing Exchange Rate Risk

| Method | Description |
|--------|-------------|
| **FX hedging** | Use forward contracts to hedge FX exposure |
| **Quick execution** | Minimize time between counterparties |
| **Matched book** | Find both counterparties simultaneously |
| **Position limits** | Cap unhedged FX exposure |
| **Correlation analysis** | Understand interest rate/FX relationships |

---

## 4. Credit Risk (Default Risk)

### Definition

**Credit risk** refers to the probability that a counterparty, or even the swap bank itself, will **default** on its obligations.

### Important Distinction

The credit exposure in a swap is **NOT** the notional principal. It is only:
- The **net present value difference** between payment streams
- Typically **2-4% of notional** for interest rate swaps
- Can be larger for currency swaps (due to FX movements)

### Credit Exposure Over Swap Life

```
Credit
Exposure
    ^
    |      /\
    |     /  \
    |    /    \
    |   /      \
    |  /        \
    | /          \
    |/            \
    +----------------> Time
    Inception  Mid-Life  Maturity
```

**Pattern**:
- Zero at inception (equal values)
- Increases as rates/FX move
- Peaks at mid-life
- Declines toward maturity (fewer payments remaining)

### Credit Risk Mitigation

#### Pre-Financial Crisis

- Bilateral counterparty credit assessment
- Credit limits by counterparty
- Master netting agreements (ISDA)
- Credit triggers for early termination

#### Post-Financial Crisis

| Feature | Description |
|---------|-------------|
| **Central clearing** | CCP stands between counterparties (interest rate swaps) |
| **Initial margin** | Collateral deposited at inception |
| **Variation margin** | Daily mark-to-market settlement |
| **Credit support annex** | Standardized collateral arrangements |

### Central Clearing for Swaps

**Currently Required**: Interest rate swaps (in most jurisdictions)
**Not Currently Required**: Currency swaps

The central counterparty (CCP):
- Guarantees both sides of the swap
- Collects margin from both parties
- Manages default process if counterparty fails

---

## 5. Mismatch Risk

### Definition

**Mismatch risk** refers to the difficulty of finding an **exact opposite match** for a swap the bank has agreed to take.

### Sources of Mismatch

| Dimension | Issue |
|-----------|-------|
| **Principal size** | Counterparties may need different amounts |
| **Maturity dates** | Different loan terms |
| **Payment dates** | Different debt service schedules |
| **Day count conventions** | 30/360 vs. Actual/365 |
| **Reset frequencies** | 3-month vs. 6-month LIBOR |
| **Currencies** | Less common currency pairs |

### Example

**First Counterparty Request**:
- $25 million notional
- 7-year maturity
- Quarterly payments
- 30/360 day count

**Available Offsetting Counterparty**:
- $20 million notional
- 5-year maturity
- Semiannual payments
- Actual/365 day count

**Residual Exposures**:
- $5 million unmatched notional
- 2 years unmatched maturity
- Payment frequency mismatch
- Day count mismatch

### Managing Mismatch Risk

| Method | Description |
|--------|-------------|
| **Warehousing** | Hold unmatched positions until offset found |
| **Partial hedging** | Use futures/other instruments for residual |
| **Standardization** | Encourage standard terms |
| **Portfolio approach** | Offset across multiple swaps |
| **Synthetic matching** | Combine multiple smaller swaps |

---

## 6. Sovereign Risk

### Definition

**Sovereign risk** refers to the probability that a **country will impose exchange restrictions** on a currency involved in a swap.

### Types of Sovereign Restrictions

| Restriction | Impact |
|-------------|--------|
| **Capital controls** | Cannot transfer currency across borders |
| **Exchange restrictions** | Cannot convert currency |
| **Forced redenomination** | Currency replaced with new currency |
| **Transfer moratorium** | Temporary halt to payments |
| **Nationalization** | Government seizes foreign assets |

### Impact on Swaps

If exchange restrictions are imposed:
- Counterparty may be **unable** to fulfill obligations
- Even if willing to pay, **cannot** execute transfers
- Swap may need to be terminated early

### Example

A counterparty in Country X:
- Owes USD payments under currency swap
- Government imposes capital controls
- Cannot convert local currency to USD
- Cannot transfer USD out of country
- Swap obligations cannot be met

### Managing Sovereign Risk

| Method | Description |
|--------|-------------|
| **Country limits** | Cap exposure to any single country |
| **Currency diversification** | Spread across multiple currencies |
| **Termination provisions** | Contract clauses for political events |
| **Political risk insurance** | Coverage for sovereign actions |
| **Offshore structures** | Use entities outside restricted jurisdictions |

### Swap Termination Provisions

When sovereign risk materializes, contracts typically include provisions for:
- **Early termination** of the swap
- **Calculation of termination payment** based on market values
- **Close-out netting** across multiple swaps

---

## Risk Management Framework

### Swap Dealer Risk Management

| Risk | Measurement | Mitigation |
|------|-------------|------------|
| Interest Rate | Duration, DV01, VaR | Hedging, limits |
| Basis | Historical correlation | Matching, basis swaps |
| Exchange Rate | FX delta, VaR | FX hedging, limits |
| Credit | Potential Future Exposure | Margin, netting, CCP |
| Mismatch | Gap analysis | Warehousing, portfolio |
| Sovereign | Country ratings | Limits, diversification |

### Counterparty Risk Management

For end-users entering swaps:

| Action | Purpose |
|--------|---------|
| **Choose reputable dealer** | Reduce dealer default risk |
| **Understand collateral terms** | Know margin requirements |
| **Monitor mark-to-market** | Track swap value |
| **Review termination events** | Understand early exit triggers |
| **Diversify counterparties** | Avoid concentration |

---

## Quantifying Credit Exposure

### Potential Future Exposure (PFE)

PFE estimates the **maximum expected credit exposure** at a future date:

```
PFE = Current MTM + Add-on for potential future increase
```

### Credit Exposure Factors

For regulatory capital purposes, typical add-on factors:

| Residual Maturity | Interest Rate Swap | Currency Swap |
|-------------------|-------------------|---------------|
| < 1 year | 0.0% | 1.0% |
| 1-5 years | 0.5% | 5.0% |
| > 5 years | 1.5% | 7.5% |

*Applied to notional principal*

### Example Credit Exposure Calculation

**5-year interest rate swap**:
- Notional: $100,000,000
- Current MTM: $2,000,000 (in your favor)
- Add-on factor: 0.5%

```
Credit Exposure = $2,000,000 + (0.5% x $100,000,000)
Credit Exposure = $2,000,000 + $500,000
Credit Exposure = $2,500,000
```

---

## Summary

1. **Interest rate risk**: Rates move before hedge is placed; can make swap unprofitable
2. **Basis risk**: Different floating indexes not perfectly correlated; can cause periodic losses
3. **Exchange rate risk**: FX moves during position building; affects currency swap economics
4. **Credit risk**: Counterparty default; mitigated by margins and central clearing
5. **Mismatch risk**: Difficulty finding exact offset; creates residual exposures
6. **Sovereign risk**: Government actions restrict currency transfers; may force termination
7. Credit exposure is typically **2-4% of notional**, NOT the full notional amount
8. Post-crisis reforms (central clearing, margin) have reduced but not eliminated credit risk

---

## Key Risk Management Takeaways

| For Swap Dealers | For End Users |
|------------------|---------------|
| Hedge interest rate exposure quickly | Choose reputable counterparties |
| Match floating rate indexes | Understand collateral requirements |
| Hedge FX exposure in currency swaps | Monitor mark-to-market values |
| Maintain credit assessment processes | Review termination provisions |
| Monitor sovereign risk exposure | Consider central clearing benefits |
| Use portfolio approach to mismatch | Diversify across dealers |

---

## Cross-References

- **Chapter 7**: Futures contracts for hedging swap dealer exposure
- **Chapter 8-10**: Exposure management concepts applicable to swap risks
- **Chapter 11**: Bank risk management in international context
- **[02-swap-market-size-and-structure.md](./02-swap-market-size-and-structure.md)**: Central clearing and regulation
- **[03-interest-rate-swaps.md](./03-interest-rate-swaps.md)**: Interest rate swap mechanics and pricing
- **[04-currency-swaps.md](./04-currency-swaps.md)**: Currency swap mechanics and FX exposure
- **[05-swap-variations.md](./05-swap-variations.md)**: Basis swaps and basis risk
