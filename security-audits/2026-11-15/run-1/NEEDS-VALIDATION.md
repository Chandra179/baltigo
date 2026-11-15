# Needs validation

8 unique source-grounded leads remain unresolved. None is assigned severity or described as a confirmed vulnerability. Each lead has a specific blocker and bounded next step.

## 1. Mailbox limits permit a large aggregate payload

**Fingerprint:** `baltigo/mailbox/global-payload-budget`

A relay-authorized peer can store blobs for allowlisted recipients. The source limits each blob to 70 KiB, each recipient to 200 active messages, and the relay to 10,000 recipient buckets, but defines no aggregate byte quota. Those limits permit about 133.5 GiB of blob payload in the mailbox database, plus storage overhead. Whether this can exhaust a shared relay volume depends on the deployed RELAY_DB capacity and quota.

**Repository trace:**
- entrypoint: [mailbox/server.go:122](/home/koala/Work/baltigo/mailbox/server.go:122) — Accepts a request from a connected peer and passes the authenticated peer ID to the mailbox operation handler.
- propagation: [mailbox/server.go:141](/home/koala/Work/baltigo/mailbox/server.go:141) — Checks that the sender is allowed and, for put operations, that the recipient is also allowed before storing the blob.
- propagation: [mailbox/server.go:182](/home/koala/Work/baltigo/mailbox/server.go:182) — Rejects empty blobs and blobs over MaxBlob, then enforces MaxRecipients and MaxPerRecipient.
- sink: [mailbox/server.go:214](/home/koala/Work/baltigo/mailbox/server.go:214) — Persists the timestamp and blob without checking an aggregate database-byte quota.

**Source evidence:**
- [mailbox/server.go:29](/home/koala/Work/baltigo/mailbox/server.go:29) — MaxBlob is 70 KiB; MaxPerRecipient is 200; MaxRecipients is 10,000; messages have a seven-day TTL.
- [mailbox/server.go:190](/home/koala/Work/baltigo/mailbox/server.go:190) — Admission limits recipient buckets, but has no aggregate byte-accounting check.
- [mailbox/server.go:205](/home/koala/Work/baltigo/mailbox/server.go:205) — Admission limits active messages per recipient, not total stored bytes across recipients.
- [mailbox/server.go:214](/home/koala/Work/baltigo/mailbox/server.go:214) — The accepted blob is persisted in the bbolt database.
- [mailbox/server.go:262](/home/koala/Work/baltigo/mailbox/server.go:262) — Expired messages are pruned hourly, so storage is bounded by the configured count, size, and retention limits rather than unbounded accumulation.
- [relay/relay.go:86](/home/koala/Work/baltigo/relay/relay.go:86) — An empty relay allowlist is permitted only when RELAY_OPEN is enabled.
- [README.md:109](/home/koala/Work/baltigo/README.md:109) — The documentation says the relay allowlist governs mailbox use and describes RELAY_OPEN as allowing anyone to use it.
- [README.md:115](/home/koala/Work/baltigo/README.md:115) — RELAY_DB selects the mailbox database path, but the repository does not specify its deployed filesystem capacity or quota.

**Exact blocker:**
- The deployed RELAY_DB volume's available capacity and enforced quota are not visible in the repository, so the source alone cannot establish that the allowed mailbox payload will exhaust a shared resource.

**Owner-observed deployment plan:**
Have the relay owner inspect the actual RELAY_DB filesystem or volume quota and available capacity, including any container or host-level limits, and compare that enforced bound with the source maximum of 10,000 × 200 × 70 KiB (about 133.5 GiB of payload). Confirm whether mailbox writers include untrusted peers under the deployed allowlist or open-relay configuration. Do not send audit traffic to the deployment.

## 2. Rendezvous discovery may be vulnerable to DHT provider censorship

**Fingerprint:** `baltigo:dht:public-rendezvous-provider-censorship`

