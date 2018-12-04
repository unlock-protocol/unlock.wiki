### Terminology
In an effort to promote clarity around this subject, the following terms are used as such:
- zOS - 
Zepplin OS, https://docs.zeppelinos.org/docs/start.html
- Artifacts - 
The `<ContractName>.json` files in the `smart-contracts/build/contracts/` directory. These are created by truffle and contain (among other things) a record of each network a contract has been deployed to and the address of the contract on each network, the contract's ABI and bytecode.

### Blockchain and CI
 Using a blockchain brings with it some additional challenges when it comes to CI, as we're adding a new layer to the stack.

### Existing Development Workflow
- Upon the submission of a PR, if the build is mergable, Travis takes over (config = `travis.yml`). 
- Ganache is run in it’s own container. 
- All the tests run in a seperate container built from `./docker/unlock.tests.dockerfile`. 
- This container copies the entire unlock project into its newly created `/home/unlock` dir, sets that to be the WORKDIR, and runs the script `./tests.sh`. 
- `./tests.sh` will have some additions to run the integration tests in the `./test` directory.
- If all test pass, Travis updates the PR accordingly, making it mergeable pending review. 
- If reviewed/accepted, the PR can be merged into master, triggering an automatic deployment to Staging on Netlify.
### Desired Development Workflow
Two areas that need some work for the blockchain-layer specifically are consistency and automation.
 
The current deployed Unlock contract on the Rinkby network (networkID 3) was deployed without the use of zOS, and is therefore not upgradeable. It has served its purpose in allowing the front-end development to progress, but ideally, all future significant deployments should be managed through zOS for consistency, upgradeability, and also to become very familiar with the process prior to the first mainnet deployment.

Ideally, changes to the smart contracts will be tested a few different ways. 
- Locally, via running `npm run test` in the `smart-contracts` directory.
- In the `unlock-app` directory by running `npm run test`.
- Integration testing - The web app needs to be run and manually(for now) tested to make sure there are no breaking changes.
- If all tests are passing a PR can be submitted which will trigger the current Travis CI process. For now, this PR should be tagged with "pleasetest", at least until we have solid integration-testing coverage.
- If all checks pass and the PR is merged into master, it would be optimal (at least for testnet deployments) for the new version of the contract to be pushed to the blockchain automatically using zos-cli or zos-lib as required.



### Questions:
- Q: When zOS is used to deploy a contract to a "real" network, are the existing artifacts overwritten?
- A This is touched on in https://github.com/zeppelinos/zos/issues/420. Basically, the address of the latest proxy created is stored in the corresponding truffle artifact.
- Q: When zOS is used to deploy a contract to a "development" network, are the existing artifacts overwritten?
- A: A new zos deployment to a dev network (using ganache-cli, `--network development`) only creates a new (disposable) `zos.dev-1542305193871.json` file. It does not add a new entry to `build/contracts/Unlock.json`. `zos.dev-1542305193871.json` and `.zos.session` need to be cleaned up manually, but are already ignored by git.
- Q: Running the command `zos init` in a new project will create a new, minimal truffle project with a `truffle.js` file and a `zos.json` file. What happens when zOS is used in an existing truffle project?
- A: If a `truffle.js` file exists already zos will use it and will only create a `zos.json` file.