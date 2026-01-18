# Netting Systems

## Overview

**Netting** is a process that reduces the number and size of foreign exchange transactions between affiliates of a multinational corporation. Instead of each affiliate making separate payments to every other affiliate, net amounts are calculated and only the net differences are transferred.

This chapter covers two types of netting:
1. **Bilateral Netting**: Between pairs of affiliates
2. **Multilateral Netting**: Across all affiliates simultaneously

---

## The Problem Without Netting

From the Teltrex payments matrix (Exhibit 19.2), we saw:
- **12 separate FX transactions** among 4 affiliates
- **$350,000** total funds transferred
- **$1,750 weekly cost** (at 0.5% transaction rate)

This is inefficient because:
- Administrative time wasted arranging 12 transactions
- Transaction costs on full $350,000
- Opportunity cost of funds in float (often 3-5 days per transaction)

---

## Bilateral Netting

### Definition
Under a **bilateral netting** system, each pair of affiliates determines the net amount due between them, and only the net amount is transferred.

### How It Works

**Example: U.S. Parent and Canadian Affiliate**

| Flow | Amount |
|------|--------|
| Canada owes U.S. | $30,000 |
| U.S. owes Canada | $20,000 |
| **Net: Canada pays U.S.** | **$10,000** |

Instead of two transactions ($30,000 + $20,000 = $50,000), there is one transaction of $10,000.

### Exhibit 19.4: Bilateral Netting Results

Applying bilateral netting to all pairs:

| Pair | Gross Flows | Net Flow | Direction |
|------|-------------|----------|-----------|
| U.S. - Canada | $30,000 + $20,000 | $10,000 | Canada -> U.S. |
| U.S. - Germany | $35,000 + $10,000 | $25,000 | Germany -> U.S. |
| U.S. - U.K. | $60,000 + $40,000 | $20,000 | U.K. -> U.S. |
| Canada - Germany | $25,000 + $10,000 | $15,000 | Germany -> Canada |
| Canada - U.K. | $30,000 + $40,000 | $10,000 | Canada -> U.K. |
| Germany - U.K. | $20,000 + $30,000 | $10,000 | Germany -> U.K. |

### Visual: Bilateral Netting Flows

```
                        U.S. Parent
                       /     |      \
                 $10  /      |       \ $20
                     /   $25 |        \
                    v        v         v
              Canada      Germany      U.K.
                  \          |        /
               $15 \     $10 |       / $10
                    \        |      /
                     v       v     v
                   (Flows between affiliates)
```

**Resulting 6 Bilateral Net Flows:**
1. Canada to U.S.: $10,000
2. Germany to U.S.: $25,000
3. U.K. to U.S.: $20,000
4. Germany to Canada: $15,000
5. Canada to U.K.: $10,000
6. Germany to U.K.: $10,000

### Transaction Count with Bilateral Netting

**Formula:**
```
Maximum Transactions with Bilateral Netting = N(N - 1) / 2
```

**Teltrex Example:**
```
Transactions = 4(4 - 1) / 2 = 12 / 2 = 6 transactions
```

### Cost Savings from Bilateral Netting

| Metric | Without Netting | With Bilateral Netting |
|--------|-----------------|------------------------|
| Number of Transactions | 12 | 6 |
| Total Funds Transferred | $350,000 | $90,000 |
| Transaction Cost (@ 0.5%) | $1,750 | $450 |
| **Weekly Savings** | -- | **$1,300** |
| **Annual Savings** | -- | **$67,600** |

**Calculation:**
```
Funds eliminated from transfer: $350,000 - $90,000 = $260,000
Cost savings: $1,750 - $450 = $1,300 per week
```

---

## Multilateral Netting

### Definition
Under a **multilateral netting** system, each affiliate nets **all** its interaffiliate receipts against **all** its disbursements. It then transfers or receives the balance, depending on whether it is a net payer or net receiver.

### Key Insight
Recall from Exhibit 19.2:
```
Total Interaffiliate Receipts = Total Interaffiliate Disbursements = $350,000
```

Therefore:
```
Net funds to be received by affiliates = Net disbursements to be made by affiliates
```

### Calculating Net Positions

From the interaffiliate matrix:

| Affiliate | Total Receipts | Total Disbursements | Net Position |
|-----------|----------------|---------------------|--------------|
| U.S. | $125,000 | $70,000 | **+$55,000** (Net Receiver) |
| Canada | $70,000 | $85,000 | **-$15,000** (Net Payer) |
| Germany | $65,000 | $65,000 | **$0** (Balanced) |
| U.K. | $90,000 | $130,000 | **-$40,000** (Net Payer) |
| **Total** | $350,000 | $350,000 | $0 |

### Exhibit 19.5: Multilateral Netting Results

With multilateral netting, only the net positions are transferred:

```
                        U.S. Parent
                            ^
                            |
                    +-------+-------+
                    |  $55,000      |
                    |  (receives)   |
                    |               |
            +-------+               +-------+
            |                               |
       $15,000                         $40,000
       (pays)                          (pays)
            |                               |
            v                               v
        Canadian                          U.K.
        Affiliate                       Affiliate

        German Affiliate: $0 (no transfer needed)
```

