# PermaLAN

**PermaLAN** is a Minecraft mod (version **1.3.5**) for **Fabric**, **NeoForge**, and **Forge** (1.20.1 only) that turns a singleplayer world into a permanent world your friends can join at any time. The world is stored in your own cloud — **Google Drive** (one-click sign-in, per-friend accounts, or your own Apps Script bridge), **Dropbox**, or any **S3-compatible** bucket such as Cloudflare R2 — or spread over several of them, and it is hosted by whoever is playing at that moment. When the host leaves, the world is saved to the cloud and another online player takes over. Friends never exchange IPs: they join with a single invite code starting with `permalan1:`.

Since **1.3.0**, the connection layer (LAN, UPnP, P2P hole punching, encrypted relays, `hop1:` invites, identities, passwords, and skins) lives in its own mod, **[Hopline](https://github.com/Gnevoo/hopline)**. You install **PermaLAN** and **Hopline** (only 1.3.3 and 1.3.4 had it inside the jar), plus Fabric API and Fabric Language Kotlin on Fabric, Kotlin for Forge on NeoForge, or Kotlin for Forge 4.13.0+ on Forge 1.20.1. See [Requirements and Compatibility](Requirements-and-Compatibility) for supported Minecraft versions and modpack notes.

## How a session looks

```mermaid
flowchart LR
    A["Host plays the world"] --> B["Changes upload to the cloud folder<br/>periodically and on exit"]
    B --> C["Host leaves"]
    C --> D["Another online player is offered<br/>to keep playing and takes over"]
    D --> A
    E["Friends join at any time<br/>with the invite code"] --> A
```

Whoever is playing hosts the world. While playing, only changed chunks are uploaded to the cloud folder; when the host leaves and the final upload finishes, players still online are offered to keep playing and one of them becomes the new host. Friends join at any time by pasting the invite code into Minecraft. There is no server to rent and no IP to exchange.

## Technical overview / architecture

PermaLAN separates **cloud persistence and host coordination** (in PermaLAN) from **networking and player features** (in Hopline). No central server runs the game world or coordinates who hosts:

- **[How It Works](How-It-Works)** — Overall components, cloud folder layout, and the full lifecycle of a host session.
- **[Lease and Handoff](Lease-and-Handoff)** — Compare-and-swap locking (`lease.json`), epochs, TTL/heartbeat, crash recovery, and the client-driven handoff election.
- **[Storage Format](Storage-Format)** — Chunk hashing, immutable packs, manifests, loose-file compression, compaction, local cache, and cloud retention (GC).
- **[Google Drive](Google-Drive)** — One-click OAuth setup, the `drive.file` scope, the token-exchange broker, the per-friend "boxes" layout and Google Picker flow, revocation, and migration to Apps Script.
- **[Hopline wiki](https://github.com/Gnevoo/hopline/wiki)** — Deep dive into LAN, UPnP, UDP hole punching (STUN/KCP/SecureChannel), iroh-compatible relays, ntfy signaling, `hop1:` invites, skins, player passwords, and voice chat.

## Wiki pages

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Install PermaLAN, upgrade from 1.2.x, make a world permanent, connect a cloud, and invite friends |
| [Requirements and Compatibility](Requirements-and-Compatibility) | Loaders, Minecraft/Java versions, required mods, modpack mirroring, torn-region fix, and how the mod check works |
| [Cloud Providers](Cloud-Providers) | Google Drive, Dropbox, and S3/R2 at a glance, several clouds per world, and moving a world |
| [Google Drive](Google-Drive) | Detailed guide to one-click sign-in, per-friend Google accounts, the broker, Drive layout, sharing/Picker, revocation, and Apps Script migration |
| [How It Works](How-It-Works) | Components and the life of a host session |
| [Connecting](Connecting) | How PermaLAN picks a host and a short summary of Hopline's connection routes (with links to the Hopline wiki) |
| [Lease and Handoff](Lease-and-Handoff) | Who hosts, crash recovery, closing phase, and how the next host is chosen |
| [Storage Format](Storage-Format) | Chunks, packs, manifests, compression, compaction, local cache, and cloud retention |
| [World Settings](World-Settings) | Every world setting, server appearance, and PermaLAN's PC-wide settings page |
| [Backups](Backups) | Local backups in "PermaLAN backups" |
| [Comparison](Comparison) | PermaLAN next to similar and host-only mods |
| [Security and Privacy](Security-and-Privacy) | Invites, encryption, what is logged, update checks, and third-party services |
| [FAQ](FAQ) | Short answers to common questions |

## Links

- Source code: <https://github.com/Gnevoo/permalan>
- Hopline wiki: <https://github.com/Gnevoo/hopline/wiki>
- Setup guide with screenshots: [docs/GUIDE.md](https://github.com/Gnevoo/permalan/blob/main/docs/GUIDE.md)
- Questions and bug reports: [issues](https://github.com/Gnevoo/permalan/issues) or [Discord server](https://discord.gg/bYCJXYBxtj)
- Support: [Ko-fi](https://ko-fi.com/lxgnzlz05)
- License: MIT © 2026 Gnevoo
