# ODSP

**Open Distributed Streaming Protocol**

Open infrastructure for distributed audiovisual delivery and Bitcoin-native bandwidth markets.

> Status: Research & Development — draft protocol, under active design.

## Overview

ODSP is an open application-layer protocol designed to enable distributed audiovisual streaming through a network of independent delivery operators.

The protocol aims to reduce dependence on centralized content delivery networks (CDNs) by allowing independent nodes to contribute bandwidth, storage and network availability in exchange for economic compensation through Bitcoin and the Lightning Network.

ODSP combines existing streaming standards, cryptographic identities, decentralized service discovery, multi-provider segment retrieval and verifiable delivery accounting into an interoperable infrastructure layer for audiovisual applications.

No native token, dedicated blockchain or mandatory central authority is required by the proposed architecture.

## Motivation

Modern streaming platforms depend heavily on centralized infrastructure, proprietary distribution networks and vertically integrated service providers.

Although existing decentralized technologies address media publishing, storage, transcoding and peer-to-peer distribution, an open market for interoperable audiovisual delivery remains an area of research.

ODSP aims to establish a common protocol through which:

- Content providers can distribute media across independent operators.
- Operators can monetize bandwidth and storage.
- Clients can dynamically select delivery providers.
- Developers can build interoperable streaming applications.
- Participants can settle infrastructure costs using Bitcoin.

## Design principles

- **Openness:** Public specifications and independent implementations.
- **Interoperability:** Compatibility with existing streaming and networking standards.
- **Permissionless participation:** Operators can announce services without mandatory platform registration, subject to client policies and content authorization.
- **Distributed delivery:** Clients can retrieve media from multiple independent providers.
- **Bitcoin-native economics:** Infrastructure payments denominated in sats.
- **Verifiability:** Authenticated content metadata and auditable delivery accounting.
- **Modularity:** Separation of discovery, transport, playback, accounting and settlement.
- **Progressive decentralization:** Minimize trusted intermediaries as the protocol matures.
- **Application independence:** No mandatory frontend or proprietary client.

## Architecture

```mermaid
flowchart TD
    A[Content Providers] --> B[Ingest and Media Packaging]
    B --> C[Origin Servers]

    C --> D1[ODSP Node A]
    C --> D2[ODSP Node B]
    C --> D3[ODSP Node C]

    D1 <--> D2
    D2 <--> D3
    D1 <--> D3

    D1 --> E[ODSP Client]
    D2 --> E
    D3 --> E
    C -. Origin fallback .-> E

    D1 <--> F[Nostr Discovery]
    D2 <--> F
    D3 <--> F
    E <--> F

    E --> G[Delivery Accounting]
    D1 --> G
    D2 --> G
    D3 --> G

    G --> H[Lightning Settlement]

    E --> I[VTV]
    E --> J[Third-party Applications]
```

ODSP separates the control plane, responsible for discovery and coordination, from the data plane, responsible for audiovisual delivery.

## Protocol layers

| Layer | Responsibility |
|---|---|
| Application | Streaming interfaces and media playback |
| Discovery | Operator announcements and service discovery |
| Coordination | Provider selection and segment routing |
| Delivery | Media retrieval, caching and distribution |
| Verification | Content integrity and delivery accounting |
| Settlement | Payments and operator compensation |
| Transport | HTTP, QUIC and optional P2P transports |

ODSP does not intend to replace existing transport protocols or audiovisual codecs.

## Network participants

### Content providers

Entities responsible for publishing authorized audiovisual content.

Content providers may operate their own infrastructure or contract independent operators to distribute their media.

### Origin servers

Infrastructure responsible for making source media, manifests and encoded segments available to the network.

Origin servers provide fallback delivery when distributed operators cannot satisfy playback requirements.

### Delivery operators

Independent nodes that provide network resources, including:

- Bandwidth.
- Media caching.
- Segment distribution.
- Storage.
- Geographic availability.
- Optional transcoding services.

Operators advertise their capabilities, pricing and availability through the discovery layer.

### Clients

Applications implementing ODSP for audiovisual playback.

Clients discover available operators, evaluate delivery conditions, retrieve media segments and participate in delivery accounting.

### Payment sponsors

Entities that fund delivery on behalf of viewers.

Sponsors may include content providers, streaming platforms, advertisers or subscription services. Viewers are not necessarily required to make individual payments for every stream.

