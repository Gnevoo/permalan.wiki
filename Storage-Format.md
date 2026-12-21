The world is not uploaded as one giant archive. PermaLAN splits region files into Minecraft's own chunks, hashes each one, and uploads only what changed, packed into immutable pack files per snapshot.

## From a world folder to a snapshot

```mermaid
flowchart LR
    W["World folder: region files (*.mca),<br/>level.dat and other loose files"] --> SM["StagingMirror:<br/>stable copy + ChunkPosCheck (B53)"]
    SM --> S["Split region files into chunks;<br/>list loose files"]
    S --> H["Hash every chunk and loose file<br/>(SHA-256)"]
    H --> D{"Changed since the<br/>previous manifest?"}
    D -->|"no"| K["Not uploaded"]
    D -->|"yes"| B["Changed blobs"]
    B --> P["packs/gen-seq.pack<br/>immutable pack files"]
    P --> M["manifests/gen.json<br/>each file and chunk maps to<br/>pack, offset, length, hash"]
    M --> HD["head pointer committed in<br/>lease.json with compare-and-swap"]
```

## Safe staging mirror (1.3.0)

Before hashing and packing, `StagingMirror` copies changed files from the live world folder into a staging directory (skipping `session.lock`). To prevent uploading half-written region files while Minecraft is saving:

- Each file is copied in a **stable-copy loop** (up to **5 attempts**), verifying that source size and millisecond modification time match before and after the copy.
- For `region/*.mca` and `entities/` files, `ChunkPosCheck` decompresses each chunk (GZIP, ZLIB, or uncompressed) and confirms it belongs to the slot matching its coordinates.
- On the first mirror with a new staging directory, all region files are re-copied and verified (recorded by a `.verified-b53` marker file).
- If two identical stable copies show the same damage, the damage is in the world file itself; PermaLAN logs a warning and uploads it as is.

## Chunks and exclusions

- Region files (`.mca` inside `region/`, `entities/`, and `poi/`) are split into chunks.
- Each chunk is identified by the **SHA-256 of its content** and kept in Minecraft's own compression, so identical chunks are stored only once.
- Other files (`level.dat`, `playerdata/`, modded data files, etc.) are stored as loose files identified the same way.
- **Excluded from scans:** `session.lock`, `*.tmp`, `permalan/` inside the world directory, and Distant Horizons LOD cache files (`DistantHorizons.sqlite*`).

## Packs and the manifest

- Blobs (chunks and loose files) are packed into immutable files named `packs/<gen>-<seq>.pack`.
- A manifest `manifests/<gen>.json` maps **every file and every chunk** to `(pack, offset, length, hash)`.
- Packs are uploaded first; the manifest is written only after every pack it references is safely in the cloud.
- The manifest's `head` pointer in `lease.json` is updated with compare-and-swap and epoch fencing (see [Lease and Handoff](Lease-and-Handoff)).

## Incremental upload

- Each upload compares hashes against the previous manifest and uploads **only changed blobs**. A save with no changes uploads nothing.
- Uploads run every **5, 10, or 15 minutes** (world setting; override with `-Dpermalan.uploadIntervalSeconds=N`, min 30 s) and **on exit**.

## Compression of loose files

Loose files that are not already compressed (`.dat`, `.mca`, `.gz`, `.zip`, `.png`, `.jpg`, `.ogg`), are larger than 512 bytes, and compress to less than 90% of their original size are deflate-compressed before storage (manifest `formatVersion` 2). Region chunks are already compressed and are not re-compressed.

Loose-file compression is **on by default**; launch with `-Dpermalan.compressLooseFiles=false` to disable it.

## Compaction

Packs are immutable, so overwritten blobs become dead bytes in older packs. When at least **30% of referenced pack bytes are dead** and dead data is at least **1 MiB**, compaction rewrites packs whose **live ratio is below 0.5** into fresh packs and retires the old ones (up to **64 MiB** rewritten per upload).

## Local pack cache

Downloaded packs are cached per world in `<gameDir>/permalan-cache/<cloudId>/`. Taking over as host usually downloads only packs created since this PC last hosted. When the local copy is already at the cloud head, downloading is skipped completely.

## Cloud retention (garbage collection)

Old snapshots are kept as history:

- the **newest manifest of each hour for 48 hours**;
- the **newest manifest of each UTC day for 14 days**.

Manifests and packs no longer referenced by any kept manifest are deleted. A manifest younger than **2 hours** and the manifest immediately before the head are never deleted, so slow joiners finish downloading safely.

## Cloud layout

On folder-based providers (Dropbox, S3/R2, Google Drive one-click `gdrive`, and Apps Script `gscript`):

```text
worlds/<cloudId>/
  lease.json                 holder, epoch, head, routes, heartbeat, start/closing phase
  settings.json              world settings (written with CAS)
  mods.json                  world mod list (+ optional nested and detected client lists)
  identities.json            stable player identities + password public keys
  skins.json, skins/<sha>.png
  icon.png                   server appearance icon
  manifests/<gen>.json       snapshot index
  packs/<gen>-<seq>.pack     immutable data packs
  handoff/<id>.json          handoff candidates
  p2p/<clientId>.json        encrypted P2P join requests (fallback signaling)
  volumes.json               extra clouds, if configured
  moved.json                 redirect note, if the world was moved away
```

On **Google Drive per-friend account mode (`gboxes`)**, these same virtual paths are mapped onto 96 pre-created box files using a CAS-protected `dir` file; see [Google Drive](Google-Drive#layout-2-each-friends-own-account-gboxes).

Related: [How It Works](How-It-Works) · [Requirements and Compatibility](Requirements-and-Compatibility) · [Backups](Backups) · [Lease and Handoff](Lease-and-Handoff)