Baltigo runs a custom-prefix Kademlia DHT and uses provider records for peer discovery. A controlled DHT participant might suppress honest results for a rendezvous key through Sybil placement, but the repository and review did not establish that effect with the pinned dependency. If it occurs, users may fail to discover honest peers.

**Repository trace:**
- entrypoint: [relay/relay.go:52](/home/koala/Work/baltigo/relay/relay.go:52) — Starts a server-mode DHT with Baltigo’s custom protocol prefix; source shows no application allowlist at this DHT construction point.
- propagation: [peer/dht.go:24](/home/koala/Work/baltigo/peer/dht.go:24) — Creates a client DHT with the same custom prefix and the configured relay as bootstrap peer.
- propagation: [peer/dht.go:54](/home/koala/Work/baltigo/peer/dht.go:54) — Wraps the DHT in RoutingDiscovery for provider-based rendezvous.
- sink: [main.go:426](/home/koala/Work/baltigo/main.go:426) — Uses FindPeers results for the ChatProtocol rendezvous key; returned peer addresses are added to the peerstore.

**Source evidence:**
- [relay/relay.go:52](/home/koala/Work/baltigo/relay/relay.go:52) — The relay serves a DHT in server mode using the Baltigo protocol prefix.
- [peer/dht.go:24](/home/koala/Work/baltigo/peer/dht.go:24) — Peer DHT clients use the same custom prefix and bootstrap from the relay.
- [peer/dht.go:60](/home/koala/Work/baltigo/peer/dht.go:60) — AdvertiseHost delegates to RoutingDiscovery.Advertise.
- [main.go:426](/home/koala/Work/baltigo/main.go:426) — The CLI retrieves peers through RoutingDiscovery.FindPeers.
- [main.go:438](/home/koala/Work/baltigo/main.go:438) — Addresses from returned discovery records are added to the peerstore.
- [go.mod:9](/home/koala/Work/baltigo/go.mod:9) — The project pins github.com/libp2p/go-libp2p-kad-dht v0.42.2; advisory metadata differs on whether this version is affected.

**Exact blocker:**
- The cited GitHub advisory limits affected versions to <=0.20.0, while Go Vulnerability Database GO-2024-3218 lists all versions with no known fix. The pinned v0.42.2 version therefore cannot be classified from those advisory entries alone.
- No bounded isolated check established whether a controlled peer can suppress honest providers for Baltigo’s rendezvous key using the pinned dependency. The available runner lacks the required OS-enforced execution and artifact-promotion controls.
- The repository does not establish whether deployment ingress restricts participation in the /baltigo DHT to intended peers. Do not infer that relay reservation ACLs also authorize DHT participation.

**Bounded local plan:**
When the required sandbox is available, run a small offline loopback fixture using the pinned dependency, the /baltigo prefix, one fixed dummy rendezvous key, and a bounded set of dummy peers/provider records. Check whether the controlled peer can cause the honest provider to be absent from FindPeers results; stop at that result and do not test against a deployed DHT.

**Owner-observed deployment plan:**
Have the relay operator inspect the deployed listener and ingress policy to determine which peers can speak the /baltigo DHT protocol, separately from who may reserve or use relay circuits. Do not probe the deployed service.

## 3. Slow authorized file transfers may occupy all receive slots

**Fingerprint:** `baltigo:file-transfer:slow-reader-holds-slots`

An allowlisted peer with a saved contact can start a file transfer that occupies one of the receiver’s two slots. Each read refreshes a 30-second idle deadline, with no source-visible total transfer deadline or minimum rate. Two such transfers may cause another valid contact’s offer to be refused as busy. The size cap limits bytes per transfer, but the cross-contact availability effect has not been observed in a bounded local fixture.

