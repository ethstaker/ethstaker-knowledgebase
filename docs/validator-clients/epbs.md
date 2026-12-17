# ePBS

ePBS, "Enshrined Proposer Builder Separation", arrives with the Glamsterdam hard fork. It replaces mev-boost as the way validators get blocks from external builders: the validator client connects to builders and relays directly, and builder bids are also gossiped via P2P. See [Glamsterdam Features](../upgrades/glamsterdam-features.md#epbs-configuration-changes) for how ePBS works and how slot timing changes.

If you do not use mev-boost or commit-boost-pbs now, no configuration changes are needed.

High-level, the relay parameters move from your sidecar to your validator client:

- Pre-Glamsterdam, configure relays on the validator client, as well as parameters such as min-bid, builder boost factor and max execution payment
- Wait for the Glamsterdam hard fork
- Post-Glamsterdam, remove your mev-boost or commit-boost-pbs sidecar, and remove the consensus layer client parameter that connected the CL to the sidecar

Relays for each network are in the [ePBS relay list](../guides/epbs-relay-list.md).

## Validator client guides

Builder configuration is client-specific. Follow your client's documentation, and check your validator client's `--help` as well as any staking guide or staking tooling you use.

| Client | ePBS builder configuration |
|-|-|
| Grandine | [Builder API and MEV ↗](https://docs.grandine.io/builder_api_and_mev.html) |
| Lighthouse | [Gloas builder configuration ↗](https://lighthouse-book.sigmaprime.io/gloas_builder_config.html), [Getting ready for Glamsterdam with Lighthouse ↗](https://sigmaprime.io/blog/glamsterdam-hoodi/) |
| Lodestar | [Validator client configuration ↗](https://chainsafe.github.io/lodestar/run/validator-management/vc-configuration/) |
| Nimbus | Not yet documented. Pre-Glamsterdam: [External block builder ↗](https://nimbus.guide/external-block-builder.html) |
| Prysm | [Builder configuration ↗](https://prysm.offchainlabs.com/docs/advanced/builder) |
| Teku | [Builder network for Glamsterdam ↗](https://docs.teku.consensys.com/development/how-to/configure/builder-network-glamsterdam) |
| Vero | [MEV ↗](https://vero.docs.serenita.io/usage/mev/) |
| Vouch | [Execution configuration ↗](https://github.com/attestantio/vouch/blob/master/docs/executionconfig.md#from-gloas-the-builderconfig-key) |

The community [Hoodi validator setup guide for ePBS ↗](https://hackmd.io/@thUuBZa2ScW2i3kFbsrOFA/r1nXO072Me) shows example configurations side by side for several clients. It was written for older client releases; where it disagrees with your client's documentation, follow the client documentation.

## Sidecars

A sidecar is no longer required with ePBS, but can still be used, for example to stream bids or to keep relay configuration in one place for several validator clients. Both need a Glamsterdam-ready release.

* [MEV-Boost ↗](https://github.com/PBS-Foundation/mev-boost#gloas-epbs-builder-api) - now maintained by the PBS Foundation. ePBS support starts with [v1.13-alpha1 ↗](https://github.com/PBS-Foundation/mev-boost/releases/tag/v1.13-alpha1), for testnets only. New Docker images are `pbsfndn/mev-boost`.
* [Commit-Boost ePBS ↗](https://commit-boost.github.io/commit-boost-client/get_started/epbs/)

## MEV information and monitoring

For relay monitoring, see [External relay monitoring](../guides/epbs-relay-list.md#external-relay-monitoring) on the relay list.

* [Flashbots docs ↗](https://docs.flashbots.net)
* [Inclusion Watch ↗](https://www.inclusion.watch)
* [mevboost.org ↗](https://www.mevboost.org) - Tracker with real-time stats for MEV-Boost relays and block builders.
