# RSRC — Symbiotic Resource Sharing Network

**Technical Whitepaper**

---

## Abstract

RSRC proposes a new protocol for the decentralized internet. Real-time communication — voice, video, chat, file transfer, shared presence, peer-to-peer streaming — is the first application; the deeper ambition is to define a protocol layer on top of which any kind of application can be built without dependence on a corporate intermediary.

The design is organized into **five independent, composable layers**: protocol, node, ledgers, GUIs, and user. Each layer has a single responsibility, and none attempts to perform another's functions. The network grows in capacity as more participants join, instead of degrading under load, and no single point in the system concentrates structural authority.

This document describes the complete conceptual model, its core technical mechanisms, its threat model, and the problems the design does not yet solve.

---

## 1. Motivation

### 1.1 The current state

When you talk on a platform like Discord, TeamSpeak, Zoom or Telegram, etc., your communication passes through servers owned by a company. That company observes who you are, who you talk to, when, how often, from where. It can suspend your account, change the rules tomorrow, sell your metadata, be compelled to hand over information to a government, or simply disappear and take with it years of community-building. Even where content is end-to-end encrypted, metadata — the social graph, frequency of use, patterns of activity — remains accessible to the operator. The network exists because the company pays for servers; if it stops paying, the network ends.

Classical peer-to-peer alternatives have a different but equally fatal problem: they assume all nodes are symmetric. If fifty people enter a room, a traditional P2P mesh chokes each participant's home connection by trying to maintain forty-nine simultaneous connections. It does not tolerate the real heterogeneity of internet — phones with limited battery, residential connections behind NAT, asymmetric bandwidth, variable latency. It collapses under real load, and that is why no pure P2P project has scaled to the dimensions of a centralized service.

The problem, then, is not to choose between centralization and P2P. It is to build something that takes the good from both without inheriting their failures: the robustness of the distributed model, without the rigidity of the symmetric mesh; the scalability of the centralized model, without the dependence on a single operator.

### 1.2 Philosophy

RSRC is built on four principles that are non-negotiable.

**Absolute decentralization**. No proprietary servers, no central authorities, no domain names to control or block. The network exists to the extent that its participants exist. If they all leave, nothing remains — and that is fine. The network should not outlive its usefulness.

**Privacy as structural law**. End-to-end encryption by default, cryptographic identity without accounts, emails, or phone numbers, zero commercial telemetry. Privacy is not offered as an optional feature; it is a property of the protocol that cannot be turned off without breaking it.

**Zero structural censorship**. No actor can unilaterally remove another from the network. Moderation exists — it is necessary in any open network of millions of people — but it is optional, subscribable, and reversible. Whoever moderates does so because others choose to listen, not because they have assigned authority.

**Mandatory symbiosis**. To participate in the network is to contribute to it. Every user is simultaneously a client and infrastructure. This is enforced by the protocol's design and cannot be bypassed except in specific conditions (mobile devices on critical battery, limited connections) that the network detects and respects automatically.

### 1.3 Scope: communication as the first application

This whitepaper describes RSRC focused on real-time communication because that is the first application the protocol is designed to support. The human voice is demanding: it requires low latency, tolerance to packet loss, and ordered delivery in real time. If the protocol works for group voice at scale, it works for almost anything else.

But the deeper ambition is larger. RSRC aims to define a protocol layer on top of which other applications can be built: distributed storage, decentralized identity, social networks, collaborative tools, anything that today requires a central server. The protocol's structure — the five layers described below — is designed to support this scope. The decisions made here are not tactical solutions to "decentralized communication"; they are strategic choices about how the next generation of network protocols should work.

This is a generational project. RSRC compares better with the evolution of protocols like TCP/IP, HTTP, SMTP, BitTorrent — all of which took years or decades to mature and continue to evolve — than with commercial products that aspire to immediate traction. The goal is correctness and longevity, not time-to-market.

---

## 2. Architecture: five layers

The central idea of RSRC is that **a new protocol is not designed as a single monolithic system but as a set of independent layers that compose**. Each layer has a single responsibility; layers do not blend; no layer attempts to perform another's functions. This separation is not aesthetic — it is what allows the entire system to resist external pressure, evolve gradually, and remain usable across decades.

```
┌──────────────────────────────────────────────────────────────┐
│  LAYER 5: USER                    Final authority            │
│  Chooses GUI, ledgers, hashes. Owns their cryptographic key. │
├──────────────────────────────────────────────────────────────┤
│  LAYER 4: GUIs                    Soft policy                │
│  Applications consuming the protocol, with their own rules.  │
├──────────────────────────────────────────────────────────────┤
│  LAYER 3: LEDGERS                 Rules and reputation       │
│  Signed files, subscribable, hosted anywhere.                │
├──────────────────────────────────────────────────────────────┤
│  LAYER 2: NODE                    Meeting point              │
│  A hash and nothing more. No owner after creation.           │
├──────────────────────────────────────────────────────────────┤
│  LAYER 1: PROTOCOL                Pure mechanics             │
│  Hashes, keys, encrypted transport, adaptive telemetry.      │
└──────────────────────────────────────────────────────────────┘
```

The **Protocol layer** is pure mechanics. It defines packet formats, cryptographic algorithms, transport rules, discovery and adaptive routing mechanisms. It has no opinions and no rules beyond mathematics. It is agnostic to what is transported, by whom, and for what purpose.

The **Node layer** is a meeting point identified by a cryptographic hash. It is not a server, not a room, not a channel. It is an abstraction: a space where participants can find each other and communicate. The node has no owner after its creation; while at least one participant is connected to the hash, the node exists; when everyone leaves, the hash remains valid but dormant until someone returns.

The **Ledgers layer** describes rules, reputations, and policies. Ledgers are signed files that live anywhere — a Git repository, a public URL, a distributed file system. They are not owned by the node; they are independent objects that anyone can publish, subscribe to, fork, or abandon. Moderation, trust, and reputation emerge from composition of ledgers, not from assigned authority.

The **GUIs layer** is where the applications people actually use live. Each GUI consumes the protocol, defines its own experience, suggests its own ledgers, enforces its own policies on its own users. A GUI can curate, demand, or leave open — but only within its scope, over its own user base. A GUI can never impose rules on the protocol or on users of other GUIs.

The **User layer** is the final authority. The user chooses which GUI to use, which ledgers to follow, which hashes to visit, how to manage their cryptographic keys. Their freedom is structural — guaranteed by the protocol's design, not granted by an upper layer.

This separation solves a problem that has killed previous decentralized projects: the question of who is in charge. The answer in RSRC is that **structurally, nobody is in charge**. The protocol cannot be censored because it has no operator. A GUI can be pressured by a government or court, but losing one GUI is not losing the network — users migrate to other GUIs that speak the same protocol. A ledger can be abandoned, but its subscribers can fork or migrate. Pressure points exist at the application layer, where they belong, and they do not propagate downward.

The next five sections describe each layer in detail.

---

## 3. The Protocol layer

The Protocol layer is the mechanical foundation on which everything else is built. It is where binary formats, cryptographic algorithms, transport rules, and discovery mechanisms live. It has no policy — only mathematics — and that is why it is the most stable: changes here require broad consensus because they break compatibility for everything above.

### 3.1 Cryptographic identity

Each node in RSRC generates a cryptographic keypair using the **Ed25519** scheme. The public key is 32 bytes; the hash of the public key (typically truncated SHA-256) is the node's identifier, called the `PeerID`. This identifier is stable as long as the private key exists and has never been compromised.

There is no central registry. No email, no phone number, no issuing authority, no verification process. Any device capable of generating an Ed25519 key can have an RSRC identity. The computational cost is negligible; the social cost is zero.