**Repository trace:**
- entrypoint: [peer/file.go:173](/home/koala/Work/baltigo/peer/file.go:173) — Registers the incoming FileProtocol stream handler.
- propagation: [peer/file.go:197](/home/koala/Work/baltigo/peer/file.go:197) — Reads an offer and proceeds only after signature, allowlist, saved-contact, and file-size checks.
- propagation: [peer/file.go:220](/home/koala/Work/baltigo/peer/file.go:220) — Reserves one of two shared receive slots for the accepted transfer.
- propagation: [peer/file.go:254](/home/koala/Work/baltigo/peer/file.go:254) — Keeps the receive operation active while it copies the offered byte count.
- propagation: [peer/file.go:145](/home/koala/Work/baltigo/peer/file.go:145) — Refreshes the read deadline to 30 seconds on each read, without imposing a total transfer deadline.
- sink: [peer/file.go:223](/home/koala/Work/baltigo/peer/file.go:223) — A further valid offer is refused while both slots remain occupied.

**Source evidence:**
- [peer/file.go:37](/home/koala/Work/baltigo/peer/file.go:37) — The default maximum file size is 100 MiB, bounding bytes per accepted transfer.
- [peer/file.go:40](/home/koala/Work/baltigo/peer/file.go:40) — The receiver has two concurrent transfer slots.
- [peer/file.go:42](/home/koala/Work/baltigo/peer/file.go:42) — The idle timeout is 30 seconds.
- [peer/file.go:144](/home/koala/Work/baltigo/peer/file.go:144) — Each read refreshes the stream deadline.
- [peer/file.go:204](/home/koala/Work/baltigo/peer/file.go:204) — The offer is checked against the authenticated remote identity and local recipient.
- [peer/file.go:207](/home/koala/Work/baltigo/peer/file.go:207) — The sender must pass the receiver’s allowlist.
- [peer/file.go:210](/home/koala/Work/baltigo/peer/file.go:210) — The sender must also be present in the receiver’s saved contacts.
- [peer/file.go:216](/home/koala/Work/baltigo/peer/file.go:216) — Oversized offers are refused before a receive slot is reserved.
- [peer/file.go:221](/home/koala/Work/baltigo/peer/file.go:221) — The reserved slot is released when receiveFile returns.
- [peer/file.go:254](/home/koala/Work/baltigo/peer/file.go:254) — The slot remains held during the body copy.
- [peer/file.go:223](/home/koala/Work/baltigo/peer/file.go:223) — An offer arriving when both slots are occupied receives a busy refusal.
- [peer/file_test.go:120](/home/koala/Work/baltigo/peer/file_test.go:120) — Existing tests cover contact and size refusals, but not slow concurrent transfers or slot exhaustion.

**Exact blocker:**
- The source establishes slot reservation, deadline refresh, and the busy branch, but the runner lacks the required OS-enforced sandbox controls, so the two-stream retention and third-offer result were not observed with the pinned libp2p transport. Target tests were not run.

**Bounded local plan:**
In an offline, resource-limited sandbox, use three dummy peers and a receiver configured to allow all three and save them as contacts. Have two peers send valid signed offers for tiny harmless files and trickle bytes at intervals below the 30-second idle timeout. While both transfers are incomplete, send a third valid offer and observe whether it receives the busy refusal. Stop at that result, then cancel the streams and remove scratch files; use no deployed peers or external network.

## 4. Accepted messages can accumulate in the peer database

**Fingerprint:** `baltigo:group-history:unbounded-persistent-growth`

Distinct valid chat or group messages are appended to the local bbolt database without a source-visible aggregate size or entry limit. History read limits do not prune stored entries. The separate seen-message bucket adds a record for each distinct message and prunes expired entries only when the store opens. This establishes a path to PEER_DB growth, but the actual availability impact depends on the database volume capacity and the product’s intended retention policy.

