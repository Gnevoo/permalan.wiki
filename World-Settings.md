Settings belong to the **world**, not to one PC. They are stored in the cloud (`worlds/<cloudId>/settings.json`, written with compare-and-swap) and applied by whoever hosts before players can join. Only the current host can edit them; everyone else sees them read-only.

Open world settings from **Esc → PermaLAN → World settings** (`/permalan status` opens the same panel). The screen has five tabs: **Access**, **Game**, **Skins**, **Cloud**, and **Appearance**. Hover any option for a tooltip.

## Access tab

| Setting | Default | What it does |
|---|---|---|
| **Access** | Premium and non-premium | *Premium only* (online mode): only official Mojang-verified accounts can join. *Premium and non-premium* (offline mode): players without an official account can join too — enable the whitelist or player passwords to stop impersonation. |
| **Whitelist** | Off | Only names on the list can join (up to 100 names; the host is always allowed). Turning it on kicks connected players who are not listed. |
| **Player passwords** | Off | Each player sets a password on first join and must prove it afterwards (managed by Hopline using the world's `cloudId` as auth domain). Only a public key is stored in the cloud; the password never leaves the player's PC. The host can reset a player's password from this tab. |

## Game tab

| Setting | Default | What it does |
|---|---|---|
| **Difficulty** | Normal | Peaceful, Easy, Normal, or Hard. |
| **Starting game mode** | Survival | Survival, Creative, Adventure, or Spectator for players joining for the first time. |
| **PvP** | On | Whether players can hurt each other. |
| **Commands for everyone** | Off | Lets every player use commands (cheats), not just the host. |
| **Ignored mods** | 0 | Opens the list of mods that are not checked in this world (1.3.5). |

### Ignored mods

PermaLAN compares the mods of whoever joins or opens the world with the world's. If one of yours does not need to match, press **Ignore** next to it, then **Done** and **Save**. **Check** compares it again.

- Libraries, client-side mods, and mods bundled inside others are not in the list: they are never compared.
- **⚠ Changes the world** marks mods that add blocks, items, creatures, or terrain (PermaLAN looks inside the mod's files). **⚠ Not installed** marks mods of the world that you don't have, so it can't tell.
- You can ignore a marked mod too, after a confirmation. Do it only if you are certain: if someone opens the world without a mod that adds content, that content is **deleted forever**, including what is in chests and inventories.

## Skins tab

Skins are managed by **Hopline** (using the world's settings) and downloaded only by the host, validated, and sent to clients. See the [Hopline wiki](https://github.com/Gnevoo/hopline/wiki) for `/skin` command details.

| Setting | Default | What it does |
|---|---|---|
| **PermaLAN skins** | On | Shows everyone the skin each player chose, even without a premium account. |
| **Premium account skins** | On | Automatically uses the skin of a matching premium account name. |
| **/skin for everyone** | On | Lets each player change their own skin with `/skin`. |

## Cloud tab

| Setting | Default | What it does |
|---|---|---|
| **Cloud backup** | Every 5 min | Upload interval while playing: 5, 10, or 15 minutes. The world is always saved on exit. |
| **Preferred hosts…** | Empty | Order in which the next host is chosen when the current host leaves. If none are online, the next host is picked at random among players who choose to keep playing. |
| **Clouds for more space…** | — | Add or remove extra clouds to pool free space, or move the world to another main cloud. See [Several clouds per world](Cloud-Providers#several-clouds-per-world). |
| **Revoke invite access…** | *(One-click Google Drive only, host only)* | Revokes the owner's Google Drive refresh token at Google so all old invites stop working (across all worlds on that account), then lets you sign in again with the same Google account and share new invites. |
| **Check for updates** | On | **PC-wide setting** (stored in `<gameDir>/hopline/update-check.json`, applies to PermaLAN and Hopline). Disabled when launched with `-Dhopline.updateCheck=false`. |

## Appearance tab

Controls how the world appears in everyone's server list, with a live preview:

- **MOTD** — two lines of up to 59 visible characters each. `&` plus a letter adds colors and styles (`&a` green, `&c` red, `&e` yellow, `&b` aqua, `&l` bold, `&o` italic, `&r` reset).
- **Server icon** — *Choose icon…* (PNG or JPEG, cropped square and resized to 64×64; drag-and-drop onto the window also works), *Use world icon* (the world's `icon.png`), or *Remove icon*.
- Without a custom MOTD, the server list shows the default PermaLAN status line. The icon is stored in the cloud and cached locally by hash.

## PermaLAN settings page (outside a world)

PermaLAN adds a page inside **Hopline's settings screen** that works without being in a world:

- **Cloud accounts** — view connected cloud accounts, see which worlds use each one, remove unused accounts (revoking Google Drive tokens at Google), or connect a new Google account.
- **Permanent worlds…** — list permanent worlds on this PC and turn a world back into a normal singleplayer world (**Stop being permanent…**, leaving it first and ensuring nobody else is hosting; optionally delete the cloud copy too), or remove a joined world from your list.
- **PermaLAN backups** — manage local backups (see [Backups](Backups)).
- **Debug mode** — toggle extra technical details in PermaLAN screens for troubleshooting.

## Identity and inventory

Each player keeps **one identity per world** (managed by Hopline), regardless of access mode: switching between premium and non-premium never loses inventories, non-premium accounts keep their inventory, and the host's own player data is never handed to the next host.

Related: [Getting Started](Getting-Started) · [Google Drive](Google-Drive) · [Lease and Handoff](Lease-and-Handoff) · [Security and Privacy](Security-and-Privacy)
