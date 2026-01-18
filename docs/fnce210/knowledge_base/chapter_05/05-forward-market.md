# 05 - The Forward Market

## Introduction to the Forward Market

The **forward market** involves contracting today for the future purchase or sale of foreign exchange.

### Key Characteristics

| Feature | Description |
|---------|-------------|
| **Payment timing** | No money changes hands upon entering the contract |
| **Delivery** | Foreign exchange delivered at a future date |
| **Rate** | Forward exchange rate locked in at contract initiation |
| **Customization** | Contracts can be tailored to client needs |
| **Market type** | Over-the-counter (OTC), not exchange-traded |

### Primary Users

1. **Multinational corporations** - Hedging foreign currency exposure
2. **Financial institutions** - Hedging and speculation
3. **Importers/Exporters** - Locking in costs/revenues
4. **Investors** - Hedging international investments

---

## Forward Rate Quotations

### Standard Maturities

Bank quotes are readily available for:
- **1 month**
- **3 months**
- **6 months**
- **9 months**
- **12 months**

### Non-Standard Maturities

- **Broken-term maturities** (non-standard) are also available
- Maturities beyond one year are becoming more common
- For good bank customers: up to **5, 10, or even 30 years**

### Forward Rate Notation

**F_N(j/k)** = Forward rate for delivery in N months
- Price of one unit of currency k in terms of currency j
- N = number of months until settlement

**Example:**
- F_3($/GBP) = 1.3218 means the three-month forward rate is $1.3218 per British pound

When context is clear, the simpler notation **F** may be used.

---

## Settlement Dates

### Calculating Forward Settlement

The settlement date of a forward transaction is **N calendar months from the spot settlement date**.

### Example Calculation

| Event | Date |
|-------|------|
| Trade date | Wednesday, April 3, 2019 |
| Spot settlement (T+2) | Friday, April 5, 2019 |
| 3-month forward settlement | Friday, July 5, 2019 |
| Days from spot to forward | 91 days |

---

## Forward Rate Quotations from Exhibit 5.7 (April 3, 2019)

### British Pound (GBP)

| Maturity | American Terms ($/GBP) | European Terms (GBP/$) |
|----------|----------------------|----------------------|
| Spot | 1.3158 | 0.7600 |
| 1-month forward | 1.3180 | 0.7588 |
| 3-month forward | 1.3218 | 0.7565 |
| 6-month forward | 1.3277 | 0.7532 |

### Australian Dollar (AUD)

| Maturity | American Terms ($/AUD) | European Terms (AUD/$) |
|----------|----------------------|----------------------|
| Spot | 0.7113 | 1.4060 |
| 1-month forward | 0.7117 | 1.4051 |
| 3-month forward | 0.7125 | 1.4035 |
| 6-month forward | 0.7139 | 1.4008 |

### Japanese Yen (JPY)

| Maturity | American Terms ($/JPY) | European Terms (JPY/$) |
|----------|----------------------|----------------------|
| Spot | 0.00897 | 111.49 |
| 1-month forward | 0.00899 | 111.22 |
| 3-month forward | 0.00903 | 110.70 |
| 6-month forward | 0.00910 | 109.90 |

### Swiss Franc (CHF)

| Maturity | American Terms ($/SFr) | European Terms (SFr/$) |
|----------|----------------------|----------------------|
| Spot | 1.0018 | 0.9982 |
| 1-month forward | 1.0047 | 0.9953 |
| 3-month forward | 1.0104 | 0.9897 |
| 6-month forward | 1.0193 | 0.9811 |

### Euro (EUR)

| Maturity | American Terms ($/EUR) | European Terms (EUR/$) |
|----------|----------------------|----------------------|
| Spot | 1.1233 | 0.8903 |
| 1-month forward | 1.1262 | 0.8880 |
| 3-month forward | 1.1319 | 0.8835 |
| 6-month forward | 1.1407 | 0.8767 |

---

## Forward Premium and Discount

### Definitions

**Forward Premium (American Terms):**
- When **F > S** (forward rate > spot rate)
- The foreign currency costs MORE for future delivery
- Market expects the foreign currency to **appreciate** (or USD to depreciate)

**Forward Discount (American Terms):**
- When **F < S** (forward rate < spot rate)
- The foreign currency costs LESS for future delivery
- Market expects the foreign currency to **depreciate** (or USD to appreciate)

### Relationship to Currency Value Expectations

