# Pegion Protocol

**A Decentralized Messaging Protocol for Everyone**

*Version 0.2 • January 2026*

---

## Abstract

Pegion is a decentralized, end-to-end encrypted instant messaging protocol designed to provide strong privacy guarantees while remaining accessible to non-technical users. Unlike federated protocols such as Matrix or XMPP, Pegion distributes user communications across multiple independent relay servers without binding user identity to any single server. The protocol employs a novel fragmented public registry for username resolution, stream fragmentation to obscure recipient metadata, and epoch-based rendezvous mechanisms that prevent servers from correlating users with their communications. This whitepaper describes the protocol's architecture, the innovative username system, security model, and design decisions that achieve true decentralization without compromising privacy or usability.

---

## 1. Introduction

### 1.1 Motivation

Existing messaging systems fall into two categories: centralized platforms (WhatsApp, Telegram, Signal) that provide excellent user experience but require trusting a single provider, and decentralized protocols (Matrix, XMPP, Session) that offer independence but suffer from complexity, poor user experience, or impractical privacy mechanisms.

Pegion addresses this gap by designing a protocol that is:

- **Truly decentralized** without federation's single-server dependencies
- **Privacy-preserving** through metadata minimization and stream fragmentation
- **Simple enough** for anyone to use, without requiring technical knowledge
- **Resilient against Sybil attacks** through lightweight certificate authorities

### 1.2 Design Philosophy

Pegion is designed with the principle that privacy should not require sacrificing usability. While projects like Session pursue maximum anonymity through onion routing, Pegion targets *"software-unaware privacy"* — protecting users from mass surveillance and profiling without requiring them to understand technical concepts like Tor circuits or DHT routing.

The protocol aims to be as magical and transparent as centralized services while providing decentralization and privacy guarantees that centralized platforms cannot offer.

---

## 2. Core Architecture

### 2.1 Network Topology

Pegion operates on a peer-to-peer network of **relay servers** (also referred to as nodes or peers). These servers temporarily store and forward encrypted messages but do not permanently retain any user data. Clients connect to multiple relay servers simultaneously to send and receive messages.

Unlike federated protocols where users create accounts on specific servers, Pegion user identities are server-agnostic. A user's identity consists of a username with a cryptographically-derived discriminator (e.g., `alice#r64g`), similar to Discord's historical username system. This design ensures that users remain accessible as long as any relay servers are operational, providing true decentralization without single points of failure.

### 2.2 User Identity and Registration

#### Identity Structure

User identities in Pegion consist of:

- **Username:** A human-readable identifier chosen by the user (e.g., `alice`)
- **Discriminator:** A 4-character alphanumeric string derived from the user's public key (e.g., `#r64g`)
- **Public key:** A cryptographic identity for end-to-end encryption

#### Discriminator Derivation

The discriminator is deterministically derived from the public key:

```
discriminator = last_4_chars(base36_encode(sha256(public_key)))
```

This provides 1,679,616 possible discriminators (36^4), making collisions rare even for popular usernames. The discriminator serves as cryptographic proof of public key ownership.

#### Registration Process

When a user creates an account:

1. **Step 1:** User chooses username (e.g., `alice`)
2. **Step 2:** Client generates keypair and derives discriminator (e.g., `alice#r64g`)
3. **Step 3:** Client computes which registry fragment to announce to (see Section 2.3)
4. **Step 4:** Client solves proof-of-work challenge (30 seconds on modern hardware)
5. **Step 5:** Client announces registration claim to registry fragment
6. **Step 6:** Relay servers validate claim (signature, discriminator match, PoW, uniqueness)
7. **Step 7:** If valid and unique, servers broadcast confirmation; otherwise reject

If the username is already taken, the client automatically regenerates a new keypair (producing a different discriminator) and retries up to 3 times. If all attempts fail, the user is prompted to choose a different username.

### 2.3 Fragmented Public Registry

Pegion employs a novel **fragmented public registry** to resolve usernames to public keys without compromising privacy. The registry is distributed across multiple relay servers and partitioned into fragments.

#### Fragment Calculation

Each username deterministically maps to a registry fragment:

```
fragment = sha256(username) % num_fragments
```

Protocol version 1.0 uses 16 registry fragments, distributing the namespace evenly. As the network grows, the protocol can upgrade to 32, 64, or more fragments while maintaining backwards compatibility.

#### Versioned Scaling

The fragment system scales gracefully:

