# 02 - A Typical Foreign Trade Transaction

## Overview

This section walks through a complete foreign trade transaction using a practical example. The process involves four main parties and demonstrates how the three key documents (letter of credit, time draft, and bill of lading) work together to facilitate safe international commerce.

---

## The Example Scenario

**Parties Involved:**
- **Importer**: U.S. automobile dealer (buyer)
- **Exporter**: Japanese automobile manufacturer (seller)
- **Importer's Bank**: U.S. bank
- **Exporter's Bank**: Japanese bank

**Transaction Details:**
- Product: Automobiles
- Credit Period: 60 days
- The parties do not know each other
- Significant geographic distance separates them

---

## Exhibit 20.1: Process Flow Diagram

The following diagram illustrates the complete 16-step process:

```
                           Purchase order
                    -------------------------->
     EXPORTER                    1                    IMPORTER
  (Japanese Mfr.)                                  (U.S. Dealer)
        |         <--------------------------          |
        |              Shipment of goods               |
        |                     5                        |
        |                                              |
        ^                                              |
        | 9                                            | 2
        | Payment-discounted                           | L/C application
        | value of B/A                                 |
        |                                              |
        | 6                                            v
        | Shipping documents
        | and time draft             L/C              IMPORTER'S
        v                      <--------              BANK
                                   3
   EXPORTER'S    Shipping docs      7     Payment-face    |
     BANK     ------------------>        value of B/A     | 10
              Time draft accepted                         | Signed promissory
              (B/A created)              <----------      | note for face
                                             8            | value of B/A
                     |                  Payment-          |
        4            |              discounted value      v
   L/C notification  |                  of B/A
                     |                                 11 Shipping
                     |                                    documents
                     |
                     |        B/A presented at maturity
                     |      <--------------------------
                     |                  15           MONEY MARKET
                     |                                 INVESTOR
                     |        Payment-face value of B/A
                     |      --------------------------->
                     |                  16               ^
                     |                                   |
                     |              B/A                  | 12
                     |         ------------->            |
                     |                13                 |
                     |     Payment-discounted            |
                     |        value of B/A               |
                     |      <-------------               |

```

**Legend:**
- Steps 1-6: Prior to B/A creation
- Steps 7-13: At and just after B/A creation
- Steps 14-16: At maturity date of B/A

---

## The 16-Step Process in Detail

### Phase 1: Initiating the Transaction (Steps 1-5)

#### Step 1: Purchase Order
- **Action**: U.S. importer places an order with Japanese exporter
- **Question**: Will you ship automobiles under a letter of credit?
- **Negotiation**: Price and terms of sale are agreed, including 60-day credit period

#### Step 2: Letter of Credit Application
- **Action**: U.S. importer applies to his bank for a letter of credit
- **Information provided**: Terms of sale, description of merchandise, amount, credit period
- **Bank assessment**: Importer's bank evaluates creditworthiness of the importer

#### Step 3: Letter of Credit Issuance
- **Action**: Importer's bank sends L/C to exporter's bank
- **Communication**: Typically via SWIFT (Society for Worldwide Interbank Financial Telecommunication)
- **Significance**: The importer's bank has now guaranteed payment

#### Step 4: L/C Notification
- **Action**: Exporter's bank notifies the Japanese exporter of the L/C
- **Verification**: Exporter reviews L/C terms to ensure they match the sales agreement
- **Trigger**: Receipt of acceptable L/C triggers production/shipment

#### Step 5: Shipment of Goods
- **Action**: Japanese exporter ships the automobiles
- **Carrier**: Common carrier (shipping line, airline, etc.)
- **Documents generated**: Bill of lading, commercial invoice, packing list

---

### Phase 2: Document Exchange and B/A Creation (Steps 6-11)

#### Step 6: Presentation of Documents
- **Action**: Exporter presents to his bank:
  - 60-day time draft (drawn according to L/C instructions)
  - Bill of lading
  - Commercial invoice
  - Packing list
  - Any other required documents (certificates, insurance, etc.)
- **Bank review**: Exporter's bank verifies documents comply with L/C terms

#### Step 7: Documents Forwarded to Importer's Bank
- **Action**: Exporter's bank sends shipping documents and time draft to importer's bank
- **Purpose**: Enable importer's bank to:
  - Take title via bill of lading
  - Accept the time draft

#### Step 8: Discounted Payment (if requested)
- **Action**: Importer's bank discounts the B/A and pays exporter's bank
- **Alternative**: B/A could be returned to exporter to hold
- **Calculation**: Face value minus discount and acceptance commission

#### Step 9: Payment to Exporter
- **Action**: Exporter's bank pays the discounted value to Japanese exporter
- **Timing**: Exporter receives funds shortly after shipment (not waiting 60 days)
- **Alternative**: Exporter's bank may hold B/A as investment and pay exporter

#### Step 10: Promissory Note
- **Action**: U.S. importer signs 60-day promissory note with his bank
- **Amount**: Face value of the banker's acceptance
- **Due date**: Maturity date of the B/A
- **Purpose**: Creates legal obligation for importer to reimburse bank