The protocol distinguishes two identity modes:

- **Ephemeral identity**: the keypair is generated in RAM at daemon startup and dies when the process terminates. No trace remains on disk. Suitable for casual, anonymous, or single-use sessions.
- **Persistent identity**: the private key is stored on disk, encrypted with a user passphrase. It survives across sessions and accumulates verifiable reputation over time.

The choice between the two modes belongs to the user and is transparent to the rest of the network. From the transport perspective, an ephemeral and a persistent identity are indistinguishable; the difference is only how much verifiable behavior history each accumulates.

### 3.2 Hashes and addressing

Nodes in RSRC are identified exclusively by cryptographic hashes, not by human-readable names. When someone creates a node, the system automatically generates a 256-bit hash (typically derived from a fresh cryptographic key generated at that moment). That hash is the node's permanent address.

This design has three important properties:

**No name squatting**. Because there is no registry of human-readable names at the protocol level, no one can reserve `fortnite` or `apple` ahead of the brands. Human-readable names, if they exist, live in the GUI layer or in discovery systems external to the protocol.

**Hashes are collision-proof**. The probability that two nodes generate the same 256-bit hash is mathematically negligible. There is no authority to mediate disputes because there are no possible disputes.

**Discovery is the responsibility of upper layers**. The protocol does not provide a directory saying "this is the official node of X". Whoever wants to promote a specific hash does so through a GUI, a shared link, a QR code, a URL on a website, a mention on social media, anything. The hash is data that travels through channels outside the protocol and is introduced into it when someone decides to visit it.

The structured link format for sharing hashes is something like `swarm://[node_hash]` to enter the entire node, and `swarm://[node_hash]/[channel]/[sub-channel]` or `swarm://[node_hash]#[channel_id]` to enter directly into a specific sub-channel. The exact format will be decided in the implementation specification.

### 3.3 Transport

The transport foundation is **QUIC over UDP**, running in user space. QUIC was chosen for three important technical reasons.

First, it offers **multiplexing without head-of-line blocking**: voice, video, files, and metadata travel in independent streams within the same connection, so the loss of a packet in one stream does not delay the others. This is critical for real-time.

Second, it integrates **native TLS 1.3**. Encryption is not an additional optional layer; it is built into the transport protocol itself, which reduces overhead and prevents configuration errors.

Third, it **runs entirely in user space**, requiring no elevated privileges, virtual network interfaces, or kernel modules. This is essential so that the daemon can be installed and run on any device without special permissions.

To traverse restrictive firewalls, the preferred port is **UDP/443** with MASQUE-style encapsulation (RFC 9298), making the traffic indistinguishable from normal HTTPS to casual observers. For networks that block arbitrary UDP (some aggressive corporate firewalls), there is fallback to WebSocket over TLS/443. This cascade — native UDP, MASQUE/443, WebSocket/443 — covers virtually any environment where the regular web works.

### 3.4 Audio codec

The codec chosen for real-time audio is **Opus**. It is the de facto industry standard (WebRTC uses it, commercial platforms use it), supports bitrates from 6 to 510 kbps, has minimum latency of about 5 ms, and includes Forward Error Correction integrated at the codec level. Neural-network-based compression was discarded due to its CPU and battery cost on mobile devices, which is incompatible with the protocol's general symbiosis.

For video, the decision is deferred until the audio system is functional and there is real data on load and performance. The main candidates are AV1 (superior quality and efficiency) and VP9 (more mature, lower computational cost).

### 3.5 Adaptive Forward Error Correction

Each encrypted packet, before being transmitted, is split into `N` fragments using a Forward Error Correction scheme where only `K` fragments are necessary to reconstruct the original (with `K < N`). The `K/N` ratio is dynamically adjusted to swarm conditions observed via telemetry:

- In stable networks with few hops: `N=4, K=3` (33% overhead, tolerates the loss of 1 fragment).
- In volatile networks with many hops: `N=8, K=4` (100% overhead, tolerates the loss of up to 4 fragments).
- In intermediate conditions: intermediate ratios.

Two mathematical schemes are under evaluation: **classical Reed-Solomon**, efficient for small `N` and well-understood cryptographically; and **fountain codes** like RaptorQ, more efficient for large `N` and for heterogeneous groups where receivers have differing capacities.

Adaptive FEC is what allows the protocol to tolerate the natural packet loss of internet without retransmission, which would be catastrophic for voice latency.

### 3.6 Asymmetric multipath

The `N` fragments of a packet do not travel the same route. The sender selects `N` distinct routes toward the receiver, based on available telemetry information (section 3.10). The receiver reconstructs the original packet as soon as it gets any `K` of the `N` fragments; those that arrive late are discarded.

This design provides three simultaneous benefits:

**Resilience to failure**: the drop of a single relay does not cut the conversation.

**Load distribution**: no single relay carries the entire flow. Load is distributed among available nodes according to their declared capacity.

**Structural partial privacy**: a relay that only observes one of four fragments cannot reconstruct content even if it had the key. This protection is not absolute — an attacker with many relays can accumulate the majority of fragments by statistical volume — but it raises the cost of opportunistic traffic analysis.

### 3.7 Amnesic DAG and ephemeral CRDTs

For real-time data (voice, video, instant chat messages), packets flow as a temporally validated river. If they arrive on time, they are processed; if they arrive late, they are discarded. There is no persistent storage of the flow; there is no history. This is an **amnesic DAG**: a directed acyclic graph of packets that exists only while the conversation lasts.

For shared sub-channel state — who is connected, who has the microphone, recent chat scrollback messages — **CRDTs** (Conflict-free Replicated Data Types) are used. CRDTs are data structures that automatically converge among multiple replicas without need for a central coordinator. Each participant maintains their own copy of state in RAM, and copies synchronize via differential updates propagated through the same transport.

When the last participant disconnects from the sub-channel, state evaporates. It does not remain on disk, on a server, or anywhere. If someone later re-enters the node hash, the sub-channel can be recreated — but with no memory of the previous one.

This amnesia is deliberate. It is what allows the network to operate without centralized storage and without any node accumulating responsibility for the historical content of others.

### 3.8 Pub/Sub with topic hash

Each sub-channel within a node has an associated **topic hash**, derived from node and sub-channel identifiers. Nodes subscribed to that hash forward packets tagged with it; others ignore them. The mechanism is similar in spirit to known Pub/Sub systems like GossipSub, adapted to accept FEC fragments and multipath routing.

Content privacy comes from **session-key encryption** for the sub-channel, not from the Pub/Sub. The topic hash is public by design — without it, relays would not know which packets to propagate. This is an explicit trade-off: we accept that the social graph (who participates in which sub-channel) is partially observable to an attacker with broad visibility, in exchange for efficient routing. Section 8 (Threat model) discusses the implications.

### 3.9 Ephemeral file transfer

Heavy files are handled with a mechanism conceptually similar to IPFS but with opt-in persistence and ephemeral by default. The sender splits the file into hundreds of small fragments, scatters them across the volatile RAM of the sub-channel's nodes, and publishes the cryptographic manifest to the receiver. The receiver downloads fragments in parallel from multiple sources, taking advantage of the sum of available upload bandwidths, and reconstructs the file locally.

When the sub-channel closes, fragments in cache disappear without leaving any disk trace. If the file is to be persisted, the receiver explicitly saves it to their own disk after reconstructing it; but that decision belongs to the receiver, not the protocol, and is not automatically replicated to the rest of the network.

### 3.10 Telemetry Gossip

Each node injects a few bytes of metadata into its regular packets announcing its real-time state. This metadata includes:

