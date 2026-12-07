# Solo Staking Guides

This is a list of high quality staking guides that are recommended on [ethereum.org ↗](https://ethereum.org/en/staking/solo/#staking-guides):

- [CoinCashew's Ethereum 2.0 Guide - Linux (CLI) ↗](https://www.coincashew.com/coins/overview-eth/guide-or-how-to-setup-a-validator-on-eth2-mainnet)
- [Somer Esat - Linux (CLI) ↗](https://github.com/SomerEsat/ethereum-staking-guides)
- [Rocket Pool Node Operators - Linux, macOS (CLI) ↗](https://docs.rocketpool.net/guides/node/responsibilities)

It's critically important for the health and long term sustainability of Ethereum that there is a diverse and balanced client ecosystem. Multiple, independently developed and maintained clients exist because client diversity makes the network more resilient to attacks and bugs. Multiple clients is a strength unique to Ethereum - other blockchains rely on the infallibility of a single client. However, it is not enough simply to have multiple clients available, they have to be adopted by the community and the total active nodes distributed relatively evenly across them.

Please consider running a minority client to support Ethereum.

[More information on client diversity can be found on ethereum.org ↗](https://ethereum.org/en/developers/docs/nodes-and-clients/client-diversity/)

## Practicing on a Testnet & Faucets

Before depositing real ETH on Mainnet, it is strongly recommended to practice setting up and running a validator on an Ethereum staking testnet first.

### Hoodi Testnet

[Hoodi ↗](https://github.com/eth-clients/hoodi) is Ethereum's long-lived staking and infrastructure testnet (replacing Holesky). You can follow EthStaker's step-by-step Hoodi walkthroughs for [Nethermind / Lighthouse](../guides/hoodi-testnet/hoodi-nethermind-lighthouse.md) or [Reth / Lodestar](../guides/hoodi-testnet/hoodi-reth-lodestar.md).

Ways to fund a Hoodi testnet validator:

- **EthStaker `#cheap-hoodi-validator` (recommended):** Join the [EthStaker Discord server ↗](https://dsc.gg/ethstaker) and run the `/cheap-hoodi-deposit` slash command to activate a Hoodi testnet validator without needing to collect 32 Hoodi ETH manually.
- **Hoodi PoW Faucet:** Mine testnet ETH directly in your browser using the [PK910 Hoodi PoW Faucet ↗](https://hoodi-faucet.pk910.de/), then deposit via the [Hoodi Staking Launchpad ↗](https://hoodi.launchpad.ethereum.org/).

### Ephemery Testnet

[Ephemery ↗](https://ephemery.dev/) is a lightweight Ethereum staking testnet that periodically resets to genesis, making it convenient for practicing fresh validator setups and deposits.

Ephemery faucets:

- [PK910 Ephemery PoW Faucet ↗](https://ephemery-faucet.pk910.de/)
- [Bordel Ephemery Faucet ↗](https://faucet.bordel.wtf/)

