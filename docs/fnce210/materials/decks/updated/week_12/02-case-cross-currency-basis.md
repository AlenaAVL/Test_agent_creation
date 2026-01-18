# Cross-Currency Basis Swaps: Understanding Global Funding Markets
## FNCE210 Week 12 Supplementary Material

---

## Overview

Cross-currency basis swaps are a critical component of global funding markets, allowing institutions to exchange floating-rate payments in different currencies. The "basis" - the spread added to one leg of the swap - provides important signals about relative funding costs and market stress. This case study examines the mechanics, market dynamics, and implications for international finance.

---

## Part 1: Understanding Cross-Currency Basis Swaps

### What Is a Cross-Currency Basis Swap?

**Definition**: A cross-currency basis swap is a floating-for-floating currency swap where both legs reference floating rates (typically RFRs) in different currencies, with one leg typically paying SOFR flat and the other paying a foreign RFR plus or minus a spread (the "basis").

### Basic Structure

```
At Inception:
Party A ----[USD Principal]----> Party B
Party A <---[EUR Principal]---- Party B
(Exchanged at spot FX rate)

During Term:
Party A ----[SOFR flat]---------> Party B
Party A <---[EURIBOR + Basis]--- Party B
(Periodic floating payments)

At Maturity:
Party A ----[USD Principal]----> Party B
Party A <---[EUR Principal]---- Party B
(Re-exchange at original FX rate)
```

### The Basis Explained

```
Cross-Currency Basis = Spread added to non-USD leg

If Basis is Negative:
- USD funding is "expensive" relative to RFR
- Non-USD holder pays LESS than RFR to receive USD
- Reflects USD funding premium

If Basis is Positive:
- Non-USD funding is "expensive"
- Non-USD holder pays MORE than RFR
- Reflects foreign currency funding premium

Typical Market (2024-2025):
- EUR/USD basis: Near zero to slightly negative
- JPY/USD basis: Consistently negative
- GBP/USD basis: Near neutral
```

---

## Part 2: Market Size and Structure

### Market Statistics (2024)

```
Cross-Currency Swap Market:
- Total notional: $7+ trillion
- Trade count growth: +12% YoY
- Notional volume growth: +21% YoY
- Record year for volumes

Currency Pair Distribution:
1. EUR/USD: Largest (medium-term focus)
2. JPY/USD: Second largest (short-term focus)
3. GBP/USD: Third (long-term focus, declining)
4. Others: AUD, CAD, CHF, etc.
```

### Maturity Structure by Currency

| Currency Pair | Primary Maturities | Characteristics |
|---------------|-------------------|-----------------|
| EUR/USD | 1y, 5y, 10y peaks | Medium-term focus |
| JPY/USD | 1y, 2y, 3y peaks | Short-term focus |
| GBP/USD | 10y+ significant | Long-term focus |

### Trading Venues

```
Execution Methods (2024):
- SEF (Swap Execution Facility): 65% (down from 79%)
- Bilateral/Voice: 35%

Clearing Status:
- Cross-currency swaps: NOT centrally cleared
- Remain bilateral with margin requirements
- Unlike single-currency IRS (mandatory clearing)

Concerns:
- Declining SEF transparency
- Limited D2C SEF participation
- Bilateral execution increasing
```

---

## Part 3: Relationship to Covered Interest Parity

### Covered Interest Parity (CIP)

**Textbook CIP**:
```
F/S = (1 + i_domestic) / (1 + i_foreign)

Where:
F = Forward exchange rate
S = Spot exchange rate
i = Interest rates

Implication: Forward premium/discount should equal interest rate differential
```

### CIP Deviations and the Basis

**In Practice**: CIP deviations are common and persistent.

```
CIP Deviation = Actual forward premium - Theoretical forward premium

Cross-Currency Basis ≈ CIP Deviation (for comparable maturities)

Why Deviations Exist:
1. Different credit risks across currencies
2. Regulatory costs (capital, leverage ratios)
3. Supply/demand imbalances
4. Hedging demand asymmetries
5. Balance sheet constraints
```

### Post-Crisis Persistence

```
Historical CIP Deviations:
Pre-2008: Small, short-lived (within transaction costs)
2008-2009: Large, widening during crisis
2010-present: Persistent, systematic

Causes of Persistence:
- Bank regulation (Basel III)
- Quarter-end/year-end effects
- Central bank policies
- FX hedging demand concentration
```

---

## Part 4: Drivers of the Basis

### Supply and Demand Factors