| American Terms Condition | Foreign Currency | U.S. Dollar |
|-------------------------|------------------|-------------|
| F > S (Premium) | Expected to appreciate | Expected to depreciate |
| F < S (Discount) | Expected to depreciate | Expected to appreciate |

**Note:** Under certain conditions, the forward rate is an **unbiased predictor** of the expected future spot rate (assuming risk-neutrality).

---

## Swiss Franc Example: Forward Premium

### American Terms Analysis

| Maturity | S or F ($/SFr) | Observation |
|----------|---------------|-------------|
| Spot | 1.0018 | Base rate |
| 1-month | 1.0047 | > Spot (premium) |
| 3-month | 1.0104 | > Spot (premium) |
| 6-month | 1.0193 | > Spot (premium) |

**Interpretation:** The Swiss franc is trading at a **premium** to the U.S. dollar. The premium increases with maturity, meaning:
- Market expects the dollar to **depreciate** relative to the Swiss franc
- It costs **more dollars** to buy a Swiss franc forward

### European Terms Analysis

| Maturity | S or F (SFr/$) | Observation |
|----------|---------------|-------------|
| Spot | 0.9982 | Base rate |
| 1-month | 0.9953 | < Spot (discount) |
| 3-month | 0.9897 | < Spot (discount) |
| 6-month | 0.9811 | < Spot (discount) |

**Interpretation:** The U.S. dollar is trading at a **discount** to the Swiss franc. This is exactly consistent with the American terms analysis:
- Market expects the Swiss franc to **appreciate**
- It costs **fewer Swiss francs** to buy a dollar forward

---

## Forward Premium/Discount Formula

### American Terms Formula (Equation 5.14)

$$f_{N,j} = \frac{F_N(\$/j) - S(\$/j)}{S(\$/j)} \times \frac{360}{\text{days}}$$

Where:
- f_{N,j} = Annualized forward premium for currency j
- F_N($/j) = N-month forward rate (American terms)
- S($/j) = Spot rate (American terms)
- days = Actual number of days until forward settlement

### European Terms Formula (Equation 5.15)

$$f_{N,\$} = \frac{F_N(j/\$) - S(j/\$)}{S(j/\$)} \times \frac{360}{\text{days}}$$

Where:
- f_{N,$} = Annualized forward premium for U.S. dollar
- F_N(j/$) = N-month forward rate (European terms)
- S(j/$) = Spot rate (European terms)

---

## Example 5.5: Calculating Forward Premium/Discount

### Japanese Yen vs. U.S. Dollar (American Terms)

**Given (from Exhibit 5.7):**
- S($/JPY) = 0.00897
- F_3($/JPY) = 0.00903
- Days to settlement = 91 days

**Calculation:**

$$f_{3,¥} = \frac{0.00903 - 0.00897}{0.00897} \times \frac{360}{91}$$

$$f_{3,¥} = \frac{0.00006}{0.00897} \times 3.956$$

$$f_{3,¥} = 0.00669 \times 3.956 = 0.0265 = 2.65\%$$

**Interpretation:** The Japanese yen is trading at a **2.65% annual premium** versus the U.S. dollar for delivery in 91 days.

### U.S. Dollar vs. Japanese Yen (European Terms)

**Given:**
- S(JPY/$) = 111.49
- F_3(JPY/$) = 110.70
- Days = 91 days

**Calculation:**

$$f_{3,\$} = \frac{110.70 - 111.49}{111.49} \times \frac{360}{91}$$

$$f_{3,\$} = \frac{-0.79}{111.49} \times 3.956$$

$$f_{3,\$} = -0.00709 \times 3.956 = -0.0280 = -2.80\%$$

**Interpretation:** The U.S. dollar is trading at a **2.80% annual discount** versus the Japanese yen for delivery in 91 days.

**Note:** The difference between 2.65% and 2.80% is due to rounding.

---

## Long and Short Forward Positions

### Definitions

**Long Position:**
- Agreement to **BUY** foreign exchange at the forward rate
- Profit if spot rate at maturity **exceeds** forward rate
- Loss if spot rate at maturity is **below** forward rate

**Short Position:**
- Agreement to **SELL** foreign exchange at the forward rate
- Profit if spot rate at maturity is **below** forward rate
- Loss if spot rate at maturity **exceeds** forward rate

### Payoff Formulas

**Long Position Payoff (per unit of foreign currency):**
$$\text{Profit/Loss} = S_T - F$$

