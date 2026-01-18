# Variations of Basic Interest Rate and Currency Swaps

## Overview

While the "plain vanilla" fixed-for-floating interest rate swap and fixed-for-fixed currency swap are the most common forms, numerous variations exist to meet specific hedging and financing needs. This section explores the major variants of basic swaps, including zero-coupon swaps, floating-for-floating swaps, and amortizing swaps.

---

## Interest Rate Swap Variations

### 1. Zero-Coupon-for-Floating Rate Swap

#### Structure

In a **zero-coupon-for-floating rate swap**:
- **Floating-rate payer**: Makes standard periodic floating-rate payments over the life of the swap
- **Fixed-rate payer**: Makes a **single lump-sum payment at the end** of the swap

```
During Term (Years 1 through N-1):
Floating Payer ----[Periodic LIBOR payments]----> Fixed Payer
Fixed Payer     ----[Nothing]--------------------> Floating Payer

At Maturity (Year N):
Floating Payer ----[Final LIBOR payment]----------> Fixed Payer
Fixed Payer     ----[Single large fixed payment]---> Floating Payer
```

#### Characteristics

| Feature | Description |
|---------|-------------|
| **Payment timing** | Asymmetric - floating periodic, fixed at maturity |
| **Credit risk** | Higher for floating payer (large accrued amount) |
| **Pricing** | Fixed payment compounds to maturity |
| **Use case** | Match zero-coupon bond structure |

#### Example Application

A company that has issued zero-coupon bonds may use this swap to:
- Convert the single maturity payment obligation
- Into periodic floating-rate payments
- Match cash inflows from operations

#### Pricing Considerations

The single fixed payment is the **future value** of the periodic fixed payments that would have been made in a plain vanilla swap:

```
Single Payment = Sum of [PMT x (1 + r)^(N-t)] for t = 1 to N
```

Where:
- PMT = periodic fixed payment in equivalent plain vanilla swap
- r = appropriate discount rate
- N = total periods
- t = payment period

---

### 2. Floating-for-Floating Interest Rate Swap (Basis Swap)

#### Structure

In a **floating-for-floating interest rate swap** (also called a **basis swap**):
- Both sides pay floating rates
- Each side tied to a **different floating-rate index** OR
- **Different frequency** of the same index

```
Counterparty A ----[LIBOR payments]-----------> Counterparty B
Counterparty A <---[T-bill rate payments]------ Counterparty B

        OR

Counterparty A ----[3-month LIBOR]-------------> Counterparty B
Counterparty A <---[6-month LIBOR]-------------- Counterparty B
```

#### Common Basis Swap Combinations

| Side 1 | Side 2 | Use Case |
|--------|--------|----------|
| **LIBOR** | **T-bill rate** | Hedge LIBOR-T-bill spread |
| **3-month LIBOR** | **6-month LIBOR** | Manage yield curve exposure |
| **Prime rate** | **LIBOR** | Convert between rate bases |
| **LIBOR** | **Commercial paper rate** | Hedge CP-LIBOR spread |
| **SOFR** | **LIBOR** | Transition from LIBOR |

#### Requirement for Basis Swaps

A **Quality Spread Differential (QSD)** must still exist for a basis swap to be beneficial:

```
QSD = (Spread on Index A differential) - (Spread on Index B differential)
```

#### Example: LIBOR vs. T-Bill Basis Swap

**Scenario**:
| Company | 6-month LIBOR rate | 6-month T-bill rate |
|---------|-------------------|---------------------|
| AAA Corp | LIBOR flat | T-bill + 0.20% |
| BBB Corp | LIBOR + 0.75% | T-bill + 0.80% |
| Differential | 0.75% | 0.60% |
| **QSD** | | **0.15%** |

If AAA Corp has T-bill-based revenues and BBB Corp has LIBOR-based revenues, they can swap to better match cash flows and share the 0.15% QSD benefit.

---

### 3. Amortizing Interest Rate Swap

#### Structure

In an **amortizing interest rate swap**:
- The **notional principal decreases** over time
- Debt service exchanges decrease proportionally
- Matches the amortization schedule of underlying debt

```
Year 1: Interest on $10,000,000 notional
Year 2: Interest on $8,000,000 notional (after $2M amortization)
Year 3: Interest on $6,000,000 notional (after $2M amortization)
...and so on
```

