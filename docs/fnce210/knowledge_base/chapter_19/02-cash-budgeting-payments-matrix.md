# Cash Budgeting and the Payments Matrix

## The Cash Budget: Foundation of Cash Management

The **cash budget** is a plan detailing the time and size of expected cash receipts and disbursements. It serves as the foundation of any cash management system.

### Key Characteristics

| Feature | Description |
|---------|-------------|
| **Planning Horizon** | Typically prepared for the fiscal year |
| **Planning Frequency** | Often uses weekly intervals |
| **Updates** | Periodically updated as the year progresses |
| **Scope** | Covers both internal (interaffiliate) and external transactions |
| **Currency** | Usually denominated in the reporting currency of the parent firm |

---

## Case Application: Teltrex International

The chapter uses Teltrex International to illustrate centralized cash management concepts.

### Company Profile

| Characteristic | Details |
|----------------|---------|
| **Headquarters** | California's Silicon Valley |
| **Business** | Manufactures low-priced quartz watches |
| **Markets** | North America and Europe |
| **Parent Location** | United States |
| **Affiliates** | Canada, Germany, United Kingdom |
| **Reporting Currency** | U.S. Dollar (USD) |
| **Functional Currency** | Local currency for each foreign affiliate |

### Organizational Structure

```
                    +------------------+
                    |   Teltrex Int'l  |
                    |   (U.S. Parent)  |
                    |   Silicon Valley |
                    +--------+---------+
                             |
          +------------------+------------------+
          |                  |                  |
    +-----+------+    +------+-----+    +------+------+
    |  Canadian  |    |   German   |    |    U.K.     |
    |  Affiliate |    |  Affiliate |    |  Affiliate  |
    | (Sales)    |    |  (Sales)   |    |  (Sales)    |
    +------------+    +------------+    +-------------+
```

---

## Exhibit 19.1: Cash Receipts and Disbursements Matrix

The payments matrix summarizes all cash flows - both interaffiliate and external - for a planning period (one week in this example).

### Complete Payments Matrix for Teltrex ($000)

|                      | **Disbursements** |        |         |       |          |                |                  |
|----------------------|-------------------|--------|---------|-------|----------|----------------|------------------|
| **Receipts**         | U.S.              | Canada | Germany | U.K.  | External | Total Internal | Total Receipts   |
| U.S.                 | --                | 30     | 35      | 60    | 140      | 125            | 265              |
| Canada               | 20                | --     | 10      | 40    | 135      | 70             | 205              |
| Germany              | 10                | 25     | --      | 30    | 125      | 65             | 190              |
| U.K.                 | 40                | 30     | 20      | --    | 130      | 90             | 220              |
| External             | 120               | 165    | 50      | 155   | --       | --             | 490^a            |
| Total Internal       | 70                | 85     | 65      | 130   | --       | 350            | --               |
| **Total Disbursements** | 190            | 250    | 115     | 285   | 530^b    | --             | 1,370^c          |

**Notes:**
- ^a Total cash disbursed by Teltrex to external parties
- ^b Total cash received by Teltrex from external parties
- ^c Balancing check figure
- $350,000 is shifted among affiliates (interaffiliate flows)
- $530,000 - $490,000 = $40,000 = net increase in cash for Teltrex during the week

---

## How to Read the Payments Matrix

### Reading Receipts (Rows)
Each row shows what an affiliate **receives** from others:

**Example - U.S. Parent receives:**
- $30,000 from Canadian affiliate (in CAD equivalent)
- $35,000 from German affiliate (in EUR equivalent)
- $60,000 from U.K. affiliate (in GBP equivalent)
- $140,000 from external parties
- **Total receipts: $265,000**

### Reading Disbursements (Columns)
Each column shows what an affiliate **pays** to others:

**Example - U.S. Parent pays:**
- $20,000 to Canadian affiliate
- $10,000 to German affiliate
- $40,000 to U.K. affiliate
- $120,000 to external parties
- **Total disbursements: $190,000**

---

## Analyzing the Cash Flows

### Interaffiliate Transactions

**Key Insight**: Interaffiliate transactions do **not** change total MNC cash.

```
Total Interaffiliate Receipts = Total Interaffiliate Disbursements = $350,000
```

This represents taking money from one pocket of the MNC and putting it in another.

**Implication**: These transactions:
- Incur FX transaction costs
- Create administrative burden
- Can be reduced through netting

### External Transactions

**Key Insight**: Only external transactions change total MNC cash.

```
Total External Receipts:      $530,000
Total External Disbursements: $490,000
Net Increase in Cash:         $40,000
```

---

## Exhibit 19.2: Interaffiliate Cash Flows Only

Isolating just the interaffiliate transactions:

|                         | **Disbursements** |        |         |       |                  |        |
|-------------------------|-------------------|--------|---------|-------|------------------|--------|
| **Receipts**            | U.S.              | Canada | Germany | U.K.  | Total Receipts   | Net^a  |
| U.S.                    | --                | 30     | 35      | 60    | 125              | 55     |
| Canada                  | 20                | --     | 10      | 40    | 70               | (15)   |
| Germany                 | 10                | 25     | --      | 30    | 65               | 0      |
| U.K.                    | 40                | 30     | 20      | --    | 90               | (40)   |
| **Total Disbursements** | 70                | 85     | 65      | 130   | 350              | 0      |

