Unlock is currently live on the ethereum Mainnet, Rinkeby and [Kovan](https://github.com/unlock-protocol/unlock/wiki/Running-Unlock-in-dev#running-unlock-on-kovan-testnet) networks.

In order to add support for a new network, theses are the steps which have to be taken.
After going through the deployment [steps](https://github.com/unlock-protocol/unlock/wiki/Releasing-a-new-version-of-the-contracts#third-stage-upgrade-the-rinkeby-and-main-net-contracts):

1.) The owner of the ProxyAdmin contract needs to be set to the multisig wallet address for that network. This can be done in different ways. It’s relatively straightforward in mycrypto: https://mycrypto.com/contracts/interact.
Once you’ve accessed the contract, select the `transferOwnership` function from the dropdown and enter the multisig address for the new network. Make sure you’re currently using the existing owner’s account and are on the correct network.

2.) Call `transferOwnership` on the UnlockProxy contract so that `ownerOnly` calls are also from the multi-sig. To do this we’ll need to use the abi from Unlock, and the Unlock Proxy address for the given network.