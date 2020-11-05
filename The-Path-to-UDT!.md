Our UDT tokens will ensure the self sustainability of the protocol in the long run.
This doc explains the steps to reach a point where UDT are live on mainnet.

1. Release UDT mining

We are first working on rinkeby.

a. Upgrade to v8 (thru Multisig)
b. Use zos to deploy the UDT ERC20 contract from a "known" address (not multi-sig for convenience)
c. Premine 1,000,000 tokens (this has very little impact on short term behavior of the protocol, but allows to work on liquidity in the early days)
d. Add Unlock contract as "Minter"
e. Forfeit minter role for "know" address
f. Create Eth-UDT pair on Uniswap
g. Deploy Oracle for Uniswap
h. Configure Unlock to point to right UDT token, gas estimate, symbol.. etc
i. And oracle to Unlock

After that we should be all set!
Things to verify:
- Are tokens mined on referral
- Is  there a dev reward going to Multisig
2. Release UDT discount claims

4. Release UDT governance