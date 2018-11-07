### Terminology
In an effort to promote clarity around this subject, the following terms are used as such:
- zOS - 
Zepplin OS, https://docs.zeppelinos.org/docs/start.html
- Artifacts - 
The `<ContractName>.json` files in the `smart-contracts/build/contracts/` directory. These are created by truffle and contain (among other things) a record of each network a contract has been deployed to and the address of the contract on each network, the contract's ABI and bytecode.

### Blockchain and CI
 Using a blockchain brings with it some additional challenges when it comes to CI, as we're adding a new layer to the stack.

### Existing Development Workflow

### Open Questions:
- When zOS is used to deploy a contract, are the existing  artifacts overwritten?
- Running the command `zos init` in a new project will create a new truffle project. What happens when zOS is used in an existing truffle project?