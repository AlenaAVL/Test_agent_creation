# Empirical Tests of Currency Options, Summary, and Practice Problems

## Empirical Tests of Currency Options

### Testing the Boundary Relationships

**Shastri and Tandon (1985)** empirically tested the American boundary relationships (Equations 7.4, 7.5, 7.6, 7.7, 7.8, and 7.9) using PHLX put and call data.

**Findings**:
- Discovered many violations of the boundary relationships
- Concluded that **nonsimultaneous data** could account for most of the violations

### Testing Immediate Exercise Boundaries

**Bodurtha and Courtadon (1986)** tested the immediate exercise boundary relationships (Equations 7.4 and 7.5) for PHLX American put and call options.

**Findings**:
- Found many violations when using **last daily trade data**
- However, when they used **simultaneous price data** and incorporated **transaction costs**, they concluded that PHLX American currency options are **efficiently priced**

### Testing the European Option-Pricing Model

**Shastri and Tandon (1986)** tested the European option-pricing model using PHLX American put and call data.

**Findings**:
- A nonmember of the PHLX could **not earn abnormal profits** from the hedging strategies they examined
- This implies that the European option-pricing model **works well** in pricing American currency options

### American Option Pricing

**Barone-Adesi and Whaley (1987)** found that:
- The European option-pricing model works well for pricing American currency options that are **at or out-of-the-money**
- The model does **not do well** in pricing **in-the-money** calls and puts
- For in-the-money options, their **approximate American option-pricing model** yields superior results

---

## Chapter Summary

This chapter introduced currency futures and options on foreign exchange. These instruments are useful for speculating on foreign exchange price movements and hedging exchange rate uncertainty.

### Key Points

1. **Forward, futures, and options contracts** are derivative, or contingent claim, securities. Their value is derived or contingent upon the value of the asset that underlies these securities.

2. **Forward and futures contracts** are similar instruments, but there are differences:
   - Both are contracts to buy or sell a certain quantity of a specific underlying asset at some specific price in the future
   - Futures contracts are exchange-traded with standardized features (contract size and maturity date)
   - Forward contracts are OTC with tailor-made terms

3. **Futures contracts are marked-to-market** on a daily basis at the new settlement price:
   - Performance bond account is increased or decreased
   - Reflects daily realized profits or losses
   - Results from change in futures settlement price from previous day

4. **A futures market requires speculators and hedgers** to effectively operate:
   - Hedgers attempt to avoid the risk of price change
   - Speculators attempt to profit from anticipating future price changes

5. **The CME Group is the largest currency futures exchange**

6. **The pricing equation** typically used to price currency futures is the **IRP relationship**, also used to price currency forward contracts

7. **An option** is the right, but not the obligation, to buy or sell the underlying asset:
   - Call options give the right to buy
   - Put options give the right to sell
   - American options can be exercised anytime during their life
   - European options can only be exercised at maturity

8. **Exchange-traded options** with standardized features are traded on two exchanges:
   - Options on spot foreign exchange: NASDAQ OMX PHLX
   - Options on currency futures: CME

9. **Basic boundary expressions** for put and call option prices were developed and examined using actual option-pricing data

10. **A European option-pricing model** for put and call options was presented and explained using actual market data

---

## Key Words and Definitions