- Recently observed average latency
- Jitter (latency variation)
- Observed packet loss to immediate relays
- CPU load
- Network queue depth
- Declared connection type (wifi, 4G, 5G, fiber, VPS)
- Battery state on mobile devices
- Declared availability (active mode, in background, critical battery)

Neighboring nodes aggregate this information to build a local map of the swarm. This map is what allows the relay-selection algorithm to avoid saturating anyone: it does not seek "the best node" (which would saturate immediately) but the nodes that are **available in this exact millisecond** and meet minimum criteria. Load distributes like a dynamic fluid that routes around bottlenecks instead of concentrating at them.

Telemetry is **passive**: it travels embedded in packets that would be transmitted anyway, with no additional dedicated traffic. And it is **local**: each node has visibility only of its immediate neighbors, not of the global network. There is no centralized network map and no monitoring service.

### 3.11 Distributed DHT for peer discovery

To find nodes that participate in a given hash and to distribute persistent reputation information, the protocol uses a **distributed hash table (DHT)** organized by XOR proximity, in the style of the Kademlia algorithm. Each node stores only a small portion of the key space — typically a few hundred entries — distributed by their XOR proximity to the keys. The average lookup resolves in `O(log N)` hops across the network.

The DHT stores three kinds of information:

- **`PeerID → known endpoints`**: how to contact a node (its IPs, ports, available NAT traversal methods).
- **`PeerID → Proof of Relay score`**: the verifiable reputation accumulated by the node (section 3.13).
- **`topic_hash → list of subscribers`**: to discover who participates in a given sub-channel.

The DHT is resilient to individual failures by design: if a node disappears, the information it held redistributes to its neighbors. There is no coordinator.

### 3.12 NAT traversal cascade

More than eighty percent of residential users sit behind NAT, and many of them behind aggressive configurations (CGNAT in mobile carriers, symmetric NATs in some homes). For the protocol to be usable in real conditions, it implements a cascade of traversal strategies, attempted in parallel:

| Level | Strategy | Approximate coverage |
|-------|----------|----------------------|
| 1 | Direct connection (public IP, IPv6) | Servers, VPS, dual-stack IPv6 connections |
| 2 | UPnP / NAT-PMP / PCP (automatic router mapping) | ~60% of home routers |
| 3 | STUN + hole punching | ~80% of NATs ("cone NATs") |
| 4 | MASQUE encapsulation over UDP/443 | Restrictive corporate firewalls allowing HTTPS |
| 5 | WebSocket over TLS/443 | Firewalls blocking arbitrary UDP |
| 6 | Blind relay through public node | CGNAT and symmetric NATs (last resort) |

The daemon attempts these strategies in parallel, not strictly sequentially. If Level 3 works in two hundred milliseconds, it does not wait for Level 4 to finish. Final selection is based on observed latency and stability.

### 3.13 Proof of Relay

A node's reputation is based strictly on its **verifiable physical behavior**, not on declared identity or attributed reputation. If a node forwards others' packets quickly and without losing them, its Proof of Relay rises; if it drops or holds them, it falls.

The preliminary scheme works like this:

1. Each packet a node forwards carries a signature from the original receiving node certifying "I received this packet from node A via node B at time T". This signature is a simple cryptographic commitment, not a complete proof.
2. Periodically, accumulated signatures are aggregated and published in the DHT as mathematical evidence of the node's relay behavior.
3. The accumulated score is weighted by the **diversity of signing nodes** (resistance to colluding Sybils — if all signers are from the same attacker, the score does not really rise) and by **age** (a high score requires time, not just instantaneous volume).

The exact formula and fraud-prevention techniques (false-relay signatures, double-counting, eclipse of the verifier) are open work. There are precedents in academic literature on mixnet networks and in distributed storage systems like Filecoin (Proof of Spacetime), but adapting them to a real-time context with minimal computational cost is nontrivial. Section 8 discusses the threats this must defend against.

---

## 4. The Node layer

### 4.1 The node as ephemeral meeting point

A node in RSRC **is not a server**. It is not a physical place, not a walled room, not anyone's property. It is an abstraction: a meeting point identified by a cryptographic hash. When someone creates a node, the only thing they do is generate a hash and share it. The creator's IP is relevant only during the initial first encounter — it acts as a map for others to arrive — but as soon as a second participant connects, both are equivalent entries to the node. When there are ten participants, there are ten entries. When the creator disconnects, the node continues to exist while at least one participant remains.

This is an important distinction: **the creator of the node is not its owner**. The key that generated the hash does not grant them permanent authority. At creation, the creator can suggest an initial ledger (section 5.4), but after that they have no structural power over the node. They are like a founding parent: they define the initial rules and then leave. If they want to push changes later, they must publish new versions of their ledger and participants will decide whether to adopt them.

The node persists while at least one entity — human, donor, institutional adopter — is connected to the hash. If everyone leaves, the hash remains valid but **dormant**. If someone later attempts to connect to the same hash and no one responds, their client will know that the node is empty and can offer the user to start a new session under the same hash, with no inherited state.

### 4.2 Internal hierarchy: node, channels, sub-channels

Within a node, organization is hierarchical but flexible. A node contains **channels** — logical functional divisions — and channels can contain **sub-channels** — finer groupings, generally ephemeral.

For a small community (five friends playing), the node has a single channel and a single sub-channel, the three blur together and no one notices the hierarchy. For a large community (a video game studio that millions of players connect to), the node has channels for different regions, game modes, forums, and within each channel ephemeral sub-channels form for specific groups (a squad of four playing a match).

Mid-level channels are typically **structured** by the main GUI of the node: the creator defines what channels exist and what they are for. Sub-channels, in contrast, are typically **emergent**: users create them when they meet, they live as long as the meeting lasts, and they disappear when it disbands. This distinction is not imposed by the protocol — the protocol only knows topic hashes — but by the conventions of each GUI.

### 4.3 Node states: ephemeral, donor, institutional

There are no rigid categories of nodes in RSRC. There is one type of node, which can be in different states depending on how it is operated:

**Ephemeral state**: the node is born when a human turns it on and dies when they turn it off. Friends gaming, the casual user chatting with their group, the participant of a one-time meeting — all are ephemeral nodes. Their contribution to the network is proportional to the time they are connected, their reputation grows slowly, and the cost of operating them is zero (it is just the daemon running on their PC or phone).

**Donor state**: the node is deliberately configured to live beyond immediate human presence. A user or community runs a five-dollar-per-month VPS running the daemon in pure relay mode: no microphone capture, no media decompression, no UI API active. Its sole purpose is to be always present, forward opaque packets, and keep the node it is part of alive when human participants are absent.

**Institutional adopter state**: a company or large community integrates RSRC into their product. Each user of their product, by using it, automatically contributes to the network — but also consumes from it. A video game studio integrates the RSRC client into their game; when six million players are connected, there are six million potential relays, and the studio gets massive communication infrastructure without paying for additional servers. Casual users benefit without knowing they are contributing; institutional users benefit because they get scale for free.

**The critical thing is that all three states speak the same protocol**. There are no structural privileges assigned to donors or institutionals. Their greater influence in the network comes from their uptime and sustained honest behavior over time, not from a special category. A donor node of one year has more reputation than an ephemeral node of five minutes, simply because it has demonstrated more verifiable behavior. But not because it belongs to a "superior category".

### 4.4 Persistence and continuity

A node in RSRC is persistent only to the extent that someone wants to maintain it persistent. This is a deliberate design choice: the protocol does not provide automatic persistence guarantees because doing so would require central infrastructure, which contradicts the project's philosophy.

