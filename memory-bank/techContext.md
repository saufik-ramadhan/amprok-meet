# Tech Context — Amprok Development Environment

## Core Technology Stack

### Frontend (Client)
| Category       | Technology      | Version | Purpose                              |
|----------------|-----------------|---------|--------------------------------------|
| Framework      | Tauri           | 2.x     | Desktop app shell, system integration|
| UI Library     | React           | 18.x    | Component library, reactivity        |
| Language       | TypeScript      | 5.x     | Type safety, IDE support             |
| Styling        | Tailwind CSS    | 3.x     | Utility-first CSS, theming           |
| State Mgmt     | Zustand         | 4.x     | Lightweight store, messages + cache  |
| Server State   | React Query     | 5.x     | API caching, sync                    |
| WebRTC         | webrtc-rs       | native  | Voice/video capture + processing    |
| Crypto         | libsodium       | native  | X3DH, encryption, signatures        |
| Local DB       | IndexedDB       | browser | Offline message storage             |
| Tauri SQL      | tauri-plugin-sql| native  | Persistent cache via SQLite         |

### Backend Services
| Service        | Technology | Version | Purpose                              |
|----------------|------------|---------|--------------------------------------|
| Gateway        | Go         | 1.21+   | WebSocket, auth, rate limit          |
| Messaging      | Elixir     | 1.14+   | BEAM pub/sub, presence               |
| Guilds/Roles   | Go         | 1.21+   | Channel management, ACL              |
| Voice SFU      | Rust/Pion  | 2024    | WebRTC server, peer management       |
| Search         | Meili      | 1.x     | Full-text, faceted search            |
| Analytics      | ClickHouse | 23.x    | Time-series metrics, moderation      |

### Storage & Infrastructure
| Layer          | Technology | Purpose                              |
|----------------|------------|--------------------------------------|
| Primary DB     | PostgreSQL | Users, guilds, channels, permissions|
| Cache          | Redis      | Message ordering, presence, session  |
| Blob Storage   | MinIO/S3   | File uploads, media attachments      |
| Event Bus      | NATS → Kafka | Message streams, fan-out            |
| Container      | Docker     | Dev environment, CI/CD               |
| Orchestration  | Kubernetes | Production (future)                  |
| Monitoring     | OpenTelemetry + Grafana | Distributed tracing, metrics |

## Development Setup

### Prerequisites
```bash
# Frontend
- Node.js 18+ (npm/yarn)
- Rust toolchain (for Tauri)
- cargo install tauri-cli

# Backend
- Go 1.21+
- Elixir 1.14+
- Docker & Docker Compose

# Optional
- k6 (load testing)
- mitmproxy (API debugging)
```

### Local Environment (Docker Compose)
```yaml
services:
  postgres:
    image: postgres:15
    env: POSTGRES_PASSWORD=local_dev

  redis:
    image: redis:7-alpine

  nats:
    image: nats:latest

  minio:
    image: minio/minio
    env: MINIO_ROOT_USER=minioadmin

  # Backend services run locally (cargo run / go run)
```

### Running Dev Server

**Frontend**
```bash
cd frontend
npm install
npm run tauri dev  # Hot reload + Rust debugging
```

**Backend Gateway**
```bash
cd backend/gateway
go run ./cmd/gateway
# Listens on :3000 (WebSocket), :3001 (HTTP)
```

**Messaging Service**
```bash
cd backend/messaging
mix ecto.setup  # Database migrations
iex -S mix phx.server
# Listens on :4000
```

## Technical Constraints

### Frontend
- **Minimum OS**: Windows 10, macOS 10.15, Ubuntu 18.04
- **Max Bundle Size**: 50 MB (compressed)
- **Min Memory**: 100 MB free (Tauri runs lean)
- **Offline Capability**: Must work with no network for 24 hours
- **Crypto Keys**: Never serialized to disk unencrypted; stored in OS keychain

### Backend
- **Database**: PostgreSQL 13+, no MySQL
- **Event Bus**: NATS or Kafka (not RabbitMQ)
- **Rate Limits**: 100 msg/min/user, 1000 msg/sec/guild
- **Timeouts**: API request timeout = 10 sec, WebSocket ping = 30 sec
- **Replication**: 3-node minimum for production (NATS JetStream)

## CI/CD Pipeline

### GitHub Actions Matrix
```yaml
Matrix:
  - os: [ubuntu-latest, windows-latest, macos-latest]
  - rust: [stable]
  - go: [1.21]
  - elixir: [1.14]

Jobs:
  1. Lint (rust clippy, go fmt, elixir credo)
  2. Unit Tests (>80% coverage)
  3. Integration Tests (Docker + load test with k6)
  4. Build Artifacts (Flatpak, MSI, DMG)
  5. Security Scan (OWASP Dependency-Check, cargo audit)
```

## Dependency Management

### Frontend
- `npm audit` run on every commit
- Renovate bot for dependency updates
- Lock files (package-lock.json) mandatory

### Backend
- Go modules: `go mod tidy` before commit
- Elixir deps: `mix deps.unlock --check-unused`
- Cargo: `cargo update --aggressive` quarterly

## Security Policies

1. **Secrets Management**: HashiCorp Vault for prod, `.env.local` for dev (gitignored)
2. **JWT Expiry**: 1 hour access token, 7 day refresh token
3. **PASETO**: Token format (not JWT) for refresh tokens
4. **TLS**: 1.3 minimum, `tls_prefer_server_cipher_suites` enabled
5. **CORS**: Only client origins (no wildcard)
6. **Content Security Policy**: No inline scripts, strict media-src
7. **SQL Injection**: Parameterized queries everywhere (ORM or explicit)
8. **Rate Limiting**: Redis-backed sliding window (100 msg/min/user)

## Observability Stack

### Tracing
- OpenTelemetry SDK
- Jaeger backend (local dev), Tempo (prod)
- Traces exported via gRPC

### Metrics
- Prometheus scrape endpoints
- Key metrics: message latency, connection count, error rate
- Grafana dashboards for SRE

### Logging
- Structured logging (JSON format)
- ELK Stack or Loki for aggregation
- Log retention: 90 days prod, 7 days dev

## Known Limitations & Roadmap

### Current Phase (MVP)
- ❌ No mobile clients (React Native in Phase 2)
- ❌ Single SFU node (no video > 10 participants)
- ❌ No message encryption by default (E2EE opt-in)
- ❌ No plugin marketplace (static WASM sandboxing only)
- ✅ Single-guild focus for testing

### Future Tech Improvements
- [ ] QUIC protocol upgrade (instead of WebSocket)
- [ ] CRDT sync for concurrent editing
- [ ] GraphQL federation for API
- [ ] WebAssembly plugin system
- [ ] Mobile SDKs (iOS/Android)
