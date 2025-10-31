# System Patterns — Amprok Architecture

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│ User (Desktop)                                              │
├─────────────────────────────────────────────────────────────┤
│ React 18 + TypeScript (UI)                                  │
│ Tauri Bridge (IPC)                                          │
│ Rust Crates (crypto, cache, I/O)                            │
└───────────────┬──────────────────────────────────────────────┘
                │ WebSocket / QUIC
┌───────────────▼──────────────────────────────────────────────┐
│ Backend Services                                            │
├──────────────────────────────────────────────────────────────┤
│ Gateway (Go)           → WebSocket termination, auth        │
│ Messaging (Elixir)     → BEAM pub/sub, presence            │
│ Guilds & Roles (Go)    → Channel management, ACLs          │
│ Voice SFU (Rust/Go)    → Pion / webrtc-rs                  │
│ Search (Meili/Elastic) → Per-channel full-text search      │
│ Analytics (ClickHouse) → Metrics, moderation               │
└───────────────┬──────────────────────────────────────────────┘
                │
┌───────────────▼──────────────────────────────────────────────┐
│ Storage & Queues                                            │
├──────────────────────────────────────────────────────────────┤
│ Postgres (primary DB)  → Users, guilds, channels, roles    │
│ Redis (cache/queue)    → Message ordering, presence cache  │
│ S3 / MinIO (blob)      → File uploads, attachments         │
│ NATS → Kafka (events)  → Message streams, fan-out          │
└──────────────────────────────────────────────────────────────┘
```

## Realtime Path

1. **User types message** → Client optimistically updates UI
2. **Tauri IPC → WebSocket** → Gateway validates auth
3. **Gateway → Messaging Service** → BEAM pub/sub broadcasts
4. **Event Bus (NATS/Kafka)** → Ordered message stream
5. **Subscribers notified** → Receive via WebSocket
6. **React Query invalidates** → UI updates with server ACK

**Latency Budget**: Client→Gateway (10 ms) + Processing (30 ms) + BEAM pub/sub (20 ms) + Client receive (20 ms) = ~80 ms ✓

## Key Design Decisions

### 1. Tauri + React for Frontend
- **Why**: Native executable, <100 MB footprint, WebRTC + system APIs available
- **Trade-off**: Tauri has smaller ecosystem vs. Electron, but safety >> features
- **Pattern**: React Query for server state, Zustand for local state

### 2. BEAM (Elixir) for Realtime Messaging
- **Why**: Lightweight processes, hot code reload, built-in clustering
- **Pattern**: Actor model per guild → supervise message fan-out
- **Limitation**: Vertical scaling (single node for MVP)

### 3. Go Gateway + Services
- **Why**: HTTP/gRPC, fast startup, easy deployment
- **Pattern**: Stateless microservices behind a load balancer
- **Async I/O**: Database connection pooling + context timeouts

### 4. Offline-First with IndexedDB
- **Why**: Users can compose, react, edit while offline; sync queue on reconnect
- **Pattern**: Optimistic updates + conflict resolution via server timestamps
- **Trade-off**: More complex state management, but better UX

### 5. E2EE with Double Ratchet (X3DH)
- **Why**: End-to-end encryption for sensitive DMs without key distribution overhead
- **Scope**: Optional per-channel flag; not forced (UX burden)
- **Implementation**: `xsalsa20-poly1305` + `x25519` curves (libsodium)

## Data Flow Patterns

### Message Publishing
```
React Component
  ↓ (onSubmit)
Zustand store (optimistic update)
  ↓ (useQuery mutation)
Tauri IPC → Rust handler
  ↓ (sign + encrypt)
WebSocket → Gateway
  ↓ (validate JWT, check ACL)
Messaging Service (Elixir)
  ↓ (store in Postgres, emit event)
NATS Pub/Sub
  ↓ (fanout subscribers)
All connected clients
  ↓ (React Query invalidation)
UI updates with server ACK
```

### Presence Updates
```
Client joins channel
  ↓ (WebSocket SUBSCRIBE)
Gateway registers with Messaging service
  ↓ (Redis ZADD with TTL)
Presence ticker (Elixir)
  ↓ (publishes presence_changed event every 30s)
All subscribers receive updates
  ↓ (React state → UI)
Active users list rendered
```

### File Uploads
```
React Dropzone
  ↓ (Tauri file API)
Chunked S3 upload (multipart)
  ↓ (server-side virus scan)
File pointer stored in Postgres
  ↓ (message embeds pointer)
Other clients fetch via S3 pre-signed URL
  ↓ (cached in IndexedDB)
Offline playback works
```

## Component Relationships

### Frontend
- **AuthContext** → Holds JWT + user profile
- **GuildStore (Zustand)** → Active guild + channels
- **MessageStore (Zustand)** → Messages in current channel + optimistic updates
- **usePresence Hook** → Subscribes to presence updates
- **useWebSocket Hook** → Manages connection, heartbeat, reconnect logic

### Backend
- **AuthService** → JWT validation, passkey registration
- **GuildService** → CRUD guilds, channels, roles
- **MessagingService** → BEAM OTP, pub/sub, back-pressure
- **FileService** → S3 upload, virus scan, cleanup
- **SearchService** → Meili indexing, query parsing

## Critical Paths

### 1. Login Flow
```
Client: Passkey prompt → WebAuthn
Gateway: Verify assertion → Issue PASETO token
Client: Store token in IndexedDB + memory
```

### 2. Channel Sync on Startup
```
Client: Fetch guilds + channels (cold start)
React Query: Cache for 5 minutes
Subscription: WebSocket SUBSCRIBE to presence
Local: Restore messages from IndexedDB
```

### 3. Voice Call Setup
```
User: Click "Join Voice"
SFU: Allocate peer + ICE candidates
Client: WebRTC offer → answer handshake
Media: Pion forwards audio/video frames
Fallback: Relay if P2P NAT fails
```

## Performance & Caching

- **HTTP Cache Headers**: 1 hour for static assets, 5 min for API responses
- **Local IndexedDB**: Last 1000 messages per channel, auto-cleanup
- **Redis TTL**: Presence data expires after 2 minutes of inactivity
- **Message Batching**: Client buffers up to 10 messages per 100 ms burst
- **Image Lazy Loading**: Intersection Observer for gallery embeds

## Security Boundaries

1. **JWT + PASETO**: All API calls must have valid token
2. **ACL Check**: Every channel read/write checked against user roles
3. **TLS/QUIC**: Encrypted transport (certificate pinning on client)
4. **Rate Limiting**: 100 msgs/min per user, 1 file/5 sec
5. **CORS**: Only accept requests from known client origins