**Repository trace:**
- entrypoint: [peer/protocol_chat.go:40](/home/koala/Work/baltigo/peer/protocol_chat.go:40) — Reads a remote chat frame before signature and replay checks.
- propagation: [peer/protocol_chat.go:46](/home/koala/Work/baltigo/peer/protocol_chat.go:46) — Accepts the message only if its signature, sender, recipient, and timestamp verify.
- propagation: [peer/peer.go:112](/home/koala/Work/baltigo/peer/peer.go:112) — Passes the accepted message to Store.AppendMessage.
- propagation: [store/store.go:305](/home/koala/Work/baltigo/store/store.go:305) — Allocates a new sequence key and seals each entry without a count or byte cap.
- sink: [store/store.go:323](/home/koala/Work/baltigo/store/store.go:323) — Persists the entry in bbolt without pruning older history.

**Source evidence:**
- [peer/protocol_chat.go:66](/home/koala/Work/baltigo/peer/protocol_chat.go:66) — Accepted direct messages are recorded after signature and replay checks.
- [peer/group.go:274](/home/koala/Work/baltigo/peer/group.go:274) — Group messages require an allowed sender; decryption also requires knowledge of the group secret.
- [peer/group.go:293](/home/koala/Work/baltigo/peer/group.go:293) — Each accepted group message is appended to persistent group history.
- [store/store.go:300](/home/koala/Work/baltigo/store/store.go:300) — AppendGroupMessage uses the same appendEntry persistence path as direct history.
- [store/store.go:310](/home/koala/Work/baltigo/store/store.go:310) — appendEntry creates or reuses the conversation bucket, allocates a sequence, seals the record, and writes it.
- [store/store.go:342](/home/koala/Work/baltigo/store/store.go:342) — History retrieval reads a limited number of records but does not delete older records.
- [store/store.go:122](/home/koala/Work/baltigo/store/store.go:122) — MarkSeen creates a persistent key for each previously unseen sender and sequence pair.
- [store/store.go:116](/home/koala/Work/baltigo/store/store.go:116) — Expired seen-message entries are pruned when a Store is opened.
- [store/store.go:138](/home/koala/Work/baltigo/store/store.go:138) — The seen-message pruning routine is separate from message appends and is not invoked by MarkSeen.
- [peer/protocol_chat.go:24](/home/koala/Work/baltigo/peer/protocol_chat.go:24) — Direct chat frames are capped at 64 KiB, bounding each message but not aggregate history.

**Exact blocker:**
- The PEER_DB volume’s enforced capacity and the application’s intended history-retention policy are not specified in the repository, so the source trace alone cannot establish whether accepted messages can exhaust a resource outside the user’s intended storage allocation.
- The required OS-enforced sandbox controls are unavailable, so a bounded fixture confirming persisted growth was not run.

**Bounded local plan:**
In an offline scratch-only sandbox, create a temporary dummy Store, append a small fixed number of valid-size direct and group entries and distinct seen-message keys, then compare entry counts and database size. Stop after confirming the expected writes; do not generate load.

**Owner-observed deployment plan:**
Have the application owner inspect the PEER_DB filesystem or volume quota and current capacity, and confirm the intended retention/deletion policy for direct history, group history, and seen-message records. Do not send audit traffic to a deployed peer.

## 5. Fresh group messages trigger repeated nonce-cache scans

**Fingerprint:** `baltigo:group:nonce-cache-sweep-amplification`

A peer on the recipient’s allowlist that knows the group secret can send distinct, valid messages. Once the nonce cache contains more than 4,096 entries, each new message scans the cache and removes only entries older than 15 minutes before adding its nonce. The group consumer handles messages sequentially, so these scans delay processing for that group. Whether the resulting delay is security-relevant has not been measured.

**Repository trace:**
- entrypoint: [peer/group.go:257](/home/koala/Work/baltigo/peer/group.go:257) — Reads group subscription messages in a sequential loop and passes each remote message to the handler.
- propagation: [peer/group.go:273](/home/koala/Work/baltigo/peer/group.go:273) — Accepts only allowlisted senders, then decrypts the message and checks its version, nonempty text, and timestamp.
- propagation: [peer/group.go:288](/home/koala/Work/baltigo/peer/group.go:288) — Calls the nonce-cache check for each accepted message with a distinct nonce.
- sink: [peer/group.go:110](/home/koala/Work/baltigo/peer/group.go:110) — When the cache already exceeds 4,096 entries, scans every entry and removes only those older than the 15-minute window before adding the new nonce.