- **v1.0:** 16 fragments → suitable for ~100K-1M users
- **v1.5:** 32 fragments → suitable for ~1M-10M users
- **v2.0:** 64 fragments → suitable for ~10M+ users

During version transitions, clients supporting older versions continue to function correctly. New clients monitor additional fragments during the transition period to ensure complete registry coverage.

#### Registry Operation

When a registration claim is announced to a fragment:

- Relay servers validate the claim cryptographically
- Valid claims are added to the server's local registry
- Claims are broadcast to all clients subscribed to that fragment
- Subscribing clients update their local caches with the new username→pubkey mapping

#### On-Demand Registry Fetching

**Critical clarification:** Clients do **not** store all usernames in the network. Instead:

1. When Bob wants to message `alice#r64g`, his client computes: `fragment = sha256("alice#r64g") % 16`
2. Bob's client queries servers for registry fragment entries (e.g., fragment 9)
3. The server returns all usernames in that fragment
4. Bob's client caches these results locally
5. On subsequent queries, Bob's client asks: "Give me fragment 9 entries since [timestamp - random_offset]"
   - The random offset (e.g., 1-6 hours older than actual last fetch) prevents servers from linking queries to specific users
6. Server returns only new registrations since that timestamp

This approach means:
- Clients only fetch the specific fragments they need
- Registry queries are unlinkable to individual users (timestamp fuzzing)
- Bandwidth scales with actual usage, not network size
- Servers cannot determine which specific username a client is looking for (they only see fragment requests)

#### Privacy Properties

- **Registration anonymity:** Registry fragments typically have hundreds or thousands of subscribers. When a claim is announced, servers cannot determine which subscriber made the claim.
- **Lookup privacy:** Username→pubkey resolution requires querying servers, but timestamp fuzzing and fragment-based requests prevent servers from linking queries to specific users or determining lookup intent.
- **Pseudonymous identities:** Usernames are public knowledge (like Bitcoin addresses), but cryptographically pseudonymous. Servers cannot correlate usernames with IP addresses or communication patterns.

### 2.4 Message Objects

Pegion messages are structured as **objects** rather than simple plaintext. This extensible design allows the protocol to support various content types:

- **Text messages:** Standard UTF-8 encoded text
- **Group chat objects:** Messages with multiple recipients and group metadata
- **Story objects:** Ephemeral content with time-limited visibility
- **Attachment references:** Links to files uploaded to relay servers

For large attachments, clients upload files to a relay server and include the retrieval link in the message object. This prevents bandwidth waste from transmitting large files through multiple relays simultaneously.

---

## 3. Privacy Mechanisms

### 3.1 End-to-End Encryption

All message objects are encrypted using the Signal Protocol, ensuring that only intended recipients can decrypt message contents. Relay servers cannot read message payloads and serve only as temporary storage and forwarding infrastructure.

The protocol provides the following cryptographic guarantees:

- **Forward secrecy:** Compromising current encryption keys does not compromise past messages
- **Post-compromise security:** Session keys are regularly rotated to limit damage from key compromise
- **Sender authentication:** Recipients can cryptographically verify message authenticity

### 3.2 Metadata Protection Through Stream Fragmentation

While end-to-end encryption protects message content, relay servers could still observe metadata: which users are communicating, when messages are sent, and message frequency patterns. Pegion addresses this through **stream fragmentation**.

Each relay server maintains multiple **message streams**, identified by fragment numbers (e.g., fragments 1 through 32). When Alice and Bob establish a conversation, they agree on which relay servers to use and which fragment numbers to monitor on each server. When Alice sends a message:

- The message is sent to three relay servers simultaneously
- Each server places the message in the agreed-upon fragment stream
- Bob subscribes to those specific fragments on those servers
- Bob receives all messages in those fragments but can only decrypt his own

From the relay server's perspective, it cannot determine which messages in a fragment are intended for which subscribers. This obscures recipient identity and prevents correlation between IP addresses and user identities.

### 3.3 Dynamic Fragment Selection

Fragment selection balances two competing concerns:

- **Privacy:** Fragments should have enough traffic that individual messages cannot be correlated to subscribers
- **Bandwidth efficiency:** Fragments should not have excessive traffic that forces clients to download and attempt decryption of unnecessary messages

To achieve this balance, clients employ a deterministic algorithm that runs periodically (synchronized via UTC timestamps) to evaluate fragment selection:

