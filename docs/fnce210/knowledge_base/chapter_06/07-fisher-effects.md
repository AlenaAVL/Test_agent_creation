# Fisher Effects

## Overview

The **Fisher Effect** is another important parity condition that links nominal interest rates, real interest rates, and expected inflation. Named after American economist **Irving Fisher**, this relationship is fundamental to understanding how inflation expectations affect financial markets.

---

## The Fisher Effect

### Definition

The Fisher Effect holds that:

> **An increase (decrease) in the expected inflation rate in a country will cause a proportionate increase (decrease) in the interest rate in that country.**

### Formal Statement (Equation 6.16)

$$\boxed{i_\$ = \rho_\$ + E(\pi_\$) + \rho_\$ \times E(\pi_\$) \approx \rho_\$ + E(\pi_\$)}$$

Where:
- $i_\$$ = Nominal interest rate in the United States
- $\rho_\$$ = Equilibrium expected **real** interest rate in the United States
- $E(\pi_\$)$ = Expected inflation rate in the United States

### Exact vs. Approximate Form

**Exact Form:**
$$(1 + i) = (1 + \rho)(1 + E(\pi))$$

Expanding:
$$i = \rho + E(\pi) + \rho \times E(\pi)$$

**Approximate Form** (for small rates):
$$i \approx \rho + E(\pi)$$

The approximation works well when $\rho \times E(\pi)$ is small (i.e., when both real rate and inflation are low).

---

## Derivation of Fisher Effect

### Starting Point

Lenders want to be compensated for:
1. **Time value of money** (real return): $\rho$
2. **Erosion of purchasing power** (expected inflation): $E(\pi)$

### Intuition

If a lender expects 4% inflation and wants a 2% real return:
- Must charge approximately 6% nominal rate
- This ensures the lender's purchasing power grows by 2% after accounting for inflation

### Example

**Given:**
- Expected real interest rate ($\rho_\$$): 2% per year
- Expected inflation rate ($E(\pi_\$)$): 4% per year

**Calculate nominal interest rate:**

*Approximate:*
$$i_\$ \approx 2\% + 4\% = 6\%$$

*Exact:*
$$i_\$ = 2\% + 4\% + (2\%)(4\%) = 6\% + 0.08\% = 6.08\%$$

**Interpretation:**
With a 6% nominal interest rate, the lender is fully compensated for:
- Expected erosion of purchasing power (4% inflation)
- Real return of 2%

---

## Extracting Expected Inflation from Interest Rates

### Rearranging the Fisher Effect

The Fisher Effect implies that expected inflation equals the difference between nominal and real interest rates:

$$\boxed{E(\pi_\$) = \frac{i_\$ - \rho_\$}{1 + \rho_\$} \approx i_\$ - \rho_\$}$$

### Application

If we observe:
- Nominal interest rate: 5%
- Estimate real rate: 2%

Then market-implied expected inflation ≈ 3%

### Important Note

> The Fisher Effect should hold in each country as long as the bond market is **efficient**.

---

## International Fisher Effect (IFE)

### Setup: Equal Real Interest Rates

Assume the real interest rate is the **same between countries** due to unrestricted capital flows:

$$\rho_\$ = \rho_£$$

This is a key assumption for deriving the International Fisher Effect.

### Deriving IFE

**Step 1:** From Fisher Effect in each country:
$$E(\pi_\$) \approx i_\$ - \rho_\$$$
$$E(\pi_£) \approx i_£ - \rho_£$$

**Step 2:** Calculate expected inflation differential:
$$E(\pi_\$) - E(\pi_£) \approx (i_\$ - \rho_\$) - (i_£ - \rho_£) = i_\$ - i_£$$

(Since $\rho_\$ = \rho_£$, the real rates cancel)

**Step 3:** Substitute into Relative PPP ($E(e) \approx E(\pi_\$) - E(\pi_£)$):

### Formal Statement (Equation 6.17)

$$\boxed{E(e) \approx i_\$ - i_£}$$

### Interpretation

The **International Fisher Effect (IFE)** states that:

> The nominal interest rate differential reflects the expected change in exchange rate.

---

## IFE Example

**Given:**
- U.S. interest rate: 5% per year
- U.K. interest rate: 7% per year

**IFE Prediction:**
$$E(e) \approx 5\% - 7\% = -2\%$$