#### Characteristics

| Feature | Description |
|---------|-------------|
| **Notional principal** | Decreases according to schedule |
| **Payment amounts** | Decrease over time |
| **Use case** | Match amortizing loans/mortgages |
| **Pricing** | More complex; each period different notional |

#### Example Application

A bank with a portfolio of amortizing mortgages can use an amortizing swap to:
- Hedge the interest rate risk on the mortgage portfolio
- Match the declining principal balance
- Maintain proper asset-liability matching

#### Amortization Schedules

Common patterns include:
- **Straight-line**: Equal principal reduction each period
- **Mortgage-style**: Constant total payment, increasing principal
- **Bullet with partial amortization**: Some reduction, large final payment
- **Custom**: Tailored to specific debt structure

---

### 4. Other Interest Rate Swap Variations

#### Forward Start Swap (Deferred Swap)

- Swap starts at a **future date**
- Terms locked in today
- Used to hedge anticipated borrowing

```
Today: Agree on swap terms
Future Date: Swap begins
```

#### Swaption (Swap Option)

- **Option to enter** into a swap at a future date
- Payer swaption: right to pay fixed, receive floating
- Receiver swaption: right to receive fixed, pay floating
- Premium paid upfront for flexibility

#### Callable/Puttable Swap

- One party has the **right to terminate** early
- Callable: fixed-rate payer can terminate
- Puttable: fixed-rate receiver can terminate

#### Step-Up/Step-Down Swap

- Fixed rate **changes** over the life of the swap
- May increase (step-up) or decrease (step-down)
- Matches structured financing needs

#### Differential Swap (Diff Swap)

- Floating rates in **different currencies**
- Both payments in **same currency**
- Used to take views on relative interest rates

---

## Currency Swap Variations

### 1. Fixed-for-Floating Currency Swap

#### Structure

Combines features of:
- A currency swap (different currencies)
- An interest rate swap (fixed vs. floating)

```
Counterparty A ----[Fixed-rate Currency A]------> Counterparty B
Counterparty A <---[Floating-rate Currency B]---- Counterparty B
```

#### Example

- U.S. company pays fixed euros
- Receives floating dollars (LIBOR-based)
- Principal exchanged at inception and maturity

#### Characteristics

| Feature | Description |
|---------|-------------|
| **Currencies** | Two different currencies |
| **Interest types** | Fixed in one, floating in other |
| **Principal exchange** | Yes (like standard currency swap) |
| **Risk hedged** | FX risk + interest rate risk |

---

### 2. Floating-for-Floating Currency Swap (Cross-Currency Basis Swap)

#### Structure

Both payments are floating rate, but in **different currencies**:

```
Counterparty A ----[EUR LIBOR]----> Counterparty B
Counterparty A <---[USD LIBOR]---- Counterparty B
```

#### Characteristics

| Feature | Description |
|---------|-------------|
| **Currencies** | Two different currencies |
| **Interest types** | Both floating |
| **Principal exchange** | Yes |
| **Common structure** | LIBOR flat vs. LIBOR + spread |

#### The Cross-Currency Basis

In practice, cross-currency basis swaps often have a **spread** on one leg:
- USD LIBOR vs. EUR LIBOR + X basis points
- The "basis" reflects supply/demand for different currencies
- During stress periods, basis can be significantly negative

---

### 3. Amortizing Currency Swap

#### Structure

Incorporates **amortization** of notional principals in both currencies:
- Notional decreases over time
- **Amortized portions re-exchanged** periodically
- Matches amortizing cross-border financing

```
At each amortization date:
- Exchange amortized principal in Currency A
- For amortized principal in Currency B
- At original exchange rate
```

#### Characteristics

| Feature | Description |
|---------|-------------|
| **Principal** | Decreases over time |
| **Re-exchange** | Periodic (as principal amortizes) |
| **Use case** | Cross-border project finance, export credits |
| **Complexity** | Higher than basic currency swap |

---

### 4. Currency Swap with Initial/Final Exchange Only

#### Variations in Principal Exchange

Not all currency swaps exchange principal at both inception and maturity:

| Type | Initial Exchange | Final Exchange |
|------|-----------------|----------------|
| **Standard** | Yes | Yes |
| **No initial exchange** | No | Yes |
| **No final exchange** | Yes | No |
| **Interest only** | No | No |

