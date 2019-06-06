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

Please, refer to https://github.com/unlock-protocol/unlock/wiki/Smart-Contracts-Deployments-and-Upgrades