## Distributed media delivery

ODSP initially targets segmented audiovisual delivery using HTTP Live Streaming (HLS).

A proposed delivery session consists of:

1. Discovering a content manifest.
2. Retrieving authenticated media metadata.
3. Discovering eligible delivery operators.
4. Evaluating pricing, latency and availability.
5. Selecting one or more operators.
6. Requesting audiovisual segments.
7. Verifying segment integrity.
8. Recording delivery metrics.
9. Settling eligible operator balances.

Clients may switch between operators during playback without interrupting the audiovisual session.

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Discovery Relays
    participant A as Operator A
    participant B as Operator B
    participant O as Origin

    C->>R: Discover eligible operators
    R-->>C: Signed operator announcements

    C->>O: Retrieve authenticated manifest
    O-->>C: Manifest and segment metadata

    C->>A: Request segment 001
    A-->>C: Segment 001

    C->>B: Request segment 002
    B-->>C: Segment 002

    C->>A: Request segment 003
    A-->>C: Segment 003

    Note over C: Verify integrity and record delivery

    C->>O: Request unavailable segment
    O-->>C: Fallback segment
```

Adaptive bitrate selection remains a client responsibility, coordinated with segment availability and network performance.

## Operator discovery

ODSP proposes using Nostr as an interoperable discovery and announcement layer.

Operators may publish signed service announcements containing:

- Public key.
- Network endpoints.
- Supported protocol versions.
- Available content or namespaces.
- Supported delivery transports.
- Bandwidth capacity.
- Geographic region.
- Pricing.
- Payment endpoints.
- Announcement expiration.

Nostr relays distribute discovery metadata rather than carrying audiovisual traffic.

ODSP-specific event formats and event kinds remain to be defined through the specification process.

Compatibility with NIP-53 live-stream announcements and existing Nostr media standards will be evaluated.

## Content addressing and integrity

Media segments may be identified using cryptographic hashes.

Authenticated manifests or associated metadata bind segment identifiers to a content provider, stream, rendition and playback sequence.

This allows clients to verify that segments retrieved from independent operators match the intended content.

Potential integration with Blossom-compatible media infrastructure will be evaluated.

Content integrity verification does not, by itself, establish that useful bandwidth was delivered or that redistribution is authorized.

## Operator selection

Clients may select operators according to configurable policies involving:

- Latency.
- Available bandwidth.
- Segment availability.
- Price per GB.
- Historical reliability.
- Geographic proximity.
- Operator reputation.
- Content authorization.

Operator selection algorithms should prioritize playback continuity while maintaining competitive delivery costs.

No single routing algorithm is mandated at this stage.

## Delivery verification

Delivery verification is a primary research objective of ODSP.

The protocol aims to establish an accounting mechanism that allows independent operators to receive compensation for useful network resources without relying entirely on self-reported metrics.

Potential mechanisms include:

- Signed delivery receipts.
- Session-bound challenges.
- Authenticated segment identifiers.
- Independent delivery sampling.
- Replay protection.
- Payment budgets and rate limits.
- Reputation mechanisms.
- Duplicate-delivery detection.
- Adversarial traffic analysis.

Signed receipts alone cannot establish useful delivery when clients and operators collude.

Fraud-resistant accounting, Sybil resistance and economic security remain unresolved research problems.

## Economic model

ODSP proposes a competitive bandwidth marketplace where independent operators advertise prices for audiovisual delivery.

Pricing may be expressed in satoshis per gigabyte:

```text
delivery_cost_sats =
    verified_bytes / 1,000,000,000
    * price_sats_per_gb
```

For example:

```text
Verified delivery:  500 GB
Operator price:     100 sats/GB
Settlement:         50,000 sats
```

The example represents a hypothetical pricing model, not an established market rate.

Alternative pricing mechanisms may include:

- Fixed session pricing.
- Subscription-based infrastructure.
- Reserved bandwidth capacity.
- Sponsor-funded delivery.
- Performance-based reward pools.
- Storage and transcoding fees.

ODSP does not require a native token, inflation schedule or protocol-level staking mechanism.

## Bitcoin and Lightning

Bitcoin is the proposed primary monetary settlement layer of ODSP.

The Lightning Network enables low-value payments and aggregated operator settlements without requiring an on-chain transaction for every media segment.

Potential payment flows include:

```mermaid
flowchart LR
    A[Viewer] --> B[Content Provider]
    A --> C[Delivery Operator]
    D[Payment Sponsor] --> C
    B --> C
    C --> E[Other Operators]
