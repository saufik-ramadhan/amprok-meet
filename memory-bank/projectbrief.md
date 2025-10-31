# Amprok — Project Brief (Discord-Class Realtime Chat Built with Tauri + React)

## 1 · Vision

**Amprok** is a privacy-first, low-latency communication platform inspired by Discord—built to be **lightweight, open, and Rust-secure**.
The goal: deliver real-time text, voice, and community features with a native feel and an order-of-magnitude smaller footprint than Electron-based apps.

**Tagline:** “Realtime conversation, Rust-fast.”

---

## 2 · Core Architecture

| Layer                   | Tech                                     | Purpose                                                         |
| ----------------------- | ---------------------------------------- | --------------------------------------------------------------- |
| **UI / Frontend**       | **Tauri + React + TypeScript**           | Cross-platform desktop app using system WebView.                |
| **Core Logic (Client)** | Rust crates via Tauri commands           | Secure, high-performance local ops (crypto, caching, file I/O). |
| **Backend Services**    | Go + Elixir (+ Rust where perf-critical) | Identity, messaging, presence, voice SFU, search.               |
| **Storage**             | Postgres · Redis · S3 · ClickHouse       | Reliable persistence + analytics.                               |
| **Event Bus**           | NATS → Kafka                             | Ordered message streams + presence fan-out.                     |

**Realtime Path:** React ↔ Tauri bridge ↔ WebSocket Gateway ↔ BEAM Pub/Sub ↔ Client.

---

## 3 · Frontend Plan (Tauri + React)

### Stack

* **React 18 / TypeScript**
* **Tailwind CSS** for theming
* **React Query / Zustand** for state & cache
* **WebRTC APIs** for voice & media
* **Tauri Plugins**: notifications, system-tray, auto-update, window management

### Local Store

* IndexedDB + Rust `tauri-plugin-sql` for messages and media pointers
* Offline-first model with sync queue

### Advantages

✅ Native-feeling desktop UX
✅ Low memory (< 100 MB typical)
✅ WebRTC & Media Devices API out-of-the-box
✅ Same codebase targets Linux / Windows / macOS
✅ Easy theming & plugin UIs via React ecosystem

---

## 4 · Backend Overview

* **Gateway (Go):** WebSocket / QUIC termination, auth check, rate limit
* **Messaging (Elixir):** BEAM pub/sub, presence, back-pressure control
* **Guilds & Roles (Go):** channel management, ACLs
* **Voice SFU (Rust or Go):** Pion / webrtc-rs
* **Search (Meili/Elastic):** per-channel visibility
* **Analytics (ClickHouse):** moderation & usage metrics

---

## 5 · Security & Privacy

* Passkey + PASETO auth
* Opt-in **E2EE DMs & private channels** (X3DH / Double Ratchet)
* Encrypted local cache + key verification
* Role-based permissions, content filters, audit logs
* GDPR-style export/delete, 13+ age gate

---

## 6 · MVP Scope

**Must-Have**

* Auth, profile, servers, channels
* Text messaging + presence + typing indicators
* Voice rooms (1 SFU node)
* File uploads & embeds
* Role permissions v1
* Offline compose + sync
* Observability stack (Otel + Prometheus + Grafana)

**Nice-to-Have**

* Reactions / threads
* Basic search
* Moderation tools
* Auto-update / system tray
* Theming & dark mode

---

## 7 · Non-Goals (Phase 1)

* Full federation
* Marketplace / plugin store
* Video rooms > 10 participants

---

## 8 · Deployment & DevOps

* **Dev Env:** Docker Compose (Postgres · Redis · NATS · MinIO)
* **CI/CD:** GitHub Actions · Rust/Go/Elixir matrix · unit & load tests (k6)
* **Packaging:** Tauri builds → Flatpak, MSI, DMG
* **Telemetry:** OpenTelemetry traces → Grafana Cloud

---

## 9 · Differentiators vs Discord

| Area           | Discord          | Amprok                           |
| -------------- | ---------------- | -------------------------------- |
| Framework      | Electron (heavy) | **Tauri + Rust (native-light)**  |
| Offline        | Partial          | **Full local-first cache**       |
| Privacy        | Server-decrypted | **Scoped E2EE DMs**              |
| Extensibility  | Bots (JS)        | **Plugins via WASM sandbox**     |
| Open Hosting   | Closed           | **Self-host ready (Helm chart)** |
| Latency Budget | ~200 ms fan-out  | **≤ 100 ms target**              |

---

## 10 · 30 / 60 / 90 Plan

**Days 0-30**
· Set repo + CI/CD + lint pipeline
· Auth service + WS gateway
· React + Tauri shell (login → channel view → chat pane)

**Days 31-60**
· Text chat MVP + presence + typing
· File uploads + reactions + offline cache
· Voice rooms Pion SFU prototype
· Monitoring dashboards & metrics

**Days 61-90**
· Moderation UI + roles v2
· E2EE DM prototype
· Packaged Flatpak / MSI / DMG release
· Community testing & feedback loop

---

## 11 · Future Extensions

* **Mobile Companion** (React Native / Flutter bridge)
* **CRDT collaboration** for threads and notes
* **Federation Hooks** (domain-scoped IDs, matrix-like interop)
* **AI-powered moderation / summaries** via LLM API

---

### TL;DR — Why Tauri + React?

* **Small binaries**, **native feel**, **web velocity**.
* **Rust safety** for core logic.
* **Cross-platform parity** without Electron bloat.
* **Fast iteration** path to Discord-class experience.
