# Bilateral Netting of Internal and External Net Cash Flows

## Overview

Up to this point, the chapter has treated two types of cash flows separately:
1. **Interaffiliate flows** (multilateral netting) - Exhibit 19.6
2. **External transaction flows** - Exhibit 19.8

While it was easier to develop the concepts separately, it is not necessary, practical, or efficient to handle them as two separate processes. This section shows how to **bilaterally net** these two sets of flows for maximum efficiency.

---

## The Two Sets of Cash Flows

### Set 1: Multilateral Netting of Interaffiliate Flows (Exhibit 19.6)

| Affiliate | Net Receipts from (Payments to) Central Depository |
|-----------|---------------------------------------------------|
| U.S. | +$55,000 (receives) |
| Canada | -$15,000 (pays) |
| Germany | $0 (no transfer) |
| U.K. | -$40,000 (pays) |

**Total Flow Through Depository**: $55,000

### Set 2: External Transactions (Exhibit 19.8)

| Affiliate | Net External Position | Flow Direction |
|-----------|----------------------|----------------|
| U.S. | +$20,000 | Remits surplus to pool |
| Canada | -$30,000 | Receives from pool |
| Germany | +$75,000 | Remits surplus to pool |
| U.K. | -$25,000 | Receives from pool |

**Total Flow Through Depository**: $95,000 in + $55,000 out = $150,000

---

## The Problem: Two Separate Flow Systems

If handled separately, total flows through the central depository would be:

```
Interaffiliate netting flows:     $55,000
External transaction flows:       $150,000 ($95,000 + $55,000)
─────────────────────────────────────────
Total separate flows:             $205,000
```

This is inefficient - we can do better by netting these two sets against each other.

---

## Exhibit 19.9: Combined Netting

### The Solution: Net Internal and External Flows Together

For each affiliate, calculate:
```
Net Flow = Net from Multilateral Netting (a) - Net from External Transactions (b)
```

| Affiliate | Net Receipts from Multilateral Netting (a) | Net Excess Cash from External Transactions (b) | Net Flow (a - b) |
|-----------|-------------------------------------------|-----------------------------------------------|------------------|
| United States | $55,000 | $20,000 | **$35,000** |
| Canada | ($15,000) | ($30,000) | **$15,000** |
| Germany | $0 | $75,000 | **($75,000)** |
| United Kingdom | ($40,000) | ($25,000) | **($15,000)** |
| **Total** | | | **($40,000)** |

### Interpretation of Net Flow Column

**Positive value**: Payment TO the affiliate FROM the central cash depository
**Negative value**: Payment FROM the affiliate TO the central cash depository

### Results

| Affiliate | Action | Amount |
|-----------|--------|--------|
| U.S. | **Receives** from central depository | $35,000 |
| Canada | **Receives** from central depository | $15,000 |
| Germany | **Pays** to central depository | $75,000 |
| U.K. | **Pays** to central depository | $15,000 |

---

## Exhibit 19.10: Combined Flow Diagram

```
                        U.S. Parent
                          ^
                          |
                      $35,000 (receives)
                          |
                    +-----+-----+
         $75,000    |           |    $15,000
         (pays) --->|  Central  |<--- (pays)
                    |Depository |
                    +-----+-----+
                          |
                          | $15,000 (receives)
                          v
                      Canadian
                      Affiliate

        German                    U.K.
        Affiliate                Affiliate
```

### Flow Summary

| Direction | Flow |
|-----------|------|
| **INTO Central Depository** | |
| From Germany | $75,000 |
| From U.K. | $15,000 |
| **Total In** | **$90,000** |
| **OUT OF Central Depository** | |
| To U.S. | $35,000 |
| To Canada | $15,000 |
| **Total Out** | **$50,000** |
| **Net Increase in Depository** | **$40,000** |

---

## Calculating the Savings

### Before Combined Netting
Two separate sets of flows:
- Multilateral netting: $55,000
- External transactions: $150,000
- **Total: $205,000**

### After Combined Netting
Single set of combined flows:
- Flows into depository: $90,000
- Flows out of depository: $50,000
- **Total: $140,000**

### Savings
```
Reduction in flows: $205,000 - $140,000 = $65,000 per week
At 0.5% transaction cost: $65,000 x 0.005 = $325 saved per week
Annual savings: $325 x 52 = $16,900
```

---

## Step-by-Step Calculation Process

### Step 1: Calculate Multilateral Netting Position
From the interaffiliate payments matrix, determine each affiliate's net position:
- Net Receipts = Total Interaffiliate Receipts - Total Interaffiliate Disbursements

### Step 2: Calculate External Net Position
From external transactions:
- Net External = External Receipts - External Disbursements

