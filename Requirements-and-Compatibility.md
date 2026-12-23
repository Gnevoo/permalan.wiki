PermaLAN is a **client-side only** mod: only the players need it (it works with the vanilla integrated server). Its connection layer is a separate mod, **[Hopline](https://github.com/Gnevoo/hopline)**, which you install next to it.

## Supported Minecraft versions

| Minecraft | Fabric | NeoForge | Forge | Java |
|---|---|---|---|---|
| 1.20.1 (`1.20`–`1.20.1`) | Yes | — | Yes | Java 17 |
| 1.21.1 (`1.21`–`1.21.1`) | Yes | Yes | — | Java 21 |
| 1.21.11 | Yes | Yes | — | Java 21 |
| 26.1.2 | Yes | Yes | — | Java 25 |
| 26.2 | Yes | Yes | — | Java 25 |
| 26.3 | Yes | Yes | — | Java 25 |
| 26.4.1 | Yes | — | — | Java 25 |

The Minecraft launcher normally supplies the required Java version.

## Required mods and loaders

| Loader | Requirements |
|---|---|
| **Fabric** | Fabric Loader **0.16.0 or newer**, **Fabric API**, **Fabric Language Kotlin**, and **Hopline** |
| **NeoForge** | **Kotlin for Forge** (`[5,)`) and **Hopline** |
| **Forge (1.20.1)** | **Kotlin for Forge 4.13.0 or newer** and **Hopline 1.1.1 or newer** |

Hopline is a separate required mod: 1.0.0 or newer (1.1.1 or newer on Forge 1.20.1); **1.1.1 is recommended**. Get it from [CurseForge](https://www.curseforge.com/minecraft/mc-mods/hopline), [Modrinth](https://modrinth.com/mod/hopline) or [GitHub Releases](https://github.com/Gnevoo/hopline/releases). Only PermaLAN 1.3.3 and 1.3.4 had it inside the jar: if you update from one of them, install Hopline too.

Every player in the group needs PermaLAN (1.3.3 or newer recommended) and the same world mods. Everyone should upgrade together so everyone supports the current relays and cloud options.

## Cloud storage requirements

You need one of the following:

- A **Google** account (recommended: [one-click Google Drive or per-friend accounts](Google-Drive); advanced: your own Apps Script bridge).
- A **Dropbox** account (with an app configured as **App folder**).
- An **S3-compatible** bucket that supports conditional writes (`If-Match` / `If-None-Match: *`), such as Cloudflare R2, Backblaze B2, or MinIO.

## Compatibility with large and heavily modded modpacks

PermaLAN can store and sync heavily modded worlds, with a few practical things to keep in mind.

### What gets mirrored

PermaLAN snapshots the **entire world folder** — including modded dimension folders, region/entity/POI `.mca` files, `level.dat`, `playerdata/`, and modded data files — and uploads only changed chunks and files.

Only these files are excluded from uploads:

- `session.lock`
- Temporary files ending in `.tmp`
- The `permalan/` folder inside the world directory
- Distant Horizons LOD cache files (`DistantHorizons.sqlite*`, including `-wal` and `-shm` files), because they are large, rebuilt automatically, and written continuously during gameplay

Because large modpacks produce larger world folders and more generated chunks:

- **Cloud space matters.** Free tiers fill up faster on heavily modded worlds (Dropbox free is 2 GB; Google Drive is 15 GB; Cloudflare R2 is 10 GB free). You can combine accounts with [Several clouds per world](Cloud-Providers#several-clouds-per-world).
- **Google Drive "each friend's own account" mode (`gboxes`)** uses a fixed pool of 96 files (`box-000`–`box-095`). Small and medium worlds fit comfortably inside those packs, but worlds with very large or many historical snapshots rely on compaction and pack sizes. See [Google Drive](Google-Drive#files-and-folders-created-in-drive).
- **Upload and download time** depend on your internet speed and cloud provider limits. On exit, the sync gets a 3-minute base deadline (extended automatically so active attempts and retries are not cut short).

### Every player needs the same world mods

Modded blocks, items, entities, and worldgen require every player (and anyone who takes over as host) to have the same content mods installed. Opening a modded world without one of its mods would delete that mod's blocks and items, so PermaLAN checks mod lists before you join or host.

### How the mod-list check works

PermaLAN stores the world's mod list in `worlds/<cloudId>/mods.json` (fields: `version`, `mods`, optional `nested`, and optional `client`). When comparing your local mods against `mods.json`:

1. **System and internal entries are dropped:** `java`, `minecraft`, `fabricloader`, `mixinextras`, `forge`, `neoforge`, PermaLAN, Hopline, and every `fabric-*` entry (since 1.3.5 also `fabric-api` and `fabric-language-kotlin`).
   - **Libraries are ignored too (1.3.5):** a built-in list of libraries and fix mods that add no blocks, items, or worldgen (Kotlin for Forge, Architectury, GeckoLib, Balm, ResourcefulLib…). On Fabric, any mod with Mod Menu's `library` badge counts as well, as long as its files contain no content.
2. **Client-only and optional mods are ignored (fixed in 1.3.0):**
   - A built-in list covers common client/optional/performance mods (such as `hopline`, `krypton`, `sodium`, `iris`, `embeddium`, `oculus`, `rubidium`, `modmenu`, minimaps like Xaero's/JourneyMap/VoxelMap, HUD/UI mods like JEI/REI/EMI/Jade/WTHIT, `distanthorizons`, `voicechat`, `dreamsmenu`, `ferritecore`, `lithium`, `modernfix`, `c2me`, `cloth-config`, `yet_another_config_lib_v3`, and others).
   - **Automatic loader detection:** on Fabric, mods declaring `"environment": "client"` are detected automatically; on NeoForge, mods whose `displayTest` is `IGNORE_ALL_VERSION` or `IGNORE_SERVER_VERSION` are detected automatically. On Forge 1.20.1, mods whose `displayTest` is `IGNORE_SERVER_VERSION` (or similar client-only markers) are detected the same way as on NeoForge. Detected client-only ids are also recorded in `mods.json` under `client` and never compared.
   - Mods bundled inside another mod (jar-in-jar) are also excluded; since 1.3.5 on NeoForge and Forge as well, not only on Fabric.
   - **Ignored mods (1.3.5):** mods chosen in [World settings → Game → Ignored mods](World-Settings#ignored-mods) are not compared for anyone.
3. **Verdict:**
   - **Missing mod** (in `mods.json`, absent locally) → **blocks joining and blocks hosting** so modded content is not deleted. When hosting, you can optionally choose **Remove these mods…**, which saves a backup zip first (if the backup fails, nothing is removed) and removes them from `mods.json`.
   - **Different version** of a world mod → **warns**, and lets you continue anyway. Since 1.3.5 a difference you accepted is not asked again in that world; hosting and joining are remembered separately.
   - **Extra mod** (present locally, not in `mods.json`) → **warns when hosting**, because from then on all players will need it.

### Known caveats and 1.3.0 fixes

- **Torn region files prevented (fixed in 1.3.0):** Before packing a snapshot, PermaLAN mirrors the world into a staging directory. On live worlds, Minecraft can rewrite a region file while it is being copied. Starting in 1.3.0, `StagingMirror` uses a stable-copy loop (up to 5 attempts verifying size and modification time before and after copying) and `ChunkPosCheck` validates that each chunk in `region/*.mca` and `entities/` files is stored in the slot matching its coordinates and decompresses cleanly. On the first mirror with a new staging directory, all region files are re-copied and verified (tracked by a `.verified-b53` marker file). If a region file is genuinely damaged on disk in two identical stable copies, PermaLAN logs a warning and uploads it as is instead of hanging.
- **Client-side mods (fixed in 1.3.0):** Minimaps, shaders, HUD mods, and other client-only mods no longer trigger false mod-mismatch blocks or warnings when joining or hosting.
- **Never-uploaded worlds from the server list (fixed in 1.3.0):** Opening a permanent world that was never uploaded from the server list now loads it properly and starts the first upload, and duplicate Drive files are cleaned up instead of leaving uploads stuck.
- **Voice chat:** Simple Voice Chat and Plasmo Voice are supported on every connection path through Hopline 1.1.0 or newer. Install the same voice mod on the host and on every guest who wants to talk. Details: [Voice Chat](https://github.com/Gnevoo/hopline/wiki/Voice-Chat) on the Hopline wiki.
- **Distant Horizons:** Supported; LOD cache files (`DistantHorizons.sqlite*`) are kept local and skipped during uploads.
- **Conflicting LAN/tunnel mods:** Hopline warns on the title screen about other mods that open singleplayer worlds to players (such as Custom LAN, LAN World Plug-n-Play, World Host, and Essential), since they are unnecessary alongside PermaLAN and Hopline.
- **Menu replacement mods:** Mods that replace the Singleplayer or Multiplayer screens (such as Dreams Menu) work alongside PermaLAN: permanent worlds stay hidden from Singleplayer, invites stay masked, and joining routes through PermaLAN.

Related: [Getting Started](Getting-Started) · [Storage Format](Storage-Format) · [Backups](Backups) · [Hopline wiki](https://github.com/Gnevoo/hopline/wiki)