#### Step 11: Release of Shipping Documents
- **Action**: Importer's bank provides shipping documents to U.S. auto dealer
- **Result**: Importer can now take possession of automobiles from the carrier
- **Document**: Bill of lading serves as title document

---

### Phase 3: Secondary Market and Settlement (Steps 12-16)

#### Step 12: Sale of B/A to Money Market
- **Action**: Importer's bank sells B/A to money market investor
- **Alternative**: Bank could hold B/A as investment until maturity
- **Market**: Active secondary market for banker's acceptances

#### Step 13: Discounted Payment for B/A
- **Action**: Money market investor pays discounted value to importer's bank
- **Rate**: Based on current B/A market rates
- **Investor motivation**: Earn spread between purchase price and face value

#### Step 14: Collection from Importer
- **Action**: At maturity, importer's bank collects face value from U.S. importer
- **Mechanism**: Via the promissory note signed in Step 10
- **Timing**: 60 days after B/A creation

#### Step 15: B/A Presented at Maturity
- **Action**: Money market investor presents B/A to importer's bank for payment
- **Timing**: On the maturity date

#### Step 16: Payment to Investor
- **Action**: Importer's bank pays face value of B/A to investor
- **Completion**: Transaction is fully settled
- **Default scenario**: If importer defaults, bank must still pay investor (bank seeks recourse against importer)

---

## Summary of Document Flow

| Document | Path | Purpose |
|----------|------|---------|
| **Letter of Credit** | Importer's Bank --> Exporter's Bank --> Exporter | Guarantee payment |
| **Time Draft** | Exporter --> Exporter's Bank --> Importer's Bank | Payment instruction |
| **Bill of Lading** | Carrier --> Exporter --> Banks --> Importer | Title to goods |
| **Promissory Note** | Importer --> Importer's Bank | Importer's obligation |
| **Banker's Acceptance** | Importer's Bank --> (Exporter or Investor) | Negotiable instrument |

---

## Summary of Payment Flow

| Step | From | To | Amount |
|------|------|------|--------|
| 8 | Importer's Bank | Exporter's Bank | Discounted value |
| 9 | Exporter's Bank | Exporter | Discounted value |
| 13 | Money Market Investor | Importer's Bank | Discounted value |
| 14 | Importer | Importer's Bank | Face value |
| 16 | Importer's Bank | Money Market Investor | Face value |

---

## Timeline of Events

```
Day 0:          Purchase order placed
Day 1-5:        L/C application and issuance
Day 6-10:       L/C notification to exporter
Day 11-20:      Production and shipment of goods
Day 21-25:      Documents presented; B/A created
Day 25-30:      B/A discounted or sold
Day 85:         Maturity date (60 days after B/A creation)
                - Importer pays face value
                - B/A holder receives face value
```

---

## Risk Allocation

### Exporter's Risk is Minimized
- **Before L/C**: No shipment without L/C guarantee
- **After shipment**: Payment assured by bank (not dependent on importer)
- **Credit risk**: Transferred from unknown importer to reputable bank

### Importer's Risk is Minimized
- **No advance payment**: Payment only after goods are shipped
- **Documentation**: Bill of lading proves goods were shipped
- **Inspection**: Can inspect goods before final payment (in some arrangements)

### Banks' Role
- **Importer's Bank**: Bears credit risk on importer; earns acceptance commission
- **Exporter's Bank**: Facilitates documentation; may hold B/A as investment
- **Key**: Banks only deal with documents, not goods

---

## Key Points to Remember

1. **The L/C substitutes bank credit** for unknown buyer credit
2. **The B/L transfers title** - whoever holds it owns the goods
3. **The time draft becomes a B/A** when accepted by the bank
4. **B/As are negotiable** - can be sold in the money market
5. **Maturities typically range** from 30 to 180 days
6. **Banks examine documents** - they do not inspect actual merchandise
7. **In default**, the bank pays the B/A holder and pursues the importer

---

## Variations from the Standard Process

### Option A: Exporter Holds B/A
- Steps 8-9 replaced: B/A returned to exporter
- Exporter holds B/A for 60 days
- At maturity, presents B/A directly to importer's bank for payment

### Option B: Exporter Sells B/A Later
- Initially holds B/A
- If cash needed, sells at discount in money market
- Sells at prevailing market rate (not necessarily to importer's bank)

### Option C: Exporter's Bank Holds B/A
- Exporter's bank keeps B/A as investment
- Pays exporter discounted equivalent immediately
- Collects face value at maturity

### Option D: Importer's Bank Holds B/A
- Bank does not sell to money market
- Holds as investment until maturity
- Collects from importer via promissory note

---

## Connection to Chapter 11: International Banking

The trade finance process relies heavily on the international banking infrastructure:

- **Correspondent banking relationships** enable L/C transmission
- **SWIFT network** facilitates secure communication
- **Money markets** provide liquidity for B/As
- **Bank creditworthiness** is the foundation of trade finance

---

*Previous: [01-introduction-trade-risks.md](01-introduction-trade-risks.md)*

*Next: [03-letter-of-credit.md](03-letter-of-credit.md) - Letter of Credit Details*
