# RSRC

**A new protocol for the decentralized internet, where every participant is the infrastructure.**

> A foundational design document. No code yet — this repository is the idea.
>
> [Whitepaper (English)](./WHITEPAPER.md) · [Whitepaper (Español)](./WHITEPAPER.es.md) · [License](./LICENSE)

---

## The premise

Every time you talk on Discord, send a message on TeamSpeak, or play with friends on a corporate platform, you depend on a company. That company sees who you are, who you talk to, when, how often, and from where. It can suspend your account, change the rules, sell your metadata, or disappear. The network exists because the company pays for servers; if it stops paying, the network stops.

This is not the internet that was promised. It is what we ended up with because no one built the alternative.

RSRC is an attempt to build it.

## What RSRC is

RSRC is an open protocol for real-time communication and shared digital presence — voice, video, chat, files, screen sharing, group streaming — that runs without central servers. Each participant is simultaneously a consumer and a piece of infrastructure. The more people join, the stronger the network becomes. There are no companies in the middle, no servers paying rent, no metadata harvesting, no terms of service changing overnight.

Communication is the first application. The deeper goal is to define a new protocol layer for decentralized networks — a foundation on which any kind of application can be built without dependency on a corporate intermediary. RSRC is meant to be to the next decade of the internet what P2P was to the early 2000s: a structural rethinking, not an incremental improvement.

This is a generational project. The expectation is years of conceptual refinement, then years of careful implementation. The aim is not a product launch; the aim is a protocol that lasts.

## Why this matters

The centralized model concentrates control, surveillance, and metadata in a small number of corporations whose incentives do not align with their users'. The classical peer-to-peer model collapses under real load because it ignores the heterogeneity of actual networks — phones with limited battery, residential connections behind NAT, uneven bandwidth between participants, users in restrictive jurisdictions.

RSRC takes a different path: **adaptive symbiotic routing**. The network adjusts to the real capacity of each node in real time. A phone on wifi gets treated differently from a fiber-connected desktop. A user behind CGNAT can still participate. A small donor node running on a five-dollar VPS can keep a community alive when its members are offline. None of this requires central coordination — it falls out of the protocol's mechanics.

## The architecture, briefly

RSRC is organized as five independent, composable layers. Each layer has a single job, and none of them tries to do another's work.

```
1. Protocol  — pure mechanics: hashes, keys, signatures, encrypted transport
2. Node      — a hash and nothing more, no owner after creation
3. Ledgers   — signed files of rules and reputation, hosted anywhere, opt-in
4. GUIs      — applications consuming the protocol, with their own policy
5. User      — final authority on which GUI to use, which ledgers to follow
```

The **protocol** is pure mechanics: hashes that identify nodes, cryptographic keys that identify participants, signed messages, encrypted transport. It has no opinions and no rules beyond mathematics.

The **node** is a hash and nothing more — a meeting point. After creation it has no owner. While anyone is connected to the hash, the node exists; if everyone leaves, the hash remains valid but dormant until someone returns.

The **ledgers** are signed files describing rules and reputation. They live anywhere — a Git repository, a public URL, a distributed file system. They are not owned by nodes; they are subscribable objects that anyone can follow, fork, or abandon. There are channel ledgers, personal ledgers, public ledgers maintained by communities, and ledgers suggested by GUIs.

The **GUIs** are the applications people actually use. Each GUI defines its own experience: which hashes it promotes, which ledgers it ships with, what policies it enforces on its users. A GUI is where curated experience lives. A user who dislikes a GUI's choices switches to another GUI that speaks the same protocol.

The **user** is the final authority. They choose which GUI to install, which ledgers to subscribe to, which hashes to visit, how to manage their cryptographic keys. The protocol guarantees this freedom structurally; no layer above can override it.

This separation matters because it solves a problem that has killed previous decentralized communication projects: the question of who is in charge. The answer in RSRC is — nobody, structurally. The protocol cannot be censored because it has no operator. A GUI can be pressured by a government or a court, but losing one GUI does not lose the network. A ledger can be abandoned, but its subscribers can fork or migrate. Pressure points exist at the application layer, where they belong, and they do not propagate downward.