```

The settlement layer should address:

- Invoice generation and expiration.
- Payment confirmation.
- Idempotent settlement.
- Configurable payout thresholds.
- Spending limits.
- Payment failures.
- Dispute handling.
- Key management.

Delivery accounting occurs off-chain.

## Interoperability

ODSP aims to build upon existing open technologies rather than introduce replacements for established standards.

| Technology | Proposed role |
|---|---|
| HLS | Segmented audiovisual delivery |
| MPEG-DASH | Alternative adaptive streaming |
| HTTP / HTTPS | Media retrieval |
| QUIC / HTTP/3 | Efficient network transport |
| Nostr | Discovery and signed announcements |
| NIP-53 | Live-stream discovery compatibility |
| Blossom | Content-addressed media infrastructure |
| libp2p | Optional peer networking |
| WebRTC | Optional peer-assisted delivery |
| Bitcoin | Monetary settlement |
| Lightning Network | Operator payments |
| FFmpeg | Media processing and packaging |

## Ecosystem

The ODSP ecosystem separates protocol specifications, reference implementations, infrastructure services and consumer applications.

| Repository | Purpose |
|---|---|
| `odsp` | Protocol specifications and research |
| `odsp-core` | Rust reference implementation |
| `odsp-node` | Independent delivery operator |
| `odsp-sdk` | Developer integration libraries |
| `odsp-relay` | Discovery and coordination services |
| `odsp-origin` | Media ingestion and origin infrastructure |
| `odsp-payments` | Payment and settlement modules |
| `odsp-explorer` | Network monitoring and statistics |
| `vtv-android` | Android and Android TV reference client |
| `vtv-web` | Web streaming client |
| `vtv-studio` | Content publishing interface |

Repository names represent the proposed ecosystem structure.

## VTV

VTV is the proposed open-source reference application implementing ODSP.

Its intended features include:

- Native Android and Android TV support.
- Live television and IPTV.
- Video on demand.
- Electronic program guides.
- M3U playlist support.
- Adaptive bitrate playback.
- Distributed operator selection.
- Lightning payments.
- Optional WireGuard connectivity.

VTV is independent of the protocol specification. Third-party developers may build alternative ODSP-compatible applications.

VPN functionality belongs to the application and infrastructure ecosystem rather than the core protocol.

## Related projects

ODSP shares technical objectives with several existing projects.

| Project | Primary focus |
|---|---|
| [Zap.stream](https://zap.stream/) | Nostr-native live streaming |
| [Livepeer](https://livepeer.org/) | Distributed video processing |
| [Theta Network](https://www.thetatoken.org/) | Distributed video and edge infrastructure |
| [PeerTube](https://joinpeertube.org/) | Federated video hosting |
| [BitTorrent](https://www.bittorrent.com/) | Peer-to-peer content distribution |
| [Blossom](https://github.com/hzrd149/blossom) | Content-addressed media storage |

ODSP's intended research focus is the combination of multi-provider audiovisual segment delivery, interoperable bandwidth markets and Bitcoin-native operator settlement.

Existing projects may become complementary infrastructure providers rather than competing implementations.

Technical novelty and interoperability require further investigation.

## ODSP Improvement Proposals

Protocol development is intended to follow an open proposal process through **OIPs — ODSP Improvement Proposals**.

| Proposal | Proposed subject |
|---|---|
| OIP-0000 | Proposal process |
| OIP-0001 | Protocol fundamentals |
| OIP-0002 | Operator identities |
| OIP-0003 | Service discovery |
| OIP-0004 | Content manifests and addressing |
| OIP-0005 | Distributed segment delivery |
| OIP-0006 | Delivery accounting and verification |
| OIP-0007 | Lightning settlement |
| OIP-0008 | Operator reputation |
| OIP-0009 | Content authorization |
| OIP-0010 | Client routing policies |

These identifiers are preliminary and do not represent accepted specifications.

## Repository structure

```text
odsp/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
├── specs/
│   ├── architecture.md
│   ├── discovery.md
│   ├── delivery.md
│   ├── verification.md
│   └── settlement.md
├── oips/
│   ├── OIP-0000.md
│   ├── OIP-0001.md
│   └── ...
├── research/
│   ├── bandwidth-markets.md
│   ├── delivery-verification.md
│   ├── related-work.md
│   └── threat-model.md
├── diagrams/
├── test-vectors/
└── simulations/
```

## Development roadmap

### v0.1 — Protocol foundations

- [ ] Publish initial protocol specifications.
- [ ] Establish the OIP proposal process.
- [ ] Define operator identities and service announcements.
- [ ] Define authenticated media metadata.
- [ ] Implement an origin-based streaming test environment.

### v0.2 — Distributed delivery

- [ ] Develop the Rust reference implementation.
- [ ] Implement independent delivery nodes.
- [ ] Implement segment caching.
- [ ] Implement Nostr-based operator discovery.
- [ ] Demonstrate multi-provider segment retrieval.
- [ ] Implement origin fallback.

### v0.3 — Delivery accounting

- [ ] Define signed delivery receipts.
- [ ] Implement session-level accounting.
- [ ] Evaluate duplicate-delivery detection.
- [ ] Simulate adversarial operators and clients.
- [ ] Benchmark bandwidth savings and playback performance.

### v0.4 — Bitcoin settlement

- [ ] Implement Lightning test payments.
- [ ] Introduce operator pricing announcements.
- [ ] Implement aggregated settlement.
- [ ] Evaluate payment sponsorship.
- [ ] Demonstrate an experimental bandwidth marketplace.

### v0.5 — Ecosystem integration

- [ ] Integrate ODSP into VTV.
- [ ] Publish client SDKs.
- [ ] Evaluate interoperability with existing streaming platforms.
- [ ] Introduce network monitoring tools.
- [ ] Conduct multi-operator pilot deployments.

### v1.0 — Protocol stabilization

- [ ] Complete interoperability testing.
- [ ] Publish security and economic analyses.
- [ ] Conduct independent security reviews.
- [ ] Stabilize core specifications.
- [ ] Publish production deployment guidelines.

## Research objectives

ODSP development will investigate:

- Multi-provider segment routing.
- Fraud-resistant bandwidth accounting.
- Economic incentives for independent operators.
- Lightning settlement efficiency.
- Decentralized service discovery.
- Adaptive bitrate performance across heterogeneous nodes.
- Origin bandwidth reduction.
- Network resilience under operator failures.
- Client privacy and metadata exposure.
- Low-resource device compatibility.

Research outcomes should be reproducible through publicly documented simulations, benchmarks and test vectors.

## Security considerations

The ODSP threat model must account for:

- Malicious delivery operators.
- Fabricated delivery receipts.
- Operator-client collusion.
- Sybil attacks.
- Content poisoning.
- Replay attacks.
- Discovery manipulation.
- Denial-of-service attacks.
- Payment fraud.
- Unauthorized content redistribution.
- Privacy leakage.

ODSP does not currently provide trustless delivery verification or guaranteed censorship resistance.

Production deployment requires independent security reviews and validation of the proposed economic mechanisms.

## Content authorization

ODSP is intended for independently produced, authorized, openly licensed and public-domain audiovisual content.

The protocol does not grant redistribution rights or replace content licensing, access controls or DRM requirements.

Content providers and delivery operators are responsible for respecting applicable distribution rights.

## Contributing

Contributions are welcome in the following areas:

- Protocol specification.
- Rust development.
- Distributed systems.
- Bitcoin and Lightning integration.
- Nostr interoperability.
- Audiovisual streaming.
- Cryptographic verification.
- Network economics.
- Security research.
- Documentation.

Proposed protocol changes should be discussed publicly and documented through the OIP process.

## References

- [Bitcoin](https://bitcoin.org/bitcoin.pdf)
- [Lightning Network specifications](https://github.com/lightning/bolts)
- [Nostr specifications](https://github.com/nostr-protocol/nips)
- [NIP-53 — Live Streaming](https://nips.nostr.com/53)
- [Blossom](https://github.com/hzrd149/blossom)
- [RFC 8216 — HTTP Live Streaming](https://www.rfc-editor.org/rfc/rfc8216)
- [libp2p](https://libp2p.io/)
- [QUIC — RFC 9000](https://www.rfc-editor.org/rfc/rfc9000)

## License

The protocol specifications are intended to be published under an open documentation license.

A formal license will be selected before the initial specification release.

---

**ODSP — Open streaming. Independent operators. Bitcoin-native infrastructure.**
