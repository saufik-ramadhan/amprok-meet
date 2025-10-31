# Active Context — Current Work Focus

## Current Status

**Phase**: MVP Foundation (Days 0–30)
**Last Update**: 2025-10-31
**Primary Goal**: Establish CI/CD + Auth + Tauri shell with login flow

## What We're Doing Right Now

1. **Repository Setup**
   - Project structure: Frontend (React/Tauri) + Backend (Go/Elixir microservices)
   - Memory Bank established (projectbrief.md → productContext.md flow)
   - Git workflow: main (prod) + dev (staging) + feature branches

2. **Priority Path (Next 7 Days)**
   - [ ] Tauri build pipeline + vite config
   - [ ] React project setup with TypeScript + Tailwind
   - [ ] Auth service stub (Passkey endpoints, JWT generation)
   - [ ] WebSocket gateway (Go) + connection handling
   - [ ] Login UI component (Passkey prompt → home screen)
   - [ ] Docker Compose dev environment
   - [ ] CI/CD pipeline (GitHub Actions) for linting + unit tests

## Recent Decisions

### 1. Passkey (WebAuthn) over Passwords
- **Decision**: Use Passkey authentication instead of traditional passwords
- **Rationale**: Phishing-resistant, matches user expectations (Discord-style)
- **Implementation**: `@simplewebauthn/browser` + `@simplewebauthn/server`
- **Trade-off**: Requires compatible browser/OS; fallback to username+TOTP if needed

### 2. Zustand over Redux
- **Decision**: Use Zustand for client state management
- **Rationale**: Smaller bundle, less boilerplate than Redux
- **Pattern**: Separate stores per concern (auth, messages, guilds, presence)
- **Trade-off**: No time-travel debugging; mitigated by React DevTools plugin

### 3. Go Gateway instead of Rust
- **Decision**: Go for WebSocket gateway layer
- **Rationale**: Fast iteration, excellent http2/gRPC support, simpler deployment
- **Pattern**: Stateless gateway behind load balancer (NATS fan-out to messaging service)
- **Trade-off**: Slightly higher memory than Rust; mitigated by connection pooling

### 4. Elixir for Messaging (BEAM)
- **Decision**: Elixir (OTP) for pub/sub and presence
- **Rationale**: Lightweight processes, built-in clustering, hot code reload
- **Pattern**: Actor per guild, supervise message delivery
- **Trade-off**: Less common in web dev; offset by small team & experimental nature

### 5. IndexedDB + Tauri SQL for Offline
- **Decision**: Hybrid local storage (IndexedDB for cache, SQLite via tauri-plugin-sql for sync queue)
- **Rationale**: IndexedDB is transactional, SQLite handles durability for failed sends
- **Pattern**: Messages in IndexedDB, outgoing queue in SQLite with retry logic
- **Trade-off**: More complex state management; worth it for offline-first UX

## Known Patterns & Preferences

### Frontend Architecture
- **React Hooks Pattern**: All components use hooks; no class components
- **Naming**: `useXxx` for hooks, `XxxComponent` for components, `useXxxStore` for Zustand
- **Styling**: Tailwind utility classes; dark mode via `className="dark:..."` + CSS variables
- **Error Handling**: Try-catch in async functions, error boundary component for UI crashes
- **Testing**: Jest + React Testing Library; test user behavior, not implementation

### Backend Architecture
- **Go**: Interface-driven design, dependency injection, early error returns
- **Elixir**: Supervisor trees, try-rescue only for recoverable errors, pipe operator
- **Database**: All queries parameterized; never raw SQL without validation
- **Logging**: Structured JSON logs; log level set via ENV
- **Observability**: Every external call (DB, API, queue) instrumented with spans

### Shared Patterns
- **API Contracts**: gRPC for service-to-service, HTTP REST for public API
- **Versioning**: Semantic versioning (MAJOR.MINOR.PATCH) on releases
- **Secrets**: Never in code; environment variables or Vault
- **Config**: JSON/YAML files for non-secrets, allow override via ENV

## Important Context & Learnings

### Why Tauri Over Electron
- Electron: 300+ MB per install, Chromium + Node bundled
- Tauri: 50–100 MB, uses OS WebView, Rust for core logic
- **Implication**: We get native feel + small footprint, but fewer polyfills needed

### Why Low Latency Matters
- Discord users expect < 200 ms message round-trip
- Amprok targets ≤ 100 ms by:
  - Client-side optimistic updates (instant feedback)
  - BEAM pub/sub (fast fanout)
  - Minimal database queries (Redis cache for hot data)
- **Implication**: Every service call must be instrumented; measure everything

### Why Offline-First
- Users expect to compose messages while offline
- Mobile users lose connectivity frequently
- **Implication**: Zustand + IndexedDB for everything; sync on reconnect
- **Conflict Resolution**: Server timestamp wins; visual indicator if local version stale

### Why Optional E2EE
- Privacy is a differentiator; not all users want it
- Mandatory E2EE breaks search, moderation, GDPR compliance
- **Implication**: E2EE flag per channel; server can still read public channels
- **Key Management**: X3DH for DMs; keys never leave client

## Open Questions & TODOs

### Architecture
- [ ] How do we handle message ordering in NATS/Kafka if a service crashes mid-fanout?
- [ ] Should voice rooms support > 10 participants in MVP? (Bandwidth constraints)
- [ ] How granular should role permissions be? (Channel-level vs. message-level)

### UX
- [ ] What's the default theme? (Dark mode first? Light mode?)
- [ ] Should offline-composed messages show a "pending" indicator?
- [ ] How do we handle "user typing" if they're offline? (Publish on reconnect?)

### DevOps
- [ ] Should we use Kubernetes from day 1 or Docker Compose + manual scaling?
- [ ] How do we handle database migrations in a live service?
- [ ] What's our backup & disaster recovery strategy?

## Next Session Priorities

1. **Verify project structure** — Clone template repos, confirm all directories exist
2. **Run Docker Compose** — Get Postgres + Redis + NATS running locally
3. **Stub out Auth Service** — HTTP server with `/auth/register` + `/auth/login` endpoints
4. **Build Tauri Shell** — Create login screen, save JWT to IndexedDB, navigate to home
5. **Connect WebSocket** — Wire up Tauri to gateway; handle disconnect + reconnect logic
6. **Write CI/CD** — GitHub Actions for linting, testing, artifact builds

## Blockers / Help Needed

None at this time. Team is aligned on MVP scope and tech stack.