**Only 2 transactions needed!** (Because Germany's net is zero)

### Transaction Count with Multilateral Netting

**Formula:**
```
Maximum Transactions with Multilateral Netting = N - 1
```

**Teltrex Example:**
```
Maximum Transactions = 4 - 1 = 3 transactions
Actual Transactions = 2 (because Germany's net = 0)
```

### Cost Savings from Multilateral Netting

| Metric | Without Netting | Bilateral | Multilateral |
|--------|-----------------|-----------|--------------|
| Number of Transactions | 12 | 6 | 2 |
| Total Funds Transferred | $350,000 | $90,000 | $55,000 |
| Transaction Cost (@ 0.5%) | $1,750 | $450 | $275 |
| **Weekly Savings vs. No Netting** | -- | $1,300 | **$1,475** |
| **Annual Savings vs. No Netting** | -- | $67,600 | **$76,700** |

---

## Comparison of Netting Methods

### Transaction Volume Reduction

| Method | Transactions | Funds Transferred | Reduction |
|--------|--------------|-------------------|-----------|
| No Netting | 12 | $350,000 | -- |
| Bilateral Netting | 6 | $90,000 | 74% |
| Multilateral Netting | 2 | $55,000 | **84%** |

### Formula Summary

| Metric | Formula |
|--------|---------|
| Transactions (No Netting) | N(N - 1) |
| Transactions (Bilateral) | N(N - 1) / 2 |
| Transactions (Multilateral) | N - 1 (maximum) |

### Decision Matrix

| Factor | Bilateral | Multilateral |
|--------|-----------|--------------|
| Complexity | Lower | Higher |
| Coordination Required | Between pairs only | Centralized oversight needed |
| Maximum Savings | Moderate | Higher |
| Administrative Structure | Minimal | Requires netting center |
| Suitable For | Smaller MNCs | Larger MNCs with many affiliates |

---

## Additional Benefits of Netting

### 1. Reduced Foreign Exchange Risk
Netting reduces the **volume of currency flows**, which directly reduces transaction exposure.

> "Multilateral netting reduces foreign exchange risk because currency flows are reduced. In a typical multilateral netting operation, it is common to cut FX volume and expense by up to 70 percent."

### 2. Reduced Intercompany Float
- Each wire transfer can take 3-5 days
- Fewer transactions = less funds tied up in transit
- Opportunity cost savings from reduced float

### 3. Administrative Efficiency
- Fewer transactions to initiate, track, and reconcile
- Reduced errors and disputes
- Simplified accounting

### 4. Better Exchange Rates
- Larger net transactions may command better FX rates
- More negotiating power with banks

---

## Implementing Multilateral Netting

### Required Infrastructure

1. **Netting Center Manager**
   - Has overview of all interaffiliate cash flows
   - Determines net payment amounts
   - Decides which affiliates pay or receive

2. **Standardized Settlement Periods**
   - All affiliates settle on the same schedule
   - Weekly, bi-weekly, or monthly cycles

3. **Common Reporting Currency**
   - All flows expressed in one currency
   - Simplifies netting calculations

4. **Information Systems**
   - Cash budget and forecasting
   - Real-time visibility into positions

### Netting Process Flow

```
Week 1: Forecast         Week 2: Execute
+------------------+     +------------------+
| 1. Gather        |     | 5. Settle        |
|    forecasts     |---->|    net amounts   |
+------------------+     +------------------+
        |                        ^
        v                        |
+------------------+     +------------------+
| 2. Build         |     | 4. Communicate   |
|    payments      |---->|    to affiliates |
|    matrix        |     +------------------+
+------------------+             ^
        |                        |
        v                        |
+------------------+     +------------------+
| 3. Calculate     |---->| (Approval if     |
|    net positions |     |  required)       |
+------------------+     +------------------+
```

---

## Worked Example: Cost Savings Calculation

### Given Data
- 4 affiliates
- $350,000 in gross interaffiliate flows
- Transaction cost: 0.5%

### Without Netting
```
Transactions: 4 x 3 = 12
Total transferred: $350,000
Cost: $350,000 x 0.005 = $1,750
```

### With Bilateral Netting
```
Transactions: 6 (maximum)
Total transferred: $90,000
Cost: $90,000 x 0.005 = $450
Savings: $1,750 - $450 = $1,300 per week
```

### With Multilateral Netting
```
Transactions: 2 (Germany balanced)
Total transferred: $55,000
Cost: $55,000 x 0.005 = $275
Savings: $1,750 - $275 = $1,475 per week
```

### Additional Savings: Bilateral to Multilateral
```
Additional savings: $450 - $275 = $175 per week
Annual additional savings: $175 x 52 = $9,100
```

---

## Regulatory Considerations

### Countries That Restrict Netting
Some countries require **gross settlement**:
- All receipts grouped into one large receipt
- All disbursements grouped into one large payment
- No netting of individual transactions

### Reason for Restrictions
> "The reason for requiring gross settlement is precisely the opposite of the reason that MNCs desire to net. By limiting netting, more needless foreign exchange transactions flow through the local banking system, thus generating income for the local banks that handle them."

### Implications
- MNCs must understand local regulations
- May need different strategies for different countries
- Some countries may be excluded from netting systems

---

## Key Takeaways

1. **Bilateral netting** reduces transactions by having each pair of affiliates net their flows
2. **Multilateral netting** is more powerful, reducing transactions to N-1 maximum
3. **Cost savings** come from reduced transaction fees and float
4. Typical FX volume reduction with multilateral netting: **up to 70%**
5. Netting also **reduces foreign exchange risk** by reducing currency flows
6. **Administrative infrastructure** (netting center) required for multilateral netting
7. Some countries **restrict netting** to support local banking systems
8. About **50%** of netting operations worldwide use multilateral netting without a centralized depository

---

## Formulas Summary

| Calculation | Formula |
|-------------|---------|
| Max transactions (no netting) | N(N - 1) |
| Max transactions (bilateral) | N(N - 1) / 2 |
| Max transactions (multilateral) | N - 1 |
| Transaction cost | Total Transferred x Cost Rate |
| Net position | Total Receipts - Total Disbursements |

---

*Previous: [Cash Budgeting and the Payments Matrix](02-cash-budgeting-payments-matrix.md)*
*Next: [Centralized Cash Depository](04-centralized-cash-depository.md)*
