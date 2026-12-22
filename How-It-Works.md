PermaLAN has no central server that runs the game world or coordinates who hosts. Every player runs **PermaLAN** (with Hopline inside) in Minecraft; the shared state lives in a folder in your cloud storage (the world's **main cloud**, optionally helped by extra clouds), and the main cloud's compare-and-swap writes are the only authority on who is hosting. **[Hopline](https://github.com/Gnevoo/hopline/wiki)** handles connecting players to the host (LAN, UPnP, P2P hole punching, and encrypted relay fallback), plus player identities, optional passwords, skins, and `/ping`.

## Components

```mermaid
flowchart LR
    subgraph clients["Players' computers: Minecraft + PermaLAN (with Hopline inside)"]
        H["Host: plays the world,<br/>uploads changes, holds the lease"]
        G["Guest: joins with permalan1: invite"]
    end
    subgraph cloud["Your cloud storage: Google Drive, Dropbox, or S3/R2"]
        L["lease.json: holder, epoch, head, routes"]
        S["settings.json, mods.json,<br/>identities.json, skins, icon"]
        M["manifests/ and packs/: world data"]
        X["handoff/ and p2p/: coordination files"]
        V["volumes.json: extra clouds"]
    end
    EX["Extra clouds (optional)<br/>more packs/"]
    BR["Google Drive broker (gdrive/gboxes only)<br/>OAuth exchange & token refresh"]
    HP["Hopline networking<br/>(STUN, iroh relays, optional ntfy.sh)"]

    H -->|"CAS writes, heartbeats, uploads"| L
    H -->|"new packs go to the cloud<br/>with the most free space"| EX
    G -->|"download packs"| EX
    H --> M
    H --> S
    G -->|"read lease"| L
    G -->|"download packs"| M
    H <-.->|"OAuth token refresh only"| BR
    G <-.->|"direct/P2P/relay via Hopline"| HP
    H <-.->|"stays connected while hosting"| HP
    G -.->|"fallback: request file"| X
```

| Component | Role |
|---|---|
| Minecraft client with **PermaLAN** | Builds and uploads snapshots, holds or claims the lease, runs the handoff election, manages world settings, backups, and cloud providers |
| **Hopline** (inside the PermaLAN jar since 1.3.3) | Connects players (LAN, UPnP, P2P hole punching, iroh relays, ntfy signaling), handles `hop1:` invites (and invite scheme registration for `permalan1:`), player identities, optional passwords, skins, `/ping`, voice chat transport, and daily update checks. See the [Hopline wiki](https://github.com/Gnevoo/hopline/wiki). |
| Your cloud storage (main cloud) | Single source of truth: lease, settings, manifests, packs, handoff candidates, cloud-fallback P2P requests, extra cloud list |
| Extra clouds (optional) | Additional accounts added to spread packs across free space |
| Google Drive sign-in broker *(only for `gdrive` / `gboxes`)* | Handles OAuth code exchange and token refresh so no client secret is shipped in the mod; never sees world data. See [Google Drive](Google-Drive). |
| Mojang | Skin lookups for premium account names (done by the host only, via Hopline) |

### What lives in the cloud

In standard folder-based providers (**Dropbox**, **S3/R2**, **Google Drive one-click `gdrive`**, and **Apps Script `gscript`**), everything sits under `worlds/<cloudId>/`:

- `lease.json` — who hosts, epoch, head manifest, published routes, heartbeat, and start/closing phase.
- `settings.json` — the [world settings](World-Settings).
- `mods.json` — the world's mod list (plus optional `nested` and detected `client` lists).
- `identities.json` — stable player identities and password public keys (managed by Hopline using `cloudId` as the auth domain).
- `skins.json`, `skins/` and `icon.png` — skins and server appearance icon.
- `manifests/<gen>.json` and `packs/<gen>-<seq>.pack` — snapshots of the world (see [Storage Format](Storage-Format)).
- `handoff/<id>.json` — handoff candidacies.
- `p2p/<clientId>.json` — encrypted P2P join requests (fallback signaling via `StorageSignalStore`).
- `volumes.json` — extra clouds holding overflow packs, if any (see [Several clouds per world](Cloud-Providers#several-clouds-per-world)).
- `moved.json` — only in a cloud the world was moved away from: points old invites to the new cloud.

In **Google Drive per-friend account mode (`gboxes`)**, these same virtual paths are stored inside a fixed pool of 96 pre-created Drive files indexed by a CAS-protected `dir` file; see [Google Drive](Google-Drive#layout-2-each-friends-own-account-gboxes).

## A host session

```mermaid
sequenceDiagram
    autonumber
    participant H as Host
    participant C as Cloud folder
    participant G as Guests
    participant N as Hopline (P2P / relay / ntfy)

    H->>C: Claim lease with CAS: epoch + 1, state STARTING
    H->>C: Publish start phase: downloading, confirming, opening
    H->>C: Download missing packs, or skip if local copy is at head
    H->>H: Open the world
    H->>C: Read settings.json
    H->>H: Apply settings: access, whitelist, difficulty...
    H->>C: Publish routes and heartbeat (state HOSTING)
    G->>C: Read lease: routes and state
    G->>N: P2P join request (relay, ntfy, or cloud fallback)
    G->>H: Connect via Hopline (LAN / UPnP / P2P / relay)
    loop Every 5, 10 or 15 min (world setting)
        H->>C: Mirror staging (stable copy check), upload changed chunks & manifest
        H->>C: Commit head with CAS (epoch check)
    end
    H->>C: Publish startPhase = "closing" before kicking players
    H->>C: Final upload on exit
    H->>C: Release lease (CAS, state IDLE)
```

1. **Claim.** The player starting the world claims the lease before downloading anything, bumping the epoch. While downloading, confirming mods, and opening, the claim is kept alive and the start phase is published so waiting guests see progress.
2. **Download.** Only packs missing from the local cache are downloaded; if the local copy is already at the cloud head, the download is skipped.
3. **Settings.** The host reads `settings.json` and applies it (online/offline mode, whitelist, difficulty, default game mode, PvP, commands for players) before players join.
4. **Open and publish.** The world opens and Hopline publishes its routes (LAN, UPnP, and P2P offer with the chosen relay).
5. **Play.** A heartbeat refreshes the lease every 30 s. Every 5, 10, or 15 minutes (and when the session starts), the host mirrors the world with a stable-copy check, uploads changed chunks as new packs plus a new manifest, and commits the new head only if it still holds the lease at the current epoch.
6. **Exit.** Before kicking guests, the host marks `startPhase = "closing"` (so guests wait cleanly instead of failing to reconnect), uploads the final snapshot, and releases the lease. If players remain online, the [handoff](Lease-and-Handoff) election picks the next host.

Compare-and-swap on `lease.json` guarantees that at most one host can advance the world at a time.

## Deep-dive pages

- [Requirements and Compatibility](Requirements-and-Compatibility) — supported versions, required mods, modpacks, and mod checks
- [Lease and Handoff](Lease-and-Handoff) — locking, epochs, TTL, crash recovery, and handoff election
- [Storage Format](Storage-Format) — chunking, packs, manifests, compression, compaction, and GC
- [Google Drive](Google-Drive) — one-click flow, `drive.file`, broker, `gboxes` layout, Picker, and migration
- [Connecting](Connecting) & [Hopline wiki](https://github.com/Gnevoo/hopline/wiki) — transports, P2P, relays, and invites
