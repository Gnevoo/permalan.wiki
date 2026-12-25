## Requirements (summary)

- **PermaLAN** and **[Hopline](https://github.com/Gnevoo/hopline)** 1.1.2 or newer
- **Fabric:** Minecraft 1.20.1, 1.21.1, 1.21.11, 26.1.2, 26.2, 26.3, or 26.4.1 — Fabric Loader `>= 0.16.0`, Fabric API, and Fabric Language Kotlin
- **NeoForge:** Minecraft 1.21.1, 1.21.11, 26.1.2, 26.2, 26.3, or 26.4.1 — Kotlin for Forge (26.4.1 also needs Hopline 1.2.1 and NeoForge 26.4.1.5-beta or newer)
- **Forge (1.20.1):** Kotlin for Forge 4.13.0 or newer
- **Java:** 17 (1.20.1), 21 (1.21.x), or 25 (26.x)
- A cloud account: **Google Drive** (one-click, per-friend accounts, or Apps Script), **Dropbox**, or an **S3-compatible** bucket (Cloudflare R2, Backblaze B2, MinIO…)

Full details and modpack notes: [Requirements and Compatibility](Requirements-and-Compatibility).

## 1. Install PermaLAN and Hopline

1. Install Fabric, NeoForge, or Forge (1.20.1 only) for your Minecraft version.
2. Put the PermaLAN `.jar` in your Minecraft `mods` folder (along with Fabric API + Fabric Language Kotlin on Fabric, Kotlin for Forge on NeoForge, or Kotlin for Forge 4.13.0+ on Forge 1.20.1):
   - [Modrinth](https://modrinth.com/mod/permalan) · [CurseForge](https://www.curseforge.com/minecraft/mc-mods/permalan) · [GitHub Releases](https://github.com/Gnevoo/permalan/releases)

3. Put the **Hopline** `.jar` for the same loader and Minecraft version in `mods` too: [CurseForge](https://www.curseforge.com/minecraft/mc-mods/hopline) · [Modrinth](https://modrinth.com/mod/hopline) · [GitHub Releases](https://github.com/Gnevoo/hopline/releases). It is the connection layer and PermaLAN does not start without it (only 1.3.3 and 1.3.4 had it inside the jar).

### Upgrading from 1.2.x

Replace the PermaLAN jar and add Hopline. Everything saved by 1.2.x is kept and read in place: accounts, worlds and bindings, backups, cloud data, and existing `permalan1:` invites in your server list. Guest passwords are copied to `hopline/keys` on first launch, so keep the old `permalan/` folder. Everyone in the group should update together (older versions cannot use the new US relay).

## 2. Make your world permanent

1. Enter a singleplayer world (new or existing).
2. Open it to LAN (**Esc → Open to LAN**), or run `/permalan enable`.
3. Accept **Make permanent** when asked.

Permanent worlds leave the Singleplayer list and appear in the Multiplayer server list. (To turn a permanent world back into a normal singleplayer world later, leave it and open **PermaLAN settings → Permanent worlds…**.)

## 3. Pick a cloud provider

The first time, the wizard asks where to store the world. Choose one and connect your account:

| Provider | How to set it up |
|---|---|
| **Google Drive** | Choose **One click (recommended)**, **Each friend's own account (most secure)**, or **Apps Script (advanced)**. Full walkthrough: [Google Drive](Google-Drive). |
| **Dropbox** | See [Cloud Providers](Cloud-Providers#dropbox) and [Dropbox step by step](https://github.com/Gnevoo/permalan/blob/main/docs/GUIDE.md#dropbox-step-by-step) |
| **S3 / Cloudflare R2** | See [Cloud Providers](Cloud-Providers#s3-compatible-buckets-and-cloudflare-r2) and the **Open guide** button in the mod's S3 screen |

Wait for the first upload to finish: the cloud indicator at the top right fills in green (it turns red if the copy could not be saved).

## 4. Share the invite

Once the world is in the cloud, a chat message appears with a **Copy invite** button. You can also use `/permalan invite` or the **PermaLAN** button on the pause screen. The copied code starts with `permalan1:`; send it to your friends through any private channel.

- For **One click Google Drive**, **Dropbox**, **S3/R2**, and **Apps Script**, the invite carries access to the world's cloud folder: share it only with people you trust.
- For **Each friend's own account (`gboxes`)**, add each friend's Google e-mail in **PermaLAN → Share with friends…** first; the invite carries no token or password.

See [Security and Privacy](Security-and-Privacy).

## 5. Friends join

1. Each friend installs **PermaLAN** (1.3.3 or newer recommended) and the same world mods.
2. In Minecraft they open **Multiplayer** and paste the invite into **Direct Connection** or **Add Server** (or use **Join via PermaLAN**).
3. If the world uses per-friend Google Drive accounts (`gboxes`), the friend completes the one-time **Google Picker** step in their browser.
4. The mod reads the world's state from the cloud:
   - Someone is already hosting: the friend connects through Hopline.
   - Nobody is hosting: the friend downloads the world from the cloud, opens it, and becomes the host.
   - Someone is starting or saving the world right now: the friend waits automatically and connects (or takes over) once ready.

## While you play

- The world uploads every 5, 10, or 15 minutes (a world setting; default 5) and on exit.
- On exit, the **Saving world to cloud…** screen shows progress. The exit sync has a 3-minute base deadline (extended so active attempts and retries are not cut short); if the cloud does not respond, anything missing is uploaded the next time someone hosts the world.
- When the host leaves, players still online wait while the leaving host finishes saving, then see **Do you want to keep playing?** and one of them takes over. Details in [Lease and Handoff](Lease-and-Handoff).

## Next steps

- **Full setup guide with screenshots:** <https://github.com/Gnevoo/permalan/blob/main/docs/GUIDE.md>
- [Requirements and Compatibility](Requirements-and-Compatibility) · [Google Drive](Google-Drive) · [Cloud Providers](Cloud-Providers) · [Connecting](Connecting) · [World Settings](World-Settings) · [FAQ](FAQ)
