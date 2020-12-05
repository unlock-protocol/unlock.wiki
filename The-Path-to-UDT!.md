Our UDT tokens will ensure the self sustainability of the protocol in the long run.
This doc explains the steps to reach a point where UDT are live on mainnet.

# Release UDT mining

We are first working on rinkeby.

1. Upgrade to v8 (thru Multisig) : #25 on Gnosis Multisig at 0xa39b44c4AFfbb56b76a1BF1d19Eb93a5DfC2EBA9
2. Use zos to deploy the UDT ERC20 contract from a "known" address (not multi-sig for convenience): `0x90DE74265a416e1393A450752175AED98fe11517` (
3. Premine 1,000,000 tokens (this has very little impact on short term behavior of the protocol, but allows to work on liquidity in the early days) : `https://etherscan.io/tx/0xfacea4358297b0a9f8536b8dd25dd29b412deb9f8737b43c0ddaaf89b9f525d2`
4. Add Unlock contract as "Minter": https://etherscan.io/tx/0x7c66279251a60828f013f64a267494e2aa8f94d31fe56d32425c70ec3a195cb0
5. Create Eth-UDT pair on Uniswap: https://app.uniswap.org/#/add/ETH/0x90DE74265a416e1393A450752175AED98fe11517
6. Deploy Oracle for Uniswap: https://etherscan.io/tx/0xb36acd88ba7b2c92b18d0d66979b4f5262b91c72cca850da5e9574bceed8e5cd
7. Configure Unlock to point to right UDT token, gas estimate, symbol.. etc (transaction #26 on Multisig at 0xa39b44c4AFfbb56b76a1BF1d19Eb93a5DfC2EBA9)
   * UDT Token address: `0x90de74265a416e1393a450752175aed98fe11517`
   * WETH address: `0x90de74265a416e1393a450752175aed98fe11517`
   * gas estimate: 200,000 

8. Deploy Oracle : `0xe118d797e1c44f2e2a2823191a51d8b46a4a1d51`, and set in Unlock: transaction #27 on Multisig at 0xa39b44c4AFfbb56b76a1BF1d19Eb93a5DfC2EBA9

After this, I checked that everything worked as expected, by sending the following key purchase: https://etherscan.io/tx/0xb0e5f95ea980c1f096a841e5507f465827411cc29f80f8b95971a5241d9e81bb. UDT were minted, some of it went to referrer, some of it to multisig as dev reward! 🎉

9. Forfeit minter role for "known" address : https://etherscan.io/tx/0xd920671a9706d3f017bbe48b26407bc5f75ce6007b6a046e1a1cf6530ad96e54
10. Transfer ownership of UDT proxy to multisig: HARD!

# Release UDT governance

In this step, we want to enable UDT holders to vote on upgrades. In practice this means we'll be moving away from the Unlock Inc Multisig toward some DAO where UDT represents "shares" and proposal (upgrades) are voted on by UDT holders.

# Release UDT discount claims

In this step, we want to enable UDT holders to receive discounts when they purchase keys on locks.