- **Start low:** New conversations begin on low-numbered fragments (e.g., fragment 1)
- **Migrate up:** If a fragment becomes too crowded (exceeds message threshold), both clients automatically migrate to a higher-numbered fragment
- **Migrate down:** If a fragment has too little traffic (privacy risk from few users), clients migrate to a lower-numbered, busier fragment

Fragment thresholds are hardcoded in the protocol specification to ensure all compliant clients make identical decisions. During migration periods, clients temporarily listen to both old and new fragments and send messages to both with random delays, preventing timing analysis from revealing fragment switches.

### 3.4 Sender Anonymization

In addition to obscuring the recipient, Pegion minimizes sender metadata:

- **Encrypted sender identity:** The sender's user ID is encrypted within the message object, preventing relay servers from learning who sent a message
- **Multiple relay servers:** Messages are sent to three servers simultaneously, preventing any single server from building a complete communication graph
- **Decoy traffic:** Clients periodically send encrypted decoy messages to random fragments, making traffic analysis more difficult

While relay servers can observe that a specific IP address sent a message to a particular fragment, they cannot link this to a user identity or determine the intended recipient.

---

## 4. Protocol Operations

### 4.1 Conversation Initiation and Rendezvous

Pegion employs a sophisticated rendezvous mechanism that allows users to initiate conversations without revealing their identities to relay servers. The system uses epoch-based, public-key-derived fragment selection to establish initial contact.

#### Overview

When Bob wants to message Alice for the first time:

- Bob queries servers for Alice's public key (via fragmented registry lookup with timestamp fuzzing)
- Bob computes Alice's rendezvous fragments from her public key
- Bob sends an encrypted rendezvous request to those fragments
- Alice monitors her rendezvous fragments and decrypts Bob's request
- They complete the handshake and establish a conversation

#### Rendezvous Fragment Calculation

Each user's rendezvous fragments are derived deterministically from their public key and the current time epoch:

```
epoch = floor(utc_timestamp / 6_hours)

fragment_1 = sha256(pubkey + epoch + "salt1") % 32
fragment_2 = sha256(pubkey + epoch + "salt2") % 32
fragment_3 = sha256(pubkey + epoch + "salt3") % 32
```

This produces three rendezvous fragments (e.g., [7, 19, 24]) that change every 6 hours. Both Alice and any potential sender can compute the same fragments independently from Alice's public key.

#### Detailed Handshake Flow

**Phase 1: Registry lookup**

- Bob knows Alice's username `alice#r64g` (from QR code, friend, invitation link)
- Bob computes registry fragment: `sha256("alice#r64g") % 16 = 9`
- Bob queries servers: "Give me fragment 9 since [timestamp - random_offset]"
- Server returns usernames in fragment 9, including `alice#r64g → pubkey 04a1b2c3...`
- Bob caches this result locally

*Privacy property:* The timestamp is fuzzed (1-6 hours older than actual), preventing servers from linking this query to Bob's subsequent actions. Servers only see: "Someone requested fragment 9 updates."

**Phase 2: Compute rendezvous fragments**

- Bob computes Alice's current rendezvous fragments using the algorithm above
- Example result: fragments [7, 19, 24]
- Bob selects 3 relay servers from his address book

**Phase 3: Proof-of-work and message construction**

- Bob solves a proof-of-work challenge (10-30 seconds) to prevent spam
- Bob creates a rendezvous message encrypted with Alice's public key:

```json
{
  "encrypted_payload": encrypt_with_alice_pubkey({
    "from_pubkey": "bob_pubkey",
    "ephemeral_key": "bob_ephemeral_pubkey",
    "timestamp": "now()"
  }),
  "pow_nonce": "789012"
}
```

**Phase 4: Announce to rendezvous fragments**

- Bob sends the message to fragments [7, 19, 24] on his 3 chosen servers
- Total: 9 fragment streams receive the rendezvous request
- Relay servers store the message temporarily and broadcast to subscribers

*What servers observe:* Bob's IP sent an encrypted message to fragments [7, 19, 24]. Servers cannot determine the recipient, the sender's username, or the message purpose.

**Phase 5: Alice receives and decrypts**

- Alice preemptively subscribes to her rendezvous fragments when she comes online
- She computes: fragments [7, 19, 24] using the same algorithm Bob used
- Alice receives all messages posted to these fragments
- Alice attempts to decrypt each message with her private key
- Only Bob's message decrypts successfully, revealing his public key

