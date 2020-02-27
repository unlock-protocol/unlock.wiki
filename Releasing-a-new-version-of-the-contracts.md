As we're adding features to the smart contracts, we need to make sure these changes are reflected in the whole application, without breaking the development flow.

The process is this:

# First stage: publishing a new abi package.

1. Make the required changes to the smart contracts. Merge them into master.

1.5. Run `yarn verify --apiKey=<your mythx.io key>` and review results.

2. Build the contracts. In order to guarantee a clean build it is safe to run `yarn nuke && yarn` to make sure we are using a fully "clean" environment. Then run `yarn build`

3. Create a new repo under `smart-contracts/published-npm-modules` in which we copy the compiled contract artifacts (`PublicLock.json` and `Unlock.json`). Make sure to update the `README` and `package.json` (look for examples in other previously packaged ABIs) . Include the change log and git commit id so that we can easily trace back the artifacts to a commit in the code. Also include the interfaces for PublicLock and Unlock, remembering to use un-pinned solidity versions, eg: `pragma solidity ^0.5.0;`.

4. Open a pull request and merge this in master.

5. Publish the new npm mpdule: `npm publish`

This is the end of the first stage!
After that, do not forget to update the version returned by both Unlock.sol and PublicLock.sol so that the next package yields a different version!

# Second stage, adding support to `unlock-js`

You can find example of this work in [this Pull Request](https://github.com/unlock-protocol/unlock/pull/3602).

6. Add the new module to `unlock-js` as a dev dependency (`yarn add [package] --dev`)

7. After that, add the new module to the code. Start by reading instructions in the README file.
Then, the easiest way to achieve this is to look at all places where previous versions are used and just add the new version. Additionally create `unlock-js/src/v1x/` and the matching `unlock-js/src/__tests__/v1x` where the custom implementations for the new abi will live. [duplicating the code from the previous version is probably a way to get started].

8. If your ABI changes some of the function or event signatures, it is likely that some tests will break. It is now time to implement them.

9. Bump the package version and add a changelog.

10. Open a pull request, merge once approved and `npm publish` the new version of `unlock-js`.

11. Once the new version of the npm package has been published, update all apps which rely on it. Once updated, make sure the script which deploy unlock to the local node (ganache...) uses the latest version of the contract. 

# Third stage: upgrade the rinkeby and main-net contracts

We use the ZeppelinOs Library to make our contracts upgradeable. This pattern roughly involves a "proxy" contract whose address never changes, and which includes the data, as well as a sequence of "implementation" contracts. These contracts are deployed for their logic. Finally, there is a "proxyAdmin" contract which is used to control the proxy. The reason for this is that, at its core the "proxy" contract always _delegates_ calls to the current implementation contract. The only way to bypass this is to call it from a known address: that of the proxyAdmin.

We also used a Gnosis MultiSig wallet to own the Unlock contract as well as control the upgrades through the smart contract. Here are the steps to perform the upgrade.

12. Starting at version 1.2, we use templates for locks (this saves a lot of gas). Make sure you deploy the template on the corresponding network. It can be deployed from any address (does not have to be thru the multisig). For this, use the `scripts/deploy-template.js` inside of the `unlock-js` folder. It contains all the required code.
IMPORTANT: we need to initialize this template as well ([sample transaction](https://etherscan.io/tx/0x8d7f6621ce92cd69ca08ed27b10983beda10ddc6717885cb44bd6b0d1cf49f23)), to make sure that no one can self-destruct it which would break all existing locks on that version. For the initialization, make sure to set the owner param to an address you control. After successful initialization, you can then call the `renounceOwnership` function from this address to leave the template contract with no owner, which is what we want in order to prevent accidental destruction.

13. Check-out the mono repo to the git commit of the smart contract version you're trying to upgrade. 

14. Make a full clean up and re-install the dependencies `yarn nuke && yarn`. This guarantees that the contracts which will be rebuilt are perfectly identical to the ones in the package.

15. In the smart contract folder, build the contracts with the openzeppelin cli (oz insists on compiling the contracts itself apparently): `yarn zos compile --optimizer on --solc-version <use version from our truffle-config.js> --evm-version <use version from our truffle-config.js>`
(Check . the `truffle-config.js` file for the version you want to release for the correct compiler details)

16. Important: diff the build artifacts (bytecode) for  `Unlock.json` and `PublicLock.json` with the same file in the npm package for the version to be deploy. They should be identical (minus path and timestamps when built on different machines or at different times).

17. Make sure you have the latest version of `rinkeby.json` or `mainnet.json` (depending on the network to use). This is key because this file includes the current addresses for the implementation and openzeppelin will check whether this matches what it expects it to be. These files can be found in `Unlock/smart-contracts/.openzeppelin/`

18. Set-up the wallet: set an `RINKEBY_PROVIDER_URL` or `MAINNET_PROVIDER_URL` environment variable and create a file (`mnemonic.rinkeby` or `mnemonic.mainnet`) which includes the following (check the `truffle-config.js` file for details). 

```
module.exports = {
  seed: "<SEED PHRASE>",
  accountIndex: 1
}
```

19. Create a new openzeppelin session: `yarn zos session --network rinkeby --from <YOUR_ADDRESS_HERE> --expires 3600`. 

20. Actually push/deploy the new implementation: ` yarn zos push`. 

21. The next and final step aims at actually replacing the implementation in the proxy. In order to achieve this, we need to create a multisig transaction using one of our gnosis wallet (for [rinkeby](https://rinkeby.etherscan.io/address/0x04e855D82c079222d6bDBc041F6202d5A0137267#code) and/or [mainnet](https://etherscan.io/address/0xa39b44c4affbb56b76a1bf1d19eb93a5dfc2eba9). Go to https://wallet.gnosis.pm

22. As one of the authorized signers, click on `Add` under the "Multisig transactions" section. Enter the destination: it should be the address of the proxyAdmin and the [ABI for the proxyAdmin](https://gist.githubusercontent.com/nfurfaro/88455c0e25baebb277c7e91829cce935/raw/9e87742c0d05f142603f2d4ebe9cb9adaa7700e8/ProxyAdmin.abi.json). Then, select the `Upgrade` function enter the proxy address (this should be the main address for the Unlock contract) and finally enter the address for the new implementation (all of the addresses are in the updated `zos.*.json` file.

23. Configure the upgraded unlock contract version to set the right template address as well as, if applicable, the tokenURI and the ticker for the ERC721 tokens using the multisig wallet as well! Remember to revoke the ownership of the Unlock template as a best-practice!

24. The transactions needs multiple approvals. Once they have been performed, the Unlock contract upgrade is performed!

Fin