| Term | Definition |
|------|------------|
| **American option** | Option that can be exercised at any time during its life |
| **at-the-money** | Option where spot price approximately equals exercise price |
| **call** | Option to buy the underlying asset |
| **clearinghouse** | Third party to all futures transactions, eliminating counterparty risk |
| **commission** | Single round-trip fee paid to transact in futures market |
| **contingent claim security** | Security whose value depends on value of underlying asset |
| **contract size** | Standardized amount of underlying currency per futures contract |
| **daily price limit** | Maximum daily change in settlement price allowed |
| **delivery months** | Specific months when futures contracts mature |
| **derivative security** | Security whose value is derived from underlying asset |
| **European option** | Option exercisable only at maturity |
| **exchange-traded** | Traded on organized exchanges with standardized terms |
| **exercise price** | Price at which option holder can buy/sell underlying asset |
| **futures** | Standardized, exchange-traded contract for future delivery |
| **hedgers** | Participants seeking to avoid price variation risk |
| **in-the-money** | Option with positive intrinsic value |
| **initial performance bond** | Margin deposited to establish futures position |
| **intrinsic value** | Immediate exercise value of option |
| **long** | Buyer of futures or options contract |
| **maintenance performance bond** | Minimum margin level before margin call |
| **marked-to-market** | Daily settlement of gains/losses |
| **maturity date** | Date when contract expires |
| **nearby** | Contract closest to expiration |
| **open interest** | Total outstanding contracts for a delivery month |
| **option** | Right (not obligation) to buy or sell at specified price |
| **out-of-the-money** | Option with no intrinsic value |
| **premium** | Price paid for an option |
| **price convergence** | Futures price converging to spot at expiration |
| **price discovery** | Using market prices to forecast future spot rates |
| **put** | Option to sell the underlying asset |
| **reversing trade** | Trade to close out existing position |
| **settled-up** | Daily marking-to-market |
| **settlement price** | Closing price used for daily settlement |
| **short** | Seller of futures or options contract |
| **speculators** | Participants attempting to profit from price changes |
| **standardized** | Fixed contract terms (size, maturity) |
| **striking price** | Same as exercise price |
| **time value** | Option premium minus intrinsic value |
| **writer** | Seller of an option |
| **zero-sum game** | Sum of long and short daily settlements equals zero |

---

## Review Questions

1. **Explain the basic differences between the operation of a currency forward market and a futures market.**

2. **For a derivatives market to function most efficiently, two types of economic agents are needed: hedgers and speculators. Explain.**

3. **Why are most futures positions closed out through a reversing trade rather than held to delivery?**

4. **How can the FX futures market be used for price discovery?**

5. **What is the major difference in the obligation of one with a long position in a futures (or forward) contract in comparison to an options contract?**

6. **What is meant by the terminology that an option is in-, at-, or out-of-the-money?**

7. **List the arguments (variables) of which an FX call or put option model price is a function. How do the call and put premiums change with respect to a change in the arguments?**

---

## Practice Problems

### Problem 1: Marking-to-Market (Short Position)

Assume today's settlement price on a CME EUR futures contract is **$1.3140/EUR**. You have a **short position** in one contract. Your performance bond account currently has a balance of **$1,700**. The next three days' settlement prices are **$1.3126, $1.3133, and $1.3049**.

Calculate the changes in the performance bond account from daily marking-to-market and the balance of the performance bond account after the third day.

**Solution**:
- Contract size: EUR 125,000

| Day | Settlement Price | Price Change | Daily P/L | Account Balance |
|-----|-----------------|--------------|-----------|-----------------|
| 0 | $1.3140 | - | - | $1,700.00 |
| 1 | $1.3126 | -$0.0014 | +$175.00 | $1,875.00 |
| 2 | $1.3133 | +$0.0007 | -$87.50 | $1,787.50 |
| 3 | $1.3049 | -$0.0084 | +$1,050.00 | $2,837.50 |

**Note**: For short position, profit when price falls, loss when price rises.

---

### Problem 2: Marking-to-Market (Long Position)

Do Problem 1 again assuming you have a **long position** in the futures contract.

**Solution**:

| Day | Settlement Price | Price Change | Daily P/L | Account Balance |
|-----|-----------------|--------------|-----------|-----------------|
| 0 | $1.3140 | - | - | $1,700.00 |
| 1 | $1.3126 | -$0.0014 | -$175.00 | $1,525.00 |
| 2 | $1.3133 | +$0.0007 | +$87.50 | $1,612.50 |
| 3 | $1.3049 | -$0.0084 | -$1,050.00 | $562.50 |

**Note**: For long position, profit when price rises, loss when price falls.

---