**Short Position Payoff (per unit of foreign currency):**
$$\text{Profit/Loss} = F - S_T$$

Where:
- S_T = Spot rate at maturity
- F = Forward rate locked in at contract initiation

---

## Exhibit 5.12: Long and Short Forward Position Graph

### Three-Month Swiss Franc Contract

**Forward rate:** F_3($/SFr) = 1.0104

### Long Position Characteristics

| Spot at Maturity S_3($/SFr) | Outcome |
|---------------------------|---------|
| > 1.0104 | Profit: Buy SFr at 1.0104, worth more |
| = 1.0104 | Break-even |
| < 1.0104 | Loss: Buy SFr at 1.0104, worth less |

### Short Position Characteristics

| Spot at Maturity S_3($/SFr) | Outcome |
|---------------------------|---------|
| < 1.0104 | Profit: Sell SFr at 1.0104, buy back cheaper |
| = 1.0104 | Break-even |
| > 1.0104 | Loss: Sell SFr at 1.0104, must buy back higher |

### Graphical Representation

```
Profit ($)
    |
    |         Long position
    |              /
F_3 |             /
    |            /
    |           /
  0 |----------*---------- S_3($/SFr)
    |         /|
    |        / | F_3 = 1.0104
    |       /  |
-F_3|      /   |
    |     /    |  Short position
    |
```

---

## Example 5.6: Speculative Forward Position

### Scenario

**Date:** April 3, 2019
**Trader's view:** Expects dollar to appreciate against Swiss franc over next 3 months
**Action:** Short the three-month $/SFr contract
**Position size:** SFr5,000,000

### Outcome A: Dollar Appreciates (Forecast Correct)

**July 3, 2019 spot rate:** S_3($/SFr) = $1.0000

**Calculation:**
- Buy SFr spot at $1.0000
- Deliver under forward at $1.0104

**Profit per SFr:**
$$\$1.0104 - \$1.0000 = \$0.0104$$

**Total profit:**
$$SFr5,000,000 \times \$0.0104/SFr = \$52,000$$

### Outcome B: Dollar Depreciates (Forecast Wrong)

**July 3, 2019 spot rate:** S_3($/SFr) = $1.0200

**Calculation:**
- Buy SFr spot at $1.0200
- Deliver under forward at $1.0104

**Loss per SFr:**
$$\$1.0104 - \$1.0200 = -\$0.0096$$

**Total loss:**
$$SFr5,000,000 \times (-\$0.0096/SFr) = -\$48,000$$

---

## Forward Cross-Exchange Rates

### Calculation Formulas

Forward cross-exchange rates are calculated analogously to spot cross-rates.

**Using American Terms (Equation 5.16):**
$$F_N(j/k) = \frac{F_N(\$/k)}{F_N(\$/j)}$$

**Using European Terms (Equation 5.17):**
$$F_N(j/k) = \frac{F_N(j/\$)}{F_N(k/\$)}$$

**Alternative forms (Equations 5.18 and 5.19):**
$$F_N(j/k) = \frac{F_N(\$/j)}{F_N(\$/k)}$$

$$F_N(k/j) = \frac{F_N(k/\$)}{F_N(j/\$)}$$

### Example: Three-Month A$/SFr Forward Cross-Rate

**Using American Terms (Equation 5.16):**

From Exhibit 5.7:
- F_3($/SFr) = 1.0104
- F_3($/A$) = 0.7125

$$F_3(A\$/SFr) = \frac{F_3(\$/SFr)}{F_3(\$/A\$)} = \frac{1.0104}{0.7125} = 1.4181$$

**Using European Terms (Equation 5.17):**

From Exhibit 5.7:
- F_3(A$/$) = 1.4035
- F_3(SFr/$) = 0.9897

$$F_3(A\$/SFr) = \frac{F_3(A\$/\$)}{F_3(SFr/\$)} = \frac{1.4035}{0.9897} = 1.4181$$

---

## Non-Deliverable Forward (NDF) Contracts

### Background

Some emerging market currencies are not freely traded due to government-instituted capital controls. It is not possible to obtain these currencies offshore in the spot market to settle a standard forward position.

### Definition

A **non-deliverable forward (NDF)** contract is settled in cash (usually U.S. dollars) at the difference between:
- The spot exchange rate on the maturity date
- The NDF rate

Multiplied by the notional amount of the contract.

### Key Characteristics

