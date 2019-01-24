The first step is to deploy the smart contract.
We have a parity node running at `mainnet.unlock-protocol.com`.

I am connected via ssh to this node with SSL port forwarding using this command:
```
ssh  -i "Unlock-AWS.pem" -L 8545:127.0.0.1:8545 -L 8546:127.0.0.1:8546 ubuntu@[REDACTED] -vv
```

That parity node is running with the following command:
```
parity --light --geth
```

To deploy, we are running these commands:

```
$ npm run -- zos add Unlock

$ npm run -- zos session --network mainnet --from 0x33ab07dF7f09e793dDD1E9A25b079989a557119A --expires 3600

$ npm run -- zos push

$ npm run -- zos create Unlock --init initialize --args 0x3CA206264762Caf81a8F0A843bbB850987B41e16
```

Unfortunately, after a few attempts ([1](https://etherscan.io/tx/0x8d291f6febb3f3b7a63b42295b2fd74038fe79e91f41755fabb4dadbfb4c7706), [2](https://etherscan.io/tx/0x62022e2d5d45fd4e607dacf36e1ba5687b4bb6140fa2b1fe10852602698e2df3), [3](https://etherscan.io/tx/0x28087595d17464c26cd80714c549118d10d0387985ce232f3a88683fc8da19da) and [4](https://etherscan.io/tx/0xf666afec359bd176f91328b8576c4ae4a677ab6d403c7cf55c630174eb6f9f6a)... each costing $11in gas :/) it looks like deploying to zos using a light client does not work. We consistently got the same error:
```
$ npm run -- zos push --verbose

> lock@1.0.0 zos /Users/julien/repos/unlock/smart-contracts
> zos "push" "--verbose"

[Session] Using session with network mainnet, sender address 0x33ab07dF7f09e793dDD1E9A25b079989a557119A
[Truffle] Compiling contracts with Truffle...
[NetworkAppController] Validating contract Unlock
[NetworkAppController] Uploading Unlock contract as Unlock
[SimpleProject] Deploying logic contract for Unlock
[Error] Error: invalid address
    at inputAddressFormatter (/Users/julien/repos/unlock/smart-contracts/node_modules/zos-lib/node_modules/truffle-contract/node_modules/web3/lib/web3/formatters.js:274:11)
    at /Users/julien/repos/unlock/smart-contracts/node_modules/zos-lib/node_modules/truffle-contract/node_modules/web3/lib/web3/method.js:89:28
    at Array.map (<anonymous>)
    at Method.formatInput (/Users/julien/repos/unlock/smart-contracts/node_modules/zos-lib/node_modules/truffle-contract/node_modules/web3/lib/web3/method.js:88:32)
    at Method.toPayload (/Users/julien/repos/unlock/smart-contracts/node_modules/zos-lib/node_modules/truffle-contract/node_modules/web3/lib/web3/method.js:114:23)
    at Eth.send [as getCode] (/Users/julien/repos/unlock/smart-contracts/node_modules/zos-lib/node_modules/truffle-contract/node_modules/web3/lib/web3/method.js:139:30)
    at Object.callback (/Users/julien/repos/unlock/smart-contracts/node_modules/zos-lib/node_modules/truffle-contract/node_modules/web3/lib/web3/contract.js:122:39)
    at /Users/julien/repos/unlock/smart-contracts/node_modules/zos-lib/node_modules/truffle-contract/node_modules/web3/lib/web3/method.js:142:25
    at /Users/julien/repos/unlock/smart-contracts/node_modules/zos-lib/node_modules/truffle-contract/node_modules/web3/lib/web3/requestmanager.js:89:9
    at /Users/julien/repos/unlock/smart-contracts/node_modules/truffle-provider/wrapper.js:134:9
    at XMLHttpRequest.request.onreadystatechange (/Users/julien/repos/unlock/smart-contracts/node_modules/web3/lib/web3/httpprovider.js:128:7)
    at XMLHttpRequestEventTarget.dispatchEvent (/Users/julien/repos/unlock/smart-contracts/node_modules/xhr2/lib/xhr2.js:64:18)
    at XMLHttpRequest._setReadyState (/Users/julien/repos/unlock/smart-contracts/node_modules/xhr2/lib/xhr2.js:354:12)
    at XMLHttpRequest._onHttpResponseEnd (/Users/julien/repos/unlock/smart-contracts/node_modules/xhr2/lib/xhr2.js:509:12)
    at IncomingMessage.<anonymous> (/Users/julien/repos/unlock/smart-contracts/node_modules/xhr2/lib/xhr2.js:469:24)
    at emitNone (events.js:111:20)
    at IncomingMessage.emit (events.js:208:7)
    at endReadableNT (_stream_readable.js:1064:12)
    at _combinedTickCallback (internal/process/next_tick.js:138:11)
    at process._tickCallback (internal/process/next_tick.js:180:9)
```

We decided to switch gears and, rather than using our own node, use a node deployed by someone else. We talked with Alchemy yesterday and they had granted us access to some of their node.

To give it a try we modified `truffle-config.js` to use the `HDWalletProvider`. This provider encrypts and signs transactions before actually sending them to the node, removing the need to unlock the account on the node.

Deployment using the steps above was eventually successful:
```
$ npm run -- zos add Unlock

> lock@1.0.0 zos /Users/julien/repos/unlock/smart-contracts
> zos "add" "Unlock"

Compiling contracts with Truffle...
Adding Unlock
Successfully written zos.json
```
```
$ npm run -- zos session --network mainnet --from 0x33ab07dF7f09e793dDD1E9A25b079989a557119A --expires 3600

> lock@1.0.0 zos /Users/julien/repos/unlock/smart-contracts
> zos "session" "--network" "mainnet" "--from" "0x33ab07dF7f09e793dDD1E9A25b079989a557119A" "--expires" "3600"

Using network mainnet, sender address 0x33ab07dF7f09e793dDD1E9A25b079989a557119A by default.
```
```
$ npm run -- zos push

> lock@1.0.0 zos /Users/julien/repos/unlock/smart-contracts
> zos "push"

Using session with network mainnet, sender address 0x33ab07dF7f09e793dDD1E9A25b079989a557119A
Compiling contracts with Truffle...
Validating contract Unlock
Uploading Unlock contract as Unlock
Deploying logic contract for Unlock
Created zos.mainnet.json
```
```
$ npm run -- zos create Unlock --init initialize --args 0x3CA206264762Caf81a8F0A843bbB850987B41e16

> lock@1.0.0 zos /Users/julien/repos/unlock/smart-contracts
> zos "create" "Unlock" "--init" "initialize" "--args" "0x3CA206264762Caf81a8F0A843bbB850987B41e16"

Using session with network mainnet, sender address 0x33ab07dF7f09e793dDD1E9A25b079989a557119A
Creating proxy to logic contract 0x51783f6117d36c3c782cf2d0b33bd5bc6b9470c7 and initializing by calling initialize with:
 - _owner (address): "0x3CA206264762Caf81a8F0A843bbB850987B41e16"
Instance created at 0x3d5409cce1d45233de1d4ebdee74b8e004abdd13
Updated zos.mainnet.json
```
```




