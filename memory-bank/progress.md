# Progress — Amprok Development Status

**Last Updated**: 2025-10-31
**Current Phase**: MVP Foundation (Days 0–30)
**Phase Goal**: Establish CI/CD, Auth, Tauri shell, WebSocket gateway

---

## What's Working ✅

### Project Setup
- [x] Project brief finalized (Tauri + React + Go + Elixir stack confirmed)
- [x] Memory Bank structure created (projectbrief.md → activeContext.md flow)
- [x] Vision & 30/60/90 plan documented

### Documentation
- [x] Core architecture documented (high-level diagram)
- [x] Tech stack choices explained with trade-offs
- [x] Data flow patterns articulated (messaging, presence, file uploads)
- [x] Security boundaries defined (JWT, ACL, rate limiting)

---

## What's Left to Build 🚀

### Phase 1: MVP Foundation (Days 0–30)

#### Frontend
- [ ] **Tauri + React Setup**
  - [ ] `tauri init` + vite configuration
  - [ ] React 18 template with TypeScript
  - [ ] Tailwind CSS + dark mode setup
  - [ ] Build artifacts (MSI, DMG, AppImage)

- [ ] **Authentication UI**
  - [ ] Passkey registration component
  - [ ] Passkey login component
  - [ ] Error handling + validation
  - [ ] Token storage in IndexedDB

- [ ] **Core Navigation**
  - [ ] Main app shell (sidebar + content area)
  - [ ] Server/guild list
  - [ ] Channel list
  - [ ] Chat pane (skeleton)

- [ ] **State Management**
  - [ ] `useAuthStore` (Zustand)
  - [ ] `useGuildStore` (guild + channel list)
  - [ ] `usePresenceStore` (online users)
  - [ ] React Query setup for API calls

- [ ] **WebSocket Integration**
  - [ ] `useWebSocket` hook
  - [ ] Connection heartbeat + reconnect logic
  - [ ] Message subscription
  - [ ] Error recovery

#### Backend
- [ ] **Auth Service (Go)**
  - [ ] Passkey registration endpoint (`POST /auth/register`)
  - [ ] Passkey login endpoint (`POST /auth/login`)
  - [ ] JWT token issuance
  - [ ] Token validation middleware

- [ ] **WebSocket Gateway (Go)**
  - [ ] Listen on `:3000` WebSocket
  - [ ] Authenticate connections (JWT + passkey challenges)
  - [ ] Route messages to Messaging Service
  - [ ] Handle disconnects gracefully

- [ ] **Messaging Service (Elixir)**
  - [ ] Guild supervisor + message actor
  - [ ] Pub/sub via BEAM + NATS
  - [ ] Presence tracking (user online/offline)
  - [ ] Message persistence to PostgreSQL

- [ ] **Guild & Role Service (Go)**
  - [ ] Create/read/update guild endpoints
  - [ ] Create/read/update channel endpoints
  - [ ] Role-based access control (RBAC) middleware
  - [ ] Default role creation on guild spawn

#### Infrastructure
- [ ] **Docker Compose**
  - [ ] PostgreSQL 15 + init scripts
  - [ ] Redis 7 + persistence
  - [ ] NATS server
  - [ ] MinIO for local S3
  - [ ] All services healthy checks

- [ ] **CI/CD (GitHub Actions)**
  - [ ] Lint step (clippy, rustfmt, eslint, gofmt)
  - [ ] Unit test matrix (Rust, Go, Elixir, JavaScript)
  - [ ] Integration test (Docker + k6)
  - [ ] Artifact builds (Tauri + backend binaries)

- [ ] **Observability**
  - [ ] OpenTelemetry setup in all services
  - [ ] Prometheus metrics export
  - [ ] Structured logging (JSON)
  - [ ] Local Grafana dashboard

### Phase 2: Messaging & Voice (Days 31–60)