**Source evidence:**
- [peer/group.go:30](/home/koala/Work/baltigo/peer/group.go:30) — The nonce-cache retention window is 15 minutes.
- [peer/group.go:57](/home/koala/Work/baltigo/peer/group.go:57) — Each joined group owns a nonce map protected by a mutex.
- [peer/group.go:96](/home/koala/Work/baltigo/peer/group.go:96) — A ciphertext must authenticate under the group AEAD before its nonce is returned for replay checking.
- [peer/group.go:110](/home/koala/Work/baltigo/peer/group.go:110) — The cache is scanned in full once its size exceeds 4,096; unexpired entries remain.
- [peer/group.go:120](/home/koala/Work/baltigo/peer/group.go:120) — Each new nonce is added to the cache without a cardinality cap.
- [peer/group.go:130](/home/koala/Work/baltigo/peer/group.go:130) — GossipSub is configured with a 64 KiB maximum message size.
- [peer/group.go:150](/home/koala/Work/baltigo/peer/group.go:150) — Joining a group derives the topic and encryption key from the group name and shared secret.
- [peer/group.go:273](/home/koala/Work/baltigo/peer/group.go:273) — The handler enforces the sender allowlist before decrypting and processing a group message.
- [peer/group.go:285](/home/koala/Work/baltigo/peer/group.go:285) — Messages outside the five-minute clock-skew window are rejected before the cache scan.
- [peer/group.go:257](/home/koala/Work/baltigo/peer/group.go:257) — The group consumer handles subscription messages sequentially, so a cache scan delays processing of subsequent messages for that group.

**Exact blocker:**
- The source establishes repeated full-map scans, but their effect on a recipient’s group-message processing is unmeasured. The available runner does not provide the required OS-enforced network denial, empty allowlisted environment, read-only target and toolchain, scratch-only writes, explicit resource and time limits, or safe artifact-promotion controls, so no target code or fixture was run.

**Bounded local plan:**
In an approved offline sandbox with explicit low resource and time limits, use a dummy allowed peer and group secret to deliver a bounded sequence of distinct valid messages beyond the 4,096-entry threshold. Measure per-message handler latency and whether a subsequent benign group message is delayed or dropped; stop once the bounded effect is observed. Do not use deployed peers or external networking.

## 6. Replay guard retains entries for inactive peers

**Fingerprint:** `baltigo:peer:replay-guard-retains-inactive-senders`

Each verified chat message creates an entry keyed by the authenticated sender ID. Cleanup removes expired sequence numbers only within a sender’s inner map; it never removes the outer peer-ID entry. With an empty peer allowlist, inbound peers are allowed, so distinct senders may grow this map for the life of the process. The resulting memory impact and practical reachability have not been measured.

**Repository trace:**
- entrypoint: [peer/protocol_chat.go:40](/home/koala/Work/baltigo/peer/protocol_chat.go:40) — Reads a message from a connected remote peer.
- propagation: [peer/protocol_chat.go:46](/home/koala/Work/baltigo/peer/protocol_chat.go:46) — Verifies the message against the authenticated sender, local recipient, and timestamp before accepting it.
- propagation: [peer/protocol_chat.go:51](/home/koala/Work/baltigo/peer/protocol_chat.go:51) — Passes the authenticated remote peer ID and sequence number to the replay guard.
- sink: [peer/message.go:138](/home/koala/Work/baltigo/peer/message.go:138) — Creates and retains an outer map entry for each new peer ID; cleanup only deletes expired sequence numbers from an inner map.