### Problem 3: Face Value of Open Interest

Using the quotations in Exhibit 7.3, calculate the **face value** of the open interest in the September 2019 Swiss franc futures contract.

**Solution**:
- Contract size: CHF 125,000
- Open interest: 42 contracts
- Settlement price: $1.0179/CHF

**Face value** = 42 contracts x CHF 125,000 = **CHF 5,250,000**

**USD value** = CHF 5,250,000 x $1.0179 = **$5,343,975**

---

### Problem 4: Speculation with Mexican Peso Futures (Bullish)

Using the quotations in Exhibit 7.3, the June 2019 Mexican peso futures contract has a price of **$0.05143/MXN**. You believe the spot price in June will be **$0.05795/MXN**.

a) What speculative position would you enter to profit from your beliefs?
b) Calculate anticipated profits for three contracts.
c) What is your profit/loss if the futures price is an unbiased predictor of the future spot?

**Solution**:

a) Take a **long position** (buy futures) because you expect the peso to appreciate.

b) **If correct** ($S_T = $0.05795):
```
Profit = ($0.05795 - $0.05143) x MXN 500,000 x 3 contracts
       = $0.00652 x 1,500,000
       = $9,780
```

c) **If futures price is unbiased predictor** ($S_T = $0.05143):
```
Profit = ($0.05143 - $0.05143) x MXN 500,000 x 3 contracts
       = $0
```

---

### Problem 5: Speculation with Mexican Peso Futures (Bearish)

Do Problem 4 again assuming you believe the June 2019 spot price will be **$0.04491/MXN**.

**Solution**:

a) Take a **short position** (sell futures) because you expect the peso to depreciate.

b) **If correct** ($S_T = $0.04491):
```
Profit = ($0.05143 - $0.04491) x MXN 500,000 x 3 contracts
       = $0.00652 x 1,500,000
       = $9,780
```

c) **If futures price is unbiased predictor** ($S_T = $0.05143):
```
Profit = ($0.05143 - $0.05143) x MXN 500,000 x 3 contracts
       = $0
```

---

### Problem 6: Long Call Option Terminal Values

Using the market data in Exhibit 7.6, show the net terminal value of a long position in one **110 Sep Japanese yen European call** contract at the following terminal spot prices (cents per yen): 101, 105, 110, 115, and 119.

**Given**:
- Strike: 110 cents per 100 yen
- Premium: 1.40 cents per 100 yen (from Exhibit 7.6: 110 Sep call)
- Contract size: JPY 1,000,000 = 10,000 units of 100 yen

**Solution**:

| Terminal Spot ($S_T$) | Exercise Value | Premium Paid | Net Value (per 100 yen) | Net Value (contract) |
|----------------------|----------------|--------------|------------------------|---------------------|
| 101 | Max[101-110,0] = 0 | 1.40 | -1.40 | -$140 |
| 105 | Max[105-110,0] = 0 | 1.40 | -1.40 | -$140 |
| 110 | Max[110-110,0] = 0 | 1.40 | -1.40 | -$140 |
| 115 | Max[115-110,0] = 5 | 1.40 | +3.60 | +$360 |
| 119 | Max[119-110,0] = 9 | 1.40 | +7.60 | +$760 |

---

### Problem 7: Long Put Option Terminal Values

Using the market data in Exhibit 7.6, show the net terminal value of a long position in one **110 Sep Japanese yen European put** contract at the following terminal spot prices (cents per yen): 101, 105, 110, 115, and 119.

**Given**:
- Strike: 110 cents per 100 yen
- Premium: 2.89 cents per 100 yen (from Exhibit 7.6: 110 Sep put)
- Contract size: JPY 1,000,000 = 10,000 units of 100 yen

**Solution**:

| Terminal Spot ($S_T$) | Exercise Value | Premium Paid | Net Value (per 100 yen) | Net Value (contract) |
|----------------------|----------------|--------------|------------------------|---------------------|
| 101 | Max[110-101,0] = 9 | 2.89 | +6.11 | +$611 |
| 105 | Max[110-105,0] = 5 | 2.89 | +2.11 | +$211 |
| 110 | Max[110-110,0] = 0 | 2.89 | -2.89 | -$289 |
| 115 | Max[110-115,0] = 0 | 2.89 | -2.89 | -$289 |
| 119 | Max[110-119,0] = 0 | 2.89 | -2.89 | -$289 |

---

### Problem 8: Intrinsic and Time Value

Assume that the Japanese yen is trading at a spot price of **92.04 cents per 100 yen**. Further assume that the premium of an American call (put) option with a striking price of 93 is **2.10 (2.20) cents**. Calculate the intrinsic value and the time value of the call and put options.

**Solution**:

**Call Option**:
- Intrinsic value = Max[92.04 - 93, 0] = Max[-0.96, 0] = **0** (out-of-the-money)
- Time value = 2.10 - 0 = **2.10 cents**

**Put Option**:
- Intrinsic value = Max[93 - 92.04, 0] = Max[0.96, 0] = **0.96 cents** (in-the-money)
- Time value = 2.20 - 0.96 = **1.24 cents**

---

### Problem 9: American Call Option Minimum Price

Assume the spot Swiss franc is **$0.7000** and the six-month forward rate is **$0.6950**. What is the minimum price that a six-month American call option with a striking price of **$0.6800** should sell for in a rational market? Assume the annualized six-month Eurodollar rate is **3.5 percent**.

**Solution**:

For American call options:
$$C_a \geq Max[S_t - E, (F_T - E)/(1+i_\$), 0]$$

Calculate each bound:

1. **Intrinsic value**: $S_t - E = 0.7000 - 0.6800 = $0.0200$

2. **Present value of forward profit**:
   - $(1 + i_\$) = 1 + 0.035 \times (6/12) = 1.0175$
   - $(F_T - E)/(1+i_\$) = (0.6950 - 0.6800)/1.0175 = 0.0150/1.0175 = $0.0147$

**Minimum price** = Max[0.0200, 0.0147, 0] = **$0.0200** or **2.00 cents per CHF**

---

### Problem 10: American Put Option Minimum Price

Do Problem 9 again assuming an American **put option** instead of a call option.

**Solution**:

For American put options:
$$P_a \geq Max[E - S_t, (E - F_T)/(1+i_\$), 0]$$

Calculate each bound:

1. **Intrinsic value**: $E - S_t = 0.6800 - 0.7000 = -$0.0200$ (negative, so 0)

2. **Present value of forward profit**:
   - $(E - F_T)/(1+i_\$) = (0.6800 - 0.6950)/1.0175 = -0.0150/1.0175 = -$0.0147$ (negative, so 0)

**Minimum price** = Max[0, 0, 0] = **$0** (or very small positive amount)

---

### Problem 11: European Option Pricing

Use the European option-pricing models to value the call of Problem 9 and the put of Problem 10. Assume the annualized volatility of the Swiss franc is **14.2 percent**.

**Given**:
- $S_t$ = $0.7000
- $F_T$ = $0.6950
- $E$ = $0.6800
- $i_\$$ = 3.5% annualized
- $T$ = 0.5 years
- $\sigma$ = 14.2%

**Solution**:

**Step 1: Calculate d1 and d2**
$$d_1 = \frac{\ln(0.6950/0.6800) + 0.5 \times (0.142)^2 \times 0.5}{0.142 \times \sqrt{0.5}}$$

$$d_1 = \frac{\ln(1.0221) + 0.5 \times 0.0202 \times 0.5}{0.142 \times 0.7071}$$

$$d_1 = \frac{0.0219 + 0.00505}{0.1004} = \frac{0.0269}{0.1004} = 0.268$$

$$d_2 = 0.268 - 0.142 \times 0.7071 = 0.268 - 0.1004 = 0.168$$

**Step 2: Find N(d) values**
- $N(0.268) = 0.6057$
- $N(0.168) = 0.5667$
- $N(-0.268) = 0.3943$
- $N(-0.168) = 0.4333$

