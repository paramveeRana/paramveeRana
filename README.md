# Paramveer Sisodiya

I build software end to end: native and cross-platform apps, backends, real-time systems and the pipelines between them.

<img src="https://skillicons.dev/icons?i=swift,kotlin,flutter,dart,ts,react,go,rust,nodejs,py,postgres,sqlite,cloudflare,githubactions&perline=7" alt="Tech stack">

## End to end

```mermaid
flowchart LR
    subgraph Client
        UI[UI] <--> LDB[(SQLite)]
        LDB <--> SYNC[Sync engine]
    end
    subgraph Server
        API[API] --> DB[(PostgreSQL)]
        DB --> Q[Job queue]
        Q --> W[Workers]
        W --> DB
        API --> WS[WebSocket hub]
    end
    SYNC -->|HTTPS| API
    WS -->|live events| SYNC
    EXT[External APIs] --> W
```

## Offline-first sync

```mermaid
sequenceDiagram
    participant UI
    participant L as SQLite
    participant S as Server
    UI->>L: write to outbox
    L-->>UI: show it now
    L->>S: send, retry until accepted
    S-->>L: WebSocket: something changed
    L->>S: changes after cursor N
    S-->>L: rows + cursor M
    L-->>UI: re-render from local data
```

The UI only reads local data. Every row has a version, so a client that was offline for a week asks one question: what changed after N?

## Real-time media

```mermaid
flowchart LR
    CAP[Capture] --> RING[SPSC ring] --> PKT[Packetize] --> UDP((UDP))
    UDP --> JIT[Jitter buffer] --> RES[Resample] --> OUT[Output]
    CLK[Clock sync] --> RES
```

The audio thread never waits for the network. Clocks are matched with NTP-style round trips, and drift is corrected by changing playback speed by up to 0.3%.

```swift
let roundTrip = Int64(bitPattern: t4 &- t1) - Int64(bitPattern: t3 &- t2)
let offset = (Int64(bitPattern: t2 &- t1) + Int64(bitPattern: t3 &- t4)) / 2
```

For video and peer-to-peer data: WebRTC, with media tracks and data channels.

## Rendering

```mermaid
flowchart LR
    GEO[Geometry in code] --> VBO[Vertex buffers]
    VBO --> SH[Shadow map] --> LIT[Lit pass]
    VBO --> HM[Height map] --> LIT
    LIT --> FT{Frame too slow?}
    FT -->|yes| DOWN[Lower resolution] --> LIT
    FT -->|no| SCR[Screen]
```

WebGL2 and GLSL, written without a 3D library.

## Shipping

```mermaid
flowchart LR
    PUSH[git push] --> TYPES[Type check] --> BUILD[Build] --> EDGE[Edge deploy] --> LIVE[Live]
    LIVE -->|roll back| EDGE
```

## Stack

| Layer | What I use |
|:--|:--|
| Mobile and desktop | Swift, SwiftUI, Kotlin, Flutter, WidgetKit |
| Web | TypeScript, React, Astro, WebGL2 |
| Backend | Go, Node.js, Python, Rust |
| Data | PostgreSQL, SQLite, job queues, delta sync |
| Real time | WebSocket, WebRTC, UDP, Core Audio |
| Infrastructure | Cloudflare Workers, GitHub Actions |

[paramveersisodiya.com](https://paramveersisodiya.com) · [param@paramveersisodiya.com](mailto:param@paramveersisodiya.com)