## Use cases

These are the kinds of applications RSRC is designed to make possible. None of them work well today without depending on a centralized service.

### A group of friends playing online

Five friends launch a game and want voice chat. They share a hash — a link, a QR code, a copy-paste in their group chat — and join through any RSRC client. The five of them route each other's audio, balanced automatically by latency and battery. Nothing depends on a corporate platform. If a friend drops out, the others continue without interruption. When everyone leaves, the channel disappears. No subscription, no account, no servers.

### A game studio at scale

A studio operating something at the scale of a major multiplayer title embeds an RSRC client in their game. The hash of the studio's node is predefined in the client, transparent to the player. Six million simultaneous players become six million potential relays for each other. The studio publishes its own ledger — anti-cheat rules, anti-toxicity rules, account suspensions. Players using the official client subscribe to that ledger by default. Players joining the same node from a third-party RSRC client can still participate; they contribute bandwidth and benefit from the network, but live under their own ledger of choice. The studio gets infrastructure that costs them no servers; players get communication that does not depend on the studio's data center staying online. Both win, neither owns.

### A community that wants to outlast its members

A book club, a study group, a regional collective, a hobby network — they create a node and want it to survive when individual members are offline. One of them runs a donor node on a five-dollar-a-month VPS, in pure relay mode: no microphone, no UI, just a daemon helping the network. As long as that VPS exists, the node persists and new members can join via the hash. As the community grows, others contribute their own donor nodes; the network becomes redundant. No single failure kills it. No one owns it.

### A developer building a new application

A developer wants to build something — a new social platform, a collaborative whiteboard, a decentralized streaming service. Instead of paying for cloud infrastructure, building authentication, hiring moderators, and worrying about scale, they build their application as a GUI on top of RSRC. Their users get communication, presence, file sharing, identity — all from the protocol. The developer focuses on what makes their application distinct: the interface, the unique features, the curated ledgers. Their users can switch between this GUI and others without losing access to the network.

### A user in a restrictive environment

Someone in a country that filters or blocks corporate communication services. RSRC traffic looks like ordinary HTTPS over UDP/443, indistinguishable from web browsing. The user joins nodes via hashes obtained out of band — written on paper, shared in person, sent through another channel. Their participation does not require a phone number, an email, or any identifier tied to their real identity. If the GUI they use is blocked, they switch to another. The protocol survives because it has no operator and no domain to block.

## What RSRC does not pretend to be

RSRC is not Tor. It does not provide strong anonymity against adversaries with broad network visibility — traffic analysis, metadata correlation, and timing attacks remain possible against determined observers. RSRC defends content and the social graph at a reasonable level, but anyone who needs onion-routing-grade anonymity should layer Tor underneath.

RSRC is not a finished product. It is a design proposal in active conceptual development. The whitepaper documents what works in the model; it also documents, openly, the problems that are not yet solved. Sybil resistance against well-resourced attackers is the most prominent of these — no decentralized system has solved this without imposing significant cost, and RSRC does not pretend otherwise. The strategy is to raise the cost of attack and document the threat model honestly, not to promise perfect security.

RSRC is not a magic solution to the social problems of online communication. Spam, harassment, and abuse will exist on any open network; RSRC's answer is composable, subscribable moderation through ledgers, not a guarantee that bad behavior cannot happen.

## The state of this repository

This repository contains the protocol design, not its implementation. The implementation is a long-term effort — likely years of research and development before reaching a usable state. RSRC is positioned as a foundational protocol, not a startup; the goal is correctness and longevity, not time-to-market.

If you find this interesting, the place to start is the whitepaper. Read it carefully, disagree with it, find holes in it. The strongest contribution at this stage is sharp, honest critique — the kind that prevents a young design from calcifying around its first errors.

---

*RSRC — Red Simbiótica de Recursos Compartidos - Symbiotic Resource Sharing Network. Pronounced "resource".*