**Step 3: Calculate option prices**
- $(1 + i_\$)$ = 1.0175
- $e^{-i_\$ T} = e^{-0.035 \times 0.5} = e^{-0.0175} = 0.9827$

**Call**:
$$C_e = [0.6950 \times 0.6057 - 0.6800 \times 0.5667] \times 0.9827$$
$$C_e = [0.4210 - 0.3854] \times 0.9827 = 0.0356 \times 0.9827 = $0.0350$$

**Call premium = 3.50 cents per CHF**

**Put**:
$$P_e = [0.6800 \times 0.4333 - 0.6950 \times 0.3943] \times 0.9827$$
$$P_e = [0.2946 - 0.2740] \times 0.9827 = 0.0206 \times 0.9827 = $0.0202$$

**Put premium = 2.02 cents per CHF**

---

### Problem 12: Binomial Option Pricing

Use the binomial option-pricing model to value the call of Problem 9. The volatility of the Swiss franc is **14.2 percent**.

**Given**:
- $S_0$ = $0.7000
- $E$ = $0.6800
- $T$ = 0.5 years
- $\sigma$ = 14.2%
- $F_T$ = $0.6950
- $(1 + i_\$)$ = 1.0175

**Solution**:

**Step 1: Calculate u and d**
$$u = e^{\sigma\sqrt{T}} = e^{0.142 \times \sqrt{0.5}} = e^{0.142 \times 0.7071} = e^{0.1004} = 1.1056$$

$$d = 1/u = 1/1.1056 = 0.9045$$

**Step 2: Calculate possible future spot rates**
$$S_{uT} = 0.7000 \times 1.1056 = $0.7739$$
$$S_{dT} = 0.7000 \times 0.9045 = $0.6332$$

**Step 3: Calculate option values at expiration**
$$C_{uT} = Max[0.7739 - 0.6800, 0] = $0.0939$$
$$C_{dT} = Max[0.6332 - 0.6800, 0] = $0$$

**Step 4: Calculate risk-neutral probability**
$$q = \frac{F_T - S_0 \cdot d}{S_0(u - d)} = \frac{0.6950 - 0.7000 \times 0.9045}{0.7000 \times (1.1056 - 0.9045)}$$

$$q = \frac{0.6950 - 0.6332}{0.7000 \times 0.2011} = \frac{0.0618}{0.1408} = 0.439$$

**Step 5: Calculate call option price**
$$C_0 = \frac{q \times C_{uT} + (1-q) \times C_{dT}}{1 + i_\$}$$

$$C_0 = \frac{0.439 \times 0.0939 + 0.561 \times 0}{1.0175} = \frac{0.0412}{1.0175} = $0.0405$$

**Call premium (binomial) = 4.05 cents per CHF**

---

## Mini Case: The Options Speculator

### Problem Statement

A speculator is considering the purchase of **five three-month Japanese yen call options** with:
- Striking price: **96 cents per 100 yen**
- Premium: **1.35 cents per 100 yen**
- Spot price: **95.28 cents per 100 yen**
- 90-day forward rate: **95.71 cents per 100 yen**
- Contract size: JPY 1,000,000 (10,000 units of 100 yen)

The speculator believes the yen will appreciate to **$1.00 per 100 yen** over the next three months.

### Part 1: Graph the Call Option Cash Flow Schedule

```
            Profit (cents per 100 yen)
                    +
                    |                          /
                    |                         /
                    |                        /
                    |                       /
         0 ---------+----------------------/---------> S_T (cents/100 yen)
         -1.35 _____|__________           / E = 96
                    |          |         /
                    |          |        /
                    |          |       /    Breakeven = 96 + 1.35 = 97.35
                    -          |      /

            OTM           ATM        ITM
```

### Part 2: Profit if Yen Appreciates to $1.00/100 yen

**Exercise value per unit**: $S_T - E = 100 - 96 = 4$ cents