**Interest-only currency swap**: Used purely to hedge ongoing interest payments in different currencies, without principal exchange.

---

## Summary Table: Swap Variations

### Interest Rate Swaps

| Type | Fixed Side | Floating Side | Key Feature |
|------|------------|---------------|-------------|
| Plain vanilla | Periodic fixed | Periodic LIBOR | Standard |
| Zero-coupon | Single payment at end | Periodic LIBOR | Asymmetric timing |
| Basis swap | Floating Index A | Floating Index B | Both floating |
| Amortizing | Decreasing notional | Decreasing notional | Matching amortization |
| Forward start | Delayed start | Delayed start | Future hedge |
| Swaption | Option | Option | Flexibility premium |

### Currency Swaps

| Type | Currency A Payment | Currency B Payment | Key Feature |
|------|-------------------|-------------------|-------------|
| Fixed-for-fixed | Fixed rate | Fixed rate | Standard |
| Fixed-for-floating | Fixed rate | Floating rate | Combined hedge |
| Floating-for-floating | Floating rate | Floating rate | Basis exchange |
| Amortizing | Declining notional | Declining notional | Principal re-exchange |

---

## Selecting the Appropriate Swap Structure

### Decision Framework

| Need | Recommended Swap Type |
|------|----------------------|
| Convert fixed to floating (same currency) | Plain vanilla interest rate swap |
| Hedge zero-coupon bond | Zero-coupon-for-floating swap |
| Hedge LIBOR-T-bill spread | Floating-for-floating basis swap |
| Match amortizing debt | Amortizing swap |
| Foreign currency debt conversion | Currency swap |
| FX and interest rate hedge combined | Fixed-for-floating currency swap |
| Flexibility on future swap | Swaption |
| Cross-border amortizing project | Amortizing currency swap |

### Key Considerations

1. **Cash flow matching**: Align swap structure with underlying exposure
2. **Cost**: More complex structures typically cost more
3. **Liquidity**: Plain vanilla swaps most liquid
4. **Documentation**: Non-standard terms require careful documentation
5. **Counterparty acceptance**: Some structures harder to find matches

---

## QSD Requirement for All Swaps

### Universal Principle

**All swap variations require a positive QSD** for mutual benefit:
- The source of QSD may differ by swap type
- Without QSD, no net benefit to share
- Swap bank's spread comes from QSD

### QSD in Different Swap Types

| Swap Type | QSD Source |
|-----------|------------|
| Fixed-for-floating | Fixed vs. floating credit spread differential |
| Basis swap | Index A vs. Index B spread differential |
| Currency swap | Cross-border borrowing cost differential |
| Combined swaps | Multiple differentials sum together |

---

## Practical Example: Choosing a Swap Structure

### Scenario

A U.S. company has:
- EUR 50 million amortizing export credit facility at fixed rate
- Revenues in USD at floating rates
- Wants to eliminate both FX and interest rate mismatch

### Analysis

| Exposure | Hedge Need |
|----------|------------|
| EUR liability | Convert to USD |
| Fixed rate | Convert to floating |
| Amortizing | Match amortization |

### Solution: Amortizing Fixed-for-Floating Currency Swap

Structure:
- Pay floating USD (LIBOR-based)
- Receive fixed EUR
- Notional decreases matching export credit amortization
- Principal portions re-exchanged at each amortization date

---

## Summary

1. Many variations exist beyond plain vanilla swaps
2. **Zero-coupon swaps** have single fixed payment at maturity
3. **Basis swaps** exchange different floating rate indices
4. **Amortizing swaps** match declining principal structures
5. Currency swaps can be fixed-for-fixed, fixed-for-floating, or floating-for-floating
6. **QSD must exist** for any swap variation to be beneficial
7. Structure selection depends on underlying exposure characteristics
8. More complex structures typically have higher costs and lower liquidity

---

## Cross-References

- **Chapter 7**: Options concepts relevant to swaptions
- **[03-interest-rate-swaps.md](./03-interest-rate-swaps.md)**: Basic fixed-for-floating mechanics
- **[04-currency-swaps.md](./04-currency-swaps.md)**: Basic fixed-for-fixed currency swap mechanics
- **[06-swap-risks.md](./06-swap-risks.md)**: Basis risk in floating-for-floating swaps
