The world is not uploaded as one archive. PermaLAN splits region files into Minecraft's own chunks, hashes each one, and uploads only what changed, packed into a few immutable files per snapshot.

## From a world folder to a snapshot

```mermaid
flowchart LR
    W["World folder: region files (*.mca),<br/>level.dat and other loose files"] --> S["Split region files into chunks;<br/>list loose files"]
    S --> H["Hash every chunk and loose file<br/>(SHA-256)"]
    H --> D{"Changed since the<br/>previous manifest?"}
    D -->|"no"| K["Not uploaded"]
    D -->|"yes"| B["Changed blobs"]
    B --> P["packs/gen-seq.pack<br/>immutable pack files"]
    P --> M["manifests/gen.json<br/>each file and chunk maps to<br/>pack, offset, length, hash"]
    M --> HD["head pointer committed in<br/>lease.json with compare-and-swap"]
```

## Chunks

- Region files (`.mca`, including `region/`, `entities/` and `poi/`) are split into chunks.
- Each chunk is identified by the **SHA-256 of its content** and stored still in Minecraft's own compression, so identical chunks are stored only once.
- Other files (`level.dat`, `playerdata/`, etc.) are "loose files" identified the same way.

## Packs and the manifest

- Blobs (chunks and loose files) are packed into immutable files named `packs/<gen>-<seq>.pack`.
- A manifest `manifests/<gen>.json` maps **every file and every chunk** to its location: `(pack, offset, length, hash)`.
- The manifest's `head` is stored in `lease.json` and changed only through compare-and-swap, together with the epoch check (see [Lease and Handoff](Lease-and-Handoff)).
- Packs are uploaded first; the manifest is written only after every pack it references is in the cloud.

## Incremental upload

- On each upload the host compares the hashes with the previous manifest and uploads **only changed chunks**. A save with nothing changed uploads nothing.
- Uploads happen every **5, 10 or 15 minutes** (a world setting) and **on exit**.
- Distant Horizons LOD files are never uploaded.

## Compression of loose files

Loose files that are not `.dat`, `.mca`, `.gz`, `.zip`, `.png`, `.jpg` or `.ogg`, are larger than 512 bytes, and compress to less than 90% of their size are deflate-compressed before being stored. This is recorded as manifest `formatVersion` 2. Region chunks are not re-compressed: they already are.

## Compaction

A pack is immutable, but some of its blobs become dead when a newer snapshot stops referencing them. When at least **30% of pack bytes are dead** and that dead data is at least **1 MiB**, compaction rewrites the packs whose **live ratio is below 0.5** into new packs and retires the old ones. At most **64 MB** is rewritten per upload.

## Local pack cache

Downloaded packs are kept in a local cache per world (`<gameDir>/permalan-cache/<cloudId>/`). Downloads reuse packs already on disk, so taking over as host usually needs only the packs that are new since the last time this PC downloaded the world. When the local copy is already at the cloud head, the download is skipped entirely.

## Cloud retention (garbage collection)

Old snapshots are kept as history:

- the **newest manifest of each hour for 48 hours**;
- the **newest manifest of each day for 14 days**.

Manifests and packs that are no longer referenced by any kept manifest are deleted. On top of the history rule, a manifest younger than **2 hours** and the manifest immediately before the head are never deleted, because a joining player may still be downloading them.

The space used and the free space in the cloud are shown in the **PermaLAN** panel.

## Cloud layout

```
worlds/<cloudId>/
  lease.json                 holder, epoch, head, routes, heartbeat, start phase
  settings.json              world settings (written with CAS)
  mods.json                  the world's mod list
  identities.json            one stable identity per player (+ password public keys)
  skins.json, skins/<sha>.png
  icon.png                   server appearance icon
  manifests/<gen>.json       snapshot index
  packs/<gen>-<seq>.pack     immutable data packs
  handoff/<id>.json          handoff candidates
  p2p/<clientId>.json        encrypted P2P join requests
```

Related: [How It Works](How-It-Works) · [Backups](Backups) · [Lease and Handoff](Lease-and-Handoff)