**Net profit per unit**: $4 - 1.35 = 2.65$ cents per 100 yen

**Total profit**:
$$Profit = 2.65 \text{ cents} \times 10,000 \text{ units} \times 5 \text{ contracts} = \$1,325$$

### Part 3: Profit if Yen Appreciates Only to Forward Rate ($0.9571/100 yen)

**Exercise value per unit**: $S_T - E = 95.71 - 96 = -0.29$ cents

**Decision**: Option expires **out-of-the-money**, not exercised

**Net loss per unit**: $-1.35$ cents (premium paid)

**Total loss**:
$$Loss = -1.35 \text{ cents} \times 10,000 \text{ units} \times 5 \text{ contracts} = -\$675$$

### Part 4: Breakeven Spot Price

**Breakeven condition**: Exercise value equals premium paid

$$S_T - E = C_e$$
$$S_T = E + C_e = 96 + 1.35 = 97.35 \text{ cents per 100 yen}$$

Or equivalently: **$0.9735/100 yen** or **$0.009735/yen**

---

## References and Suggested Readings

### Foundational Research

- **Barone-Adesi, Giovanni, and Robert Whaley** (1987). "Efficient Analytic Approximation of American Option Values." *Journal of Finance* 42, pp. 301-20.

- **Biger, Nahum, and John Hull** (1983). "The Valuation of Currency Options." *Financial Management* 12, pp. 24-28.

- **Black, Fischer** (1976). "The Pricing of Commodity Contracts." *Journal of Financial Economics* 3, pp. 167-79.

- **Black, Fischer and Myron Scholes** (1973). "The Pricing of Options and Corporate Liabilities." *Journal of Political Economy* 81, pp. 637-54.

### Empirical Studies

- **Bodurtha, James, Jr., and George Courtadon** (1986). "Efficiency Tests of the Foreign Currency Options Market." *Journal of Finance* 41, pp. 151-62.

- **Shastri, Kuldeep, and Kishore Tandon** (1985). "Arbitrage Tests of the Efficiency of the Foreign Currency Options Market." *Journal of International Money and Finance* 4, pp. 455-68.

- **Shastri, Kuldeep, and Kishore Tandon** (1986). "Valuation of Foreign Currency Options: Some Empirical Tests." *Journal of Financial and Quantitative Analysis* 21, pp. 145-60.

### Option Pricing Models

- **Cox, John C., Jonathan E. Ingersoll, and Stephen A. Ross** (1981). "The Relation between Forward Prices and Futures Prices." *Journal of Financial Economics* 9, pp. 321-46.

- **Cox, John C., Stephen A. Ross, and Mark Rubinstein** (1979). "Option Pricing: A Simplified Approach." *Journal of Financial Economics* 7, pp. 229-63.

- **Garman, Mark, and Steven Kohlhagen** (1983). "Foreign Currency Option Values." *Journal of International Money and Finance* 2, pp. 231-38.

- **Grabbe, J. Orlin** (1983). "The Pricing of Call and Put Options on Foreign Exchange." *Journal of International Money and Finance* 2, pp. 239-54.

- **Merton, Robert** (1973). "Theory of Rational Option Pricing." *The Bell Journal of Economics and Management Science* 4, pp. 141-83.

- **Rendleman, Richard J., Jr., and Brit J. Bartter** (1979). "Two-State Option Pricing." *Journal of Finance* 34, pp. 1093-1110.

---

## Key Takeaways from This Chapter

1. **Futures and options** are essential derivative instruments for FX risk management
2. **Futures** offer standardization and daily settlement; **forwards** offer customization
3. **Options** provide asymmetric payoffs - limited downside with unlimited upside potential
4. **Boundary conditions** establish minimum rational prices for options
5. **Binomial model** provides intuitive framework for option pricing
6. **Black-Scholes-Merton** is the standard European option pricing model
7. **Empirical evidence** supports efficient pricing of currency options
8. Both instruments are useful for **hedging** and **speculation**