**Interpretation:**
- The dollar is expected to **appreciate** against the British pound by about 2% per year
- This appreciation compensates U.S. investors for the lower nominal return

### Why This Makes Sense

| Investment | Return Components |
|------------|------------------|
| U.S. bonds | 5% interest |
| U.K. bonds | 7% interest - 2% expected depreciation = 5% expected dollar return |

If IFE holds, investors are indifferent between domestic and foreign bonds (same expected return).

---

## Forward Expectations Parity (FEP)

### Derivation

Combining the International Fisher Effect with Interest Rate Parity:

**From IRP (approximation):**
$$\frac{F - S}{S} = \frac{i_\$ - i_£}{1 + i_£} \approx i_\$ - i_£$$

**From IFE:**
$$E(e) \approx i_\$ - i_£$$

**Therefore:**

### Formal Statement (Equation 6.18)

$$\boxed{\frac{F - S}{S} = E(e)}$$

Or equivalently:
$$F = E(S_{t+1})$$

### Interpretation

**Forward Expectations Parity (FEP)** states that:

> Any forward premium or discount is equal to the expected change in the exchange rate.

Alternatively:
> The forward rate equals the market's expected future spot rate.

---

## Conditions for FEP to Hold

### When FEP Holds

FEP will hold as long as the foreign exchange market is **informationally efficient** and investors are **risk-neutral**.

### When FEP May Not Hold

Even in an efficient market, FEP need not hold if investors are **risk-averse**:
- Forward rate may include a **risk premium**
- $F = E(S_{t+1}) + \text{Risk Premium}$

---

## Summary: International Parity Relationships

### Exhibit 6.9: Parity Relationships Diagram

```
                        E(e)
                    Expected Exchange
                    Rate Change
                         ↑
                        / \
                  IFE  /   \  FEP
                      /     \
                     /       \
         (i$ - i£)  ←────────→  (F - S)/S
         Interest     IRP      Forward
         Rate                  Premium/
         Differential          Discount
                     \       /
                  FE  \     /  FPPP
                       \   /
                        ↓
                    E(π$ - π£)
                    Expected Inflation
                    Rate Differential
```

### Relationships Explained

| Relationship | Abbreviation | Links | Key Assumption |
|--------------|--------------|-------|----------------|
| **Interest Rate Parity** | IRP | Interest differential ↔ Forward premium | Arbitrage equilibrium |
| **Purchasing Power Parity** | PPP | Expected FX change ↔ Inflation differential | Goods arbitrage |
| **Fisher Effect** | FE | Interest differential ↔ Inflation differential | Same real rate |
| **International Fisher Effect** | IFE | Interest differential ↔ Expected FX change | Same real rate + PPP |
| **Forward Expectations Parity** | FEP | Forward premium ↔ Expected FX change | Risk neutrality + efficiency |
| **Forward PPP** | FPPP | Forward premium ↔ Inflation differential | IFE + PPP |

### Notes on Exhibit 6.9

1. **FE (Fisher Effect):** With the assumption of same real interest rate, interest rate differential equals expected inflation rate differential

2. **FPPP (Forward PPP):** If both PPP and FEP hold, forward premium/discount equals expected inflation rate differential

3. **IFE:** Same as uncovered IRP; links interest differential to expected exchange rate change

---

## Complete Set of Parity Formulas

### Table of Key Equations

| Parity | Equation | Number |
|--------|----------|--------|
| Fisher Effect | $i = \rho + E(\pi) + \rho \cdot E(\pi) \approx \rho + E(\pi)$ | 6.16 |
| International Fisher Effect | $E(e) \approx i_\$ - i_£$ | 6.17 |
| Forward Expectations Parity | $(F - S)/S = E(e)$ | 6.18 |

### How the Parities Connect

```
Fisher Effect (each country)
         ↓
i - ρ = E(π)    [Expected inflation = nominal - real rate]
         ↓
Equal real rates assumption: ρ$ = ρ£
         ↓
(i$ - i£) = E(π$) - E(π£)    [Interest diff = Inflation diff]
         ↓
Combine with PPP: E(e) = E(π$) - E(π£)
         ↓
International Fisher Effect: E(e) = i$ - i£
         ↓
Combine with IRP: (F-S)/S = i$ - i£
         ↓
Forward Expectations Parity: (F-S)/S = E(e)
```

---

## Empirical Validity of Fisher Effects

### Fisher Effect (Domestic)

