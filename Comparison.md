Different tools solve playing a singleplayer world with friends in different ways. The biggest advantage of **PermaLAN** compared with host-only tunnel tools is that **others keep playing when the host leaves**: the world is stored in your own cloud and handed off automatically to another online player.

Compared with other cloud-world and sync mods:

| | **PermaLAN** | SharedWorld | HostHop | Share World / World Sync | Cloud-save mods ¹ | Host-only tools ² |
|---|---|---|---|---|---|---|
| Friends keep playing when the host leaves | **Yes (automatic handoff)** | Yes | Yes | Manual / no lock | No (sync only) | **No** |
| Needs a server run by the project to coordinate hosts | **No** (cloud CAS lease) | Yes (sharedworld.net) | Yes (external authority server) | No | No | Often yes (for tunneling) |
| World stored in your own cloud | **Yes** (Google Drive, Dropbox, S3/R2) | Google Drive (app data folder) or S3 | Google Drive | Google Drive, WebDAV/Koofr | Yes | No |
| Stops two players hosting at once | **Yes**, compare-and-swap in your own storage | Yes, via its backend server | Yes, via its authority server | No (presence files only) | No | N/A (single host only) |
| Google Drive permission | **`drive.file`** (only files it creates or you pick) | App data folder | `drive.file` | Whole Drive | Varies | N/A |
| Invite without cloud credentials | **Yes** (in `gboxes` mode) | — | No (OAuth client secret in invite) | — | N/A | N/A |
| Non-premium accounts supported | **Yes** (optional passwords via Hopline) | No (premium only) | — | — | — | Varies |

¹ Game Sync, Google Drive Resync, Recrive, Mat's Cloud Saves.
² Host-only sharing tools (including **[Hopline](https://github.com/Gnevoo/hopline)** used on its own): great when you only want to play while the host is online, with no cloud setup. “—” means not documented.

## Host-only tools (including standalone Hopline)

Host-only tools share your live integrated server while you are playing. They are quick to start and need no cloud account, but the moment the host closes Minecraft, everyone is kicked and the world goes offline until that same person comes back. PermaLAN builds on **Hopline** by adding cloud storage and automatic **host handoff** so anyone in the group can keep playing or start the world when nobody is online.

## SharedWorld

SharedWorld requires its own backend server (**sharedworld.net**) to coordinate hosts. It stores worlds in Google Drive's app data folder or in S3, requires premium accounts, and keeps tiered snapshots.

## HostHop

HostHop relies on an external authority server to decide who hosts. It stores worlds in Google Drive with the `drive.file` scope, and its OAuth client secret travels inside the invite.

## Share World / World Sync

These mods coordinate players using presence files only, with no atomic lock, so two people can host the world at the same time. They request full Google Drive scope and also support WebDAV/Koofr.

## Cloud-save mods

Game Sync, Google Drive Resync, Recrive, and Mat's Cloud Saves sync a save folder between your own PCs. They do not host or coordinate multiplayer sessions, so they have no multi-host locking or handoff.

## PermaLAN

PermaLAN uses **compare-and-swap in your own cloud storage** with no project-run coordination server: `lease.json` lives in your cloud folder ([Lease and Handoff](Lease-and-Handoff)) and enforces a single host at a time. When the host leaves, another online player takes over automatically. It supports Google Drive (`drive.file`, including a per-friend mode where invites carry no credentials at all), Dropbox (app folder only), and S3-compatible buckets with conditional writes, and supports non-premium accounts with optional player passwords through Hopline.

*(Note: in Google Drive one-click and per-friend modes, PermaLAN uses a small sign-in broker strictly for OAuth code exchange and token refresh; all world data goes directly between players and Google, and Apps Script / Dropbox / S3 do not touch the broker at all. See [Google Drive](Google-Drive).)*

Related: [Home](Home) · [How It Works](How-It-Works) · [Google Drive](Google-Drive) · [Security and Privacy](Security-and-Privacy)
