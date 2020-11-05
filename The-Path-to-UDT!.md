Our UDT tokens will ensure the self sustainability of the protocol in the long run.
This doc explains the steps to reach a point where UDT are live on mainnet.

# Release UDT mining

We are first working on rinkeby.

1. Upgrade to v8 (thru Multisig)
2. Use zos to deploy the UDT ERC20 contract from a "known" address (not multi-sig for convenience)
3. Premine 1,000,000 tokens (this has very little impact on short term behavior of the protocol, but allows to work on liquidity in the early days)
4. Add Unlock contract as "Minter"
5. Forfeit minter role for "know" address
6. Create Eth-UDT pair on Uniswap
7. Deploy Oracle for Uniswap
8. Configure Unlock to point to right UDT token, gas estimate, symbol.. etc
9. And oracle to Unlock

After that we should be all set!
Things to verify:

- Are tokens mined on referral
- Is  there a dev reward going to Multisig


# Release UDT discount claims

# Release UDT governance