^a Net = Total Receipts - Total Disbursements

### Net Position Analysis

| Affiliate | Total Receipts | Total Disbursements | Net Position |
|-----------|----------------|---------------------|--------------|
| U.S.      | $125,000       | $70,000             | +$55,000 (net receiver) |
| Canada    | $70,000        | $85,000             | -$15,000 (net payer) |
| Germany   | $65,000        | $65,000             | $0 (balanced) |
| U.K.      | $90,000        | $130,000            | -$40,000 (net payer) |
| **Total** | $350,000       | $350,000            | $0 |

---

## Number of Transactions Without Netting

### Formula
For N affiliates, the maximum number of interaffiliate transactions is:

```
Maximum Transactions = N(N - 1)
```

### Teltrex Example
With 4 affiliates:
```
Maximum Transactions = 4(4 - 1) = 4 x 3 = 12 transactions
```

### Exhibit 19.3: All 12 Interaffiliate Transactions (Visual)

```
                    U.S. Parent
                    /    |    \
                $20/     |     \$30
                  /   $35|$10   \
                 /       |       \
                v        v        v
           Canadian    German     U.K.
           Affiliate   Affiliate  Affiliate
                \        |        /
              $25\   $30 |$20  /$40
                  \      |    /
                   \     |   /
                    v    v  v
                   (Cross flows)
```

**All 12 Transaction Flows:**

| From | To | Amount |
|------|-----|--------|
| U.S. | Canada | $20,000 |
| U.S. | Germany | $10,000 |
| U.S. | U.K. | $40,000 |
| Canada | U.S. | $30,000 |
| Canada | Germany | $10,000 |
| Canada | U.K. | $40,000 |
| Germany | U.S. | $35,000 |
| Germany | Canada | $25,000 |
| Germany | U.K. | $30,000 |
| U.K. | U.S. | $60,000 |
| U.K. | Canada | $30,000 |
| U.K. | Germany | $20,000 |
| **Total** | | **$350,000** |

---

## Cost of Transactions Without Netting

### Transaction Cost Components
The cost of transferring funds typically ranges from **0.25% to 1.5%** of the transaction value.

This includes:
- Direct transaction expenses (wire fees, FX spreads)
- Opportunity cost of funds tied up in interaffiliate float
- Administrative costs

### Teltrex Cost Calculation
Assuming 0.5% transaction cost:

```
Total Funds Transferred: $350,000
Transaction Cost Rate:   0.5%
Weekly Cost:             $350,000 x 0.005 = $1,750
```

### Annual Impact
```
Weekly Cost:  $1,750
Annual Cost:  $1,750 x 52 = $91,000
```

**This is a needless expense that can be reduced through netting.**

---

## Exhibit 19.7: External Transactions Summary

Separate from interaffiliate flows, each affiliate also transacts with external parties:

| Affiliate      | Receipts   | Disbursements | Net        |
|----------------|------------|---------------|------------|
| United States  | $140,000   | $120,000      | $20,000    |
| Canada         | $135,000   | $165,000      | ($30,000)  |
| Germany        | $125,000   | $50,000       | $75,000    |
| United Kingdom | $130,000   | $155,000      | ($25,000)  |
| **Total**      | $530,000   | $490,000      | **$40,000**|

### Analysis
- **U.S. and Germany**: Net cash surplus (will have excess cash)
- **Canada and U.K.**: Net cash shortage (will need additional funds)
- **Overall MNC**: Net increase of $40,000

---

## Building the Cash Budget

### Step-by-Step Process

1. **Identify Planning Period**
   - Fiscal year, broken into weekly intervals

2. **Gather Receipt Forecasts**
   - Sales projections by affiliate
   - Collection patterns
   - Other income sources

3. **Gather Disbursement Forecasts**
   - Supplier payments
   - Operating expenses
   - Interaffiliate purchases

4. **Construct Payments Matrix**
   - Row: Recipients
   - Column: Payers
   - Include both internal and external flows

5. **Calculate Net Positions**
   - Interaffiliate net positions
   - External net positions
   - Overall MNC position

6. **Update Periodically**
   - Revise as actual data becomes available
   - Adjust forecasts for changing conditions

---

## Practical Considerations

### Currency Denomination
- The matrix is typically shown in the **reporting currency** (USD for Teltrex)
- Each foreign affiliate's **functional currency** is its local currency
- Conversions required when consolidating

### Timing Issues
- Payments and receipts may not align perfectly
- Float creates timing gaps
- Must account for payment terms (net 30, net 60, etc.)

### Forecast Accuracy
- More distant periods have greater uncertainty
- Regular updates improve accuracy
- Build in buffer for forecast errors

---

## Key Takeaways

1. The **cash budget** is the foundation of any cash management system
2. A **payments matrix** shows all cash flows (internal and external) for a period
3. **Interaffiliate flows** do not change total MNC cash but incur transaction costs
4. **External flows** are the only source of net cash changes for the MNC
5. Without netting, MNCs face **N(N-1) potential transactions** among N affiliates
6. Transaction costs typically range from **0.25% to 1.5%** of transferred amounts
7. The payments matrix is the starting point for designing **netting systems**

---

*Previous: [Introduction to Cash Management](01-introduction-cash-management.md)*
*Next: [Netting Systems](03-netting-systems.md)*