### Step 3: Combine the Two Positions
For each affiliate:
```
Combined Net = Multilateral Net Position - External Net Position
```

**Why subtract?**
- Positive multilateral net = affiliate receives funds (use for own needs first)
- Positive external net = affiliate has surplus cash (can fund others)
- By subtracting, we find the TRUE net flow needed with the central depository

### Step 4: Verify Balance
```
Sum of all Combined Nets should equal:
-(Total External Net of MNC)

In Teltrex case:
$35,000 + $15,000 - $75,000 - $15,000 = -$40,000
Which equals -(+$40,000 MNC external net)
```

---

## Worked Example: U.S. Parent

### Given Data
- Multilateral netting position: +$55,000 (receives from other affiliates)
- External net position: +$20,000 (surplus from external transactions)

### Without Combined Netting
1. U.S. receives $55,000 from pool (interaffiliate netting)
2. U.S. remits $20,000 to pool (external surplus)
3. **Net: $55,000 + $20,000 = $75,000 in flows**

### With Combined Netting
```
Combined Net = $55,000 - $20,000 = $35,000
```
- U.S. simply receives one payment of $35,000 from the pool
- **Net: $35,000 in flows** (53% reduction)

---

## Worked Example: Germany

### Given Data
- Multilateral netting position: $0 (balanced interaffiliate)
- External net position: +$75,000 (surplus from external transactions)

### Without Combined Netting
1. Germany: No interaffiliate transfer (net = 0)
2. Germany remits $75,000 to pool (external surplus)
3. **Net: $75,000 in flows**

### With Combined Netting
```
Combined Net = $0 - $75,000 = -$75,000
```
- Germany remits $75,000 to the pool
- **Net: $75,000 in flows** (no change in this case)

---

## Worked Example: Canada

### Given Data
- Multilateral netting position: -$15,000 (pays to other affiliates)
- External net position: -$30,000 (shortage from external transactions)

### Without Combined Netting
1. Canada pays $15,000 to pool (interaffiliate netting)
2. Canada receives $30,000 from pool (to cover shortage)
3. **Net: $15,000 + $30,000 = $45,000 in flows**

### With Combined Netting
```
Combined Net = -$15,000 - (-$30,000) = -$15,000 + $30,000 = $15,000
```
- Canada simply receives one payment of $15,000 from the pool
- **Net: $15,000 in flows** (67% reduction)

---

## Summary Comparison

| Affiliate | Separate Flows | Combined Flows | Reduction |
|-----------|----------------|----------------|-----------|
| U.S. | $75,000 | $35,000 | 53% |
| Canada | $45,000 | $15,000 | 67% |
| Germany | $75,000 | $75,000 | 0% |
| U.K. | $65,000 | $15,000 | 77% |
| **Total** | **$260,000** | **$140,000** | **46%** |

*Note: The total here counts flows in both directions for illustration*

---

## Benefits of Combined Netting

### 1. Reduced Transaction Volume
- Single net payment per affiliate (when possible)
- Fewer wire transfers
- Lower transaction costs

### 2. Simplified Administration
- One settlement per affiliate per period
- Easier reconciliation
- Clearer documentation

### 3. Reduced Float
- Fewer transactions = less time with funds in transit
- Better use of working capital

### 4. Clearer Cash Planning
- Each affiliate knows exactly one number
- Simpler forecasting

---

## Implementation Considerations

### Timing Alignment
- External transactions may occur throughout the period
- Interaffiliate transactions settled on fixed schedule
- Need to align timing for effective combined netting

### Currency Management
- External transactions in various currencies
- Must convert to common currency for netting calculation
- Central depository handles currency conversion

### Information Flow
- Affiliates must report external positions promptly
- Forecasting accuracy critical for cash planning
- Real-time systems preferred

---

## Key Formulas

### Combined Net Flow for Each Affiliate
```
Net Flow(i) = Multilateral Netting Position(i) - External Net Position(i)
```

### Verification Check
```
Sum of all Net Flows = -(MNC External Net Position)
```

### Transaction Cost Savings
```
Savings = (Separate Flows - Combined Flows) x Transaction Cost Rate
```

---

## Key Takeaways

1. **Two types of flows** (interaffiliate and external) can be **bilaterally netted** together
2. Combined netting results in **single net flow** per affiliate with the central depository
3. Teltrex example shows reduction from $205,000 to **$140,000** in total flows
4. **46% reduction** in transaction volume through combined netting
5. Benefits include reduced costs, simpler administration, and less float
6. Requires **coordination of timing** and **accurate forecasting**

---

*Previous: [Centralized Cash Depository](04-centralized-cash-depository.md)*
*Next: [Reduction in Precautionary Cash Balances](06-precautionary-cash-balances.md)*
