# Futures Contracts: Some Preliminaries

## Introduction to Derivative Securities

In Chapter 5, a **forward contract** was defined as a vehicle for buying or selling a stated amount of foreign exchange at a stated price per unit at a specified time in the future. Both forward and futures contracts are classified as **derivative** or **contingent claim securities** because their values are derived from or contingent upon the value of the underlying security.

## Futures vs. Forward Contracts: Key Distinctions

While a futures contract is similar to a forward contract, there are many important distinctions between the two:

### Forward Contracts
- **Tailor-made** for a client by their international bank
- Traded **over-the-counter (OTC)**
- Customized terms to meet specific needs
- Traded by bank dealers via telephone and computerized dealing systems

### Futures Contracts
- **Standardized features**
- **Exchange-traded** on organized exchanges
- Client contacts broker who executes through exchange's electronic trading platform
- Can arrange own front-end trading application to trade directly on exchange

## Standardized Features of Futures Contracts

### Contract Size

The **contract size** specifies the amount of the underlying foreign currency for future purchase or sale. A futures contract is written for a specific amount of foreign currency rather than for a tailor-made sum.

**Implication**: A position in multiple contracts may be necessary to establish a sizable hedge or speculative position.

### Maturity Date

Futures contracts have specific **delivery months** during the year in which contracts mature on a specified day of the month. This differs from forward contracts where the delivery date is tailor-made to meet the investor's needs.

## Performance Bond (Margin) System

### Initial Performance Bond

An **initial performance bond** (formerly called margin) must be deposited into a collateral account to establish a futures position.

**Key characteristics**:
- Generally equal to about **2 percent** of the contract value
- Either **cash or Treasury bills** may be used to meet the requirement
- Can be viewed as "good-faith" money that the contract holder will fulfill their financial obligation
- The account balance will fluctuate through daily settlement

### Maintenance Performance Bond

If the investor's performance bond account falls below the **maintenance performance bond level** (roughly equal to **90 percent** of the initial performance bond), additional funds must be deposited into the account to bring it back to the initial performance bond level in order to keep the position open.

**Important**: An investor who suffers a liquidity crunch and cannot deposit additional funds will have their position liquidated by their broker.

## Marking-to-Market (Daily Settlement)

### The Major Difference

The major difference between a forward contract and a futures contract is the way the underlying asset is priced for future purchase or sale:

| Feature | Forward Contract | Futures Contract |
|---------|-----------------|------------------|
| Pricing | States a price for the future transaction | Settled-up (marked-to-market) daily at the settlement price |
| Settlement | At maturity only | Daily |
| Profit/Loss realization | All at once at maturity | Day-to-day basis |

### Settlement Price

The **settlement price** is a price representative of futures transaction prices at the close of daily trading on the exchange. It is determined by a settlement committee for the commodity, and it may be somewhat arbitrary if trading volume for the contract has been light for the day.

### How Marking-to-Market Works

#### For Long Positions (Buyers)
A buyer of a futures contract (one who holds a **long position**) in which the settlement price is:
- **Higher** than the previous day's settlement price: Has a **positive** settlement for the day
- **Lower** than the previous day's settlement price: Has a **negative** settlement for the day

Because a long position entitles the owner to purchase the underlying asset, a higher (lower) settlement price means the futures price of the underlying asset has increased (decreased). Consequently, a long position in the contract is worth more (less).

#### For Short Positions (Sellers)
Analogously, the seller of the futures contract (**short position**) will have their performance bond account:
- **Increased** by the amount the long's account is decreased
- **Decreased** by the amount the long's account is increased

### Zero-Sum Game

Futures trading between the long and the short is a **zero-sum game**: the sum of the long and short's daily settlement is zero.

### Settlement Calculation

The change in settlement prices from one day to the next determines the settlement amount:

```
Daily Settlement = (Change in Settlement Price per Unit) x (Contract Size)
```

### Price Convergence

Because of the daily marking-to-market, the futures price will **converge through time to the spot price** on the last day of trading in the contract. That is, the final settlement price at which any transaction in the underlying asset will transpire is the spot price on the last day of trading.

**Key insight**: The effective price is, nevertheless, the original futures contract price, once the profit or loss in the performance bond account is included.

At the end of daily trading, a futures contract is analogous to a new forward contract on the underlying asset at the new settlement price with a one-day-shorter maturity.

