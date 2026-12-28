# ePBS relay list for Mainnet

Here is a list of ePBS relays for the Ethereum Mainnet network. These are in use after the Glamsterdam hardfork. To add one to your validator client configuration, simply copy and paste the desired relays to your validator client's builder URL parameter.

Trustless bids are paid by the protocol from the builder's staked balance. Trusted bids are paid by the builder in the execution payload, so you have to trust the builder to pay. Trusted bids require an additional setting on your validator client, often `--builder-max-execution-payment` or `max_execution_payment` in its builder configuration, which caps how much it will accept this way. See [ePBS](../validator-clients/epbs.md) for your client's documentation.

| Operator | Trustless bids | Trusted bids | Notes | Relay URL |
|----------|----------------|--------------|-------|-----------|
| [nflaig](https://builder.nflaig.net/) | ✅ | — | No filtering | `https://builder.nflaig.net` |
| [Ultra Sound](https://relay.ultrasound.money/) | ✅ | ✅ | No filtering | `https://relay.ultrasound.money` |
| [Ultra Sound Filtered](https://relay-filtered.ultrasound.money/) | ✅ | ✅ | OFAC filtering | `https://relay-filtered.ultrasound.money` |
| [Zeus](https://zeusrelay.xyz/) | ✅ | ✅ | No filtering | `https://zeusrelay.xyz` |

# MEV relay list for Mainnet

Here is a list of MEV relays for the Ethereum Mainnet network. These are in use prior to the Glamsterdam hardfork. To add one to your mev-boost configuration, simply copy and paste the *Relay URL* in your `-relays` flag value. You can add multiple relays comma-separated to the `-relays` flag, like this: `-relays https://relay1,https://relay2`. If you are using multiple relays, the current algorithm for mev-boost will select the relay that offers you the most profit. 

!!! info "Note"
    Clients like Prysm weigh locally built blocks with a percentage boost for comparision against submitted blocks.    
    This is used to prioritize local block construction over relay/builder block construction.    
    Boost is an additional percentage to multiple local block value. Use builder block if:    
    ` builder_bid_value * 100 > local_block_value * (local-block-value-boost + 100) `    
    The default weight is `10`    

Selecting your relays **can be an important decision** for some stakers. You should do your own diligence when selecting which relay you want to use.

| Operator/Relay Name | Filtering/Censorship/Compliance | MEV Strategies/Ethical considerations | Relay software | Profit sharing model | Builders and searchers | Status | Payload validated on the relay | Notes | Support | Relay URL |
|-|-|-|-|-|-|-|-|-|-|-|
| [Aestus](https://aestus.live) | No filtering and no censorship | Maximize validator payout by including all available transactions and MEV bundles | [Aestus' fork of mev-boost-relay](https://github.com/aestus-relay/mev-boost-relay) | 100% to validator | Public and permissionless. | [Dashboard](https://mainnet.aestus.live) | Yes | [Blog post](https://medium.com/@aestus_relay/introducing-the-aestus-relay-4a36f03acc31) | [Twitter](https://twitter.com/AestusRelay) [Email](mailto:contact@aestus.live) | `https://0xa15b52576bcbf1072f4a011c0f99f9fb6c66f3e1ff321f11f461d15e31b1cb359caa092c71bbded0bae5b5ea401aab7e@aestus.live` |
| [Agnostic Gnosis](https://twitter.com/GnosisDAO) | No filtering and no censorship | Maximize validator payout by including all available transactions and MEV bundles | [Gnosis's fork of mev-boost-relay](https://github.com/gnosis/mev-boost-relay) | 100% to validator | Public and permissionless. | [Dashboard](https://agnostic-relay.net/) | Unknown | [Blog post](https://www.gnosis.io/blog/agnostic-relay-a-credibly-neutral-tool) | [Discord](http://discord.gg/gnosischain) | `https://0xa7ab7a996c8584251c8f925da3170bdfd6ebc75d50f5ddc4050a6fdc77f2a3b5fce2cc750d0865e05d7228af97d69561@agnostic-relay.net` |
| [bloXroute Regulated](https://bloxroute.com/) | Filters out OFAC sanctioned addresses (Called *Regulated* in the [documentation][3]) | Maximize validator payout without including transactions and bundles sent from/to wallet addresses that are sanctioned by OFAC | [bloXroute's fork of mev-boost-relay](https://github.com/bloXroute-Labs/mev-relay) | Unknown | Internal and external builders. External searchers. | [Dashboard](https://bloxroute.regulated.blxrbdn.com/) | Yes | [Documentation for bloXroute relays offering](https://docs.bloxroute.com/the-merge-eth2.0/mev-relay-instructions-for-validators#relay-types) | [Discord](https://discordapp.com/invite/mB95H7s) [Email](mailto:support@bloxroute.com) | `https://0xb0b07cd0abef743db4260b0ed50619cf6ad4d82064cb4fbec9d3ec530f7c5e6793d9f286c4e082c0244ffb9f2658fe88@bloxroute.regulated.blxrbdn.com` |
| [Titan Relay](https://docs.titanrelay.xyz/) | No filtering and no censorship | Maximize validator payout by including all available transactions and MEV bundles | [Helix](https://github.com/gattaca-com/helix) | 100% to validator | Internal and external builders. Permissionless | [Dashboard](https://titanrelay.xyz/) | Yes | [Titan Relay documentation](https://docs.titanrelay.xyz/) | [Discord](https://x.com/titanbuilderxyz) | `https://0x8c4ed5e24fe5c6ae21018437bde147693f68cda427cd1122cf20819c30eda7ed74f72dece09bb313f2a1855595ab677d@global.titanrelay.xyz` |
| [Titan Relay Regional](https://docs.titanrelay.xyz/) | Filters out OFAC sanctioned addresses | Maximize validator payout without including transactions and bundles sent from/to wallet addresses that are sanctioned by OFAC | [Helix](https://github.com/gattaca-com/helix) | 100% to validator | Internal and external builders. Permissionless | [Dashboard](https://regional.titanrelay.xyz/) | Yes | [Titan Relay documentation](https://docs.titanrelay.xyz/) | [Discord](https://x.com/titanbuilderxyz) | `https://0x8c4ed5e24fe5c6ae21018437bde147693f68cda427cd1122cf20819c30eda7ed74f72dece09bb313f2a1855595ab677d@regional.titanrelay.xyz` |
| [Flashbots](https://boost.flashbots.net/) | Filters out OFAC sanctioned addresses ([Twitter Screenshot][2]) | Maximize validator payout without including transactions and bundles sent from/to wallet addresses that are sanctioned by OFAC | [mev-boost-relay](https://github.com/flashbots/mev-boost-relay) | Specific to builder of bid with highest validator value. 100% to validator from Flashbots builders. | Internal and external builders. Permissionless. | [Dashboard](https://boost-relay.flashbots.net/) | Yes | [Flashbots documentation](https://docs.flashbots.net/flashbots-mev-boost/introduction) | [Discord](https://discord.com/invite/3TjWjBerRb) | `https://0xac6e77dfe25ecd6110b8e780608cce0dab71fdd5ebea22a16c0205200f2f8e2e3ad3b71d3499c54ad14d6c21b41a37ae@boost-relay.flashbots.net` |
| [Ultra Sound](https://relay.ultrasound.money/) | Optimistic Priority Relay No filtering and no censorship | Maximize validator payout by including all available transactions and MEV bundles | private implementation | 100% to validator | Public and permissionless. | [Dashboard](https://relay.ultrasound.money/) | Yes |  | [Twitter](https://twitter.com/ultrasoundrelay) [Email](mailto:contact@ultrasound.money) | `https://0xa1559ace749633b997cb3fdacffb890aeebdb0f5a3b6aaa7eeeaf1a38af0a8fe88b9e4b1f61f236d2e64d95733327a62@relay.ultrasound.money` |
| [Ultra Sound Filtered](https://relay-filtered.ultrasound.money/) | Optimistic Priority Relay OFAC filtering and no censorship | Maximize validator payout by including all available transactions and MEV bundles | private implementation | 100% to validator | Public and permissionless. | [Dashboard](https://relay-filtered.ultrasound.money/) | Yes |  | [Twitter](https://twitter.com/ultrasoundrelay) [Email](mailto:contact@ultrasound.money) | `https://0xa1559ace749633b997cb3fdacffb890aeebdb0f5a3b6aaa7eeeaf1a38af0a8fe88b9e4b1f61f236d2e64d95733327a62@relay-filtered.ultrasound.money` |
| [Zeus](https://zeusrelay.xyz/) | No filtering and no censorship | Maximize validator payout by including all available transactions and MEV bundles | [Helix](https://github.com/zeusrelay/helix) | 100% to validator | Internal and external builders. Permissionless. | [Dashboard](https://zeusrelay.xyz/) | Yes | [Zeus Relay documentation](https://docs.zeusrelay.xyz/) | [Twitter](https://x.com/zeusrelayxyz) [Email](mailto:contact@zeusrelay.xyz) | `https://0xa7e593c8bcd1bbda7c45b7c88c7ee0c9c90529d3816b40407046a5ed8a11b252e30a907077e9bc4d3023c4ecacf2ec03@zeusrelay.xyz` |

[1]: https://discord.com/channels/761540124940697600/1019624727234490378/1024710921706295388
[2]: https://twitter.com/bantg/status/1559948198508118016
[3]: https://docs.bloxroute.com/the-merge-eth2.0/mev-relay-instructions-for-validators
[4]: https://research.lido.fi/t/lido-on-ethereum-relay-voting-proposal/3135/11
[5]: https://hackmd.io/@manifoldx/2022-10-15


## External relay monitoring

* [mevboost.pics](https://www.mevboost.pics/) by Toni Wahrstätter
* [Relays](https://beaconcha.in/relays) from beaconcha.in
* [Relay Scan](https://www.relayscan.io) from Chris Hager

# ePBS relay list for Hoodi testnet

Here is a list of ePBS relays for the Ethereum Hoodi test network. These are in use since the Glamsterdam hardfork. To add one to your validator client configuration, simply copy and paste the desired relays to your validator client's builder URL parameter.

Trustless bids are paid by the protocol from the builder's staked balance. Trusted bids are paid by the builder in the execution payload, so you have to trust the builder to pay. Trusted bids require an additional setting on your validator client, often `--builder-max-execution-payment` or `max_execution_payment` in its builder configuration, which caps how much it will accept this way. See [ePBS](../validator-clients/epbs.md) for your client's documentation.

| Operator | Trustless bids | Trusted bids | Notes | Relay URL |
|----------|----------------|--------------|-------|-----------|
| [Aestus](https://hoodi.aestus.live/) | ✅ | ✅ | | `https://hoodi.aestus.live` |
| [Bombora](https://hoodi.bombora.network/) | ✅ | ✅ | | `https://hoodi.bombora.network` |
| [Flashbots](https://boost-relay-hoodi.flashbots.net/) | ✅ | ✅ | | `https://boost-relay-hoodi.flashbots.net` |
| [nflaig](https://builder-hoodi.nflaig.dev/) | ✅ | — | | `https://builder-hoodi.nflaig.dev` |
| [Titan](https://hoodi.titanrelay.xyz/) | ✅ | ✅ | | `https://hoodi.titanrelay.xyz` |
| [Ultra Sound](https://relay-hoodi.ultrasound.money/) | ✅ | ✅ | | `https://relay-hoodi.ultrasound.money` |
| [Zeus](https://hoodi.zeusrelay.xyz/) | ✅ | ✅ | | `https://hoodi.zeusrelay.xyz` |
| [pk910](https://builder-hoodi.pk910.de/) | ✅ | — | | `https://builder-hoodi.pk910.de` |

# ePBS relay list for Sepolia testnet

Here is a list of ePBS relays for the Ethereum Sepolia test network. These are in use since the Glamsterdam hardfork. To add one to your validator client configuration, simply copy and paste the desired relays to your validator client's builder URL parameter.

Trustless bids are paid by the protocol from the builder's staked balance. Trusted bids are paid by the builder in the execution payload, so you have to trust the builder to pay. Trusted bids require an additional setting on your validator client, often `--builder-max-execution-payment` or `max_execution_payment` in its builder configuration, which caps how much it will accept this way. See [ePBS](../validator-clients/epbs.md) for your client's documentation.

| Operator | Trustless bids | Trusted bids | Notes | Relay URL |
|----------|----------------|--------------|-------|-----------|
| [Bombora](https://sepolia.bombora.workers.dev/) | ✅ | ✅ | | `https://sepolia.bombora.workers.dev` |
| [nflaig](https://builder-sepolia.nflaig.dev/) | ✅ | — | | `https://builder-sepolia.nflaig.dev` |
| [Titan](https://sepolia.titanrelay.xyz/) | ✅ | ✅ | | `https://sepolia.titanrelay.xyz` |


# ePBS relay list for Platåberget testnet

Here is a list of ePBS relays for the Ethereum Platåberget test network. These are in use since the Glamsterdam hardfork. To add one to your validator client configuration, simply copy and paste the desired relays to your validator client's builder URL parameter.

Trustless bids are paid by the protocol from the builder's staked balance. Trusted bids are paid by the builder in the execution payload, so you have to trust the builder to pay. Trusted bids require an additional setting on your validator client, often `--builder-max-execution-payment` or `max_execution_payment` in its builder configuration, which caps how much it will accept this way. See [ePBS](../validator-clients/epbs.md) for your client's documentation.

| Operator | Trustless bids | Trusted bids | Notes | Relay URL |
|----------|----------------|--------------|-------|-----------|
| [Titan](https://plataberget.titanrelay.xyz/) | ✅ | ✅ | | `https://plataberget.titanrelay.xyz` |
| [Ultra Sound](https://relay-plataberget.ultrasound.money) | ✅ | ✅ | | `https://relay-plataberget.ultrasound.money` |

# Configuring your validator client

For ePBS builder configuration per validator client, and for mev-boost and Commit-Boost, see [ePBS](../validator-clients/epbs.md).
