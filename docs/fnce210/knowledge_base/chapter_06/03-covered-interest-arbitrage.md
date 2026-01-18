# Covered Interest Arbitrage

## Definition

**Covered Interest Arbitrage (CIA)** is the process of exploiting deviations from Interest Rate Parity by:
1. Borrowing in one currency
2. Lending in another currency
3. Using a forward contract to eliminate exchange rate risk

The term "covered" refers to the fact that the exchange risk is **fully hedged** via the forward contract.

## When Does CIA Opportunity Exist?

A CIA opportunity exists when IRP is violated, meaning:

$$(1 + i_\$) \neq \frac{F}{S}(1 + i_£)$$

### Two Scenarios

| Condition | Strategy |
|-----------|----------|
| $(1 + i_\$) < \frac{F}{S}(1 + i_£)$ | Borrow in U.S., lend in U.K. |
| $(1 + i_\$) > \frac{F}{S}(1 + i_£)$ | Borrow in U.K., lend in U.S. |

**General Rule:** Borrow where the effective interest rate is **lower**, lend where it is **higher**.

---

## Example 6.1: CIA with Annual Horizon (U.S. Dollar - British Pound)

### Market Data

| Variable | Value |
|----------|-------|
| U.S. interest rate ($i_\$$) | 5% per annum |
| U.K. interest rate ($i_£$) | 8% per annum |
| Spot exchange rate (S) | $1.80/£ |
| One-year forward rate (F) | $1.78/£ |
| Borrowing capacity | $1,000,000 or £555,556 |

### Step 1: Check if IRP Holds

Calculate the right-hand side of the IRP equation:

$$\frac{F}{S}(1 + i_£) = \frac{1.78}{1.80}(1.08) = 0.9889 \times 1.08 = 1.068$$

Compare to left-hand side:

$$(1 + i_\$) = 1.05$$

### Step 2: Identify the Violation

Since:
$$\boxed{(1 + i_\$) = 1.05 < 1.068 = \frac{F}{S}(1 + i_£)}$$

**IRP is not holding!** A profitable arbitrage opportunity exists.

### Step 3: Determine Arbitrage Direction

Because the effective interest rate is **lower in the United States** after adjusting for exchange rates:
- **Borrow** in the United States
- **Lend** in the United Kingdom

### Step 4: Execute the Arbitrage

| Step | Transaction | Details |
|------|-------------|---------|
| 1 | Borrow in U.S. | Borrow $1,000,000 at 5% |
| 2 | Buy pounds spot | $1,000,000 ÷ $1.80/£ = £555,556 |
| 3 | Invest in U.K. | £555,556 at 8% for one year |
| 4 | Sell pounds forward | Sell maturity value forward at $1.78/£ |

### Step 5: Calculate Cash Flows

**At Time 0 (Today):**

| Transaction | USD | GBP |
|-------------|-----|-----|
| Borrow $1,000,000 | +$1,000,000 | |
| Buy £555,556 spot | -$1,000,000 | +£555,556 |
| Lend £555,556 | | -£555,556 |
| Sell forward (no cash now) | | |
| **Net CF₀** | **$0** | **£0** |

**At Time 1 (One Year Later):**

| Transaction | USD | GBP |
|-------------|-----|-----|
| Repay U.S. loan | -$1,050,000 | |
| | ($1,000,000 × 1.05) | |
| Receive U.K. investment | | +£600,000 |
| | | (£555,556 × 1.08) |
| Deliver on forward contract | +$1,068,000 | -£600,000 |
| | (£600,000 × $1.78) | |
| **Net CF₁** | **+$18,000** | **£0** |

### Step 6: Calculate Arbitrage Profit

$$\text{Arbitrage Profit} = \$1,068,000 - \$1,050,000 = \boxed{\$18,000}$$

**Alternative Calculation:**

$$\text{Profit} = (\text{Effective Rate Differential}) \times (\text{Amount Borrowed})$$
$$= (1.068 - 1.05) \times \$1,000,000 = \$18,000$$

### Exhibit 6.1: CIA Cash Flow Summary

| Transactions | CF₀ | CF₁ |
|--------------|-----|-----|
| 1. Borrow $1,000,000 | +$1,000,000 | -$1,050,000 |
| 2. Buy £ spot | -$1,000,000 | |
| | +£555,556 | |
| 3. Lend £555,556 | -£555,556 | +£600,000 |
| 4. Sell £600,000 forward | | -£600,000 |
| | | +$1,068,000 |
| **Net cash flow** | **$0** | **$18,000** |

---

## Example 6.2: CIA with Three-Month Horizon (U.S. Dollar - Euro)

### Market Data

