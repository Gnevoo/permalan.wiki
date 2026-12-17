Only one player hosts the world at a time. PermaLAN enforces this with a **lease** stored in the world's cloud folder (`worlds/<cloudId>/lease.json`), using the cloud's conditional writes — no third-party service is involved.

## The lease

`lease.json` is the single mutable coordination file. It carries:

| Field | Meaning |
|---|---|
| `epoch` | Bumped every time the lease changes hands; fences old hosts |
| `head` | Cloud path of the newest manifest (the current world state) |
| `holder` | Who holds the lease (installation id and player name) |
| `state` | `STARTING`, `HOSTING`, `HANDOFF` or `IDLE` |
| `transports` | Routes guests can try (direct, P2P, e4mc) |
| `heartbeatMillis` | Last heartbeat, in the cloud server's time |
| `startPhase`, `startProgress` | While starting: `downloading`, `confirming` or `opening`, shown to waiting guests |

## Compare-and-swap, TTL and fencing

- **Compare-and-swap (CAS):** every write to the lease must present the version it read. Dropbox uses the file's rev with update mode; the Google Drive script uses LockService plus a version counter; S3 uses `If-Match` / `If-None-Match: *`. If two players try to claim the world at the same moment, exactly one write wins.
- **TTL 120 s, heartbeat every 30 s.** A lease is alive only if its heartbeat is newer than 120 s, measured with the cloud's server time, not the local clock.
- **Epoch fencing.** Every heartbeat, head commit and release checks the holder id and the epoch it was granted. A host that lost the lease (another player took over with a higher epoch) sees its CAS write fail and can no longer move the world forward, so two hosts never overwrite each other.
- **Claim before download.** A player becoming host claims the lease first (`STARTING`), keeps it alive with a heartbeat every 30 s while downloading, confirming mods and opening the world (for at most 15 minutes), and publishes the start phase so guests waiting see what is happening. Only a player whose claim wins downloads the world.

## Crash recovery

If the host crashes, closes the game abruptly or loses its connection, its heartbeats stop and the lease **expires after the 120 s TTL**. From then on another player can claim the lease with `epoch + 1`, download the head snapshot and host the world. Changes made after the last successful upload are not in the cloud.

If the old host comes back after someone else took over, its writes fail on the epoch check. It receives a **Lease lost** message ("Another player took over the world") with a **Join again** button, so it can join the new host with the good version instead of keeping a dead copy. Guests still connected to the old host are disconnected with the same explanation.

## Handoff: the host leaves

When the host leaves (Save & Quit or closing the game), it uploads the final snapshot and releases the lease. The election for the next host is done **entirely by the clients through the cloud folder**:

```mermaid
sequenceDiagram
    autonumber
    participant H as Host
    participant C as Cloud folder
    participant P as Players still online

    H->>C: Final upload: new packs, manifest, commit head
    H->>C: Release lease (CAS, state IDLE)
    H-->>P: Disconnect
    P->>P: "The host has disconnected. Keep playing?"
    P->>C: Players who said yes create handoff/id.json<br/>(name, time, random value)
    P->>C: Poll lease every 2 s until it is free (max 150 s)
    Note over P,C: 8 s collection window
    P->>P: Order candidates: preferred hosts first,<br/>then lowest random value
    P->>C: Winner claims the lease, downloads and opens the world
    C-->>P: Others see the new holder in the lease and connect
```

How the winner is chosen:

1. Players who answer **Yes, keep playing** each create `worlds/<cloudId>/handoff/<id>.json` with their name, a time and a random number.
2. They wait until the lease is no longer alive with the old holder (the host releases it after its final upload, or it expires after 120 s), polling every 2 s for up to 150 s.
3. After an **8 s collection window**, entries newer than 5 minutes are ordered: names in the world setting **preferred hosts** come first, in that order; everyone else is ordered by their random number.
4. The first candidate is the chosen host. It runs the normal host path (claim, download, open, publish). The others wait for it to take the lease and then connect to it; if the chosen one does not take the lease within 90 s, it is removed from the list and the choice is repeated deterministically by every client.

Each client deletes its own handoff file when it connects or gives up; the new host deletes entries older than 10 minutes when its session starts. If nobody says yes, the world stays saved in the cloud until someone joins again with the invite.

Related: [How It Works](How-It-Works) · [Connecting](Connecting) · [World Settings](World-Settings) · [Storage Format](Storage-Format)