For small, casual groups, the absence of automatic persistence is not a problem: if the five friends leave, the node disappears, and tomorrow they make another. It is exactly what happens in a coffee conversation — it ends when it ends.

For communities, developers building applications, or institutional adopters that require continuity, the solution is to run a donor node. The cost is very low (five dollars a month for a minimal-RAM VPS, capable of forwarding several thousand packets per second) and accessible to almost any hobbyist with a serious project. An active community needs little more; a large studio can run donor nodes in every region of the world.

This changes the economics of maintaining an online community. Today, maintaining a Discord server for a small community is free but implies total dependence on Discord, and maintaining something larger (a self-hosted Mumble, a self-hosted Matrix) implies costs of several hundred dollars a month in servers, constant configuration, and exposure to abuse. In RSRC, the continuity of any community costs the same as a minimal VPS, and operational responsibility is trivial: the daemon in donor mode requires no active maintenance.

### 4.5 Bootstrap and initial discovery

How does a freshly installed node find its first peers? This question — the bootstrap problem — is one of the hard problems of any decentralized network.

The realistic options are several and combine:

**Well-known seed nodes**: a small list of persistent nodes, maintained by volunteers or institutional adopters, whose addresses are embedded in GUIs as bootstrap points. This is a form of soft centralization — seed nodes are a potential pressure point — but its impact is limited to the first encounter: once the new client is connected to the network, it does not need the seeds to keep operating.

**Local mDNS**: in local networks (offices, homes, events), the daemon can use multicast DNS to discover other daemons on the same network without external coordination. This is ideal for hyper-local peer-to-peer use cases and for bootstrapping small groups without internet.

**Peer exchange with previous instances**: if the daemon was connected before, it remembers the peers it communicated with and uses them as bootstrap in future sessions.

**Hashes shared out of band**: when someone wants to join a specific node, they receive the hash via channels external to the protocol (a message, a QR, a link on a web page). The daemon uses the hash to enter directly.

None of these options is perfect and all have trade-offs documented in section 11 (Open problems). But the combination covers most real use cases without introducing a single point of failure.

---

## 5. The Ledgers layer

### 5.1 Philosophy: moderation as composition

RSRC explicitly rejects centralized moderation. But it also rejects the fantasy that "no moderation is needed": any open network of millions of people will have spam, harassment, illegal content, abusive behavior. The right question is not *whether* to moderate, but *who moderates and under what rules*.

RSRC's answer is **composable moderation**: rules live in signed files (ledgers) that anyone can publish, subscribe to, or abandon. There is no global authority; there are electable authorities. If I trust a moderator or a maintaining community, I subscribe to their ledger and my client applies that ledger's rules to my experience. If I stop trusting, I unsubscribe. If no existing ledger convinces me, I publish my own and others will decide whether to subscribe.

This is similar in spirit to what AT Protocol (Bluesky) and Nostr are doing. The difference with RSRC is that ledgers are not just block lists — they are the central piece where any rule, policy, reputation, or curation the system needs lives. And they are objects completely external to the node: not anyone's property structurally.

### 5.2 Anatomy of a ledger

A ledger is a file cryptographically signed by its maintainer (the owner of the private key that signed it). It contains:

- An **identifier** for the ledger and the maintainer.
- A **list of entries**, each with an affected PeerID, a structured reason (spam, harassment, abuse, low technical quality as a relay, illegal content of a specific category), a timestamp, and optionally a hash of evidence that lives elsewhere.
- **Metadata** about the ledger itself: when it was last updated, what scope it intends to cover, what version it is.
- The **cryptographic signature** of the maintainer over the entire content.

```
{
  ledger_id: "...",
  maintainer: "<PeerID_or_public_key>",
  scope: "Spanish-speaking community, focus on spam moderation",
  version: 47,
  updated: "<timestamp>",
  entries: [
    {
      peer_id: "...",
      reason: "spam",
      evidence_hash: "...",
      timestamp: "..."
    },
    ...
  ],
  signature: "..."
}
```

Ledgers live wherever the maintainer decides: a public Git repository, a URL on a web server, a distributed file system, an IPFS, even shared inside the RSRC protocol itself. The location is transparent to the subscription mechanism — clients consume the ledger from wherever, validate the signature, and apply locally.

### 5.3 Types of ledger

The protocol supports four main types, distinguished by their scope and by who decides to apply them:

**Channel ledgers**: the creator of the channel or sub-channel defines a ledger specific to that space. If you enter that sub-channel, you accept the ledger — it is a condition of participation. When the sub-channel disappears, so does the ledger, because it only applied there. Useful for small groups that want clear rules: a gaming squad can have a mini-ledger that excludes a problematic user from the group while the match lasts.

**Personal ledgers**: each user maintains their own private blocklist that travels with them across channels and nodes. It is not public, not automatically shareable, applies only to that user's experience. If Alice has Bob in her personal ledger, when Alice is in any sub-channel alongside Bob, her client filters what comes from Bob.

**Community public ledgers**: maintainers external to the node — volunteers, non-profit organizations, specialized communities — publish ledgers that anyone can subscribe to. They are analogous to DNS blocklists like AdGuard, Pi-hole, or NextDNS: someone does the curation work, others benefit by subscribing. The maintainer's reputation emerges from the number and quality of their subscribers.

**Institutional ledgers**: when a GUI or an institutional adopter defines a curated experience, they may bring their own bundled ledger. Whoever uses that GUI gets the ledger by default. For example, a video game studio integrates RSRC into their game and ships with their ledger of players banned for toxicity or cheating; their players, by using the official client, apply that ledger automatically. But if a player enters the same node from a generic third-party RSRC client, that ledger does not apply — the player can contribute bandwidth to the studio's node without being subject to its rules, although they also do not receive the benefits of official curation.

### 5.4 Blocking is ignoring, not expelling

An important point of the mechanics: when I have someone in my ledger (whichever kind), my client:

- **Does not send them my packets** (they do not participate in my active sub-channels).
- **Does not decrypt theirs** addressed to me (I do not give them session keys).
- **But they can still forward opaque packets** through me, if the network routes that way.

Blocking is not expulsion from the network. The blocked party **continues contributing** to general transport — they remain a structurally useful participant — they just do not participate in the conversations of those who blocked them. This matters for two reasons.

First, it prevents blocking from becoming a weapon of structural censorship. If blocking meant expulsion from the network, a powerful actor could simply publish an aggressive ledger to exclude nodes from all infrastructure. Because blocking only means ignoring, blocking is a local decision of each subscriber, not an act of global exclusion.

Second, it preserves symbiosis: even a node blocked by many continues contributing to the network. Collective capacity is not reduced by moderation.

### 5.5 Reputation as sum of subscriptions

There is no global numerical reputation score in RSRC. The reputation of a ledger — and by extension, the indirect influence of its maintainer — emerges naturally from the **number and quality of its subscribers**. If thousands of channels and millions of users subscribe to a maintainer's ledger, that maintainer has real weight in the network. But only among those who chose them. Those who do not subscribe are not affected by their decisions.

This creates an open marketplace of moderation criteria. Ledgers compete for subscribers by demonstrating consistency, transparency, fairness. Ledgers that abuse, that add arbitrary blocks, that maintain opaque policies, lose subscribers. It is exactly the model that sustains ecosystems like AdGuard lists, uBlock Origin filters, blocklists on Twitter and Bluesky, or the yellow pages of the pre-Google era: someone curates, others choose to trust.

The reputation of an individual PeerID (not of a ledger) is then emergent: if many widely-subscribed ledgers mark them, their effective access to the network is limited in many contexts; if no ledger marks them, they are free. This reputation is not global or authoritative — it is a statistical property that depends on which ledgers the observer looks at.