| Variable | Value |
|----------|-------|
| Three-month U.S. interest rate | 8.0% per annum |
| Three-month German interest rate | 5.0% per annum |
| Spot exchange rate | €0.800/$ |
| Three-month forward rate | €0.7994/$ |
| Borrowing capacity | $1,000,000 or €800,000 |

### Important: Convert to Periodic Rates

**Exchange rates are quoted in European terms (€/$), so convert to American terms ($/€):**

| Variable | European Terms | American Terms |
|----------|----------------|----------------|
| Spot (S) | €0.800/$ | $1.2500/€ (= 1/0.800) |
| Forward (F) | €0.7994/$ | $1.2510/€ (= 1/0.7994) |

**Interest rates must be periodic (3-month), not annualized:**

| Variable | Annual Rate | 3-Month Rate |
|----------|-------------|--------------|
| U.S. rate ($i_\$$) | 8.0% | 2.0% (= 8.0%/4) |
| German rate ($i_€$) | 5.0% | 1.25% (= 5.0%/4) |

### Step 1: Check if IRP Holds

$$\frac{F}{S}(1 + i_€) = \frac{1.2510}{1.2500}(1.0125) = 1.0008 \times 1.0125 = 1.0133$$

Compare to:

$$(1 + i_\$) = 1.02$$

### Step 2: Identify the Violation

$$\boxed{(1 + i_\$) = 1.02 > 1.0133 = \frac{F}{S}(1 + i_€)}$$

**IRP is not holding!** The interest rate is lower in Germany after adjusting for exchange rates.

### Step 3: Determine Arbitrage Direction

- **Borrow** in Germany (lower effective rate)
- **Lend** in the United States (higher effective rate)

### Step 4: Execute the Arbitrage

| Step | Transaction | Details |
|------|-------------|---------|
| 1 | Borrow in Germany | Borrow €800,000 at 1.25% (3-month) |
| 2 | Buy dollars spot | €800,000 × $1.25/€ = $1,000,000 |
| 3 | Invest in U.S. | $1,000,000 at 2% (3-month) |
| 4 | Buy euros forward | Buy €810,000 forward at $1.2510/€ |

### Step 5: Calculate Cash Flows

**At Time 0:**
- Net position: $0 and €0 (self-financing)

**At Time 1 (Three Months Later):**

| Transaction | USD | EUR |
|-------------|-----|-----|
| Receive U.S. investment | +$1,020,000 | |
| | ($1,000,000 × 1.02) | |
| Pay for forward euros | -$1,013,310 | +€810,000 |
| | (€810,000 × $1.2510) | |
| Repay German loan | | -€810,000 |
| | | (€800,000 × 1.0125) |
| **Net** | **+$6,690** | **€0** |

### Step 6: Calculate Arbitrage Profit

$$\text{Arbitrage Profit} = \$1,020,000 - \$1,013,310 = \boxed{\$6,690}$$

---

## How Arbitrage Restores IRP

### The Adjustment Mechanism

When traders detect IRP violations, they immediately execute CIA transactions. The resulting market activity **automatically restores IRP**.

### Adjustments in Example 6.1

Because every trader will:
1. **Borrow in the United States** → U.S. interest rate rises ($i_\$$ ↑)
2. **Lend in the U.K.** → U.K. interest rate falls ($i_£$ ↓)
3. **Buy pounds spot** → Pound appreciates (S ↑)
4. **Sell pounds forward** → Pound depreciates in forward market (F ↓)

### Adjustments in Example 6.2

Because every trader will:
1. **Borrow in Germany** → German interest rate rises ($i_€$ ↑)
2. **Lend in the United States** → U.S. interest rate falls ($i_\$$ ↓)
3. **Buy dollars spot** → Dollar appreciates (S ↓ in $/€ terms)
4. **Sell dollars forward** → Dollar depreciates in forward market (F ↑)

### Visual Representation: The IRP Diagram

```
        (F-S)/S (%)
            ↑
          4 │         /  IRP line
          3 │       /
          2 │    •B/
          1 │   /
            │ /
    ←───────┼───────→ (i$ - i£) (%)
       -4 -3/-2 -1  1  2  3  4
           /│ -1
          / │
    •A  /   │ -2
       /    │ -3
              │ -4
```

**Point A (Example 6.1):**
- Interest rate differential: $i_\$ - i_£$ = 5% - 8% = -3%
- Forward premium: $(F-S)/S$ = (1.78 - 1.80)/1.80 = -1.11%
- Position: Below IRP line → Arbitrage: Borrow $, Lend £

**Point B (Example 6.2):**
- Interest rate differential: $i_\$ - i_€$ = 2% - 1.25% = 0.75%
- Forward premium: $(F-S)/S$ = (1.2510 - 1.2500)/1.2500 = 0.08%
- Position: Above IRP line → Arbitrage: Borrow €, Lend $

