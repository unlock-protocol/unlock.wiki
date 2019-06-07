
---
Note : some content in this document has been superseeded by the content in this one: https://github.com/unlock-protocol/unlock/wiki/Releasing-a-new-version-of-the-contracts
---

The Unlock smart contract is upgradable (Locks are not).
We currently use [ZeppelinOS](https://zeppelinos.org/) as the framework to deploy and manage the Unlock smart contract.

This document explains how to deploy the Unlock smart contract. We eventually plan on having automated deployments of upgrades to rinkeby while we believe deployments to mainnet should always be manually triggered.

# Pre-deployment:
The Truffle [documentation](https://truffleframework.com/docs/truffle/testing/testing-your-contracts) recommends running tests on a real testnet such a srinkeby at least once before deploying to the mainnet (Olympic) network.
>"As a general workflow, we recommend you use Ganache or Truffle Develop during normal development and testing, and then run your tests once against go-ethereum or another official Ethereum client when you're gearing up to deploy to live or production networks."

# Deployment (step-by-step):
There are basically 2 stages to deploying  an upgradeable `Unlock.sol` via zOS.

1. Set up the neccessary workspace (Geth, Geth console, extra terminal for running zos-cli commands).
2. Run the zos-cli commands with the correct args.

## Setup
There are a few different ways to approach this part. 
The first thing we need to do is to launch our ethereum client. There are a few options; I'm using [Geth](https://geth.ethereum.org/). If you don't have geth installed already, you'll need to go deal with that first.

"As a general workflow, we recommend you use Ganache or Truffle Develop during normal development and testing, and then run your tests once against go-ethereum or another official Ethereum client when you're gearing up to deploy to live or production networks." 

From here on we will assume you have a working installation of Geth on your machine.
We're going to open 3 terminal windows (t1, t2, t3).

### t1 (syncing a node)

This step consists in syncing an ethereum node with the ethereum network of choice. This can be long (up to days!). There are 2 ways to achieve this: locally (the ethereum node is running a local machine) or using an existing node.

#### Locally 
In t1, we'll now start your geth client (the ethereum node client). CD into `./smart-contracts`.

You will need to download the rinkeby genesis block:
`wget https://www.rinkeby.io/rinkeby.json`

Run this the first time you connect to Rinkeby:
`$ geth --datadir=$HOME/.rinkeby init rinkeby.json`

Run this in t1 to start geth each time:
`$ geth --rinkeby --datadir $HOME/.ethereum/rinkeby --rpc --rpcapi db,eth,net,web3,personal`

It can be more convenient to create a simple bash script, such as `launchRinkeby.sh`, and put all your options/flags in there. Make it executable with `$ chmod a+x launchRinkeby.sh`, and then just run `./launchRinkeby.sh` in t1.

Syncing may take a couple hours. We are considering running a node on an AWS hosted server, which would allow us to always have a fully sync'ed node.

#### Unlock Inc. hosted node

For Unlock team members, [we deployed nodes](https://github.com/unlock-protocol/unlock/issues/744) on AWS connected to the networks (Rinkeby at time of writing) which lets user connect to them from their local machine. (the access to the rpc is password protected).

**WARNING** this node is shared with anyone connected to it. This means that any unlocked account on it is available to anyone connected to it.

### t2 attaching to node

In t2, we have a geth console running which lets us interface with the geth client running in t1.

Change directory to `./smart-contracts` and open a Geth console:

`$ geth attach ipc://${HOME}/.ethereum/rinkeby/geth.ipc`

Note: It's possible to add a `console` option to the command we used to start geth, but I find it hard to work with as the console is then polluted with the output of the running geth client, which is very verbose. There's an option to silence the output as well, but I like to see what is going on in a seperate window.

You can now play around with the geth console in t2. You can run commands like `eth.blockNumber`, `eth.accounts`, etc.
A useful command is `eth.sync` which would return `undefined` when the node is fully sync'ed (and ready to send transactions).

Tip: type `eth` followed by tab  3 times to see all eth commands. the same goes for `personal`.
Some command may require an unlocked account on the node. See below for how to import a private key and unlock it on the node. However, when doing so, please make sure that the node is only accessible to you because anyone who can access the machine can then issue transactions (and steal your funds for example!)

A good gist for getting started: https://gist.github.com/bneiluj/7c704ac37e07dbafb8e5b7552186f7d3
The CLI docs:
https://github.com/ethereum/go-ethereum/wiki/Command-Line-Options

Note: we can also use truffle to connect to the local node: `truffle console  --network rinkeby`. The benefit here is that we can directly interface with the deployed smart contract (this is possible in theory using geth but much harder). Generally though we should only consider the use of scripts.

## First Deployment

- You're going to need an ethereum address on Rinkeby with a balance of ether to pay for the transaction fee. This is going to become the Owner/Administrator of the `Proxy` contract; We'll call it `address1`.
- You'll also need a second (**different**) ethereum address on Rinkeby. It does not need to have a balance > 0. This is going to become the Owner of the `Unlock` logic contract; We'll call it `address2`.

There are a few ways to approach importing an address into geth. We'll use the `personal.importRawKey` method. In metamask, select the address you want to use as `address1` and click on "Account Options", followed by "Account Details", then "Export Private Key". You'll need to enter your metamask password and will then be able to copy the private key and add it to the command below. You need to come up with a passphrase and add it to the command below as well. (Keep track of this passphrase, as it is how you will be able to unlock your account in geth.)

In t2, run:

`personal.importRawKey("<Private_Key_Here>", "<Pass_Phrase_Here>")`

Then:

`personal.unlockAccount("<address1>", null, 0)`

You will be prompted to enter your passphrase to unlock the account. It will stay unlocked for the duration of the geth session. You can modify the duration of the unlock by changing the 3rd param (0). Omitting it will use the default duration.

Run `personal` and check the status of your account. It should now be unlocked.

### t3

We use t3 to issue zos transactions.
In t3, run:

`npm -- zos add Unlock`

This adds the specified contract to the `zos.json` file. Next, run:

`npm -- zos session --network rinkeby --from <address1_here> --expires 3600`

Now, to deploy the logic contract to the blockchain on the network specified in the `zos session` command, run:
 
`npm -- zos push`

and finally, to deploy the Proxy contract, run:
  
`npm -- zos create Unlock --init initialize --args <address2_here>`
 
This will return the deployed proxy's address, which will stay the same on this network even after upgrades to the logic contract (`Unlock.sol`). Some new files have been created for you in `./smart-contracts`. There is a `.zos.session` file which you can delete, and a `zos.rinkeby.json` file which is important to keep. As well as these files, `build/contracts/Unlock.json` should have been modified to reflect the new address on the rinkeby network (network_ID '4')

If you're just using `--network development` instead of rinkeby, you'll get a new file created similar to this: `zos.dev-1542305193871.json`. These are disposable as well, and are ignored by git just like the `.zos.session` file.

## Next deployments (Upgrades)

Upgrading the Unlock contract after changes to the contract requires the same setup steps as deploying did above, so you'll need to start your geth client in t1 and attach a geth console to it in t2.
In t3, run:

`npm -- zos session --network rinkeby --from <address1_here> --expires 3600`

using the same proxy admin address you deployed with in place of <address1_here>.

Next, run `npm -- zos push`, followed by `npm -- zos update Unlock`. That's it!