**Source evidence:**
- [peer/message.go:125](/home/koala/Work/baltigo/peer/message.go:125) — Replay state is keyed first by peer ID, then by sequence number.
- [peer/message.go:132](/home/koala/Work/baltigo/peer/message.go:132) — Every accepted message looks up or creates its sender's inner map.
- [peer/message.go:140](/home/koala/Work/baltigo/peer/message.go:140) — Expiration cleanup runs only when that sender's inner map exceeds 256 entries.
- [peer/message.go:141](/home/koala/Work/baltigo/peer/message.go:141) — Cleanup iterates and deletes expired entries from the inner map but does not remove the outer peer-ID key.
- [peer/message.go:150](/home/koala/Work/baltigo/peer/message.go:150) — A new sequence number is retained with the current time.
- [peer/protocol_chat.go:46](/home/koala/Work/baltigo/peer/protocol_chat.go:46) — Messages must pass sender, recipient, signature, and timestamp verification before reaching the replay guard.
- [access/access.go:44](/home/koala/Work/baltigo/access/access.go:44) — An empty peer allowlist allows every peer.
- [access/access.go:73](/home/koala/Work/baltigo/access/access.go:73) — The connection gater applies the allowlist to inbound connections; outbound dials are left to the user.

**Exact blocker:**
- The source shows process-lifetime outer-map retention, but the required isolated run was not available to measure retained entries or memory impact. Practical reachability also depends on the deployed PEER_ALLOWLIST, inbound connectivity, and process resource limits.

**Bounded local plan:**
In an approved offline sandbox, use a bounded unit harness with a small fixed set of dummy peer IDs. Accept one message per ID, advance time beyond replayRetention, then accept one new message and inspect whether the expired senders' outer map entries remain. Measure only the bounded allocation/count needed to assess impact, and stop there. Do not use deployed peers or external networking.

**Owner-observed deployment plan:**
Have the operator inspect whether PEER_ALLOWLIST is empty, whether the peer accepts inbound connections from unlisted identities, and what memory limits contain the process. Do not send audit traffic to the deployed peer.

## 7. DHT provider records may accumulate in relay memory

**Fingerprint:** `baltigo:relay:dht-provider-store-growth`

The relay starts the pinned DHT dependency without configuring a custom datastore or aggregate provider-record quota. In that dependency, provider records for distinct keys are stored in the default in-memory datastore and expire after 48 hours, with hourly cleanup. A reachable DHT participant may therefore retain many records during that window. Whether this creates meaningful resource pressure depends on deployment reachability and memory limits.

**Repository trace:**
- entrypoint: [relay/relay.go:36](/home/koala/Work/baltigo/relay/relay.go:36) — Creates the host listening on the configured relay addresses; the relay starts the DHT on this host.
- sink: [relay/relay.go:52](/home/koala/Work/baltigo/relay/relay.go:52) — Starts the server-mode DHT without custom datastore, provider-manager, or aggregate storage quota options.

**Source evidence:**
- [relay/relay.go:52](/home/koala/Work/baltigo/relay/relay.go:52) — The relay constructs the DHT without application-supplied datastore, provider quota, or provider-manager options.
- [go.mod:9](/home/koala/Work/baltigo/go.mod:9) — Pins go-libp2p-kad-dht v0.42.2; that version’s reviewed defaults use an in-memory provider datastore with 48-hour record validity and hourly cleanup.

**Exact blocker:**
- The repository does not establish whether unlisted peers can reach the relay’s /baltigo DHT listener in deployment or what memory limit applies to the relay process, so meaningful shared-resource impact is unverified.
- No isolated DHT fixture was run because the available runner lacks the required OS-enforced network, environment, filesystem, resource-limit, and artifact-promotion controls.

**Bounded local plan:**
In an approved offline sandbox, use a dummy DHT server and peer to submit at most 16 valid provider records for distinct keys. Observe whether the records are admitted and retained until expiry, then stop; do not test against a deployed DHT or generate load.

