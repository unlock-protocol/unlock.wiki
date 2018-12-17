Remix is a handy tool for working with smart contracts, and makes worthy addition to the developer's toolbox. 
>"Remix is a powerful, open source tool that helps you write Solidity contracts straight from the browser. Written in JavaScript, Remix supports both usage in the browser and locally. Remix also supports testing, debugging and deploying of smart contracts and much more."

Refer to the docs [Here](https://remix.readthedocs.io/en/latest/index.html) for more info.

To use the local version of Remix, run `npm run remix` in the `unlock/smart-contracts/` directory. This should fire up the IDE at `http://localhost:8080`. From Remix IDE, you will need to activate the connection. 



## Load Contracts
At the top left click the small link icon, (6th from the left), then click "connect" in the pop-up. The icon should turn green once you've connected.

This should make the "localhost" directory appear below "browser" and "config". This is a direct, read-only link to the `/smart-contracts/contracts` directory, which is where most of the contracts we'll need live. Most of them. To add more contracts, click the 2nd icon from the left (the folder), navigate to the contract file and add 2 contracts:
- smart-contracts/node_modules/openzeppelin-eth/contracts/ownership/Ownable.sol
- smart-contracts/node_modules/zos-lib/contracts/Initializable.sol

## Compile Tab
Cool. With all our contracts, loaded the next step is to get them to compile.

At the top right, make sure you're on the 
"Compile" tab. Select Auto compile and set the compiler version accordingly (0.4.24) to match the version at the top of the contracts.

This is not going to compile at first, but it's an easy fix. You'll see some red compilation errors:
"Unable to import "localhost/browser/Initializable.sol": File not found"

The only thing we need to do is modify the file paths in our text editor (not in remix) to reflect the actual relative paths in the remix folder structure. For example, to fix the error above, In `Unlock.sol`, change `import "openzeppelin-eth/contracts/ownership/Ownable.sol";` to: `import "../browser/Ownable.sol";`. You'll need to do this everywhere we're importing `Ownable.so`l and `Initializable.sol`. Here's a handy list of places to make this change:
- [ ] `Unlock.sol` => `import "../browser/Ownable.sol";` & `import "../browser/Initializable.sol";`
- [ ] `ILockPublic.sol` => `import "../../browser/Ownable.sol";`
- [ ] `Ownable.sol` => `import "./Initializable.sol";`

The red errors should disappear. Open `Unlock.sol` in the IDE.

## Run Tab
- Select the "Run" tab.
- Select your environment. Injected Web3 will use the network your metamask is currently set to, while "Javascipt VM" is fast & kind of like using ganache.
- Select the contract to interact with, and the account you want to use to do so.
- There are two options now: `Deploy` (new contract deployed to the network) or `AtAddress`, which takes the address of the currently deployed Unlock proxy contract on the chosen network and connects to it directly.
The most recent address of Unlkock on Rinkeby at the time of writing is: 0xd8c88be5e8eb88e38e6ff5ce186d764676012b0b

Click on `AtAddress`. You should see a new entry appear under "Deployed Contracts" below:

Click the small arrow to expand the contract...
Behold! The API for the contract! The functions in blue are getters and do not modify state. Click on `Owner` and you should get the contract owner in return.

The red functions are state-modifying. For payable functions, you need to set the "Value" at the top under the active account and gas limit.

## Extra
At the bottom left you can toggle the console to get more feedback about what's happening.

There's also a built-in debugger at the top right that should be familiar if you've used debuggers before.

## Summary
There's lots more info and tutorials out there if you want to dig deeper. It's important to remember that depending on your network settings, you may be interacting with the live contract, so think before calling functions. It's worthwhile to set the environment to "Javascript VM" at first, deploy a new Unlock contract and play around. 
***

***
