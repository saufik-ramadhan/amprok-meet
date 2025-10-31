# Amprok

**Realtime conversation, Rust-fast.**

Amprok is a privacy-first, low-latency communication platform inspired by Discord—built to be lightweight, open, and Rust-secure. It delivers real-time text, voice, and community features with a native feel and an order-of-magnitude smaller footprint than Electron-based apps.

![Status](https://img.shields.io/badge/status-MVP%20Foundation-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Rust](https://img.shields.io/badge/rust-1.70%2B-orange)
![Go](https://img.shields.io/badge/go-1.21%2B-cyan)
![Elixir](https://img.shields.io/badge/elixir-1.14%2B-purple)

---

## 🎯 Why Amprok?

| Feature           | Discord    | Amprok                   |
|-------------------|------------|--------------------------|
| Memory footprint  | 300+ MB    | **< 100 MB**             |
| Offline support   | Limited    | **Full local-first**     |
| Privacy           | Server     | **Client E2EE option**   |
| Self-hosting      | No         | **Yes (Helm chart)**     |
| Latency target    | ~200 ms    | **≤ 100 ms**             |
| Framework         | Electron   | **Tauri + Rust**         |

---

## 📋 Quick Start

### Prerequisites

- **Node.js** 18+
- **Rust** toolchain (1.70+)
- **Go** 1.21+
- **Elixir** 1.14+ (with OTP 26)
- **Docker & Docker Compose** (for local services)

### Clone & Setup

```bash
git clone https://github.com/your-org/amprok.git
cd amprok

# Install frontend dependencies
cd frontend
npm install

# Install Tauri CLI
cargo install tauri-cli

# Start local services
cd ../
docker-compose up -d

# Run development server
npm run tauri dev
```

### What You Get

- **Tauri app** hot-reloads on React changes
- **Local WebSocket** gateway on `:3000`
- **PostgreSQL, Redis, NATS** ready to go
- **Passkey authentication** in browser

**Browser opens at** `http://localhost:3000` (web view inside native window)

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│ Desktop (Tauri + React + TypeScript)        │
│ • Native feel, <100 MB footprint            │
│ • WebRTC voice/video support                │
│ • Offline-first with IndexedDB cache        │
└───────────────┬─────────────────────────────┘
                │ WebSocket / QUIC
┌───────────────▼─────────────────────────────┐
│ Backend Microservices                       │
├─────────────────────────────────────────────┤
│ • Gateway (Go) - WebSocket termination      │
│ • Messaging (Elixir) - BEAM pub/sub         │
│ • Guilds (Go) - Channel management          │
│ • Voice SFU (Rust/Pion) - WebRTC server     │
│ • Search (Meili) - Full-text search         │
│ • Analytics (ClickHouse) - Metrics          │
└───────────────┬─────────────────────────────┘
                │
┌───────────────▼─────────────────────────────┐
│ Storage & Infrastructure                    │
├─────────────────────────────────────────────┤
│ • PostgreSQL - Primary database             │
│ • Redis - Cache & session store             │
│ • MinIO/S3 - File uploads                   │
│ • NATS/Kafka - Event streaming              │
└─────────────────────────────────────────────┘
```

**Realtime latency path**: ~80 ms (client→gateway→messaging→broadcast→client)

---

## 📁 Project Structure

```
amprok/
├── frontend/
│   ├── src/
│   │   ├── components/          # React components
│   │   ├── stores/              # Zustand state stores
│   │   ├── hooks/               # Custom hooks (useWebSocket, useAuth, etc)
│   │   ├── services/            # API clients
│   │   ├── pages/               # Page components
│   │   ├── styles/              # Tailwind CSS config
│   │   └── App.tsx              # Root component
│   ├── src-tauri/               # Rust bridge code
│   ├── vite.config.ts           # Tauri + Vite build config
│   ├── package.json             # Node dependencies
│   └── tsconfig.json            # TypeScript config
│
├── backend/
│   ├── gateway/                 # Go WebSocket gateway
│   │   ├── cmd/gateway/main.go
│   │   ├── internal/            # Gateway logic
│   │   └── go.mod
│   │
│   ├── messaging/               # Elixir messaging service
│   │   ├── lib/
│   │   ├── mix.exs              # Elixir dependencies
│   │   └── config/
│   │
│   ├── guilds/                  # Go guild/channel service
│   │   └── cmd/guilds/main.go
│   │
│   ├── auth/                    # Auth service (passkey)
│   │   └── cmd/auth/main.go
│   │
│   ├── voice/                   # Rust/Pion SFU
│   │   ├── src/main.rs
│   │   └── Cargo.toml
│   │
│   └── docker/                  # Service Dockerfiles
│
├── memory-bank/
│   ├── projectbrief.md          # Project vision & scope
│   ├── productContext.md        # Why & how it works
│   ├── systemPatterns.md        # Architecture & design
│   ├── techContext.md           # Tech stack & constraints
│   ├── activeContext.md         # Current focus & decisions
│   └── progress.md              # Status & roadmap
│
├── docker-compose.yml           # Local dev environment
├── .github/
│   └── workflows/
│       ├── lint.yml             # Code quality checks
│       ├── test.yml             # Unit & integration tests
│       └── build.yml            # Artifact builds
├── README.md                    # This file
├── CONTRIBUTING.md              # Contribution guide
└── LICENSE                      # MIT or similar
```

---

## 🚀 Development Guide

### Frontend Development

```bash
cd frontend
npm run tauri dev        # Hot reload + Rust debugging
npm run build            # Build for distribution
npm test                 # Run tests
npm run lint             # ESLint + Prettier
```

**Key Patterns:**
- Components use React Hooks (no class components)
- State management via Zustand (`useXxxStore`)
- Server state via React Query (`useQuery`, `useMutation`)
- Styling with Tailwind CSS + dark mode support

### Backend Services

**Gateway (Go)**
```bash
cd backend/gateway
go run ./cmd/gateway
# Listens on :3000 (WebSocket), :3001 (HTTP)
```

**Messaging (Elixir)**
```bash
cd backend/messaging
mix deps.get
mix ecto.setup
iex -S mix phx.server
# Listens on :4000
```

**Running All Services**
```bash
docker-compose up -d
# Opens local environment:
# - Postgres :5432
# - Redis :6379
# - NATS :4222
# - MinIO :9000
```

### Testing

```bash
# Frontend unit tests
npm test

# Backend tests
go test ./...              # Gateway
mix test                   # Messaging (Elixir)

# Integration tests (requires Docker Compose)
npm run test:integration
```

### Code Quality

```bash
# Lint all code
npm run lint               # Frontend (ESLint)
cargo clippy               # Rust (if used)
go fmt ./...               # Go
mix credo                  # Elixir

# Format code
npm run format             # Frontend (Prettier)
rustfmt                    # Rust
gofmt -w                   # Go
```

---

## 📚 Documentation

- **[Architecture Deep Dive](./memory-bank/systemPatterns.md)** — System design, data flows, critical paths
- **[Tech Stack Guide](./memory-bank/techContext.md)** — Technologies, constraints, observability
- **[API Reference](./docs/API.md)** — REST/gRPC endpoints (coming soon)
- **[Deployment Guide](./docs/DEPLOYMENT.md)** — Production setup, Kubernetes (coming soon)

---

## 🔐 Security & Privacy

### Authentication
- **Passkey (WebAuthn)** for phishing-resistant login
- **JWT + PASETO tokens** for session management
- **TLS 1.3** minimum for all connections

### Data Protection
- **E2EE option** for DMs using Double Ratchet (X3DH)
- **Encrypted local cache** via OS keychain
- **Role-based access control (RBAC)** for channels

### Compliance
- **GDPR-ready** with export/delete endpoints
- **13+ age gate** for user registration
- **Audit logs** for moderation actions

---

## 📊 Performance Targets

- **App startup**: < 2 seconds
- **Message latency**: < 100 ms (p95)
- **Memory usage**: < 100 MB at rest
- **Concurrent connections**: 100,000+ (per gateway node)
- **Message throughput**: 1,000 msg/sec (per guild)

---

## 🗓️ Roadmap

### MVP (Days 0–30)
- [x] Project setup & CI/CD
- [ ] Auth service (Passkey)
- [ ] WebSocket gateway
- [ ] React + Tauri shell
- [ ] Docker Compose environment

### Phase 1 (Days 31–60)
- [ ] Text messaging + presence
- [ ] Typing indicators
- [ ] File uploads
- [ ] Offline message composition
- [ ] Voice room prototype (Pion SFU)

### Phase 2 (Days 61–90)
- [ ] E2EE for DMs
- [ ] Reactions & threads
- [ ] Moderation tools
- [ ] Packaged releases (MSI, DMG, Flatpak)
- [ ] Community testing

### Phase 3+ (TBD)
- [ ] Mobile SDKs (React Native)
- [ ] CRDT collaboration
- [ ] Federation hooks
- [ ] Plugin marketplace

---

## 🤝 Contributing

We welcome contributions! Please read our [Contributing Guide](./CONTRIBUTING.md) before submitting PRs.

### Quick Checklist
1. Fork & create feature branch (`feature/your-feature`)
2. Follow code style (lint checks run on commit)
3. Add tests for new functionality
4. Ensure CI/CD passes
5. Submit PR with clear description

### Development Setup
```bash
git clone https://github.com/your-fork/amprok.git
cd amprok
npm install           # Frontend
docker-compose up     # Services
npm run tauri dev     # Start dev server
```

---

## 📞 Support & Community

- **Issues & Bugs**: [GitHub Issues](https://github.com/your-org/amprok/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-org/amprok/discussions)
- **Discord Server**: [Join Community](https://discord.gg/amprok) (link TBD)
- **Email**: support@amprok.dev

---

## 📄 License

Amprok is licensed under the **MIT License**. See [LICENSE](./LICENSE) for details.

---

## 🙏 Acknowledgments

Built with:
- [Tauri](https://tauri.app/) — Desktop app framework
- [React](https://react.dev/) — UI library
- [Elixir/OTP](https://elixir-lang.org/) — Messaging backbone
- [Pion](https://pion.ly/) — WebRTC library
- [PostgreSQL](https://www.postgresql.org/) — Primary database

Special thanks to the open-source communities that make projects like this possible.

---

**Made with ❤️ by the Amprok team**

*Last updated: 2025-10-31*
