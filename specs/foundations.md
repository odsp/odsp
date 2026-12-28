# ODSP Protocol Foundations

**Status:** Draft for v0.1  
**Scope:** Protocol scope, terminology, trust assumptions and versioning

This document establishes the baseline vocabulary and compatibility rules for the Open Distributed Streaming Protocol (ODSP). Concrete wire formats and cryptographic encodings are specified by the relevant OIPs and specifications.

## 1. Scope

### 1.1 v0.1 protocol scope

ODSP v0.1 specifies an application-layer protocol for delivering authorized, segmented audiovisual media through independently operated delivery nodes. It covers:

- Signed operator announcements and their expiration.
- Discovery of delivery endpoints and supported capabilities.
- Retrieval and integrity verification of media segments identified by authenticated metadata.
- Client-side selection among discovered providers and fallback to an authorized origin.
- Local delivery measurements and experimental accounting receipts.
- Interoperation over HTTP(S), with HLS as the initial media format.

The v0.1 reference implementation is experimental. Its purpose is to demonstrate that separately operated nodes and a client can interoperate while preserving segment integrity and playback fallback.

### 1.2 Out of scope for v0.1

The following are not protocol guarantees or requirements in v0.1:

- Trustless proof that a provider delivered useful bandwidth or that a client consumed it.
- Production payment or settlement, including Lightning payments; sat-denominated values may be simulated for testing.
- A globally consistent registry, consensus mechanism, mandatory relay, or mandated routing algorithm.
- DRM, content licensing decisions, transcoding, or determining whether an operator is legally permitted to redistribute content.
- A guarantee of availability, playback quality, privacy, anonymity, or resistance to Sybil attacks.
- Support for media formats or transports beyond those explicitly declared by an implementation.

ODSP authenticates protocol statements and media bytes where specified. It does not grant distribution rights. Publishers and operators remain responsible for authorization, and clients should apply an explicit trust policy before using a content source or operator.

## 2. Normative language

The words **MUST**, **MUST NOT**, **REQUIRED**, **SHOULD**, **SHOULD NOT**, and **MAY** express requirements only when written in uppercase. They are to be interpreted as normative terms in the sense of RFC 2119 and RFC 8174. Lowercase uses are ordinary English.

## 3. Terminology

| Term | Definition |
|---|---|
| **Protocol** | The interoperable rules, message formats and behaviors defined by ODSP specifications and OIPs. |
| **Publisher** | An entity that controls a publishing identity and authorizes a stream and its metadata. |
| **Origin** | An endpoint authorized by the publisher to provide source manifests, metadata or segments. |
| **Delivery operator** | An entity operating one or more nodes that serve or cache media. |
| **Node** | A software instance operated by a delivery operator and reachable at one or more endpoints. A node identity identifies a signing key, not a person or legal entity. |
| **Client** | Software that discovers providers, requests media, verifies it, and makes playback or routing decisions. |
| **Announcement** | A signed, time-bounded statement of a node's endpoint, capabilities and claimed availability. It is a claim, not proof of performance. |
| **Stream** | A publisher-defined audiovisual program or live channel represented by one or more playlists or manifests. |
| **Rendition** | An encoded variant of a stream, such as a particular bitrate, resolution or codec profile. |
| **Segment** | A bounded media object referenced by a playlist or manifest and identified by its authenticated metadata and content hash. |
| **Control plane** | Discovery, announcements, metadata and coordination messages. |
| **Data plane** | Requests and responses that carry manifests, metadata and media bytes. |
| **Authorized origin** | An origin that the publisher or the client's configured policy permits for a particular stream. |
| **Fallback** | A client's attempt to retrieve an unavailable object from another eligible provider, including an authorized origin. |
| **Protocol version** | A version label identifying a defined set of wire and behavioral rules. It is distinct from an implementation's software release version. |
| **Major version** | The compatibility generation of the protocol. A change that can make an existing conforming implementation misinterpret messages or violate required behavior needs a new major version. |
| **Minor version** | An additive, backward-compatible capability level within a major version, when the relevant specification defines negotiation or feature signaling. |

Use **node** for a running service and **operator** for the entity running it. Use **publisher** for the authority over content metadata; do not use “origin” to imply ownership or authorization.

