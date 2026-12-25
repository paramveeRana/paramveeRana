# Paramveer Singh

I write apps and the systems under them: real-time audio, live sockets, graphics, mobile and backend. Ahmedabad, India.

<img src="https://skillicons.dev/icons?i=swift,kotlin,flutter,dart,ts,react,go,rust,nodejs,py,postgres,sqlite,supabase,firebase,cloudflare,docker&perline=8" alt="Swift, Kotlin, Flutter, Dart, TypeScript, React, Go, Rust, Node.js, Python, PostgreSQL, SQLite, Supabase, Firebase, Cloudflare, Docker">

## AudioShare

Plays one Mac's audio on other Macs, in sync, over plain Wi-Fi. Swift, no third-party packages.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    Note over S: Core Audio process tap
    R->>S: ping (t1)
    S->>R: pong (t1, t2, t3)
    Note over R: keep the shortest round trip
    S->>R: UDP audio, 240 frames, stamped with the sender's clock
    Note over R: buffer, resample, play on time
```

Two machines never agree on what time it is, and their sound cards don't run at the same speed. So the receiver estimates the sender's clock the way NTP does, then trusts the sample that spent the least time queued in Wi-Fi:

```swift
let roundTrip = Int64(bitPattern: t4 &- t1) - Int64(bitPattern: t3 &- t2)
let estimate = (Int64(bitPattern: t2 &- t1) + Int64(bitPattern: t3 &- t4)) / 2

guard let best = samples.min(by: { $0.rtt < $1.rtt }) else { return }
offset += (best.offset - offset) / 4
```

- **Drift:** playback speeds up or slows down by at most 0.3% to stay on target. Over 30 ms off, it jumps to the right spot.
- **Audio thread:** capture writes into a preallocated single-producer, single-consumer ring, and another thread does the networking.
- **Lost packets** play as silence, never as stale audio.

<details>
<summary>Packet layout</summary>

```text
audio, 36-byte header + Int16 samples, little-endian, fits a 1500-byte MTU

 0  kind        u8      16  hostTimeNs  u64
 1  flags       u8      24  frameCount  u32
 2  channels    u8      28  streamID    u32
 4  sampleRate  u32     32  token       u32
 8  frameIndex  i64
```

</details>

## A WebGL2 engine without three.js

Every 3D model on [paramveersisodiya.com](https://paramveersisodiya.com) is geometry built in TypeScript and drawn by a renderer I wrote for it. No 3D library and no model files.

- Soft shadows from a depth map: 6 taps first, 16 more only where the edge is.
- Contact shading from a second, top-down height map.
- It watches its own frame time and lowers the resolution when a machine can't keep up.
- Scenes load just before they scroll into view.

## Parcelwalaa

Local delivery: four Flutter apps on one Node.js API.

```mermaid
flowchart LR
    Apps["Customer, restaurant,<br>rider and admin apps"] --> API[Express API]
    API --> DB[(PostgreSQL)]
    API --> E{{Order events}} --> IO[Socket.IO]
    IO --> O["order room<br>status, rider location"]
    IO --> V["restaurant room<br>order changes"]
    IO --> R["riders room<br>orders to pick up"]
```

- **Two riders tap accept at once:** the update only matches an unassigned order, so one wins and the other gets a `409`.
- **Placing an order** is one Postgres function. If the items fail, the order rolls back.
- **Rider location** goes out live on every update, but is saved at most every 10 seconds.

## Smaller things

- **Nudge**, Swift: say a reminder and it becomes a real one in Apple Reminders. A rule-based parser works offline, with Apple's on-device model on top where the phone has it.
- **Finch**, Flutter and SQLite: an expense tracker with no account, plus a native WidgetKit widget.
- **[tt-bounty-watch](https://github.com/paramveeRana/tt-bounty-watch)**, Python: a GitHub Action that checks for new Tenstorrent bounties and gets them to Slack.

---

[paramveersisodiya.com](https://paramveersisodiya.com) · [param@paramveersisodiya.com](mailto:param@paramveersisodiya.com)