- [ ] **Text Chat MVP**
  - [ ] Send message flow (client → gateway → messaging → all subscribers)
  - [ ] Typing indicators
  - [ ] Message history fetch
  - [ ] Offline message composition + sync queue

- [ ] **Presence**
  - [ ] Track online/offline status
  - [ ] Broadcast presence updates
  - [ ] UI: Show active users in channel sidebar

- [ ] **Voice Rooms**
  - [ ] Pion SFU setup (basic single-node)
  - [ ] WebRTC offer/answer exchange
  - [ ] ICE candidate gathering
  - [ ] Audio stream forwarding

- [ ] **File Uploads**
  - [ ] Multipart upload to MinIO
  - [ ] Virus scan (ClamAV or similar)
  - [ ] File pointer embedded in message
  - [ ] Thumbnails for images

- [ ] **Reactions & Threads** (if time)
  - [ ] React to message endpoint
  - [ ] Fetch reactions + subscribers
  - [ ] Thread reply UI

### Phase 3: E2EE & Moderation (Days 61–90)

- [ ] **E2EE for DMs**
  - [ ] X3DH key exchange
  - [ ] Double Ratchet implementation
  - [ ] Encrypt/decrypt on client
  - [ ] Visual encryption indicator

- [ ] **Moderation Tools**
  - [ ] Ban/kick user endpoints
  - [ ] Message deletion (soft delete with audit log)
  - [ ] User role reassignment
  - [ ] Audit log UI (admins only)

- [ ] **Packaging & Release**
  - [ ] Tauri signing + auto-update setup
  - [ ] Flatpak build
  - [ ] MSI installer (Windows)
  - [ ] DMG installer (macOS)

---

## Known Issues 🐛

### Current
- None reported yet (project in early stage)

### Deferred to Phase 2
- Mobile support (React Native bridge)
- Video room scaling (SFU clustering)
- Full-text search (Meili integration)
- Message threading UI

---

## Technical Debt & Improvements

### To Address Soon
1. **Error Handling**: Standardize error codes across services (gRPC error types)
2. **Logging**: Ensure all external calls have tracing spans
3. **Testing**: Establish test pyramid (unit > integration > e2e)
4. **Documentation**: API reference (OpenAPI / gRPC reflection)

### Future Optimizations
1. **Database**: Add read replicas for message fetches
2. **Caching**: Redis-back Zustand for offline persistence
3. **Crypto**: Hardware acceleration for X3DH (if available)
4. **Monitoring**: Custom Grafana dashboard with SLO alerts

---

## Dependency Evolution

### Initial Choices
- Tauri 2.x (latest stable)
- React 18.x (current LTS)
- Go 1.21 (latest)
- Elixir 1.14+ (stable with OTP 26)

### Likely Changes (Phase 2+)
- Upgrade Tauri to next major if released
- Add WebRTC library (Pion for Go, libsodium for Rust crypto)
- Evaluate GraphQL for API (vs. gRPC)

---

## Success Criteria (MVP)

### Performance
- [ ] App startup time < 2 seconds
- [ ] Message round-trip latency < 100 ms (p95)
- [ ] Memory usage < 100 MB at rest

### Reliability
- [ ] 0 data loss (all messages persisted)
- [ ] Graceful disconnect + auto-reconnect
- [ ] Handle 100+ concurrent connections

### User Experience
- [ ] Passkey login works on Windows/macOS/Linux
- [ ] Offline message composition works
- [ ] Voice room with 2–4 participants stable
- [ ] File upload < 100 MB works end-to-end

### DevOps
- [ ] CI/CD runs in < 10 minutes
- [ ] Docker Compose local dev environment reproducible
- [ ] Artifact builds pass security scan

---

## Session Log

### 2025-10-31
- Created memory bank core files
- Documented project vision, architecture, tech stack
- Established activeContext & progress tracking
- Team ready to begin implementation (Day 1 of 30)

---

**Next Session**: Begin Tauri + React scaffolding + Auth service stub
