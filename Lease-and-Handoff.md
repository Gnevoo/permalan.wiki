Only one player hosts the world at a time. PermaLAN enforces this with a **lease** stored in the world's main cloud (`worlds/<cloudId>/lease.json`), using compare-and-swap writes — no central coordination server is involved.

## The lease

`lease.json` is the single mutable coordination file. It carries:

| Field | Meaning |
|---|---|
| `epoch` | Bumped every time the lease changes hands; fences old hosts |
| `head` | Cloud path of the newest manifest (the current world state) |
| `holder` | Who holds the lease (installation id and player name) |
| `state` | `STARTING`, `HOSTING`, `HANDOFF`, or `IDLE` |
| `transports` | Routes guests can try (published by Hopline; same JSON format as 1.2.x) |
| `heartbeatMillis` | Last heartbeat, in the cloud server's time |
| `hostingSinceMillis` | When `state` became `HOSTING` (server clock) |
| `startPhase`, `startProgress` | While starting: `downloading`, `confirming`, or `opening`; while leaving: **`closing`** (with optional 0–100 progress), shown to waiting guests |

## Compare-and-swap, TTL, and fencing

- **Compare-and-swap (CAS):** every write to the lease must match the version previously read:
  - **Dropbox:** file `rev` with update mode.
  - **S3-compatible (R2, B2, MinIO):** `If-Match` / `If-None-Match: *` (verified during setup).
  - **Google Apps Script (`gscript`):** LockService plus a version counter.
  - **Google Drive v3 (`gdrive` and `gboxes`):** Drive v3 has no native `If-Match` / ETag writes, so PermaLAN checks the file's `version`, writes with a random per-call nonce in `appProperties.plw`, waits a **2-second settle delay**, and re-reads to confirm its nonce won. Create-if-absent keeps the oldest same-name file and deletes duplicates.
- **TTL 120 s, heartbeat every 30 s.** A lease is alive only if its heartbeat is newer than 120 s, measured using the cloud server's clock rather than the local PC's clock.
- **Epoch fencing.** Every heartbeat, head commit, and release checks the holder id and epoch. A host that lost the lease sees its CAS write fail and stops updating the world, preventing two hosts from overwriting each other.
- **Claim before download.** A player becoming host claims the lease first (`STARTING`), keeps it alive while downloading, confirming mods, and opening the world, and publishes `startPhase` so waiting guests see progress. Only the player whose claim wins downloads the world.

## Crash recovery

If the host crashes, closes abruptly, or loses internet, its heartbeats stop and the lease **expires after the 120 s TTL**. Another player can then claim the lease with `epoch + 1`, download the head snapshot, and host the world. Changes made after the last successful upload are not in the cloud.

If the old host comes back after someone else took over, its writes fail on the epoch check. It shows a **You are no longer this world's master** screen ("Another player took over the world. Changes made since the last upload are not in the cloud.") so it cannot overwrite the newer version. Guests still connected to the old host are kicked with a matching explanation.

## Handoff: the host leaves

When the host leaves (Save & Quit or closing the game), it publishes `startPhase = "closing"` **before kicking players** (fixed in 1.3.0), uploads the final snapshot, and releases the lease. The election for the next host is performed **entirely by the clients through the cloud**:

```mermaid
sequenceDiagram
    autonumber
    participant H as Host
    participant C as Cloud folder
    participant P as Players still online

    H->>C: Set startPhase = "closing" (B46)
    H-->>P: Disconnect
    H->>C: Final upload: new packs, manifest, commit head
    H->>C: Release lease (CAS, state IDLE)
    P->>P: "The host has disconnected. Keep playing?"
    P->>C: Players who said yes create handoff/id.json<br/>(name, time, random value)
    P->>C: Poll lease every 2 s (wait while host is saving,<br/>or max 150 s for release)
    Note over P,C: 8 s collection window
    P->>P: Order candidates: preferred hosts first,<br/>then lowest random value
    P->>C: Winner checks if someone else already claimed,<br/>otherwise claims lease, downloads, and opens world
    C-->>P: Others see the new holder and connect
```

Key timings and rules:

1. Players who click **Yes, keep playing** each write `worlds/<cloudId>/handoff/<id>.json` with their name, server timestamp, and a random number.
2. While the old host has `startPhase == "closing"` and its lease heartbeat is fresh, waiting players see **"… is saving the world to the cloud"** (with percentage when available) instead of repeatedly failing to reconnect to a server that is shutting down.
3. Otherwise, they wait up to **150 s** (polling every **2 s**) until the lease is no longer alive with the old holder. (If a guest merely lost connection while the old host is still running normally, it retries connecting to the old host directly.)
4. After an **8 s collection window**, entries newer than **5 minutes** are ordered: names listed in **preferred hosts** come first (in configured order), and everyone else is ordered by their random value (tie-broken by name, then id).
5. **No false "you are the new host" messages (fixed in 1.3.0):** Before claiming, the chosen candidate checks whether another player (such as someone joining from the server list) already claimed the lease. If so, it joins them silently. If a race happens while trying to host, it checks the lease again and joins the winner instead of failing with an error.
6. If the chosen host does not claim the lease within **90 s**, it is excluded and the remaining clients deterministically repeat the election.

Each client deletes its own handoff file when connecting or giving up; the new host cleans up entries older than **10 minutes** when its session starts. If nobody chooses to keep playing, the world stays saved in the cloud until someone joins again.

Related: [How It Works](How-It-Works) · [Connecting](Connecting) · [World Settings](World-Settings) · [Storage Format](Storage-Format)