### 5.6 Ledger succession and abandonment

What happens when the maintainer of an important ledger disappears? Three realistic scenarios:

**Natural freezing**: the ledger stops being updated. Its subscribers retain the last version, valid but static. For many cases, this is acceptable — most entries in a blocklist remain relevant long after their last update.

**Community fork**: someone takes the last published version and starts maintaining it under their own key. Old subscribers can migrate to the fork if they trust the new maintainer, or stay with the frozen version, or migrate to a completely different ledger. This is exactly how abandoned open source repositories work: if the project matters, someone continues it.

**Multi-signature from the start**: for critical ledgers that the maintainer wants to outlive their own disappearance, the ledger can be configured as multi-signature from the beginning, designating N signers and requiring M of them to sign any change. If the original maintainer disappears but other signers remain, the ledger continues to evolve.

This also applies to the case of the **institutional adopter going under**. If a video game studio falls, its ledger freezes. Its users who had subscribed to it can keep the frozen version, fork it, or migrate. The studio's node continues to exist (because the node never depended on the ledger), and users keep communicating. The continuity of the node and the continuity of the ledger are independent.

---

## 6. The GUIs layer

### 6.1 The GUI as soft policy layer

A GUI in RSRC is any application that consumes the protocol and presents it to a human. It can be a desktop app, a mobile app, an integration in a video game, a web page, an IDE plugin, anything. GUIs are where the diversity of expression of the project lives: each one decides who it is for, which hashes it promotes, which ledgers it ships with, which policies it requires of its users.

This is the layer where **soft policy** is exercised. Soft policy is:

- **Suggesting** certain ledgers as defaults to users.
- **Requiring** certain ledgers as a condition of using the GUI specifically (not the node).
- **Curating** the list of hashes promoted in the interface (it does not prevent visiting others).
- **Defining** identity recovery mechanisms appropriate to the user type.
- **Filtering** or presenting information in ways specific to the use context.

The critical word is "soft": the GUI's decisions **bind only its own voluntary users**. If a user does not accept a GUI's policies, they simply use another GUI. The GUI cannot prevent the same user, in another application, from visiting the same node, talking to the same people, subscribing to different ledgers.

### 6.2 Suggesting versus requiring

GUIs are distinguished by where they sit on the spectrum between **suggesting** and **requiring**:

A minimalist, agnostic GUI oriented at technical users might bring no predefined ledgers and ask the user to configure everything manually. It works like a classical IRC client: it gives you the tools and gets out of the way.

A GUI oriented at casual users might bring reasonable predefined ledgers and curate a list of recommended hashes, but allow the user to change them at any time. Similar to how a modern browser ships with a default search engine but lets you change it.

A corporate or institutional GUI might require specific ledgers to use the GUI: "if you want to use our client, you have to accept our moderation ledger". The user who does not accept cannot use that GUI — but can use any other GUI on the same node, without those ledgers. The GUI has power over its own experience, not over the user in the abstract.

This diversity of approaches is desirable. RSRC privileges none of them; the four coexist, and users choose according to their needs.

### 6.3 Coexistence: the same node from multiple GUIs

An important property of the model is that **different GUIs can connect to the same node simultaneously with different policies**. The node imposes no rules; each GUI brings its own for its own users.

Consider a large game studio's node. Its official players use the studio's client, subscribed by default to the studio's ledger (which excludes known cheaters and abusers). A technical, curious, or critical user can enter the same node from a generic RSRC client, without the studio's ledger. That user will see the same as other participants except that they will not be protected (or restricted) by the studio's rules. If the studio has a PeerID in its ledger and this user does not, the user will see messages from that PeerID; official players will not.

This solves something important: **institutional GUIs do not monopolize access to the node**. Any external developer can build an alternative GUI that connects to a large studio's node, offer a different experience, attract a subset of users. The network remains the same, the participants remain the same, only curation changes.

This is the fundamental difference from a centralized system like Discord: in Discord, the "server" is controlled by whoever creates it, and the only way to access is through the official client. In RSRC, the node is an open meeting point, and GUIs are lenses through which it is seen.

### 6.4 Identity and recovery at GUI level

Management of the user's cryptographic identity — key generation, storage, backup, recovery — lives in the GUI layer, not in the protocol. The protocol only knows keys: if you have the right key, you are you; if you lost it, you are someone new.

This gives space for each GUI to offer the mechanism appropriate to its user type:

**Basic GUIs** generate the key automatically and ask the user for a passphrase. If they lose the key, they lose their PeerID and start over. It is the equivalent of losing the Discord session — annoying but not catastrophic for a casual user whose reputation was low anyway.

**Advanced GUIs** offer optional mechanisms: encrypted backup of the key in the user's own cloud, BIP39-style derivation from a remembered passphrase, integration with hardware wallets, social recovery where N out of M friends cryptographically sign that a new key is the same person. The user who values their reputation can choose a GUI that offers these mechanisms.

**Institutional GUIs** can tie the RSRC identity to internal systems of the provider: "if you lose your Fortnite key, we give you a new one and sign it as yours in our ledger". That recovery only applies within that institution's scope (the studio's ledger recognizes you as continuity), but for the rest of the network you are a new user.

The diversity of approaches is not accidental. Personal identity on the internet is a generally poorly solved problem, and RSRC recognizes that different users have different needs. The protocol does not impose a solution; it lets GUIs experiment and converge where it makes sense.

### 6.5 Legal resilience of the model

A side property, not minor, of the five-layer model is that it **distributes legal responsibility** so that no single point of the system concentrates all the risk.

The protocol is an open standard, analogous to SMTP, BitTorrent, or HTTP. It has no operator. Jurisdictions that regulate operators have no direct target here.

GUIs do have operators: the company or individual that publishes a GUI is identifiable and responsible for the decisions of their software. If a jurisdiction requires compliance (for example, requires filtering certain illegal content), that requirement is directed at GUIs operating in that jurisdiction, not at the protocol in the abstract. GUIs comply by incorporating specific ledgers into their distributions, modifying their UI, or limiting their functionality — exactly as a web browser complies with local laws without that taking responsibility away from the HTTP protocol.

Ledgers have identifiable maintainers (the key that signs them). But they have no structural authority — only the influence their subscribers give them. A ledger that abuses loses subscribers; a ledger that complies with specific regulations complies with them for its voluntary subscribers.

Users have cryptographic identities, but those identities are not tied to civil identities unless the user voluntarily ties them. Jurisdictions pursuing individual behavior do so as always — investigation, evidence, due process — without counting on metadata served by a central company.

This distribution is not a promise of impunity nor an absolute shield. It is recognition that responsibility should live where power is exercised. If GUIs can impose policies on their users, GUIs are responsible for those policies. If users can act on the network, users are responsible for their acts. If the protocol imposes nothing, the protocol does not carry the responsibility of imposing anything.

---

## 7. The User layer

### 7.1 Final authority

Above all other layers is the user. The user:

- Chooses which GUI to install.
- Chooses which ledgers to subscribe to.
- Chooses which hashes to visit.
- Chooses which identity to use (ephemeral or persistent, one identity or several).
- Chooses how to manage their cryptographic keys.
- Chooses when and how to participate in the network.

This freedom is **structural**: it is guaranteed by the protocol's design, not granted by an upper layer. No GUI, no ledger, no node can override the user's decisions. A GUI can say "do not use me if you do not accept these rules", and the user is free to seek another GUI. A ledger can have the user on its blocklist, and the user can ignore that ledger or change identities. A node can have a required ledger and the user can choose not to enter that node.