### Adjustment Path

The **actual path of adjustment** to IRP involves:
- Foreign exchange markets (spot and forward rates adjusting)
- Money markets (interest rates adjusting)
- Both markets share the burden of adjustment

---

## How Long Do Arbitrage Opportunities Last?

### Answer: Only for a Short While

As soon as deviations from IRP are detected:
1. Informed traders immediately execute CIA transactions
2. Market prices adjust
3. IRP is restored quickly

In modern markets with electronic trading and algorithms:
- Arbitrage opportunities may last only **milliseconds**
- Large institutional traders have systems to detect and exploit tiny deviations
- Competition among arbitrageurs keeps markets efficient

---

## General CIA Framework

### Step-by-Step Procedure

```
1. GATHER DATA
   - Domestic interest rate (i_d)
   - Foreign interest rate (i_f)
   - Spot exchange rate (S)
   - Forward exchange rate (F)
   - Ensure all rates have matching maturities!

2. CHECK IRP
   Calculate: (F/S)(1 + i_f)
   Compare to: (1 + i_d)

3. IF IRP VIOLATED
   If (1 + i_d) < (F/S)(1 + i_f):
      Borrow domestic, Lend foreign
   If (1 + i_d) > (F/S)(1 + i_f):
      Borrow foreign, Lend domestic

4. EXECUTE ARBITRAGE
   - Borrow in low-effective-rate currency
   - Convert to high-effective-rate currency at spot
   - Invest in high-effective-rate currency
   - Hedge exchange risk with forward contract

5. CALCULATE PROFIT
   Profit = (Effective rate differential) × (Amount borrowed)
```

### Common Mistakes to Avoid

| Mistake | Correction |
|---------|------------|
| Using annual rates for 3-month horizon | Convert to periodic rates: Annual ÷ 4 |
| Mixing European and American quotes | Convert all to same convention |
| Forgetting to match maturities | Interest rate and forward rate must have same maturity |
| Not hedging with forward | Without forward, it's speculation, not arbitrage |
| Using bid for one rate and ask for another | Use consistent bid or ask for each transaction |

---

## CIA Profit Formula

### General Formula

If borrowing amount $B$ in the domestic currency:

$$\text{Profit} = B \times \left[\frac{F}{S}(1 + i_f) - (1 + i_d)\right]$$

If borrowing amount $B^*$ in the foreign currency:

$$\text{Profit (in domestic currency)} = B^* \times S \times \left[(1 + i_d) - \frac{F}{S}(1 + i_f)\right]$$

### Percentage Arbitrage Profit

$$\text{Arbitrage Return} = \left|\frac{F}{S}(1 + i_f) - (1 + i_d)\right| \times 100\%$$

---

## Real-World Considerations

### Why Perfect Arbitrage May Not Be Possible

1. **Transaction costs** (bid-ask spreads)
2. **Different borrowing and lending rates**
3. **Credit constraints** (limited borrowing capacity)
4. **Counterparty risk**
5. **Execution delays**
6. **Regulatory restrictions**

### Institutional Arbitrageurs

CIA is typically executed by:
- Large commercial banks
- Investment banks
- Hedge funds
- Proprietary trading firms

These institutions have:
- Low transaction costs
- High borrowing capacity
- Fast execution systems
- Direct market access

---

## Summary

| Concept | Key Point |
|---------|-----------|
| CIA Definition | Risk-free arbitrage exploiting IRP violations |
| When to arbitrage | When $(1 + i_d) \neq \frac{F}{S}(1 + i_f)$ |
| Direction | Borrow low, lend high (adjusted for FX) |
| Hedging | Forward contract eliminates FX risk |
| Profit source | Interest rate differential not offset by forward premium/discount |
| Duration | Opportunities are short-lived |
| Effect | Restores IRP through market adjustments |

---

## Practice Problems

### Problem 1
Given:
- U.S. 6-month rate: 4% per annum
- U.K. 6-month rate: 6% per annum
- Spot rate: $1.50/£
- 6-month forward rate: $1.48/£

a) Does IRP hold?
b) If not, describe the CIA strategy and calculate the profit on $1,000,000.

### Problem 2
Given:
- Japanese 3-month rate: 0.5% per annum
- U.S. 3-month rate: 2.0% per annum
- Spot rate: ¥110/$
- 3-month forward rate: ¥109/$

a) Convert rates and check IRP.
b) If arbitrage exists, calculate profit on $500,000.

---

*Previous: [Interest Rate Parity](02-interest-rate-parity.md)*

*Next: [Currency Carry Trade and IRP Deviations](04-currency-carry-trade-and-irp-deviations.md)*
