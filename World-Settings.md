Settings belong to the **world**, not to one PC. They are stored with the world in the cloud (`worlds/<cloudId>/settings.json`, written with compare-and-swap) and applied by whoever hosts the world before players can join. Only the current host can change them; everyone else sees them read-only.

Open them from the **PermaLAN** menu (Esc → PermaLAN → **World settings**; `/permalan status` opens the same panel). The screen is split into tabs: **Access**, **Game**, **Skins**, **Cloud** and **Appearance**; hover any option for a short explanation.

## Access and gameplay

| Setting | Default | What it does |
|---|---|---|
| **Access** | Premium and non-premium | *Premium only* (online mode): only official Minecraft accounts verified by Mojang can join. *Premium and non-premium* (offline mode): players without an official account can join too — anyone can use any name, so turn on the whitelist or passwords. |
| **Whitelist** | Off | Only the names on the list can join. Up to 100 names; the host is always allowed. Turning it on kicks connected players who are not listed. |
| **Difficulty** | Normal | Peaceful, Easy, Normal or Hard. |
| **Starting game mode** | Survival | Survival, Creative, Adventure or Spectator: the mode new players start with. |
| **PvP** | On | Whether players can hurt each other. |
| **Commands for everyone** | Off | Lets every player use commands (cheats), not only the host. |

## Cloud and hosting

| Setting | Default | What it does |
|---|---|---|
| **Cloud backup** | Every 5 min | How often the world is uploaded while playing: 5, 10 or 15 minutes. It is always saved on exit. |
| **Preferred hosts** | Empty | Order in which the next host is chosen when the current host leaves. If none of them is online, the next host is picked at random among the players who choose to keep playing. |

## Players and skins

| Setting | Default | What it does |
|---|---|---|
| **Player passwords** | Off | Each player picks a password the first time they join and must prove it afterwards. Stops others from using their name, in offline and online worlds. Only a public key is stored in the world; the password never goes to the cloud. The host can reset a player's password from the settings. |
| **PermaLAN skins** | On | Shows everyone the skin each player chose, even without a premium account. |
| **Premium account skins** | On | If a player has the same name as a premium account, that skin is used automatically. |
| **/skin for everyone** | On | Lets each player change their own skin with `/skin`, without asking the host. |

Skins are downloaded by the host only (from Mojang for premium names, or from an HTTPS URL given with `/skin url`), validated, and sent to the clients.

## Server appearance (new in 1.0.26)

The **Appearance** tab controls how the world looks in everyone's server list, with a live preview:

- **MOTD** — two lines of up to 59 visible characters each. `&` plus a letter adds colors and styles (`&a` green, `&c` red, `&e` yellow, `&b` aqua, `&l` bold, `&o` italic, `&r` reset); any other `&` stays as text.
- **Server icon** — *Choose icon…* (PNG or JPG, resized to 64x64), *Use world icon* (the world's own `icon.png`) or *Remove icon*.
- With no custom MOTD, the server list shows the default PermaLAN status line. The icon is stored in the cloud and cached locally by its hash, so friends download it once.

## Identity and inventory

Each player keeps **one identity per world**, whatever the access mode: switching between premium and non-premium never loses a player's inventory, offline/cracked accounts keep their inventory, and the host's own player data is never handed to the next host.

Related: [Getting Started](Getting-Started) · [Lease and Handoff](Lease-and-Handoff) · [Security and Privacy](Security-and-Privacy)
