# ePBS at scale

With the Glamsterdam hard fork, ePBS, "Enshrined Proposer Builder Separation", replaces mev-boost and commit-boost-pbs. For large-scale node operators this greatly simplifies MEV: the builder and relay settings now live on the validator client (VC), not on the beacon node or a sidecar. See [ePBS](../validator-clients/epbs.md) for how to configure each client, and the [ePBS relay list](../guides/epbs-relay-list.md) for relays per network.

### **🏗️ Beacon nodes are shared freely**

Pre-Glamsterdam, each beacon node was tied to the relays configured in its mev-boost sidecar. Sharing beacon nodes between validator clients that needed different relays required separate beacon node and sidecar stacks, or a builder API proxy.

With ePBS, the beacon node needs no builder or relay configuration. The validator client brings its builder configuration with it, so:

- A validator client connecting to multiple beacon nodes, for failover or load balancing, works without any special configuration.
- Multiple validator clients with different builder URL requirements can share the same beacon nodes. One VC can use only filtered relays while another uses a different set, against the same beacon nodes.
- Builder settings can be configured per validator key, so customers or key sets with different requirements can share a validator client as well.

Per-key configuration can be managed with client-neutral tooling that uses the [keymanager API ↗](https://github.com/ethereum/keymanager-APIs) `builder_config` endpoint, `/eth/v1/validator/{pubkey}/builder_config`, or with client-specific tooling that writes the validator client's own config file. Check your client's documentation for its config file format.

The same tooling can set custom `auth_data` per builder URL. This may be required when using mev-boost or Commit-Boost with ePBS: the validator client's builder entries point at the sidecar, and the sidecar relies on `auth_data` to handle each request. For mev-boost it names the relay the request is meant for; for Commit-Boost it is the sidecar's delegate public key. See [ePBS](../validator-clients/epbs.md#sidecars) for the sidecars' documentation.

There is no sidecar to deploy, monitor, update and keep in sync with the beacon nodes. Removing mev-boost or commit-boost-pbs after the fork removes a component from every node.

### **🎛️ Dedicated beacon nodes for proposals**

Some validator clients allow the configuration of different beacon nodes for distinct operations. Operators can designate dedicated, well-connected beacon nodes for block proposing. Because builder settings live on the validator client, those beacon nodes need no extra configuration either.

### **💸 Untrusted P2P bids and trusted bids**

A proposing beacon node collects bids from three sources: its own locally built payload, bids that builders gossip over P2P, and bids from the builders and relays in the validator client's configuration. The client always chooses the highest-paying bid, after applying any builder boost factor.

- **P2P bids are trustless.** Any staked builder can gossip them, and the protocol pays them from the builder's staked balance. You do not need to trust or even know the builder.
- **Trusted bids** are paid by the builder in the execution payload, so the proposer has to trust the builder to pay. Validator clients only count a trusted payment up to the configured maximum execution payment, often `--builder-max-execution-payment` or `max_execution_payment` in the builder configuration. Some clients default this to 0, which ignores trusted payments altogether.

Trusted bids can pay more than trustless ones, because the builder does not have to lock up that value in its staked balance. With a low maximum execution payment, those bids are capped, and a P2P or local payload often wins instead.

It can therefore be rational to set a high maximum execution payment, and make sure only vetted builders and relays are in the configuration. The trust you extend is then limited to builders you chose, while P2P bids from everyone else remain trustless. Whichever maximum you choose, it is the amount per proposal you could lose if a configured builder does not pay.

Some builders offer only trusted or only trustless bids; the [ePBS relay list](../guides/epbs-relay-list.md) shows which.

### **⚖️ Compliance**

Operators serving clients with specific requirements, such as producing only OFAC-compliant blocks, configure only the builders and relays that meet those requirements, per validator client or per key.

P2P bids can come from any builder. If your requirements limit which builders you may use, check how your client lets you limit or disable P2P bids.

As before, a locally built block is only compliant if your execution client's transaction pool is, so falling back to a local block may not be an option. In that case prioritize availability and response time of your chosen builders and relays over profitability.
