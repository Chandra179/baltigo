# Architecture and trust map

Baltigo is a Go terminal peer-to-peer chat and file-transfer program with a relay mode. Users run peers identified by libp2p keys; a relay provides circuit-relay connectivity, a private Kademlia DHT, and offline mailbox storage. The main local principal is the operator, who supplies identity/configuration through environment variables or `.env` and enters CLI commands. Remote principals are authenticated libp2p peers. The relay operator controls the relay allowlist and database. Protected resources are local message/contact history, received files, peer and relay availability, and message integrity/confidentiality.

The source uses Go 1.27.2, libp2p v0.50.0, its DHT and GossipSub packages, bbolt, and `x/crypto`. `main.go` selects peer or relay mode. Peer handlers register chat, receipt, and file streams; groups use GossipSub. Relay mode listens on configured TCP/QUIC addresses and starts a DHT server and mailbox. The repository documents libp2p, circuit relay v2, Kademlia, and GossipSub as protocol baselines; it does not provide an independent comparable implementation.

## Entry points and controls

- **Configuration and CLI:** `config/config.go` loads environment and optional `.env` values. Peer and relay identities, allowlists, file-size limit, database paths, and download directory are validated before use. `main.go` routes operator commands to peer functions. The audit treats the local operator as trusted and checks whether remote-derived values remain safe when displayed or stored.
- **Live chat and receipts:** `peer/protocol_chat.go` and `peer/receipt.go` read length-prefixed JSON streams. `peer/message.go` verifies claimed sender against the authenticated transport peer, recipient, timestamp, version, and signature. `access/access.go` filters inbound connections after peer identity is authenticated; an empty peer allowlist allows all. `peer/message.go` maintains an in-memory replay guard; `store/store.go` persists deduplication and message history.
- **Offline mailbox and relay:** `mailbox/server.go` applies the relay allowlist to the caller and to `put` recipients; `fetch` and `ack` are scoped to the authenticated caller. Blobs are size-limited and sealed for the recipient. Per-recipient count, recipient count, batch size, and TTL controls are source-visible. `relay/relay.go` refuses an empty allowlist in CLI `Run` unless `RELAY_OPEN=true`; relay listener reachability still depends on deployment networking.
- **Files:** `peer/file.go` verifies signed offers, sender allowlist and contact membership, file size, and a two-transfer concurrency cap. `safeFileName`, `os.Root`, exclusive `.part` creation, exact-size streaming, hashing, and no-replace commit confine received writes.
- **Groups:** `peer/group.go` derives a shared key/topic, caps message size, and checks allowlist, decryption, timestamp, and nonce replay before storage/callback. GossipSub author verification is supplied by the dependency and is described in source.
- **Wire and storage:** `wire/wire.go` rejects zero or oversized length-prefixed frames before allocation. `store/store.go` encrypts contact names and message entries with AEAD keyed from the identity secret and binds ciphertext to its owner key; peer IDs and replay metadata remain clear.
- **Build/release:** `Dockerfile` runs `go mod download` in its build stage and launches the relay image. There are no repository CI workflow, release-signing, or update files in the source inventory.

The principal security boundaries are the authenticated peer ID to application authorization transition, live versus queued message validation, relay mailbox caller/recipient scoping, group secret and author checks, sender-controlled file metadata to local filesystem operations, and untrusted message values to local display/storage. The standard coverage plan assigns units to these boundaries plus wire framing, DHT discovery, relay startup policy, and dependency/build inputs.

## Execution and prior coverage

The worktree is clean at commit `d51058569412755e3f9df3716e9b331d1d7868ed`. No compatible prior audit ledger was found in the configured audit and visualization locations. Existing tests cover access lists, wire framing, relay/mailbox, messages, groups, storage, file constraints, and CLI behavior. They start local libp2p peers and use temporary databases. The runner does not establish every required OS-enforced control (external network denial, target/toolchain read-only mounts, scratch-only writes, and explicit CPU/memory/process/file/disk/time limits), and no safe artifact-promotion facility is available. Therefore no target-controlled build, test, or fixture is run in this audit; any candidate needing local behavioral evidence remains `needs_validation` with a bounded local plan.

## Companion guidance selected

- `PROTOCOLS-RPC-AND-MESSAGING.md`: custom peer streams, identity binding, message framing, replay/delivery, GossipSub, and mailbox queue paths.
- `RESOURCE-EXHAUSTION-AND-AVAILABILITY.md`: remote message, group, and file inputs can create process memory, local disk, queue, and transfer-slot costs.
- `DATA-ISOLATION-AND-LIFECYCLE.md`: mailbox expiry/acknowledgment and owner-bound local message storage are lifecycle boundaries.
- `SUPPLY-CHAIN-AND-RELEASE.md`: module versions, Docker dependency download, and build inputs are source-visible supply-chain surfaces.
