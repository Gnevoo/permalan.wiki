## Requirements

- Minecraft Java Edition 1.20.1 (Fabric only), 1.21.1, 1.21.11, 26.1.2, 26.2, 26.3 or 26.4.1 (NeoForge up to 26.3). Java 17 for 1.20.1, Java 21 for 1.21.x, Java 25 for 26.x; the launcher usually provides it.
- **Fabric**: Fabric Loader 0.16 or newer, Fabric API and Fabric Language Kotlin. Or **NeoForge** (nothing else is needed).
- Every player needs PermaLAN and the same world mods.
- A cloud to store the world: Dropbox, Google Drive, or any S3-compatible bucket such as Cloudflare R2, Backblaze B2 or MinIO.

## 1. Install PermaLAN

1. Install Fabric or NeoForge for your Minecraft version. On Fabric also install Fabric API and Fabric Language Kotlin; on NeoForge, Kotlin for Forge.
2. Download PermaLAN from [Modrinth](https://modrinth.com/mod/permalan), [CurseForge](https://www.curseforge.com/minecraft/mc-mods/permalan) or [GitHub Releases](https://github.com/Gnevoo/permalan/releases) and put the `.jar` in your Minecraft `mods` folder.

## 2. Make your world permanent

1. Enter a singleplayer world (new or existing).
2. Open it to LAN (**Singleplayer → Open to LAN**), or run `/permalan enable`.
3. Accept **Make permanent** when asked.

Permanent worlds leave the Singleplayer list and appear in the server list.

## 3. Pick a cloud provider

The first time, the wizard asks where to store the world. Choose one and connect your account:

| Provider | How to set it up |
|---|---|
| **Dropbox** | [Dropbox step by step](https://github.com/Gnevoo/permalan/blob/main/docs/GUIDE.md#dropbox-step-by-step) |
| **Google Drive** | [Google Drive step by step](https://github.com/Gnevoo/permalan/blob/main/docs/GUIDE.md#google-drive-step-by-step) |
| **S3 / Cloudflare R2** | See [Cloud Providers](Cloud-Providers#s3-compatible-buckets-and-cloudflare-r2) and the **Open guide** button in the mod's S3 screen |

Wait for the first upload to finish: the cloud indicator at the top right fills in green, and it turns red if the copy could not be saved.

## 4. Share the invite

Once the world is in the cloud, a chat message appears with a **Copy invite** button. You can also use `/permalan invite` or the **PermaLAN** button on the pause screen. The copied code starts with `permalan1:`; send it to your friends through any private channel.

The invite is a key to the world's folder in the cloud: share it only with people you trust. See [Security and Privacy](Security-and-Privacy).

## 5. Friends join

1. Each friend installs PermaLAN and the same mods.
2. In Minecraft they open **Multiplayer** and paste the invite into **Direct Connection** or **Add Server**. Alternatively, use **Join via PermaLAN** on the Multiplayer screen.
3. The mod reads the world's state from the cloud:
   - You are playing and hosting: the friend connects to you directly.
   - Nobody is hosting: the friend downloads the world from the cloud, opens it and becomes the host.
   - Someone is starting the world right now: the friend waits a few seconds and connects automatically.

## While you play

- The world uploads every 5, 10 or 15 minutes (a world setting; default 5) and on exit.
- On exit, the **Saving world to cloud…** screen shows progress. If the cloud does not respond, the game closes anyway after 3 minutes and anything missing is uploaded the next time someone hosts the world.
- When the host leaves, players still online see **Do you want to keep playing?** and one of them takes over. Details in [Lease and Handoff](Lease-and-Handoff).

## Next steps

- **Full setup guide with screenshots:** <https://github.com/Gnevoo/permalan/blob/main/docs/GUIDE.md> — it also lists common problems and how to fix them.
- [Cloud Providers](Cloud-Providers) · [Connecting](Connecting) · [World Settings](World-Settings) · [FAQ](FAQ)
