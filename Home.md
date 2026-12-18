# PermaLAN

**PermaLAN** is a Minecraft mod for **Fabric** and **NeoForge** (Minecraft Java Edition 1.20.1 to 26.4.1) that turns a singleplayer world into a permanent world your friends can join any time. The world is stored in your own cloud — Dropbox, Google Drive through a small Apps Script bridge you deploy, or any S3-compatible bucket such as Cloudflare R2 — or spread over several of them, and it is hosted by whoever is playing at that moment. When the host leaves, the world is uploaded and another online player takes over. Friends never exchange IPs: they join with a single invite code that starts with `permalan1:`.

## How a session looks

```mermaid
flowchart LR
    A["Host plays the world"] --> B["Changes upload to the cloud folder<br/>periodically and on exit"]
    B --> C["Host leaves"]
    C --> D["Another online player is offered<br/>to keep playing and takes over"]
    D --> A
    E["Friends join at any time<br/>with the invite code"] --> A
```

Whoever is playing hosts the world. While playing, only changed chunks are uploaded to the cloud folder; when the host leaves and the final upload is done, the players still online are offered to keep playing and one of them becomes the new host. Friends join at any time by pasting the invite code into Minecraft. There is no server to rent, no IP to exchange, and no server run by the author.

## Wiki pages

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Install the mod, make a world permanent, connect a cloud and invite friends |
| [Cloud Providers](Cloud-Providers) | Dropbox, Google Drive and S3/R2: what each needs, how to connect it, several clouds per world and moving a world |
| [How It Works](How-It-Works) | Components and the life of a host session |
| [Connecting](Connecting) | Connection order: direct routes, P2P hole punching with the relay fallback |
| [Lease and Handoff](Lease-and-Handoff) | Who hosts, crash recovery and how the next host is chosen |
| [Storage Format](Storage-Format) | Chunks, packs, manifests, compression, compaction and cloud retention |
| [World Settings](World-Settings) | Every world setting and server appearance |
| [Backups](Backups) | Local backups in "PermaLAN backups" |
| [Comparison](Comparison) | PermaLAN next to similar mods |
| [Security and Privacy](Security-and-Privacy) | Invites, what is logged, third-party services |
| [FAQ](FAQ) | Short answers to common questions |

## Links

- Source code: <https://github.com/Gnevoo/permalan>
- Setup guide with screenshots: [docs/GUIDE.md](https://github.com/Gnevoo/permalan/blob/main/docs/GUIDE.md)
- Questions and bug reports: [issues](https://github.com/Gnevoo/permalan/issues) or Discord [**lex05**](https://discord.com/users/461604931489628164)
- License: MIT © 2026 Gnevoo

<sub>Note: e4mc integration/compatibility has been removed at the author's request.</sub>