**Owner-observed deployment plan:**
Have the relay owner inspect the deployed listener and ingress rules for /baltigo DHT participation, separately from relay-circuit ACLs, and confirm the relay process’s enforced memory limit. Do not send audit traffic to the deployed service.

## 8. Remote-controlled text reaches CLI output without terminal-safe encoding

**Fingerprint:** `baltigo:terminal:remote-message-control-codes`

Verified remote message text is printed directly by the CLI; related paths also print remote protocol metadata, error strings, and received filenames. Fixed format strings prevent format-string injection, and the filename sanitizer removes Cc controls but retains some Unicode format characters. A terminal-specific display effect has not been verified, so this does not establish command execution or another stronger outcome.

**Repository trace:**
- entrypoint: [peer/protocol_chat.go:40](/home/koala/Work/baltigo/peer/protocol_chat.go:40) — Reads a framed message from the authenticated remote peer.
- propagation: [peer/protocol_chat.go:46](/home/koala/Work/baltigo/peer/protocol_chat.go:46) — Verifies the message signature, sender, recipient, and timestamp; the message text is not visibly escaped for terminal output.
- propagation: [peer/protocol_chat.go:69](/home/koala/Work/baltigo/peer/protocol_chat.go:69) — Passes the verified message text to the CLI callback.
- sink: [main.go:66](/home/koala/Work/baltigo/main.go:66) — Prints the remote text directly through a fixed fmt.Printf format string.

**Source evidence:**
- [peer/protocol_chat.go:24](/home/koala/Work/baltigo/peer/protocol_chat.go:24) — Direct chat frames are capped at 64 KiB, but the size cap does not escape terminal control characters.
- [peer/group.go:298](/home/koala/Work/baltigo/peer/group.go:298) — Accepted group text is passed to the OnGroupMessage callback.
- [main.go:72](/home/koala/Work/baltigo/main.go:72) — The group callback prints the remote message text directly.
- [main.go:186](/home/koala/Work/baltigo/main.go:186) — Direct-message history prints stored entry text without visible terminal escaping.
- [main.go:300](/home/koala/Work/baltigo/main.go:300) — Group history prints stored entry text without visible terminal escaping.
- [main.go:406](/home/koala/Work/baltigo/main.go:406) — Remote protocol metadata is printed directly after connecting.
- [main.go:518](/home/koala/Work/baltigo/main.go:518) — Peerstore addresses, which can include remotely discovered address data, are printed directly.
- [peer/file.go:110](/home/koala/Work/baltigo/peer/file.go:110) — safeFileName removes Unicode Cc controls and path separators but preserves other runes, including Unicode Cf format characters.
- [peer/file.go:274](/home/koala/Work/baltigo/peer/file.go:274) — An accepted filename is included in the path passed to the OnFile callback.
- [main.go:69](/home/koala/Work/baltigo/main.go:69) — The OnFile callback prints the path containing the accepted filename.
- [peer/file.go:388](/home/koala/Work/baltigo/peer/file.go:388) — A remote file refusal reason is included in an error string.
- [mailbox/client.go:37](/home/koala/Work/baltigo/mailbox/client.go:37) — A mailbox response error is turned into an error string without terminal encoding.

**Exact blocker:**
- No isolated PTY check established how the supported operator terminal displays ANSI control sequences or retained Unicode format characters. The available runner lacks the required OS-enforced network denial, empty allowlisted environment, read-only target and toolchain, scratch-only writes, explicit resource and time limits, and safe artifact-promotion controls, so target code and fixtures were not run.

**Bounded local plan:**
When the required sandbox is available, use an offline PTY fixture with harmless dummy message text containing a bounded ANSI cursor or visibility control, plus harmless filenames containing U+202E or U+200B. Exercise the actual message, history, and OnFile formatting paths and compare the terminal display with the literal input. Stop after observing whether the display changes or reorders characters; use no live peers or executable file contents.
