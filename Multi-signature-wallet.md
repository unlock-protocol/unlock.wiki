The Unlock team uses a multi-sig wallet to "own" the Unlock Smart Contract on each chain on which it is deployed.

We use the MultiSig wallet provided by [Gnosis](https://wallet.gnosis.io/#/wallets).

* Rinkeby: `0x04e855D82c079222d6bDBc041F6202d5A0137267`
* Mainnet: `0xa39b44c4AFfbb56b76a1BF1d19Eb93a5DfC2EBA9`.

The multi-sig wallet is a smart contract that can be "controlled" by its Owners. Each owner can send transactions that need to be approved/confirmed by other members based on the multi-sig wallet settings. Adding/removing owners is itself a transaction that requires others to approve.

When sending transactions, the owner has to fill the following forms:

<img width="943" alt="image" src="https://user-images.githubusercontent.com/17735/73489368-7a95de00-4378-11ea-99e6-111b4966e704.png">

* Destination: where the transaction is sent (most likely a smart contract)
* Amount: most likely 0 as we do not use the multisig to make payments
* ABI String: complete or partial ABI string which is used to provide a more readable way to perform transactions

Once the ABI had been added, select the method and add the attributes.
After the transaction has been submitted, the owner sends the transaction which is then "stored" in the multi-sig but not executed until enough owners have confirmed it.

## Future

In the future, we might want to migrate to using the newest version of Gnosis, called SAFE.
We may also want to ramp-up our use of Multis which provides a MUCH better UI to interact with the multi-sig wallets, including the fact that it "stores" data so that owners do not have to re-upload the ABI and addresses every time they use a new web browser (the current gnosis UI stores everything in localStorage...)




