# ODSP v0.1 — Development Roadmap

**Open Distributed Streaming Protocol**  
Status: Proposed / Research & Development  
Target: Experimental reference implementation  
Estimated duration: 8 weeks

## 1. Objective

Demonstrate interoperable audiovisual delivery through independent operators using authenticated HLS segments, dynamic provider selection and automatic origin fallback. Establish the foundations for a Bitcoin-native bandwidth marketplace without requiring production payments or a native token.

## 2. Architecture

```mermaid
flowchart TD
    O[Authorized HLS Origin] --> A[ODSP Node A]
    O --> B[ODSP Node B]
    A --> C[ODSP Client]
    B --> C
    O -. Fallback .-> C
    A --> D[Discovery Registry]
    B --> D
    D --> C
    C --> V[VTV / Test Client]
    C --> M[Local Delivery Metrics]
```

Use HTTP(S) for the data plane and signed operator announcements for the control plane. Begin with static discovery, then implement experimental Nostr discovery. No global consensus is required.

## 3. Repositories

| Repository | v0.1 responsibility |
|---|---|
| `odsp/odsp` | Specifications, OIPs, threat model and test vectors |
| `odsp/odsp-core` | Rust protocol types, verification, discovery and routing |
| `odsp/odsp-node` | HTTP segment cache and delivery server |
| `odsp/vtv-android` | Optional reference playback integration |

Keep origin fixtures and the test client within the initial repositories. Split additional services only when justified.

## 4. Weekly milestones

### Week 1 — Protocol foundations
- [x] Define scope, terminology, trust assumptions and protocol versioning in [`specs/foundations.md`](specs/foundations.md).
- [x] Draft OIP-0000 (proposal process) and OIP-0001 (architecture).
- [ ] Specify canonical serialization, signature scheme and test vectors.
- [ ] Initialize Rust workspace, CI, formatting and linting.
- [ ] Document content authorization and threat model.

### Week 2 — Origin and authenticated media
- [ ] Create a reproducible FFmpeg HLS fixture using authorized media.
- [ ] Define stream, rendition, sequence and segment identifiers.
- [ ] Define signed metadata binding segment hashes to the publisher and stream.
- [ ] Implement SHA-256 verification and manifest freshness checks.
- [ ] Test live playlist updates, discontinuities and expired metadata.

### Week 3 — Delivery nodes
- [ ] Implement Rust HTTP server and bounded disk cache.
- [ ] Fetch segments only from configured authorized origins.
- [ ] Coalesce simultaneous cache misses and enforce request limits.
- [ ] Expose health, capacity and cache metrics.
- [ ] Run two nodes with independent keys and caches.

### Week 4 — Discovery
- [ ] Define signed operator announcements: key, endpoint, capabilities, stream availability and expiration.
- [ ] Implement static registry for deterministic tests.
- [ ] Prototype Nostr discovery with explicitly experimental event schema.
- [ ] Reject invalid, stale and replayed announcements.
- [ ] Test relay failure and untrusted endpoint handling.

### Week 5 — Client routing
- [ ] Implement provider selection using availability, latency and throughput.
- [ ] Retrieve successive segments from different operators.
- [ ] Verify segment integrity before forwarding to playback.
- [ ] Implement bounded retries, deadlines and authorized origin fallback.
- [ ] Build a CLI or local HLS gateway compatible with an existing player.

### Week 6 — Delivery accounting
- [ ] Record bytes, latency, cache hits, failures and session identifiers.
- [ ] Prototype signed session receipts and duplicate detection.
- [ ] Simulate operator pricing in sats/GB without real payments.
- [ ] Document receipt trust assumptions and collusion limitations.
- [ ] Export machine-readable benchmark results.

### Week 7 — Integration and adversarial tests
- [ ] Integrate the reference gateway with Media3 or another HLS player.
- [ ] Test node shutdown, corrupted segments, stale manifests and slow providers.
- [ ] Benchmark direct origin delivery against ODSP under identical workloads.
- [ ] Test SSRF defenses, cache limits, timeouts and malformed inputs.
- [ ] Run a remote two-operator pilot where feasible.

### Week 8 — Release
- [ ] Publish versioned draft specifications and test vectors.
- [ ] Publish Docker Compose quickstart and reproducible demo.
- [ ] Publish benchmark results, limitations and known issues.
- [ ] Tag reference implementation v0.1.0.
- [ ] Document integration instructions and v0.2 research priorities.

## 5. Technical stack

| Component | Proposed technology |
|---|---|
| Reference implementation | Rust, Tokio, Axum, reqwest |
| Serialization | JSON with explicitly specified canonical signing format |
| Identities | secp256k1 Schnorr signatures; separate domain-tagged messages |
| Integrity | SHA-256 |
| Media | FFmpeg, HLS |
| Discovery | Static registry, experimental Nostr |
| Cache | Bounded local filesystem |
| Observability | tracing, structured metrics |
| Testing | Cargo test, Docker Compose, GitHub Actions |
| Settlement | Simulated sat-denominated accounting |

## 6. Acceptance criteria

- [ ] A documented clean setup starts an origin, two independently keyed nodes and a test client.
- [ ] One authorized live HLS stream plays for at least 30 minutes in a controlled test.
- [ ] Logs demonstrate successful segment retrieval from both nodes during one session.
- [ ] Invalid segment hashes and invalid signatures are rejected in all defined negative test vectors.
- [ ] Playback resumes automatically after a node failure; target recovery within two segment durations under the documented test conditions.
- [ ] A controlled shared-content workload demonstrates at least 50% reduction in origin bytes versus direct delivery, including cache fills and replication traffic.
- [ ] Startup time, rebuffering ratio, failover latency, origin bytes and operator bytes are published with workload and network conditions.
- [ ] Delivery receipts are explicitly described as experimental accounting, not trustless proof of useful bandwidth.
- [ ] A third party can reproduce the demo using public documentation.

Performance targets are provisional and must be measured rather than claimed in advance. Two local containers demonstrate interoperability of components, not independent real-world ownership; a remote pilot is a separate validation step.

## 7. Security and authorization

- [ ] Restrict origin fetching to authorized sources; block unsafe private-network requests by default.
- [ ] Authenticate manifests and verify segments before playback.
- [ ] Enforce cache quotas, request limits, timeouts and announcement expiry.
- [ ] Minimize viewer metadata and avoid publishing viewing history to relays.
- [ ] Use only content with appropriate distribution permission.
- [ ] Document Sybil attacks, collusion, discovery manipulation and denial-of-service risks.

## 8. Out of scope

Production Lightning settlement, trustless delivery verification, public reward pools, native tokens, P2P viewer uploads, DRM, transcoding marketplaces, VPNs, drone missions and production-scale deployments.

## 9. Next releases

- **v0.2:** Remote operator pilot, discovery interoperability, session budgets and experimental Lightning settlement.
- **v0.3:** Adversarial accounting research, pricing competition, reputation and economic benchmarks.
- **v0.4+:** Third-party SDKs, broader streaming formats and marketplace extensions such as ODSP Drone.

## 10. Definition of done

ODSP v0.1 is complete when a third party can reproduce authenticated multi-provider streaming, observe automatic failover and inspect published performance and accounting results. It is an experimental protocol milestone, not a production decentralized CDN.

---

**ODSP — Open streaming. Independent operators. Bitcoin-native infrastructure.**
