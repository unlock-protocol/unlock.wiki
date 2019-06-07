As we're adding features to the smart contracts, we need to make sure these changes are reflected in the whole application, without breaking the development flow.

The process is this:

# First stage: publishing a new abi package.

1. Make the required changes to the smart contracts. Merge them into master.

2. Build the contracts. In order to guarantee a clean build it is safe to run `npm run nuke` and `npm ci` to make sure we are using a fully "clean" environment. Then run `npm run build`

3. Create a new repo under `smart-contracts/published-npm-modules` in which we copy the compiled contract artifacts (`PublicLock.json` and `Unlock.json`). Make sure to update the `README` and `package.json` (look for examples in other previously packaged ABIs) . Include the change log and git commit id so that we can easily trace back the artifacts to a commit in the code.

4. Open a pull request and merge this in master.

5. Publish the new npm mpdule: `npm publish`

This is the end of the first stage!
After that, do not forget to update the version returned by both Unlock.sol and PublicLock.sol so that the next package yields a different version!

# Second stage, adding support to `unlock-js`

You can find example of this work in [this Pull Request](https://github.com/unlock-protocol/unlock/pull/3602).

6. Add the new module to `unlock-js` as a dev dependency (`npm install --dev ...`)

7. After that, add the new module to the code. The easiest way to achieve this is to look at all places where previous versions are used and just add the new version. Additionally create `unlock-js/src/v1x/` and the matching `unlock-js/src/__tests__/v1x` where the custom implementations for the new abi will live. [duplicating the code from the previous version is probably a way to get started].

8. If your ABI changes some of the function or event signatures, it is likely that some tests will break. It is now time to implement them.

9. Bump the package version and add a changelog.

10. Open a pull request, merge once approved and `npm publish` the new version of `unlock-js`.

11. Once the new version of the npm package has been published, update all apps which rely on it. Once updated, make sure the script which deploy unlock to the local node (ganache...) uses the latest version of the contract. 

# Third stage: upgrade the rinkeby and main-net contracts

We use the ZeppelinOs Library to make our contracts upgradeable. This pattern roughly involves a "proxy" contract whose address never changes, and which includes the data, as well as a sequence of "implementation" contracts. These contracts are deployed for their logic. Finally, there is a "proxyAdmin" contract which is used to control the proxy. The reason for this is that, at its core the "proxy" contract always _delegates_ calls to the current implementation contract. The only way to bypass this is to call it from a known address: that of the proxyAdmin.

We also used a Gnosis MultiSig wallet to own the Unlock contract as well as control the upgrades through the smart contract. Here are the steps to perform the upgrade.

12. Check-out the mono repo to the git commit of the smart contract version you're trying to upgrade.

13. Make a full clean up and re-install the dependencies `npm run nuke && npm ci`. This guarantees that the contract which will be rebuilt are perfectly identical to the ones in the package.

14. In the smart contract folder, `npm run build` to build the contracts.

15. Important: diff the build artifacts `Unlock.json` and `PublicLock.json` with the same file in the npm package for the version to be deploy. They should be identical (minus path and timestamps when applicable).

16. Make sure you have the latest version of `zos.rinkeby.json` or `zos.mainnet.json` (depending on the network to use). This is key because this file includes the current addresses for the implementation and Zos will check whether this matches what it expects it to be.

17. Build the contracts thru Zos (zos insists on compiling the contracts itself apparently): `npm run zos -- add Unlock`

18. Push/deploy the new version of the contract (the account sending the transaction does not matter). This can be achieved by using the following command (replace the `from` address)

19. Set-up the wallet: set an `RINKEBY_PROVIDER_URL` or `MAINNET_PROVIDER_URL` environment variable and create a file (`mnemonic.rinkeby` or `mnemonic.mainnet`) which includes the following (check the `truffle-config.js` file for details). 

```
module.exports = {
  seed: "<SEED PHRASE>",
  accountIndex: 1
}
```

19. Create a new zos session: `npm run zos -- session --network rinkeby --from 0x33ab07dF7f09e793dDD1E9A25b079989a557119A --expires 3600`. 

20. Actually push/deploy the new implementation: `npm run zos -- push`. 

21. The next and final step aims at actually replacing the implementation in the proxy. In order to achieve this, we need to create a multisig transaction using one of our gnosis wallet (for [rinkeby](https://rinkeby.etherscan.io/address/0x04e855D82c079222d6bDBc041F6202d5A0137267#code) and/or [mainnet](0xa39b44c4AFfbb56b76a1BF1d19Eb93a5DfC2EBA9). Go to https://wallet.gnosis.pm

22. As one of the authorized signers, click on `Add` under the "Multisig transactions" section. Enter the destination: it should be the address of the proxyAdmin, then, enter the proxy address (this should be the main address for the Unlock contract) and finally enter the address for the new implementation.

23. The transaction needs multiple approvals. Once they have been performed, the Unlock contract upgrade is performed!

Fin