The user's authority is not negotiated or purchased; it is exercised.

### 7.2 Cryptographic identity as personal property

A user's identity in RSRC is exactly one private key. Whoever has the key is the user; whoever does not have it, is not. There is no authority that can say otherwise, no email-based account-recovery process, no support department to petition for restitution.

This is harsh but coherent with the decentralized model. Traditional centralization offers "account recovery" because the company has the power to decide who is who — but that same power is what turns it into a control point. RSRC trades that comfort for freedom: the user is responsible for their keys in the same way they are responsible for their own physical keys.

GUIs, as discussed in 6.4, can offer mechanisms to make this responsibility more manageable: encrypted backups, mnemonic phrases, social recovery. But the protocol itself provides no recovery guarantees. If you lose your key and had no backup, you lose your identity and start over. Your accumulated reputation stays in the lost key, untransferable.

### 7.3 Recovery in levels

Identity recovery works in levels, depending on the user's decisions and the capabilities of the GUI they use.

**Level zero — no recovery**: the user never set up backup. If they lose the device or the passphrase, their identity dies. They start over. For casual users with no important reputation, this level is perfectly acceptable and in fact preserves maximum anonymity.

**Level one — self-managed backup**: the user exports an encrypted version of their key and saves it somewhere (a USB, another device, a storage service). If they lose the primary, they restore from backup. The GUI can facilitate this process but operational responsibility belongs to the user.

**Level two — derived recovery**: the user derives their key from a sufficiently strong passphrase using BIP39-style schemes (the "seed phrases" of cryptocurrency wallets). If they remember the passphrase, they can regenerate the key on any device. It puts the responsibility on remembering (or storing in a safe place) twelve or twenty-four words.

**Level three — social recovery**: the user designates N trusted people (friends, family, accountants). If they lose the key, a majority M of them sign a cryptographic attestation that a new key is the same person. The ledgers the user was subscribed to (or, more precisely, the ledgers that knew them) can accept this attestation and reconnect the new key with past reputation.

**Level four — institutional recovery**: the user is linked to an institution (a corporate GUI, a provider) that maintains an internal record of their identity. If they lose the key, the institution issues a new one and signs it. This recovers reputation within the institution's scope, but not outside.

Each successive level offers more resilience at the cost of complexity or additional attack surface. The user chooses the level according to the value they give to their identity and the complexity they are willing to accept.

### 7.4 Privacy by composition

A user's privacy in RSRC is not a single parameter — it is the result of decisions made across the layers:

- **At the protocol level**: end-to-end encryption always, identity as cryptographic key with no link to civil identity, public sub-channel hashes but opaque content.
- **At the node level**: no mandatory persistence, nothing remains on disk after sub-channel closure except what the user explicitly saves.
- **At the ledgers level**: the user decides which ledgers to follow; ledgers requiring personal information are optional.
- **At the GUI level**: the user chooses GUIs that respect their privacy preferences (no telemetry, no integration with civil identity, etc.).
- **At the user level**: the user can maintain multiple identities (an ephemeral one, a persistent one for reputation, a private one for intimate conversations) and rotate between them by context.

None of these individual decisions guarantees absolute privacy. Their composition does offer a level of privacy significantly higher than any centralized service. And, crucially, **privacy by composition does not require trust in any operator**. The user does not have to trust RSRC for their privacy to work; they have to understand the model and make decisions consistent with their priorities.

---

## 8. Threat model

This section is deliberately honest about what RSRC protects and what it does not. Transparency about the design's limits is part of the proposal, not an appendix.

### 8.1 What RSRC protects

**Content confidentiality**. End-to-end encryption with session keys derived per participant. Only legitimate participants of a sub-channel can decrypt the voice, video, or messages flowing there. Neither intermediate relays nor external observers have access to content.

**Content integrity**. Each packet is cryptographically signed or authenticated. In-transit modification is detectable.

**Availability under natural failure**. The combination of redundant FEC, asymmetric multipath, and adaptive relay selection tolerates individual node drops without audible interruption. If one relay fails, the others compensate.

**Resistance to censorship by server blocking**. There is no server to block. An authority can block a specific GUI, but users migrate to other GUIs over the same protocol and the same network.

**Resistance to censorship by IP or port blocking**. MASQUE encapsulation over UDP/443 makes traffic indistinguishable from normal HTTPS to casual observers. Blocking RSRC requires blocking HTTPS, which breaks the internet for everyone.

**Resistance to name manipulation**. There are no human-readable names at the protocol level, so there is no naming system to compromise.

### 8.2 What RSRC does not solve

**Strong Tor-like anonymity**. RSRC is not an onion routing system. An adversary with broad network visibility can correlate traffic by timing and volume to infer the social graph — who talks to whom, when, how often. The public topic hashes, necessary for Pub/Sub to function, are an important source of information for traffic analysis. Whoever needs real anonymity should use Tor or equivalent systems in parallel, not assume RSRC substitutes for them.

**Privacy against massive Sybils in small sub-channels**. If an attacker deploys a hundred nodes in a ten-person sub-channel, they receive most fragments by statistical volume. They cannot decrypt content (without the session key), but they accumulate material for long-term cryptanalysis and behavioral analysis. Very small sub-channels are vulnerable to saturation by determined attackers.

**Eclipse attacks**. An attacker controlling enough nodes in a target's DHT neighborhood can isolate them, filter what they see, and fabricate false responses. Mitigations (forced diversity in relay selection based on approximate geolocation, IP autonomous system, age) reduce but do not eliminate the risk.

**Selective censorship by malicious relays**. A relay can accept packets and silently drop them. Mitigation is FEC plus multipath: if one relay drops, the others compensate. But an attacker controlling the majority of available paths between two points can selectively degrade specific conversations. The real defense is path diversity, not absolute guarantee.

**Coercion of the individual user**. If someone takes the device or the key from a user, that user has no cryptographic defense. This is a limitation of any key-based system, not specific to RSRC.

### 8.3 Sybil: the open problem nobody solves

The Sybil attack — an actor creates many false identities to gain disproportionate influence — is **the main open problem of every decentralized network**. It is important to say it clearly: no decentralized system has solved it without imposing significant costs. Tor has Sybils. Bitcoin has Sybils mitigated only by the extreme cost of Proof of Work. Ethereum mitigates them with Proof of Stake, requiring capital. Systems based on verified civil identity (some decentralized identity projects) solve them by betraying anonymity.

RSRC does not solve Sybil. What it does is raise the cost of attack through a combination of defenses that, together, filter the majority of opportunistic attackers but do not resist actors with massive sustained resources.

**Defense by time**. Reputation based on verifiable Proof of Relay accumulates over time. Spinning up a thousand nodes costs an hour; making those thousand nodes appear to have six months of honest behavior costs six months of effective honest operation. By then, the attacker has invested significant resources — and if their behavior is genuinely honest during that time, they are in practice contributing to the network.

**Defense by structural diversity**. The relay selection algorithm does not concentrate traffic in a single geographic region, a single IP autonomous system, or a single identity creation date range. If an attacker has a thousand nodes but all in the same datacenter, the network prefers to distribute among diverse nodes. It does not detect the Sybils individually, but it dilutes them.

**Defense by ledger composition**. If a community recognizes a Sybil pattern, community ledgers can mark the involved PeerIDs. Subscribers to those ledgers protect themselves. The protection is not global, but coordinated communities obtain effective protection.

**Defense by economic scale**. For attackers targeting a small sub-channel, the cost of Sybils is high relative to the value of the attack. For attackers targeting the entire network, the cost scales with the network — attacking a network of millions requires massive resources.

