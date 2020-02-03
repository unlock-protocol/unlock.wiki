This document presents a brief Unlock roadmap and should guide our decisions.

As of January 2020, the Unlock ecosystem consists of the following:
- a set of smart contracts which let creators deploy their locks, as well as lets consumer unlock the locks
- an unlockjs library which developers can use to interact with the contracts
- a paywall application which can be embedded on any web site or application to limit access to members and then lets users purchase keys to unlock content
- an unlock-app application that lets creators deploy their lock and view their members, as well as lets consumers view the keys they purchased and interact with them (keychain). The Unlock app also provides user accounts that enable people to create an account with their email and password and then purchase keys with their credit cards through Unlock Inc.

In the next few months we will focus on the following projects.

# Paywall refactor

Our paywall application does not have a great design/architecture. We are moving the "key purchase" logic off of it and into the unlock-app. The rationale here is that the paywall application mostly does not have a UI and needs to be extremely simple and lightweight as it can be loaded on many websites by many visitors. Once the unlock-app implements the key purchase logic, we can remove this part from the paywall application itself.

Additionally, the key purchase experience will be "augmented" with the ability to 
1. save metadata (this is already being implemented inside of the paywall)
2. enable "swap and purchase" which lets the users swap ERC20/Ether for others and purchase a key in a single transaction.

# User Accounts

Our user accounts are fairly "constrained". We want to let users create them through Google's OAuth (on top of email) so we can store the private key inside of the users' Google Drive. This will provide a much smoother experience to non-crypto users.

We also want to let crypto wallet users have the ability to store their credit card information in order to let them purchase a key through Unlock with their credit cards if they do not have the required amount of crypto currency on their wallets. 

We need to improve the "logged in" state of the Unlock app so that it is persisted between refreshes, but still "secured" (requires the user to enter their password or re-authenticate with Google) to perform an action which requires their private-key.

# Credit card payments

Our current approach to credit card payments will be improved.
For every lock, we want the lock owner to be able to "enable" credit card payments from the dashboard, without any intervention from us. This requires the ability for lock owners to grant Unlock Inc. (or someone else) the "right" to grant keys for free. 

One of the pre-requisites for this is the fact that "granted keys" are set to be only transferrable by the purchaser (not the owner) by default. This will significantly reduce the risk around stolen cards and/or charge backs.

This new approach will let us to "pay" the lock in an "asynchronous" (could even be off-chain) way for key purchases which have been performed through our Stripe account. It is important to note that we will also change our approach to fees in that case in order to show the same price to crypto and non-crypto users, abstracting away for consumers the presence of fees (stripe, gas,...). We will also charge creators a percentage of the key purchase for any key purchase performed through credit cards. 

Another improvement would be to provide the ability to lock owners to submit their own Stripe API key, which would remove any risk for us.


# Meta Transactions

In our quest to provide a seamless experience, one of the important roadblocks are gas fees paid by consumers. To solve this problem, we need to move to meta-transactions for most key purchases. 

In this new approach, rather than sending a transaction, a user will be signing the transaction for some other sender to execute. We should expect to be one of the many services sending transactions on behalf of users.

Since this will eventually not be sustainable, we should also implement a mechanism whereby locks are "refunding" (and more!) the gas spent from their own proceeds. When doing so we also create a new class of economic actors in the Unlock ecosystem (after creators and consumers): the "miners" whose job is to process transactions and be paid for this.

The final step in the meta-transaction field is to enable recurring transactions. Instead of signing a single key purchase (which of course should remain an option) the user can sign a recurring transaction which can be executed several times, when the "current" key is either expired or about to expire.

# Unlock Discount Tokens

Our version 5 introduced the "skeleton" for our ERC20 contract. The next step will consist in adding the mechanism to mint new tokens upon referrals. This page [[The Unlock Discount Tokens]] highlights the mechanism.