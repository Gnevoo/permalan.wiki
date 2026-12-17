PermaLAN has no central server. Every player runs the mod inside Minecraft; the shared state lives in a folder in your cloud storage, and the cloud's conditional writes (compare-and-swap) are the only authority on who is hosting.

## Components

```mermaid
flowchart LR
    subgraph clients["Players' computers: Minecraft + PermaLAN"]
        H["Host: plays the world,<br/>uploads changes, holds the lease"]
        G["Guest: joins with the invite"]
    end
    subgraph cloud["Your cloud folder: Dropbox, Google Drive or S3/R2"]
        L["lease.json: holder, epoch, head, routes"]
        S["settings.json, mods.json,<br/>identities.json, skins, icon"]
        M["manifests/ and packs/: world data"]
        X["handoff/ and p2p/: coordination files"]
    end
    NT["ntfy.sh (optional)<br/>encrypted P2P signaling"]
    ST["STUN servers<br/>stun.cloudflare.com:3478<br/>stun.l.google.com:19302"]

    H -->|"CAS writes, heartbeats, uploads"| L
    H --> M
    H --> S
    G -->|"read lease"| L
    G -->|"download packs"| M
    G -.->|"P2P join request"| NT
    NT -.-> H
    G -.->|"fallback: request file"| X
    H -.->|"STUN queries"| ST
    G -.->|"STUN queries"| ST
```

| Component | Role |
|---|---|
| Minecraft client with PermaLAN | Runs the integrated server, builds and uploads snapshots, holds or claims the lease, runs the handoff election |
| Your cloud folder | Single source of truth: lease, settings, manifests, packs, handoff candidates, P2P requests |
| ntfy.sh (optional) | Instant, encrypted delivery of the P2P join request from guest to host; the cloud folder is the fallback |
| STUN servers | Tell each side its public UDP address so P2P hole punching can work |
| e4mc (optional) | Last-resort connection path, only when the host has the e4mc mod installed |
| Mojang | Skins: the host downloads them and sends them to clients |

### What lives in the cloud

Everything for a world sits under `worlds/<cloudId>/`:

- `lease.json` — who hosts, the epoch, the head manifest, published routes, heartbeat and start phase.
- `settings.json` — the [world settings](World-Settings); `mods.json` — the world's mod list; `identities.json` — one stable identity per player and their password public keys; `skins.json`, `skins/` and `icon.png` — skins and server appearance.
- `manifests/<gen>.json` and `packs/<gen>-<seq>.pack` — snapshots of the world (see [Storage Format](Storage-Format)).
- `handoff/<id>.json` — handoff candidacies; `p2p/<clientId>.json` — encrypted P2P join requests.

## A host session

```mermaid
sequenceDiagram
    autonumber
    participant H as Host
    participant C as Cloud folder
    participant G as Guests
    participant T as ntfy and STUN

    H->>C: Claim lease with CAS: epoch + 1, state STARTING
    H->>C: Publish start phase: downloading, confirming, opening
    H->>C: Download missing packs, or skip if local copy is at head
    H->>H: Open the world
    H->>C: Read settings.json
    H->>H: Apply settings: access, whitelist, difficulty...
    H->>C: Publish routes and heartbeat (state HOSTING)
    G->>C: Read lease: routes and state
    G->>T: P2P hole punching, optional ntfy signaling
    G->>H: Connect: direct route, P2P or e4mc
    loop Every 5, 10 or 15 min (world setting)
        H->>C: Upload changed chunks: new packs, new manifest
        H->>C: Commit head with CAS (epoch check)
    end
    H->>C: Final upload on exit
    H->>C: Release lease (CAS, state IDLE)
```

1. **Claim.** The player who starts the world claims the lease before downloading anything, bumping the epoch. While downloading, confirming mods and opening, the claim is kept alive and the start phase is published so guests see what the host is doing.
2. **Download.** Only packs missing from the local cache are downloaded; if the local copy is already at the cloud head, the download is skipped.
3. **Settings.** The host reads `settings.json` and applies it (online/offline mode, whitelist, difficulty, default game mode, PvP, commands for players) before players can join.
4. **Open and publish.** The world is opened and the host publishes its routes: direct ones (LAN, Tailscale, UPnP), a P2P offer, and e4mc if installed.
5. **Play.** A heartbeat refreshes the lease every 30 s. Every 5, 10 or 15 minutes (and immediately when the world session starts) the host uploads changed chunks as new packs plus a new manifest, then commits the new head only if it still holds the lease at the current epoch.
6. **Exit.** The host uploads the final snapshot, then releases the lease. If players are still online, the [handoff](Lease-and-Handoff) election picks the next host.

There is no lock on the cloud files other than the lease: compare-and-swap on `lease.json` guarantees that at most one host can move the world forward.