What RSRC does not defend against: actors at nation-state scale, corporate attackers with sustained massive budgets, long-duration attacks with patience. For those, the cost is within their range and defenses are insufficient. The honest strategy is to admit it in the documentation, not pretend otherwise.

### 8.4 Available mitigations with cost

For users requiring additional protection against traffic analysis, future versions of the protocol will consider optional mitigations with explicit costs:

**Packet padding**: uniformizing packet sizes to hide patterns of speech versus silence, audio versus video, files versus voice. Approximate cost: twenty percent additional bandwidth.

**Cover traffic**: noise packets when the user is silent, to make the active period indistinguishable from the inactive period. Cost: constant bandwidth even without real activity.

**Topic hash rotation**: public sub-channel identifiers change periodically to hinder long-term correlation. Cost: operational complexity of re-subscription and possible connection interruption.

**Optional onion mode**: routing through multiple hops without intermediate knowledge of origin or destination, at the cost of unacceptable latency for live audio. Useful only for sensitive text chat or for deferred file transfer.

These mitigations are **optional and configurable per sub-channel**. RSRC will never claim to be Tor; whoever needs strong anonymity should combine RSRC with systems dedicated to anonymity.

### 8.5 Defense in layers: the role of each layer

An important property of the five-layer model is that **each threat is defended at the appropriate layer**, not at a single layer that bears all the responsibility.

Threats to **transport** (interception, modification, denial) are defended at the Protocol layer: encryption, signatures, multipath, FEC.

Threats to **persistence** (a node disappearing and continuity being lost) are defended at the Node layer: donor nodes, stable hashes.

Threats to **coexistence** (spam, abuse, toxic content) are defended at the Ledgers layer: composable moderation, voluntary subscription.

Threats to **experience** (inadequate policies, external pressure on operators) are defended at the GUIs layer: diversity of implementations, possibility of migration.

Threats to **autonomy** (coercion, compromised identity) are defended at the User layer: key management, recovery levels, multiple identities.

No single layer attempts to defend against all threats. Each one has its job. Composition is what makes the system robust.

---

## 9. Use cases

These cases illustrate how the protocol operates in real conditions. Each one uses all five layers, although participants do not need to know it.

### 9.1 Five friends gaming online

A group of five friends wants voice while they game. One of them opens a GUI (any) and creates a new node. The GUI generates a hash, assigns it a unique channel and a sub-channel "voice", and gives the user a shareable link. The user sends the link to their four friends via a messaging app.

Each friend opens the link in their own GUI (not necessarily the same one). The five daemons discover each other through the information embedded in the link and initial bootstrap. The conversation begins: each voice packet is split into four fragments, each sent through a different route between the participants, reconstructed by receivers. Route selection adjusts in real time based on latency and battery.

If one of the friends loses connection for a moment, the other four continue without interruption. If they return, they rejoin. If they all close, the sub-channel disappears. Tomorrow they make another.

No company in the middle. No cost. No civil identity revealed. The GUI can be from any developer; the protocol is the same.

### 9.2 A video game studio at scale

A studio operating something at the scale of a massive multiplayer game decides to adopt RSRC. They integrate an RSRC client into their game. The hash of the studio's node is predefined in the client: when a player launches the game, it automatically connects to that node, transparent to the player.

The studio publishes its ledger — anti-cheat, anti-toxicity, players banned for abuse — on its own infrastructure. The studio's client ships with that ledger as default. The six million connected players constitute the network: each is a potential relay for the others. A squad of four playing a specific match occupies a sub-channel with its own temporary ledger (the participants of that match); their voice travels among them but also helps transport the opaque fragments of other squads that coincidentally need them as relays.

The studio does not pay for communication servers. Collective capacity scales with the number of players: more users, more capacity. If the studio goes under, its ledger freezes but players who were already connected can keep communicating with each other, possibly migrating to a community ledger maintained by the fan base. The node, while it has participants, continues.

A critical, technical user can enter the same node from a generic RSRC client unaffiliated with the studio. They do not have the studio's ledger applied, so they see messages from people the studio had marked. Their bandwidth contribution helps the rest of the network equally. The studio cannot prevent them from accessing the node (does not own the node) — it can only exclude them from its ledger, which means players using the official client do not see them, but those using other GUIs do.

### 9.3 A community that wants to last

A regional collective, a book club, a mutual aid network, a group of friends that values its community — they want a space that lasts years, without paying Discord, without depending on a single person, without being trivially censorable.

They create a node. One member, or a rotating volunteer, runs a donor node on a five-dollar-per-month VPS. That VPS runs the daemon in pure relay mode: no microphone, no UI, nothing but forwarding. The node persists while the VPS exists, which costs sixty dollars a year.

As the community grows, other members run their own donor nodes. After a year, there are five distributed VPS maintaining the node. If one falls, the others continue. The community is now resilient: no individual member sustains it, no company could shut it down.

They maintain their own internal ledger — who has moderation power, what rules apply — signed by a committee of trusted members with multi-signature. They can additionally subscribe to community public ledgers for general protection (anti-spam, broad anti-abuse). If in five years the moderation committee changes, it reflects in the signed ledger, without affecting node operation.

### 9.4 A developer building a new application

A developer wants to build something new — a poetry-oriented social network, a collaborative tool for researchers, an indie music streaming service. Traditionally, this would mean serving infrastructure: AWS, authentication, moderation, scaling, growing costs.

She builds her application as a GUI on top of RSRC. Her users get communication, presence, file transfer, cryptographic identity — all from the protocol, without her having to implement any of it. Her work focuses on what makes her application unique: the interface, the specific features, the curated ledgers for her audience.

Her users can migrate between her GUI and others without losing access to the network — the network is not hers, it is the protocol's. But her GUI offers a distinctive experience: her ledgers, her UI conventions, her user community. If she abandons the project, the network continues, and her users can move to another similar GUI.

This changes the economic calculus of building communication software. The cost of entry is negligible compared to building infrastructure. Differentiation concentrates on product and community, not plumbing.

### 9.5 A user in a restrictive environment

Someone in a country that filters or blocks corporate communication services. RSRC traffic looks like normal HTTPS over UDP/443 — indistinguishable from web browsing. The phone operator or state firewall cannot block it without breaking the entire internet.

The user obtains a hash of a trusted channel through out-of-band means — paper passed in person, message in another app, mention in a conversation. They enter it into their RSRC client and join. They do not need a phone, email, or civil identity. Their PeerID is a cryptographic key generated locally.

If the specific GUI they were using is blocked by the state, they download a different GUI that speaks the same protocol. Their cryptographic identity travels with them (if they took backup precautions). Their access to the network continues.

The protection is not absolute — sustained traffic analysis by the operator could detect patterns — but the cost of doing so is much higher than the cost of blocking a centralized service, and for an attacker with limited resources, the attack ceases to be economical.

---

## 10. Related work

RSRC does not invent the field. It learns from and builds on decades of prior work. Comparisons are not competitive — they are acknowledgments to projects that demonstrated what works and what does not.

**Tor** demonstrated that onion routing is viable at scale and that a decentralized protocol can survive sustained pressure from powerful actors over decades. Its volunteer relay model is the direct inspiration for RSRC's donor nodes. However, Tor is optimized for anonymity, not low latency, and therefore does not work for live audio. RSRC trades strong anonymity for real-time usability.

**libp2p** and **IPFS** (from Protocol Labs) are the most mature modern implementations of DHT-based peer discovery and distributed Pub/Sub. Their algorithms (Kademlia, GossipSub) are direct references for RSRC's Protocol layer. If at some point it makes sense to reuse parts of their implementation rather than rewriting from scratch, that is a tactical decision to be made when the time comes to implement; RSRC's design does not depend on it.

