### Do I need to install Hopline too?

No. Since **PermaLAN 1.3.3**, Hopline comes inside the PermaLAN jar. If you also have Hopline in your `mods` folder there is no conflict: only that one is loaded, so keep it up to date or remove it. In 1.3.0, 1.3.1 and 1.3.2 it has to be installed separately.

Hopline is the connection layer (LAN, UPnP, P2P hole punching, relays, `hop1:` invites, identities, passwords, skins, and `/ping`), kept in its own mod, **[Hopline](https://github.com/Gnevoo/hopline)**. Install **PermaLAN** (+ Fabric API and Fabric Language Kotlin on Fabric, Kotlin for Forge on NeoForge, or Kotlin for Forge 4.13.0+ on Forge 1.20.1). If you only want to play while the host is online without cloud storage, you can install Hopline by itself.

### Do my existing 1.2.x worlds and invites keep working in 1.3.x?

Yes. Replace the PermaLAN jar with 1.3.3 or newer, nothing else to install — everything saved by 1.2.x (accounts, worlds, bindings, backups, cloud data, and `permalan1:` invites) is kept and read in place. Guest passwords are copied to `hopline/keys` on first launch. Everyone in the group should update together.

### Do I need a server?

No. There is nothing to rent: whoever is playing hosts the world inside Minecraft, and the world lives in your own cloud storage (Google Drive, Dropbox, or an S3-compatible bucket).

### Which Google Drive mode should I pick?

- **One click (`gdrive`, recommended):** Fastest setup (~1 min); only you sign in to Google. Good for trusted friends.
- **Each friend's own account (`gboxes`, most secure):** Invites carry **no token or password**. You add/remove friends by Google e-mail, and each friend runs a one-time Google Picker step.
- **Apps Script (`gscript`, advanced):** Use your own deployed Apps Script web app if you do not want to use PermaLAN's sign-in broker at all.

See [Google Drive](Google-Drive) for the full comparison.

### What if two people open the world at the same time?

Only one can become host. Both try to claim `lease.json` with a compare-and-swap write; exactly one wins. The other waits while the host starts (downloading, confirming mods, opening) and connects once routes are published.

### What happens when the host leaves?

The host marks the lease as `closing` before kicking players (so guests wait cleanly instead of failing to reconnect), uploads the final snapshot, and releases the lease. Players still online see **Do you want to keep playing?**; those who say yes enter an election (preferred hosts first, otherwise random) and one becomes the new host. Since 1.3.0, if someone else already claimed the world first, the candidate joins them silently without false "you are the new host" messages. If nobody continues, the world stays safely saved in the cloud until someone joins again.

### What if the host crashes?

Its heartbeats stop, so the lease expires after **120 seconds**, and another player can claim the world with a new epoch. Changes made after the last successful upload are not in the cloud. If the old host comes back after someone else took over, it sees **You are no longer this world's master** and cannot overwrite the newer world.

### Does it work with non-premium (cracked) accounts?

Yes. The default access setting is **Premium and non-premium** (offline mode). Enable the **whitelist** or **player passwords** (managed by Hopline) so nobody else can use your name. Each player keeps one stable identity and inventory per world.

### Which mods must match?

All players need PermaLAN and the world's content mods. Before joining or hosting, your mod list is compared with `mods.json`:

- **Missing world mod:** blocks joining and blocks hosting (so its blocks and items are not deleted).
- **Different version:** warns, and lets you continue anyway.
- **Extra content mod when hosting:** warns, because from then on everyone will need it.

Since 1.3.0, **client-side mods** (minimaps, shaders, HUD mods, etc.) are automatically detected from Fabric (`environment: client`), NeoForge (`displayTest`), and Forge 1.20.1 (`displayTest`) in addition to the built-in list, and are never counted as mismatches. Since 1.3.5, **libraries** (Fabric API, Kotlin, Architectury…) and mods bundled inside others don't count either, an accepted difference is not asked again, and you can leave out other mods in [Ignored mods](World-Settings#ignored-mods). See [Requirements and Compatibility](Requirements-and-Compatibility#how-the-mod-list-check-works).

### Can I turn a permanent world back into a normal singleplayer world?

Yes. Leave the world, then go to **Hopline settings → PermaLAN → Permanent worlds…** and click **Stop being permanent…**. It checks that nobody else is hosting, optionally downloads the latest version and optionally deletes the cloud copy, and returns the world to Singleplayer.

### How much cloud space does it need?

Only changed chunks are uploaded, identical chunks are stored once, compressible loose files are deflate-compressed by default, and old snapshots are pruned automatically (newest per hour for 48 h, newest per UTC day for 14 days). Distant Horizons LOD files are excluded. If one account runs low on space, [add another cloud](Cloud-Providers#several-clouds-per-world).

### My friend and I can't connect directly. Can we still play?

Yes. When direct LAN, UPnP, and UDP hole punching cannot connect, **Hopline** plays through an encrypted iroh-compatible relay and keeps trying to upgrade back to a direct path. Details on the [Hopline wiki](https://github.com/Gnevoo/hopline/wiki).

### Can I go back to an older version of the world?

There is no in-game browser to load an old cloud snapshot. Older snapshots stay in the cloud under the retention policy, and whenever a cloud download replaces your local copy (or saves unsynced progress, or before removing mods), the previous copy goes to **PermaLAN backups**, where you can recover it as a Singleplayer world. See [Backups](Backups).

### Does it work with voice chat and Distant Horizons?

- **Voice chat:** Yes. **Hopline** 1.1.0 or newer supports Simple Voice Chat and Plasmo Voice on every connection path. Install the same voice mod on the host and every guest who wants to talk.
- **Distant Horizons:** Yes; LOD cache files (`DistantHorizons.sqlite*`) are kept local and never uploaded.

### I forgot my player password. What now?

Passwords never leave your PC, so they cannot be recovered. Ask the current host to reset it from **Esc → PermaLAN → World settings → Access → Reset a player's password…**; you will be prompted to pick a new one on your next join.
