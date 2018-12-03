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

## zOS-Rinkeby-deployment (step-by-step):
There are basically 2 stages to deploying  an upgradeable `Unlock.sol` via zOS.

1.) Set up the neccessary workspace (Geth, Geth console, extra terminal for running zos-cli commands).

2.) Run the zos-cli commands with the correct args.

### Setup
There are a few different ways to approach this part. 
The first thing we need to do is to launch our ethereum client. There are a few options; I'm using Geth. If you don't have geth installed already, you'll need to go deal with that first. https://geth.ethereum.org/

From here on we will assume you have a working installation of Geth on your machine.
We're going to open 3 terminal windows (t1, t2, t3).

#### t1
In t1, we'll now start your geth client. CD into `./smart-contracts`.

You will need to download the rinkeby genesis block:
`wget https://www.rinkeby.io/rinkeby.json`

Run this the first time you connect to Rinkeby:
`$ geth --datadir=$HOME/.rinkeby init rinkeby.json`

Run this in t1 to start geth each time:

`$ geth --rinkeby --datadir $HOME/.ethereum/rinkeby --rpc --rpcapi db,eth,net,web3,personal`

It can be more convenient to create a simple bash script, such as `launchRinkeby.sh`, and put all your options/flags in there. Make it executable with `$ chmod a+x launchRinkeby.sh`, and then just run `./launchRinkeby.sh` in t1.

#### t2
In t2, CD into `./smart-contracts` and open a Geth console:

`$ geth attach ipc://${HOME}/.ethereum/rinkeby/geth.ipc`

It's possible to add a `console` option to the command we used to start geth, but I find it hard to work with as the console is then polluted with the output of the running geth client, which is very verbose. There's an option to silence the output as well, but I like to see what is going on in a seperate window.

You can now play around with the geth console in t2. You can run commands like:
`$ eth.blockNumber`,
`$ eth.accounts`, etc.

Tip: type `eth` followed by tab  3 times to see all eth commands. the same goes for `personal`.


A good gist for getting started: https://gist.github.com/bneiluj/7c704ac37e07dbafb8e5b7552186f7d3
The CLI docs:
https://github.com/ethereum/go-ethereum/wiki/Command-Line-Options

### Deployment

- You're going to need an ethereum address on Rinkeby with a balance of ether to pay for the transaction fee. This is going to become the Owner/Administrator of the `Proxy` contract; We'll call it `address1`.
- You'll also  need a second ethereum address on Rinkeby. It does not need to have a balance > 0. This is going to become the Owner of the `Unlock` logic contract; We'll call it `address2`.

There are a few ways to approach importing an address into geth. We'll use the `personal.importRawKey` method. In metamask, select the address you want to use as `address1` and click on "Account Options", followed by "Account Details", then "Export Private Key". You'll need to enter your metamask password and will then be able to copy the private key and add it to the command below. You need to come up with a pass phrase and add it to the command below as well. (Keep track of this passphrase, as it is how you will be able to unlock your account in geth.)

In t2 , Run:

`personal.importRawKey(“<Private_Key_Here>”, “<Pass_Phrase_Here>”)`

Then:

`personal.unlockAccount(<address1>, null, 0)`

You will be prompted to enter your passphrase to unlock the account. It will stay unlocked for the duration of the geth session. You can modify the duration of the unlock by changing the 3rd param (0). Omitting it will use the default duration.

Run `personal` and check the status of your account. It should now be unlocked.

#### t3
In t3 , run:

`zos add Unlock`

This adds the specified contract to the `zos.json` file. Next, run:

`zos session --network rinkeby --from <address1_here> --expires 3600`

 Now, to deploy the logic contract to the blockchain on the network specified in the `zos session` command, run:
 
 `zos push`
 
  and finally, to deploy the Proxy contract, run:
  
 ` zos create Unlock --init initialize --args <address2_here>`
 
This will return the deployed proxy's address, which will stay the same on this network even after upgrades to the logic contract (`Unlock.sol`). Some new files have been created for you in `./smart-contracts`. There is a `.zos.session` file which you can delete, and a `zos.rinkeby.json` file which is important to keep. As well as these files, `build/contracts/Unlock.json` should have been modified to reflect the new address on the rinkeby network (network_ID '4')

If you're just using `--network development` instead of rinkeby, you'll get a new file created similar to this: `zos.dev-1542305193871.json`. These are disposable as well, and are ignored by git just like the `.zos.session` file.

### Questions:
- Q: When zOS is used to deploy a contract to a "real" network, are the existing artifacts overwritten?
- A This is touched on in https://github.com/zeppelinos/zos/issues/420. Basically, the address of the latest proxy created is stored in the corresponding truffle artifact.
- Q: When zOS is used to deploy a contract to a "development" network, are the existing artifacts overwritten?
- A: A new zos deployment to a dev network (using ganache-cli, `--network development`) only creates a new (disposable) `zos.dev-1542305193871.json` file. It does not add a new entry to `build/contracts/Unlock.json`. `zos.dev-1542305193871.json` and `.zos.session` need to be cleaned up manually, but are already ignored by git.
- Q: Running the command `zos init` in a new project will create a new, minimal truffle project with a `truffle.js` file and a `zos.json` file. What happens when zOS is used in an existing truffle project?
- A: If a `truffle.js` file exists already zos will use it and will only create a `zos.json` file.