**Veilid** (from Cult of the Dead Cow) is the contemporary project closest to RSRC in philosophy: decentralized protocol, no servers, focus on privacy, written in Rust. The main difference is structural: Veilid does not explicitly separate the five layers RSRC proposes, particularly the GUI layer as a soft policy layer. Veilid is worth studying as reference and possibly collaborating with its maintainers on common problems.

**Briar** demonstrated that peer-to-peer messaging over Tor works and that a strong threat model can coexist with acceptable user experience. Its academic work on privacy in distributed networks is directly relevant.

**Matrix** introduced modern federation to messaging, but its servers (homeservers) have real power over hosted users, which reintroduces centralization at the community level. RSRC takes that power away from the "node's server".

**Nostr** popularized the model of signed events over volunteer relays, with identity as cryptographic key. It has demonstrated that composable moderation (subscription to blocklists) scales socially. RSRC adopts that philosophy but with its own transport protocol instead of depending on opt-in relays.

**Bluesky** and the **AT Protocol** developed the most sophisticated composable moderation model in production, with labels curated by moderators external to providers. This is a direct reference for the Ledgers layer. Its limitation is that the rest of the stack (PDS servers, AppViews) remains centralized at each federation node.

**Yggdrasil** demonstrates how to build an overlay network with intelligent routing without central coordination. Its routing algorithm is relevant for RSRC's Protocol layer.

**WebRTC** is the industry standard for peer-to-peer audio and video in browsers. It is the foundation on which almost all modern video-calling services are built. RSRC aspires to be its decentralized successor in architecture — it does not compete on features, it complements on operating model. WebRTC without signaling servers does not work; RSRC operates without signaling servers by design.

**Filecoin** and other systems requiring verifiable proof of behavior are direct references for designing Proof of Relay. Adapting them to a real-time context with minimal computational cost is open work.

**Tox** is the lesson in what to avoid: a pure P2P project that did not carefully think through NAT traversal, discovery, or node heterogeneity, and therefore never scaled beyond niche use.

**SCION** and **Named Data Networking (NDN)** are academic attempts to redefine deeper layers of the network stack. RSRC operates above the existing transport layer rather than replacing it, but it shares the ambition of fundamentally rethinking how the network works.

What RSRC proposes that does not exist in any of the prior projects is **the explicit separation of five independent and composable layers, with the GUI as a distinct soft-policy layer**. That separation is not an incremental improvement on existing models — it is a different architecture.

---

## 11. Open problems

This section honestly lists problems the current design **does not solve**. They are open research and engineering work, not details to polish before implementing.

**Robust verification of Proof of Relay**. The preliminary formula described in 3.13 is vulnerable to collusion among cooperating nodes that sign false relays among themselves to mutually inflate their scores. It needs serious cryptographic review. There are precedents in academic literature but none adapt directly to the real-time case with low computational cost.

**Anti-eclipse selection**. Forced diversity in relay selection requires metrics (approximate geolocation, IP autonomous system, age) that are forgeable to some degree by determined attackers. Countermeasures exist but none are perfect.

**Mobile in background**. iOS and Android aggressively kill background network processes. How does a mobile user maintain identity and reputation if the daemon only runs when the app is in foreground? The options are: accept intermittent uptime as a mobile characteristic, delegate to an associated donor node, or use push notification mechanisms to occasionally wake the daemon.

**Channel recovery after depopulation**. If a persistent node ends with zero users and weeks later someone wants to "reopen" it, how is previous state recovered if the CRDTs were amnesic? Options are: accept that recovery means starting from zero, offer opt-in snapshots that some participants voluntarily save, or anchor state to donor nodes that persist. Each option has implications for privacy and for model simplicity.

**Robust bootstrap without soft centralization**. As discussed in 4.5, well-known seed nodes are a form of soft centralization. There are alternatives (local mDNS, peer exchange with previous instances, hashes shared out of band) but none cover the case of a completely new user on a completely unknown network. This is a fundamental problem of any decentralized network and has no clean solution.

**Long-term legal resilience of the "open protocol" stance**. Different jurisdictions are tightening regulations on encrypted communications. The "we are only a protocol" defense has practical limits, especially for primary maintainers. The strategy is to dissolve responsibility across layers (section 6.5), but that dissolution is not absolute.

**Network health metrics without centralization**. How do we collectively know if the network is healthy? Telemetry implies shared data that can be deanonymized. There are trade-offs between observability and privacy that the current design does not fully resolve.

**State convergence in multi-signature ledgers**. When a ledger is signed by M of N maintainers and the maintainers do not agree, which version is canonical? Consensus algorithms exist but introduce latency. The balance between latency and clear authority for ledgers is open work.

**Differentiating legitimate traffic from abuse at scale**. When millions of packets circulate through an institutional adopter's node, distinguishing legitimate traffic from denial-of-service attacks is nontrivial without sacrificing privacy or introducing filtering mechanisms that can be co-opted.

These problems will be tackled iteratively as the design matures. The explicit strategy is to **describe the problem honestly and advance**, not to wait for a theoretically perfect version.

---

## 12. Glossary

**CRDT** (Conflict-free Replicated Data Type) — data structure that automatically converges across multiple replicas without need for central coordination. Used for sub-channel state in RSRC.

**DAG** (Directed Acyclic Graph) — directed graph without cycles. RSRC uses "amnesic DAG" to denote a temporally validated data flow that does not persist.

**DHT** (Distributed Hash Table) — hash table distributed across many nodes, where each node stores only a portion of the key space. Used in RSRC for peer discovery and reputation.

**Ed25519** — elliptic-curve cryptographic signature scheme used for identities in RSRC.

**FEC** (Forward Error Correction) — encoding with redundancy that allows reconstructing lost data without retransmission.

**GUI** (Graphical User Interface) — in RSRC, any application that consumes the protocol and presents it to a user. Constitutes layer 4 of the model.

**Hole punching** — technique to establish direct connection between two nodes behind different NATs through coordination with a third node.

**Kademlia** — DHT algorithm based on XOR proximity between keys, widely used in P2P systems.

**Ledger** — file cryptographically signed describing rules, blocks, or reputation. Constitutes layer 3 of the RSRC model.

**MASQUE** — protocol (RFC 9298) for tunneling UDP over HTTP/3, making traffic appear as normal HTTPS.

**Asymmetric multipath** — transmission technique where fragments of the same packet travel through different routes and are reconstructed at the receiver.

**Node** — meeting point identified by a cryptographic hash. Constitutes layer 2 of the RSRC model. It is not a server.

**Opus** — low-latency audio codec used for voice in RSRC.

**PeerID** — unique identifier of a node, derived from the hash of its public key.

**Proof of Relay (PoR)** — cryptographic demonstration that a node correctly forwarded third-party packets. Basis of reputation in RSRC.

**Pub/Sub** (Publish-Subscribe) — messaging pattern where senders tag messages with topics and subscribers receive messages according to topics they subscribed to.

**QUIC** — transport protocol over UDP with integrated TLS 1.3 encryption and multiplexing without head-of-line blocking. Foundation of RSRC's transport.

**Sub-channel** — ephemeral grouping within a channel of a node, typically created by users for specific conversations.

**Sybil attack** — attack in which an actor creates multiple false identities to gain disproportionate influence in the network.

**Telemetry Gossip** — passive propagation of state metadata between neighboring nodes, embedded in regular packets.

---

*This document describes a design under development. Expect revisions as the model matures and is exposed to public scrutiny.*
