Our UDT tokens will ensure the self sustainability of the protocol in the long run.
This doc explains the steps to reach a point where UDT are live on mainnet.

# Release UDT mining

We are first working on rinkeby.

1. Upgrade to v8 (thru Multisig)
2. Use zos to deploy the UDT ERC20 contract from a "known" address (not multi-sig for convenience): `0x90DE74265a416e1393A450752175AED98fe11517` (
3. Premine 1,000,000 tokens (this has very little impact on short term behavior of the protocol, but allows to work on liquidity in the early days) : `https://etherscan.io/tx/0xfacea4358297b0a9f8536b8dd25dd29b412deb9f8737b43c0ddaaf89b9f525d2`
4. Add Unlock contract as "Minter" : https://etherscan.io/tx/0x7c66279251a60828f013f64a267494e2aa8f94d31fe56d32425c70ec3a195cb0
5. Create Eth-UDT pair on Uniswap: https://app.uniswap.org/#/add/ETH/0x90DE74265a416e1393A450752175AED98fe11517
6. Deploy Oracle for Uniswap: https://etherscan.io/tx/0xb36acd88ba7b2c92b18d0d66979b4f5262b91c72cca850da5e9574bceed8e5cd
7. Configure Unlock to point to right UDT token, gas estimate, symbol.. etc
   * UDT Token address: `0x90DE74265a416e1393A450752175AED98fe11517`
   * gas estimate: 200,000
   * Oracle: 
   * 
8. And oracle to Unlock

Last (when everything works as expected): 
9. Forfeit minter role for "know" address
10. Transfer ownership of UDT proxy to multisig


After that we should be all set!
Things to verify:

- Are tokens mined on referral
- Is  there a dev reward going to Multisig


# Release UDT discount claims

# Release UDT governance