**Demand for USD Funding**:
```
Major USD Demanders:
1. Non-US banks funding USD assets
2. Insurers hedging USD liabilities
3. Asset managers with USD exposure
4. Corporations with USD debt

Sources:
- Cross-border lending
- Dollar-denominated securities
- Trade finance
```

**Supply of USD via Swaps**:
```
Major USD Suppliers:
1. US banks with foreign currency needs
2. Money market funds (indirectly)
3. Corporations with USD excess
4. Central bank swap lines (crisis)
```

### Structural Factors

| Factor | Impact on Basis |
|--------|-----------------|
| Bank capital requirements | Widens basis (limits supply) |
| Leverage ratio constraints | Widens basis (repo limits) |
| Quarter-end reporting | Temporary spikes |
| Central bank policies | Can narrow or widen |
| USD strength | Usually negative basis |

### The "Turn" Effect

```
Year-End/Quarter-End Dynamics:

Phenomenon:
- Basis widens significantly at reporting dates
- Banks reduce balance sheet exposure
- Dollar funding becomes scarce

Example (Year-End 2024):
- EUR/USD basis typically widens 20-50 bps
- JPY/USD basis can widen 50-100+ bps
- Effect reverses quickly after turn

Implications:
- Timing matters for swap execution
- Budget for turn costs
- Consider alternative funding
```

---

## Part 5: Market Participants and Strategies

### Who Uses Cross-Currency Basis Swaps?

**Banks**:
```
Use Cases:
- Fund foreign currency assets
- Manage FX mismatch
- Arbitrage funding costs
- Regulatory capital optimization

Example:
Japanese bank with USD loan portfolio:
- Borrows JPY domestically (cheap)
- Swaps JPY for USD via basis swap
- Pays JPY floating, receives USD floating
- Net cost: USD SOFR + JPY basis cost
```

**Corporates**:
```
Use Cases:
- Hedge long-term FX exposure
- Convert foreign debt to domestic
- Access cheaper funding markets

Example:
European company with USD debt:
- Issues USD bonds (potentially cheaper)
- Swaps USD to EUR via basis swap
- Pays EUR floating, receives USD floating
- Achieves synthetic EUR debt
```

**Institutional Investors**:
```
Use Cases:
- Hedge foreign asset exposure
- Currency overlay programs
- Liability-driven investing

Example:
US pension fund with European equities:
- Owns EUR-denominated stocks
- Uses basis swap to hedge FX
- Pays USD, receives EUR
- Returns in USD terms
```

### Arbitrage Strategies

```
Basis Trading:
Long basis: Expect basis to widen
Short basis: Expect basis to narrow

Constraints:
- Balance sheet intensive
- Regulatory capital required
- Roll risk at maturity
- Margin/collateral needs
```

---

## Part 6: 2024-2025 Market Developments

### Volume Trends

```
2024 vs. 2023:
- Trade counts: +12%
- Notional volumes: +21%
- Record activity levels

Key Drivers:
- Rate volatility (central bank policy)
- FX volatility (USD strength)
- Hedging demand from corporates
- Bank funding needs
```

### Basis Levels by Currency

```
Recent Basis Observations (Late 2024):

Negative Basis (USD Premium):
- JPY: -30 to -50 bps (significant)
- CHF: -20 to -30 bps
- KRW, TWD: Negative
- CNH: Wide (capital controls factor)

Neutral/Near-Zero:
- EUR: -5 to +5 bps
- GBP: Near zero
- AUD, CAD: Near neutral

Positive Basis (rare):
- PLN: Positive basis
```

### New Product Developments

```
CME EUR/USD Cross-Currency Basis Futures:
- Launch: February 2025
- Cash settled to CME basis index
- Addresses OTC market fragmentation
- Standardized CSA assumptions

Benefits:
- Price transparency
- Central clearing
- Margin efficiency
- Position management
```

---

## Part 7: Risk Management

### Risks in Cross-Currency Basis Swaps

| Risk Type | Description | Mitigation |
|-----------|-------------|------------|
| **Basis risk** | Basis moves against position | Duration limits, hedging |
| **FX risk** | Exchange rate on principal | Typically matched |
| **Interest rate risk** | Rate changes affect value | Portfolio management |
| **Counterparty risk** | Default on bilateral swap | Margin, CSA |
| **Liquidity risk** | Cost to exit/roll position | Maturity matching |
| **Rollover risk** | Basis at maturity unknown | Laddered maturities |

### Valuation

