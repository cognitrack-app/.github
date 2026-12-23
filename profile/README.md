# CogniTrack

Multi-device cognitive load tracking built on local-first behavioral telemetry and Firebase. Raw app activity stays on-device; only aggregated daily metrics sync to Firestore.

> **Status:** Active engineering — not yet certified for production release. Heuristic model scores (`4c.1`) are behavioral estimates, not clinical or physiological measurements.

## Architecture

```mermaid
flowchart LR
  D["Desktop Agent (Electron)"] --> F["Firestore"]
  B["Browser Extension (MV3)"] -->|"127.0.0.1 opt-in"| D
  M["Mobile Agent (Flutter)"] --> F
  F --> CF["Cloud Functions (v2)"]
  CF --> DR["users/{uid}/derived/{date}"]
  DR --> D
  DR --> M
```

## Repositories

| Repo | Scope | Status |
|---|---|---|
| [cognitrack-app/cognitrack](https://github.com/cognitrack-app/cognitrack) | Monorepo: Electron desktop agent, MV3 browser extension, `@cognitrack/shared`, `@cognitrack/api-client`, `@cognitrack/sync-engine`, Cloud Functions, Firestore rules | Active |
| [cognitrack-app/cognitrack-mobile](https://github.com/cognitrack-app/cognitrack-mobile) | Flutter mobile agent: Android (`UsageStats` capture) and iOS (`manual_sessions` + Screen Time auth probe; DeviceActivity extension source-only) | Active |
| [cognitrack-app/cognitrack-desktop](https://github.com/cognitrack-app/cognitrack-desktop) | Standalone desktop repo (superseded by `apps/desktop` in `cognitrack`) | Archived |

## Privacy & Security Principles

- Raw app names, window titles, URLs, and browsing history are never uploaded to Firestore.
- Desktop and mobile isolate local SQLite databases and outbox queues per authenticated Firebase UID and random installation ID.
- Firestore rules enforce `request.auth.uid == uid` ownership; derived documents are Admin-SDK write-only.
