# Product Context — Amprok

## Why Amprok Exists

Existing chat platforms (Discord, Slack, Telegram) are built on heavy architectures—Electron apps consuming 200–500 MB of RAM, server-centric designs that don't respect offline work, and closed ecosystems.

**Amprok solves this** by delivering a lightweight, native-feeling desktop chat app with privacy at its core.

## Problems We're Solving

1. **Bloat**: Electron-based Discord takes 300+ MB. Amprok targets < 100 MB via Tauri + Rust.
2. **Latency**: Server-round-trip delays for every message. Amprok optimizes for ≤ 100 ms fan-out.
3. **Privacy**: Messages are decrypted on servers. Amprok supports optional E2EE for DMs and sensitive channels.
4. **Offline**: Limited offline support. Amprok is local-first with a sync queue.
5. **Openness**: Closed ecosystems, limited extensibility. Amprok is self-host ready with WASM plugin architecture.

## How It Should Work

### User Journey

1. **Login** → Passkey / PASETO auth
2. **Server Discovery** → Join or create servers (guilds)
3. **Channel Navigation** → Text and voice channels with role-based access
4. **Realtime Chat** → Low-latency messages, typing indicators, presence
5. **Voice Rooms** → WebRTC-based 1:1 and small-group calls via SFU
6. **Offline First** → Compose offline, sync when reconnected
7. **Privacy Controls** → E2EE for sensitive conversations, content filters, audit logs

### UX Goals

- **Native Feel**: Not a web app in a window — feels like macOS / Windows
- **Speed**: Instant feedback (client-side optimistic updates)
- **Accessibility**: Dark/light themes, keyboard shortcuts, screen reader support
- **Trust**: Clear security indicators, transparent encryption status
- **Low Friction**: Quick login, no ads, no tracking

## Product Phases

### MVP (0–90 days)
- Auth, servers, channels
- Text messaging + presence + typing
- Voice rooms (1 SFU node)
- File uploads
- Offline sync

### Phase 2 (90–180 days)
- Reactions, threads, search
- E2EE for DMs
- Moderation tools
- Auto-update, system tray

### Phase 3+ (180+ days)
- Mobile companion
- CRDT collaboration
- Federation hooks
- AI moderation
- Plugin marketplace

## Key Differentiators

| Feature           | Discord    | Amprok                   |
|-------------------|------------|--------------------------|
| Memory footprint  | 300+ MB    | < 100 MB                 |
| Offline support   | Limited    | Full local-first         |
| Privacy           | Server     | Client E2EE option       |
| Self-hosting      | No         | Yes (Helm chart ready)   |
| Latency target    | ~200 ms    | ≤ 100 ms                 |
| Extensibility     | Bots only  | WASM plugins             |
| Framework         | Electron   | Tauri + Rust             |

## Success Metrics

1. **Performance**: App startup < 2s, message delivery < 100 ms
2. **Adoption**: 1k early testers by day 90
3. **Retention**: 30-day active user rate > 60%
4. **Privacy**: 0 unencrypted DM complaints
5. **Stability**: 99.9% uptime for backend services