*What servers observe:* Alice's IP is subscribed to fragments [7, 19, 24]. Servers cannot determine which message was intended for Alice or that Bob is messaging her.

**Phase 6: Complete Signal Protocol handshake**

- Alice responds with her ephemeral key, encrypted for Bob
- Both parties establish a Signal Protocol session
- They negotiate which relay servers and conversation fragments to use going forward
- Conversation fragments are different from rendezvous fragments, preventing correlation

#### Privacy Analysis

**Anonymity set:** Each set of three rendezvous fragments [7, 19, 24] is shared by multiple users. The probability that a random user monitors this exact combination is (1/32)³ ≈ 1/32,768. With 1 million users, approximately 30 users share the same fragment set, providing a reasonable anonymity set.

**Registry lookup unlinkability:** Servers see fragment requests with fuzzed timestamps, but cannot determine which specific username Bob is looking for or link the request to Bob's identity.

**No username correlation:** Relay servers never learn Alice's username during the rendezvous process. They only observe fragment numbers and IP addresses.

**Temporal privacy:** Rendezvous fragments rotate every 6 hours (epoch-based). Long-term traffic analysis becomes infeasible as users' fragments constantly change.

**Pre-subscription mitigation:** Alice subscribes to her rendezvous fragments when coming online, not in response to Bob's message. This prevents timing correlation attacks.

### 4.2 Message Delivery

After handshake completion, message delivery proceeds as follows:

- Alice encrypts her message object using the Signal Protocol session with Bob
- Alice sends the encrypted message to all three agreed-upon relay servers simultaneously
- Each server places the message in the appropriate conversation fragment stream
- Bob, subscribed to those fragments on those servers, receives the message alongside other messages in those fragments
- Bob attempts to decrypt all received messages; only the message from Alice successfully decrypts
- The relay servers retain the message for 30 days or until all subscribers have received it, whichever comes first

This multi-relay approach provides redundancy: if one or two servers become unavailable, messages still arrive through the remaining relays. Clients can replace unavailable servers through a similar negotiation process.

### 4.3 Server Discovery and Rotation

Clients maintain an address book of known relay servers, initially populated by a hardcoded list of bootstrap servers. Over time, clients discover additional servers through:

- **Peer exchange:** Relay servers share lists of other operational servers
- **User sharing:** During handshakes, users exchange server lists
- **Manual addition:** Advanced users can manually add trusted servers

Clients track server performance metrics locally (uptime, latency, message delivery success rate) and prioritize reliable servers in their rankings. Periodically, clients rotate their server selections to prevent any single server from building long-term communication profiles.

### 4.4 Server Load Balancing

Relay servers dynamically adjust their capacity based on resource availability. When a server approaches maximum load, it employs **server raiding**:

- The overloaded server signals to clients that it is at capacity
- Clients have a probability (e.g., 33%) of migrating to different servers
- Clients that choose to migrate select new servers from their address book, preferring underutilized servers
- This creates a natural influx of users to quieter servers, providing cover traffic for new servers joining the network

Servers adjust their maximum fragment number based on their capacity. A server handling high traffic might expand from 32 fragments to 64, while a lightly-loaded server might operate with only 16 fragments. This adjustment is transparent to clients, which observe fragment traffic levels and migrate accordingly. Importantly, clients measure server load directly by observing message volume in fragments, preventing servers from lying about their capacity.

---

## 5. Security Model

### 5.1 Threat Model

Pegion is designed to protect against the following adversaries:

- **Malicious relay servers:** Servers attempting to read message contents, identify users, or profile communication patterns
- **Network observers:** Adversaries monitoring network traffic to correlate users with their communications
- **Sybil attackers:** Malicious actors attempting to flood the network with fake relay servers to compromise anonymity
- **Spam and abuse:** Unsolicited messages or denial-of-service attacks against users or relay servers

Pegion does *not* protect against global passive adversaries capable of monitoring all network traffic in real-time and performing large-scale correlation attacks. Users requiring this level of protection should use systems with onion routing (e.g., Tor, Session).

### 5.2 Certificate Authority Model

To prevent Sybil attacks without requiring cryptocurrency or complex proof-of-work systems, Pegion implements a lightweight certificate authority model:

- **Root authority:** Initially operated by the protocol creator or a nonprofit foundation, holds root signing keys (multisig with 3-5 key holders)
- **Regional coordinators:** Trusted individuals or organizations vouched for by the root authority, responsible for approving server operators in their regions
- **Server operators:** Individuals running relay servers must obtain a certificate from a coordinator, requiring identity verification and agreement to relay faithfully
- **Revocation cascade:** If a coordinator is compromised or misbehaves, the root authority can revoke their certificate, automatically invalidating all servers they approved

Certificates include:

- Server operator identity (name, contact information)
- Server hostname and public key
- Expiration timestamp (certificates valid for 6-12 months)
- Signature chain from voucher to root authority

This model prevents Sybil attacks by making server creation expensive in terms of identity verification rather than computational resources. It does not centralize control over user communications — the authority cannot read messages, censor users, or observe communication patterns. Its sole function is to verify that server operators are accountable entities rather than anonymous attackers.

### 5.3 Proof-of-Work for Users

To prevent spam and denial-of-service attacks, clients must complete proof-of-work challenges when:

- **Registering a username:** Moderate difficulty (30 seconds on modern hardware) prevents mass username squatting
- **Initiating a conversation:** Moderate difficulty (10-30 seconds) prevents spam DM attacks
- **Sending messages:** Low difficulty (milliseconds) prevents DoS on relay servers

Proof-of-work difficulty is calibrated to be imperceptible for legitimate users but prohibitively expensive for mass spam operations. The PoW algorithm uses standard SHA-256 hashing to find nonces that produce hashes with a specified number of leading zeros.

### 5.4 Server Reputation

Clients maintain network health through reputation systems:

- **Client-side reputation:** Each client tracks reliability metrics for every server it interacts with (uptime, message delivery latency, delivery success rate)
- **Automatic removal:** Servers that consistently fail to relay messages correctly are automatically removed from client address books

New servers must earn reputation over time. Clients give newly discovered servers low initial priority and gradually increase their rankings as they prove reliable. Combined with certificate requirements and the natural user influx from server raids, this prevents both drive-by malicious servers and long-term Sybil attacks.

**Note:** Server-to-server verification is not implemented, as such systems are ineffective (servers could use datacenter IPs to create fake test accounts, or collude to validate each other). Client-observed behavior is the primary trust signal.

---

## 6. Implementation Considerations

### 6.1 Client Architecture

Reference clients should implement:

- **Multi-server connections:** Maintain persistent connections to 3-5 relay servers simultaneously
- **Registry cache:** Local database storing username→pubkey mappings for relevant fragments, with timestamp tracking for differential updates
- **Fragment subscription management:** Track rendezvous fragments and conversation fragments for all active conversations
- **Local message database:** Store message history locally with encryption at rest
- **Server address book:** Maintain and update list of known servers with reputation scores
- **Automatic fragment migration:** Run deterministic algorithm periodically to adjust fragment selections

### 6.2 Server Requirements

Relay servers should be relatively lightweight to operate, requiring:

- **Temporary storage:** Space to store messages for up to 30 days (typically several gigabytes per thousand active users)
- **Registry storage:** Local database of registered usernames (grows with network size)
- **Modest bandwidth:** Sufficient to relay messages for connected clients (scales with user count)
- **Reliable uptime:** Servers should maintain high availability to build reputation
- **Valid certificate:** Operator must obtain and renew certificates through the CA hierarchy

Server software should be open source, allowing community auditing and independent operation by anyone willing to obtain a certificate.

### 6.3 Device Migration and Backup

Because relay servers do not permanently store user data, device migration requires special consideration:

- **Local backup:** Clients should offer encrypted local backups of message history and cryptographic keys
- **Peer-to-peer migration:** When adding a new device, users can transfer data directly from their existing device via local network or secure peer-to-peer connection
- **Key synchronization:** Multi-device support requires synchronizing Signal Protocol session keys across devices, similar to Signal's linked devices feature

### 6.4 Bootstrap Process for New Clients

When a new client joins the network:

1. **Step 1:** Connect to bootstrap servers from hardcoded list
2. **Step 2:** Ready to query registry fragments on-demand when users initiate conversations
3. **Step 3:** Compute and subscribe to user's own rendezvous fragments
4. **Step 4:** Ready to send and receive messages

Unlike earlier descriptions, clients do **not** download the entire registry at bootstrap. They only fetch specific fragments as needed, maintaining a local cache with differential updates.

---

## 7. Future Extensions

While this whitepaper focuses on the core protocol for direct messaging, the message object architecture enables natural extensions:

### 7.1 Group Messaging

