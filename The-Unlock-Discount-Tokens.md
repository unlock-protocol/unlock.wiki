# The Unlock Discount Tokens

## Definitions

### Lock
A Lock is a smart contract deployed on the Ethereum chain. It is owned by the person who deployed it but can be transferred to anyone (including a 3rd party smart contract). The lock acts as an "access control list" and keeps track of users who own a key (see below). Keys can be purchased from the lock and the lock defines their characteristics:
* key price (amount and currency, Ether or ERC20)
* key duration (how long each key is valid for)
* number of keys (can be infinite)
* lock name

The lock also defines a few other characteristics: a fee to be paid when transferring a key, and a cancellation fee... etc.

### Key
A Key is a non-fungible token represented by an entry inside of a lock. A key has an expiration after which it should not be considered valid anymore and which is set at the purchase time, based on the lock's duration setting. A key belongs to a single ethereum address. Keys can be transferred by default.

Keys can be purchased by sending the required price to the corresponding lock. 

### Unlock smart contract

This is the "factory" from which all locks are created. This contract keeps track of all locks created. It also keeps track of several other network-wide metrics (see below), as well as the balance of Unlock Discount Tokens.

### Unlock Discount Tokens (UDT)

These are Unlock native ERC20 tokens. They are minted progressively as the network grows (see below), and can be used to claim discounts when purchasing keys. These tokens can be transferred like other ERC20 tokens, provided that they are not "frozen" (details below).

### Unlock maintainer

The Unlock smart contract is upgradable in order to ensure that it can be improved as the network grows and our understanding of it increases. It should, however, tend toward being less and less changeable. Upgrades (or other changes in parameters) can initially only be performed by a single address called the Unlock maintainer. Eventually, the Unlock maintainer designation process should be decentralization through voting (by both lock and UDT owners). In the beginning, the Unlock Inc organization is the single maintainer of the Unlock smart contract.

### GDP

Sum of all transactions happening through all locks across the network. It is computed in Eth, based on exchange rates from [Uniswap](https://uniswap.exchange/). Keys whose currency does not have an Ethereum exchange pair are not taken into account in the GDP calculation and cannot benefit from discounts, nor grant discount tokens.
Note: the GDP can only grow (or stay stable if no one is purchasing keys anymore).

### Unlock Discount Token

Native ERC20 token (goals and characteristics of it are detailed below) for the Unlock Network. Used to claim discounts and for governance.

## Introduction

The Unlock Discount Token (UDT) is an _optional_ token which exists to add incentives to actors who are willing to grow and use the Unlock network. Unlock Discount Tokens are granted as rewards to key owners who are making referrals and can then be used to claim discounts when purchasing new keys (or extending them). The Unlock Discount Tokens are never burnt and, even though there are more tokens printed as the network grows in %, their supply will grow less and less as the network reaches a large size.

## Earning UDT

There is a single mechanism that creates new UDT: referrals.

Alice owns a key to a specific lock. Bob wants to purchase a key to the same lock (and has never owned one before). When Bob sends his transaction to the lock smart contract, Bob submits Alice's address as the person who made a referral. Since Bob supplied the required price, a new key is granted to him. Additionally, the Lock will "call back" to the Unlock smart contract in order to grant some Unlock Discount Tokens to Alice.

The amount of tokens that Alice receives is calculated during the key purchase transaction based 2 factors: the gas consumed by the purchase transaction by Bob AND the actual value added to the GDP.

In order to avoid "self-referrals" (abusers making referrals to themselves for locks they own), we must limit the value of the tokens received the amount of gas spent for the key purchase. For this, we use an oracle (Uniswap) to find the price of the UDT tokens in Ether and grant tokens based on the amount of gas spent in Ether. 
When Bob purchases a new key, he spents k Ether in fees (gas price X gas). Uniswap provides a real time value for the price of UDT in Ether (p Ether per UDT) which means that Alice receives p/k UDT.

Additionally, the reward is capped so that the growth of supply cannot be bigger than 50% of the growth of the GDP. For each referral, we can measure how much the GDP has grown since the previous purchase, so we can measure how much at most the supply of UDT should grow, capping it at half the growth of the GDP.

Renewals (users extending the duration of a key they previously purchased) cannot be the result of a referral (the contract will ignore the referrer if one is passed when a user purchases a key that they previously owned).

Note: In the early days, since we will not have a Uniswap contract to get market value from, we will arbitrarily encode a token value which can be changed by the Unlock contract owner. It is expected that this value may be changed as the network grows and as we observe user behaviors until a Uniswap contract exists and provides a good market value. Our goal will be to limit the number of self-referrals while still making it attractive for people to actually perform (legit) referrals.

## Developer reward

In order to sustain the work of the team which is creating and maintaining the protocol, the reward is split between the person making the referral (Alice in the example above) and the Unlock maintainer, with a 80%-20% balance, which could later be updated.

## Claiming discount through UDT

When Alice purchases her next key, the lock contract will query the Unlock contract to determine if she can benefit from a discount. The discount that Alice can claim is based on her share of discount tokens and the total available discount on the network.

We arbitrarily fix the maximum discount to 20% of the network GDP. The available discount is the maximum discount minus the amount of discount which was previously consumed. For example, if Alice owns 2 UDT and there is a total supply of 200 UDT and the GDP at the time of her purchase is 100Eth and only 5Eth has been consumed of the available discount, then she can claim a total of 0.15Eth in discount (1% of (20%*100 - 5)). If the item that she is purchasing is more than 0.15Eth, she then uses her 2 tokens. If the price of the items is less than 0.15th, we apply a pro-rata to calculate how many of her tokens she uses to claim the discount.

Once Alice has used (some of) her tokens to claim a discount, she cannot claim another discount or transfer her tokens for a specific duration. That duration is based on a number of blocks per tokens called "freeze factor" and the number of tokens she actually used. At first, the freeze factor should be a fixed number which can be updated by the Unlock Maintainer, but we should eventually try to automate its calculation in a way that would maintain keep the available discount stable (in value or %).

With a freeze factor of 10,000 blocks per token, if Alice used her 2 tokens, she cannot claim a discount or transfer her tokens for another 20,000 blocks.

## Economic incentives

### Growth of supply

The supply of UDT is expected to grow as long as the network grows since each new referral will mint new tokens. However, it cannot grow as fast as the network itself because not all transactions can be referrals (renewals for example are not referrals). Furthermore, the growth of supply is capped by the growth of GDP.
Arguably when the network is very large the number of referrals per transaction will decrease (as more and more users are just renewing existing memberships). This means, assuming that utilization of discount remains stable, that the GDP will grow faster than the supply, making each UDT more valuable.

### Consuming discount

The value of the discount tokens is based on the amount of available discount since each UDT holder can claim their share of the available discount. The available discount is based on the total available discount reduced by the previously consumed discounts. The total available discount grows proportionally with the GDP. If the rate of "consumption" of discount remains stable, since the supply of tokens increases slower, then the value of each token should increase.