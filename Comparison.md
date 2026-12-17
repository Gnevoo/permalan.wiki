Other mods store a world in the cloud or let friends take turns hosting. This is how they compare with PermaLAN.

| | **PermaLAN** | SharedWorld | HostHop | Share World / World Sync | Cloud-save mods ¹ |
|---|---|---|---|---|---|
| Needs a server run by the project | **No** | Yes (sharedworld.net) | Yes (external authority server) | No | No |
| World stored in your own cloud | **Yes** (Dropbox, Google Drive, S3/R2) | Google Drive (app data folder) or S3 | Google Drive | Google Drive, WebDAV/Koofr | Yes |
| Stops two players hosting at once | **Yes**, compare-and-swap in your own storage, no server | Yes, via its backend server | Yes, via its authority server | No: presence files only, no lock | No |
| Google Drive permission | **Only the files it creates** | App data folder | drive.file | Whole Drive | — |
| Premium accounts required | **No** (optional passwords) | Yes | — | — | — |
| Credentials inside the invite | — | — | OAuth client secret | — | — |

¹ Game Sync, Google Drive Resync, Recrive, Mat's Cloud Saves. “—” means not documented.

## SharedWorld

SharedWorld needs its own backend server, **sharedworld.net**, that coordinates hosts. It stores the world in Google Drive using the **app data folder** scope, or in S3. Accounts are **premium only**, and it keeps tiered snapshots.

## HostHop

HostHop uses an **external authority server** to decide who hosts. It stores the world in Google Drive with the **drive.file** scope, and its **OAuth client secret travels inside the invite**.

## Share World / World Sync

These mods coordinate players with **presence files only** and have **no lock**, so two people can host the world at once. They use the **full Google Drive scope** and also support WebDAV/Koofr.

## Cloud-save mods

Game Sync, Google Drive Resync, Recrive and Mat's Cloud Saves **sync a save between your own PCs**. They do no hosting, so they have no multi-host protection at all.

## PermaLAN

PermaLAN is the only one doing **compare-and-swap in the user's own storage with no server**: the lease lives in your cloud folder ([Lease and Handoff](Lease-and-Handoff)) and your provider's conditional writes decide who hosts, so no extra service has to stay online. It also works with non-premium accounts through offline mode, with optional player passwords.

Related: [Home](Home) · [How It Works](How-It-Works) · [Security and Privacy](Security-and-Privacy)