Group conversations can be implemented using the same relay and fragmentation mechanisms. Each group maintains a shared secret for fragment selection, and group messages are encrypted using Signal Protocol's group encryption schemes (e.g., Sender Keys or MLS).

### 7.2 Stories and Ephemeral Content

Story-style ephemeral content can be implemented as special message objects with expiration timestamps. Relay servers automatically delete expired stories, and clients enforce view-once semantics locally.

### 7.3 Large File Attachments

For files too large to transmit through multiple relays efficiently, clients can:

- Upload the encrypted file to a single relay server
- Include a retrieval link in the message object
- Recipients download the file directly from the hosting relay

This approach balances bandwidth efficiency with decentralization — files are temporarily hosted on servers but still encrypted end-to-end.

### 7.4 Voice and Video Calls

Real-time communications can leverage existing WebRTC protocols for peer-to-peer audio and video. Relay servers can facilitate NAT traversal (STUN/TURN functionality) without accessing call contents.

---

## 8. Conclusion

Pegion represents a pragmatic approach to decentralized messaging, balancing privacy, usability, and resilience. By combining proven cryptographic protocols (Signal Protocol) with novel techniques for metadata protection (stream fragmentation, fragmented public registry, epoch-based rendezvous), the protocol achieves strong privacy guarantees without requiring users to understand complex concepts like onion routing or blockchain consensus.

The key innovations—on-demand fragmented registry queries with timestamp fuzzing and public-key-derived rendezvous fragments—eliminate metadata leakage at critical points where other decentralized protocols reveal user communications. Username lookups are unlinkable to specific users, and conversation initiation happens through deterministic, epoch-rotating fragments that provide reasonable anonymity sets without requiring global network coordination.

The certificate authority model, while introducing a degree of centralized trust, prevents Sybil attacks without the complexity or environmental costs of proof-of-work cryptocurrencies. Importantly, this trust is limited — the authority can only verify server operator identity, not compromise user communications or censor individual users.

As implementation progresses, rigorous security auditing and real-world testing will be essential to validate these design choices. The ultimate goal is a messaging system that provides strong privacy protection by default while remaining as simple and intuitive to use as centralized alternatives.

---

## Appendix A: Terminology

- **Relay server / Node / Peer:** A server that temporarily stores and forwards encrypted messages
- **Registry fragment:** One of 16 (or 32, 64) partitions of the username registry, used to distribute registration announcements
- **Message fragment / Stream fragment:** A numbered message stream maintained by a relay server for ongoing conversations
- **Rendezvous fragment:** Fragments derived from a user's public key where they receive initial conversation requests
- **Epoch:** A 6-hour time period used to rotate rendezvous fragments
- **Discriminator:** A 4-character alphanumeric identifier derived from a user's public key
- **Message object:** A structured, encrypted data packet that can contain text, group chat metadata, story content, or attachment references
- **Server raiding:** A load-balancing mechanism where overloaded servers suggest clients migrate to other servers

---

## Appendix B: Comparison with Existing Protocols

| Feature | Pegion | Signal | Matrix | Session | Telegram |
|---------|--------|--------|--------|---------|----------|
| **Decentralized** | Yes | No | Federated | Yes | No |
| **E2EE by default** | Yes | Yes | Optional | Yes | Optional |
| **Metadata protection** | Strong | Moderate | Weak | Very strong | Weak |
| **Username lookup** | Fragment-based unlinkable | Central server | Federation | DHT | Central server |
| **User experience** | Simple | Simple | Complex | Moderate | Simple |
| **Server storage** | Temporary | Temporary | Permanent | Temporary | Permanent |
| **Sybil resistance** | Certificate CA | N/A | Server trust | Blockchain PoW | N/A |

---

## Appendix C: Acknowledgments

This protocol design draws inspiration from Signal Protocol (end-to-end encryption), BitTorrent (decentralized peer networks), Tor (anonymity principles), and Matrix (federation concepts). The fragmented public registry, stream fragmentation mechanism, and epoch-based rendezvous system are original contributions designed specifically to balance privacy and usability in a decentralized context.

---

## Appendix D: Contact and Contributions

Pegion is under active development. For questions, feedback, or to contribute to implementation:

- Protocol discussions and specification development
- Reference implementation in [language TBD]
- Security audits and cryptographic review

This whitepaper represents version 0.2 of the protocol design. As implementation and security analysis progress, the specification will evolve. Community feedback is essential to refining these mechanisms.