## Market Participants

Two types of market participants are necessary for a derivatives market to operate most efficiently:

### Speculators

A **speculator** attempts to profit from a change in the futures price. To do this, the speculator will take a long or short position in a futures contract depending upon their expectations of future price movement.

### Hedgers

A **hedger** wants to avoid price variation by:
- Locking in a **purchase price** of the underlying asset through a **long position** in the futures contract, OR
- Locking in a **sales price** through a **short position**

**Key insight**: In effect, the hedger passes off the risk of price variation to the speculator, who is better able, or at least more willing, to bear this risk.

## Liquidity and Reversing Trades

Both forward and futures markets for foreign exchange are very liquid. A **reversing trade** can be made in either market that will close out, or neutralize, a position.

### Key Difference in Reversing Trades

| Market | Effect of Reversing Trade |
|--------|--------------------------|
| Forward | Investor holds offsetting positions after a reversing trade |
| Futures | Investor actually exits the marketplace |

### Delivery Statistics

| Market | Contracts Resulting in Delivery |
|--------|--------------------------------|
| Forward | Approximately **90 percent** |
| Futures | Only about **1 percent** |

**Why the difference?**
- Forward contracts have tailor-made terms, making delivery natural
- Futures contracts have standardized delivery dates unlikely to correspond to actual future dates when foreign exchange transactions will transpire
- Futures are generally closed out in a reversing trade

## Trading Costs

### Commission Structure
The **commission** that buyers and sellers pay to transact in the futures market is a single amount paid up front that covers the **round-trip transactions** of initiating and closing out the position.

**Current rates**: Through a discount broker, the commission charge is often less than **$2 per currency futures contract**.

## The Clearinghouse

### Role and Function
In futures markets, a **clearinghouse** serves as the third party to all transactions:
- The buyer of a futures contract effectively **buys from the clearinghouse**
- The seller **sells to the clearinghouse**

### Benefits
This feature of futures markets facilitates active secondary market trading because the buyer and the seller **do not have to evaluate one another's creditworthiness**.

### Structure
The clearinghouse is made up of **clearing members**:
- Individual brokers who are not clearing members must deal through a clearing member to clear a customer's trade
- In the event of default on one side of a futures trade, the clearing member stands in for the defaulting party, and then seeks restitution from that party

### Limited Liability
The clearinghouse's liability is limited because a contractholder's position is **marked-to-market daily**. Given the organizational structure, the clearinghouse maintains the futures performance bond accounts for the clearing members.

## Daily Price Limits

Frequently, a futures exchange may have a **daily price limit** on the futures price - a limit as to how much the settlement price can increase or decrease from the previous day's settlement price.

**Key points**:
- Forward markets do **not** have this feature
- When the price limit is hit, trading will halt as a new market-clearing equilibrium price cannot be obtained
- Exchange rules exist for expanding the daily price limit in an orderly fashion until a market-clearing price can be established

---

## Exhibit 7.1: Differences between Futures and Forward Contracts

| Feature | Futures | Forward |
|---------|---------|---------|
| **Trading Location** | Traded competitively on organized exchanges | Traded by bank dealers via a network of telephones and computerized dealing systems |
| **Contractual Size** | Standardized amount of the underlying asset | Tailor-made to the needs of the participant |
| **Settlement** | Daily settlement, or marking-to-market, done by the futures clearinghouse through the participant's performance bond account | Participant buys or sells the contractual amount of the underlying asset from the bank at maturity at the forward (contractual) price |
| **Expiration Date** | Standardized delivery dates | Tailor-made delivery date that meets the needs of the investor |
| **Delivery** | Delivery of the underlying asset is seldom made. Usually a reversing trade is transacted to exit the market | Delivery of the underlying asset is commonly made |
| **Trading Costs** | Bid-ask spread plus broker's commission | Bid-ask spread plus indirect bank charges via compensating balance requirements |

---

## Summary of Key Concepts

1. **Derivatives** derive their value from underlying assets
2. **Futures contracts** are standardized and exchange-traded, unlike OTC forwards
3. **Performance bonds** (margins) provide security for contract fulfillment
4. **Marking-to-market** realizes gains/losses daily rather than at maturity
5. **Clearinghouses** eliminate counterparty credit risk
6. Both **speculators** and **hedgers** are essential for efficient markets
7. **Price convergence** ensures futures price equals spot price at expiration
