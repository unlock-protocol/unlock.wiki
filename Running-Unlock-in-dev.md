This is a guide to help run Unlock's web application for development on a local machine.
This was initially built and tested on an OS X machine and was reported to work on Linux as well. 

We use [docker](https://docker.com/) to run a set or containers which provide the required infrastructure.

1. Check out the code from this repository

Unlock uses a mono repo which includes all the services and applications we develop.

```
git clone https://github.com/unlock-protocol/unlock
cd unlock
```

2. Install all dependencies

This will install all dependencies required for all the Unlock components (smart contracts and react app).

```
npm ci
```

3. Set up your environment variables

At the root of the repo, add a file called `.env.dev.local` which includes the following variables and add your wallet address to the first line:

```
ETHEREUM_ADDRESS=<your ethereum address>
READ_ONLY_PROVIDER=http://localhost:8545
LOCKSMITH_URI=http://localhost:8080
WEDLOCKS_URI=http://localhost:1337
DASHBOARD_URL=http://localhost:3000
PAYWALL_URL=http://localhost:3001
PAYWALL_SCRIPT_URL=http://localhost:3001/static/paywall.min.js
UNLOCK_STATIC_URL=http://localhost:3002
UNLOCK_TICKETS_URL=http://0.0.0.0:3003
ERC20_CONTRACT_SYMBOL=DAI
ERC20_CONTRACT_ADDRESS=0x591AD9066603f5499d12fF4bC207e2f577448c46
BOOTSTRAP_AMOUNT=15.0
HTTP_PROVIDER_HOST=127.0.0.1
HTTP_PROVIDER_PORT=8545
LOCKSMITH_PURCHASER_ADDRESS=0xe29ec42f0b620b1c9a716f79a02e9dc5a5f5f98a
```

Make sure you change the value of `ETHEREUM_ADDRESS` to use your main Ethereum address (the one you use with your Metamask for example).
This will let you interract with the application using your regular setup.

4. Run the docker cluster.

Once [docker has been installed](https://docs.docker.com/install/) on your machine, start the cluster:

```
$ cd docker && docker-compose -f docker-compose.development.yml up --build
```

This cluster includes all the required "infrastructure" to run our apps locally (mostly ganache, which is an ethereum dev node.)
When starting this script does several things: deploys the unlock smart contract, transfers eth to your address, ... etc

5. Run the app

This applies to any of our applications, but we'll take `unlock-app` as an example as it is our "main" dashboard:

```
cd unlock-app && npm run dev
```

## Running unlock on Kovan testnet
With our current setup, users can interact with the Rinkeby testnet here: [Unlock-Staging](https://staging.unlock-protocol.com/)
For those who want to make use of the Kovan testnet, we do have a solution for this. Note that for now, the integration is only functional for the dashboard, not the paywall. 
In order to make this work, there are a couple things you will need to do:

1. Make sure that , in `env.dev.local`, your `ETHEREUM_ADDRESS` is set and has enough kovan-eth to deploy a lock. The best way I've found to do this is to visit this forum and comment with your kovan-ethereum address: https://gitter.im/kovan-testnet/faucet

2.) Once docker is up and running (as described in step 4 above), in the `unlock-app` directory run: 

`$ UNLOCK_ENV=dev-kovan npm run dev`