```
Mark-to-Market:
Swap Value = PV(USD leg) - PV(Foreign leg at current FX)

Where:
- USD leg discounted at USD SOFR curve
- Foreign leg discounted at foreign RFR curve + basis curve
- Basis curve derived from market quotes

Sensitivities:
- USD rate DV01
- Foreign rate DV01
- Basis DV01
- FX delta
```

### Hedge Accounting Considerations

```
Under IFRS 9/ASC 815:
- Basis can create hedge ineffectiveness
- "Cost of hedging" approach available
- Must be consistent with risk management
- Documentation required
```

---

## Part 8: Implications for MNC Financial Management

### Funding Decisions

```
Key Questions for Treasurers:
1. Borrow in home currency and swap?
2. Borrow directly in foreign currency?
3. What maturity optimizes basis cost?
4. When to execute (avoid turn periods)?
```

### Example: Optimal Funding Structure

**Scenario**: US company needs EUR 100 million for 5 years

**Option A: Direct EUR Borrowing**
- Rate: 4.00% (higher due to limited EUR market access)
- No FX risk
- No basis exposure

**Option B: USD Borrowing + Swap**
- USD rate: 3.50% (better market access)
- Swap cost: SOFR for EURIBOR - 10 bps
- Net EUR cost: Approximately 3.40%
- Basis risk over 5 years

**Decision Factors**:
- Credit spread differential
- Current basis level
- Expected basis trajectory
- Administrative complexity
- Accounting treatment

### Strategic Considerations

```
When to Use Basis Swaps:
1. Home market borrowing advantage significant
2. Basis level favorable
3. Long-term funding need
4. Natural hedge potential

When to Avoid:
1. Basis volatile/elevated
2. Short-term/uncertain need
3. Complex accounting implications
4. Counterparty credit concerns
```

---

## Discussion Questions

1. **CIP Puzzle**: Why do covered interest parity deviations persist despite apparent arbitrage opportunities? What market frictions explain this?

2. **Regulatory Impact**: How have Basel III and bank capital requirements affected the cross-currency basis market? Is this a feature or bug of regulation?

3. **Funding Strategy**: If you were treasurer of a European MNC needing long-term USD funding, how would you decide between direct USD borrowing versus EUR borrowing plus a basis swap?

4. **Crisis Dynamics**: How did the basis behave during the 2008 financial crisis and COVID-19 period? What drove the moves and how were they resolved?

5. **Market Structure**: Why do cross-currency basis swaps remain uncleared while single-currency interest rate swaps are mandatorily cleared? Should this change?

---

## Key Terms

| Term | Definition |
|------|------------|
| **Basis** | Spread added to non-USD leg in cross-currency swap |
| **CIP** | Covered Interest Parity |
| **Turn** | Quarter/year-end reporting date effect |
| **CSA** | Credit Support Annex (collateral agreement) |
| **D2C** | Dealer-to-Customer (trading) |
| **SEF** | Swap Execution Facility |
| **RFR** | Risk-Free Rate |
| **SOFR** | Secured Overnight Financing Rate |
| **EURIBOR** | Euro Interbank Offered Rate |
| **Notional** | Reference principal for swap calculations |

---

## Key Statistics Summary

| Metric | Value | Period |
|--------|-------|--------|
| Market size | $7+ trillion | 2024 |
| Trade count growth | +12% | YoY 2024 |
| Notional growth | +21% | YoY 2024 |
| EUR/USD basis | ~0 to -10 bps | Late 2024 |
| JPY/USD basis | -30 to -50 bps | Late 2024 |
| On-SEF execution | 65% | 2024 |
| Largest pair | EUR/USD | Current |

---

## Sources

### Market Data and Analysis

- Clarus Financial Technology. "Cross Currency Swaps Review 2024." https://www.clarusft.com/cross-currency-swaps-review-2024/

- CME Group. "Understanding EUR/USD Cross-Currency Basis Futures." https://www.cmegroup.com/articles/2024/understanding-eur-usd-cross-currency-basis-futures.html

- BIS. "Recent trends in cross-currency basis." https://www.bis.org/events/bissymposium0517/symposium0517_1_nagano_wr.pdf

### Regulatory Sources

- ECB. "The derivatives clearing landscape in the euro area three years after Brexit." https://www.ecb.europa.eu/press/fie/box/html/ecb.fiebox202406_02.en.html

### Academic Source

- Eun, C. S., & Resnick, B. G. (2021). *International Financial Management* (9th ed.), Chapter 14. McGraw-Hill Education.

---

*This case study supplements FNCE210 Week 12: Interest Rate and Currency Swaps.*

**Document Version**: 1.0
**Created**: January 2026
**Prepared for**: FNCE210 Week 12 Supplementary Materials