| Feature | NDF | Deliverable Forward (DF) |
|---------|-----|-------------------------|
| Settlement | Cash (usually USD) | Physical delivery |
| Currency delivered | None | Actual currencies |
| Use | Restricted currencies | Freely traded currencies |

### Currencies with NDF Markets

- Brazilian real (BRL)
- Indian rupee (INR)
- Russian ruble (RUB)
- Chinese yuan (CNY) - offshore NDF market since 1990s
- South Korean won (KRW)
- Taiwan dollar (TWD)
- And others

### Chinese Yuan Forward Markets

The forward market for the Chinese yuan consists of three parts:
1. **Offshore NDF market** - Starting in the 1990s
2. **Onshore DF market** - Since 2007
3. **Offshore DF market** - Since mid-2010

**Recent trend:** Chinese yuan DFs have been displacing NDFs offshore due to increasing internationalization of the yuan.

### NDF Settlement Example

**Contract Details:**
- Currency: Chinese yuan (CNY)
- Notional: CNY12,000,000
- Forward price: F($/CNY) = $0.1653

**At Maturity:**
- Spot rate: S($/CNY) = $0.1658

**Settlement Calculation:**

**Dollar value at forward rate:**
$$CNY12,000,000 \times \$0.1653/CNY = \$1,983,600$$

**Dollar value at spot rate:**
$$CNY12,000,000 \times \$0.1658/CNY = \$1,989,600$$

**Cash settlement (Long receives from Short):**
$$(0.1658 - 0.1653) \times CNY12,000,000 = \$6,000$$

**Note:** This $6,000 cash settlement is in lieu of physically receiving CNY12,000,000.

---

## Forward Market Statistics

### Market Size (from Exhibit 5.6)

| Category | Turnover (USD billion) | Percent |
|----------|----------------------|---------|
| **Outright Forwards (Total)** | **999** | **16%** |
| - with reporting dealers | 268 | 4% |
| - with other financial institutions | 615 | 10% |
| - with nonfinancial customers | 116 | 2% |

### Forward Swaps vs. Outright Forwards

| Type | Percentage of FX Trading |
|------|-------------------------|
| Forward swap transactions | ~50% |
| Outright forward trades | ~15% |
| Spot trades | ~32% |

---

## Key Formulas Summary

| Formula | Description |
|---------|-------------|
| F_N(j/k) = F_N($/k) / F_N($/j) | Forward cross-rate (American) |
| F_N(j/k) = F_N(j/$) / F_N(k/$) | Forward cross-rate (European) |
| f = [(F-S)/S] x (360/days) | Forward premium/discount (annualized) |
| Long payoff = S_T - F | Long forward position profit |
| Short payoff = F - S_T | Short forward position profit |

---

## Relationship to Interest Rates (Preview)

The forward premium or discount is related to the interest rate differential between two countries.

**Key relationship (to be covered in Chapter 6):**

$$\frac{F - S}{S} \approx i_\$ - i_f$$

Where:
- F = Forward rate (American terms)
- S = Spot rate (American terms)
- i_$ = U.S. dollar interest rate
- i_f = Foreign currency interest rate

**Rule of thumb:**
- When foreign interest rate < U.S. interest rate: Forward premium (F > S)
- When foreign interest rate > U.S. interest rate: Forward discount (F < S)

---

## Self-Test Questions

1. If S($/EUR) = 1.1233 and F_3($/EUR) = 1.1319, is the euro at a forward premium or discount?

2. Calculate the annualized forward premium for a 6-month forward if S($/GBP) = 1.3158 and F_6($/GBP) = 1.3277 (assume 182 days).

3. A trader takes a long position in EUR10,000,000 at F_3($/EUR) = 1.1319. If the spot rate at maturity is 1.1450, what is the profit?

4. What is the difference between an NDF and a deliverable forward?

5. Calculate the 3-month forward cross-rate F_3(EUR/GBP) given F_3($/EUR) = 1.1319 and F_3($/GBP) = 1.3218.

---

## Key Takeaways

1. Forward contracts lock in exchange rates for future delivery of currency
2. No money changes hands at contract initiation
3. Forward premium (F > S) indicates expected currency appreciation
4. Forward discount (F < S) indicates expected currency depreciation
5. Long position profits when spot at maturity exceeds forward rate
6. Short position profits when spot at maturity is below forward rate
7. Forward cross-rates are calculated similarly to spot cross-rates
8. NDFs allow trading in currencies with capital controls via cash settlement
9. Forward premiums/discounts relate to interest rate differentials (covered in Chapter 6)