| Aspect | Finding |
|--------|---------|
| Short-run | Moderate support |
| Long-run | Better support |
| Key issue | Real rates not constant |

### International Fisher Effect

| Aspect | Finding |
|--------|---------|
| Empirical support | **Weak** |
| Key issue | Same as uncovered IRP - often violated |
| Interpretation | Risk premium may exist |

### Important Caveat

From footnote 12 in the textbook:
> "The international Fisher effect is the same as the uncovered IRP previously discussed. While the Fisher effect should hold in an efficient market, the international Fisher effect need not hold even in an efficient market unless investors are risk-neutral. Generally speaking, the interest rate differential may reflect not only the expected change in the exchange rate but also a **risk premium**."

---

## Practical Implications

### For Investors

| If IFE Holds | Implication |
|--------------|-------------|
| Higher foreign interest rates | Don't indicate higher expected returns |
| Interest differential | Offset by expected currency movement |
| Cross-border investing | No systematic advantage |

### For Corporate Finance

| Application | Use of Fisher Effects |
|-------------|----------------------|
| Cost of capital | Adjust for expected inflation |
| International pricing | Account for inflation differentials |
| Hedging decisions | Compare forward rates to expectations |
| Budgeting | Project exchange rates based on interest differentials |

---

## Worked Example: Connecting the Parities

**Given:**
- U.S. real interest rate: 2%
- U.K. real interest rate: 2%
- U.S. expected inflation: 3%
- U.K. expected inflation: 5%
- Current spot rate: $1.50/£

**Step 1: Calculate Nominal Interest Rates (Fisher Effect)**
$$i_\$ \approx 2\% + 3\% = 5\%$$
$$i_£ \approx 2\% + 5\% = 7\%$$

**Step 2: Calculate Expected Exchange Rate Change (IFE)**
$$E(e) \approx i_\$ - i_£ = 5\% - 7\% = -2\%$$

Interpretation: Dollar expected to appreciate 2% (pound depreciates)

**Step 3: Calculate Expected Future Spot Rate**
$$E(S_1) = S_0 \times (1 + E(e)) = \$1.50 \times (1 - 0.02) = \$1.47/£$$

**Step 4: Calculate Forward Rate (IRP)**
$$F = S \times \frac{1 + i_\$}{1 + i_£} = \$1.50 \times \frac{1.05}{1.07} = \$1.472/£$$

**Step 5: Verify FEP**
$$\frac{F - S}{S} = \frac{1.472 - 1.50}{1.50} = -1.87\% \approx -2\% = E(e)$$

The parities are consistent!

---

## Summary

| Concept | Key Point |
|---------|-----------|
| **Fisher Effect** | Nominal rate = Real rate + Expected inflation |
| **IFE** | Interest differential = Expected exchange rate change |
| **FEP** | Forward premium = Expected exchange rate change |
| **Assumption** | Same real rate across countries |
| **Empirical validity** | IFE/FEP weak; Fisher Effect moderate |
| **Implication** | High nominal rates reflect high inflation, not high real returns |

> **Cross-Reference**: The Fisher Effect's decomposition of nominal interest rates into real rates and expected inflation becomes important in **Chapter 7: Futures and Options**. The domestic and foreign interest rates (i_$ and i_f) in the Black-Scholes-Merton option pricing formula reflect the cost-of-carry, which ties directly to the Fisher Effect's logic that interest rates incorporate inflation expectations.

---

## Key Formulas

| Formula | Name |
|---------|------|
| $i \approx \rho + E(\pi)$ | Fisher Effect |
| $E(e) \approx i_\$ - i^*$ | International Fisher Effect |
| $(F - S)/S = E(e)$ | Forward Expectations Parity |

---

## Review Questions

1. State the Fisher Effect and explain its economic intuition.
2. If the nominal interest rate is 8% and the real rate is 3%, what is the implied expected inflation?
3. Derive the International Fisher Effect from the Fisher Effect and PPP.
4. If U.S. rates are 4% and Japanese rates are 1%, what exchange rate change does IFE predict?
5. What is Forward Expectations Parity and under what conditions does it hold?
6. Explain why the IFE may not hold even in efficient markets.

---

*Previous: [PPP Evidence and Real Exchange Rates](06-ppp-evidence-and-real-exchange-rates.md)*

*Next: [Forecasting Exchange Rates](08-forecasting-exchange-rates.md)*