## 4. Trust assumptions and limits

ODSP v0.1 assumes:

1. **Key possession:** A valid signature shows that the corresponding private key signed the message. It does not prove the key's real-world identity, honesty, legal authority, or exclusive control.
2. **Publisher authorization:** The client has a trusted basis for deciding which publisher keys and stream metadata to accept. ODSP does not define a universal publisher identity authority.
3. **Endpoint risk:** An announcement can be correctly signed and still name a malicious, compromised, unavailable or misconfigured endpoint. Clients apply network and endpoint safety policy independently.
4. **Relays and registries are untrusted for truth:** Discovery infrastructure may omit, delay, reorder, replay or fabricate unsigned data. Clients verify signatures, expiry and protocol rules locally. A relay cannot make a signed announcement truthful.
5. **Transport is not content authentication:** HTTPS can protect a connection to an endpoint, but segment authenticity is determined by the specified publisher-authenticated metadata and hash verification, not by transport encryption alone.
6. **Availability is not guaranteed:** Operators, origins and relays can fail or refuse service. A valid announcement does not guarantee capacity, latency, uptime or possession of advertised segments.
7. **Accounting is not proof:** Client and operator measurements or mutually signed receipts can support auditing and dispute analysis. By themselves they do not prove useful delivery, viewer consumption, uniqueness of traffic, or absence of collusion.
8. **Authorization is external:** Cryptographic integrity does not establish redistribution permission. Implementations must use content only under an applicable authorization policy.

Implementations SHOULD minimize collection and publication of viewer or session data. Discovery announcements MUST NOT be treated as trusted routing instructions; clients remain responsible for validating endpoints and enforcing request limits, timeouts, origin allowlists and other local security policy.

## 5. Versioning and compatibility

### 5.1 Version identity

The protocol version is written `ODSP/<major>.<minor>`. The initial experimental protocol is `ODSP/0.1`. Specifications MUST identify the protocol version(s) they define. Software package versions, OIP numbers and protocol versions are separate identifiers.

### 5.2 Compatibility rules

- Within a major version, an implementation MUST ignore unknown optional fields when the containing specification permits them, and MUST reject unknown required features it cannot implement. Each message specification defines its exact parsing behavior.
- A minor version MAY add optional fields, capabilities or message types only when older implementations can safely ignore them or negotiation prevents their use. Minor versions do not silently change the meaning of existing fields or required behavior.
- A change that alters existing field meaning, canonical signing bytes, signature domain, hash interpretation, required validation, or state-machine behavior in a way that can break interoperability requires a new major version.
- An implementation MUST NOT claim support for a version or capability whose required behavior it does not implement.
- Peers MUST NOT infer support for a feature solely from a higher version number when that feature has separate negotiation or capability signaling.
- Experimental extensions MUST be explicitly identified as experimental and MUST NOT be assumed interoperable unless both peers advertise or configure support.

### 5.3 Version negotiation

Version negotiation is message- and transport-specific and MUST be defined by the relevant wire specification. Implementations MUST fail closed when no mutually supported version can be established; they MUST NOT silently downgrade to an incompatible version. For the initial v0.1 reference profile, the supported protocol version is `ODSP/0.1`; extensions are opt-in and specified separately.

### 5.4 Specification changes

Changes to a published draft are tracked through OIPs. An OIP MUST state the affected protocol version, compatibility impact, and migration or negotiation behavior. Implementations SHOULD pin the specification revision or OIP set used for interoperability testing. Draft status means details can change; deployed implementations must not assume draft wire formats are stable.

## 6. Conformance baseline

An implementation claiming the ODSP v0.1 reference profile:

- MUST identify itself as supporting `ODSP/0.1`.
- MUST implement the applicable signature and hash verification rules before accepting authenticated media.
- MUST enforce announcement expiry and reject invalid signatures.
- MUST apply local authorization and endpoint safety policy.
- MUST document which optional transports, discovery mechanisms and extensions it supports.
- MUST NOT describe experimental accounting as trustless delivery proof or simulated balances as settled payments.

The detailed wire-level conformance requirements remain in the corresponding discovery, delivery and verification specifications.
