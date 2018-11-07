### Terminology
In an effort to promote clarity around this subject, the following terms are used as such:
- zOS - 
Zepplin OS, https://docs.zeppelinos.org/docs/start.html
- Artifacts - 
The `<ContractName>.json` files in the `smart-contracts/build/contracts/` directory. These are created by truffle and contain (among other things) a record of each network a contract has been deployed to and the address of the contract on each network, the contract's ABI and bytecode.

### Blockchain and CI
 Using a blockchain brings with it some additional challenges when it comes to CI, as we're adding a new layer to the stack.

### Existing Development Workflow
This is a placeholder for a description of the existing CI process.

### Questions:
- Q: When zOS is used to deploy a contract, are the existing artifacts overwritten?
- A: ?
- Q: Running the command `zos init` in a new project will create a new, minimal truffle project with a `truffle.js` file and a `zos.json` file. What happens when zOS is used in an existing truffle project?
- A: If a `truffle.js` file exists already zos will use it and will only create a `zos.json` file.