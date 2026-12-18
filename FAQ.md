### Do I need a server?

No. PermaLAN runs no server of its own and there is nothing to rent: whoever is playing hosts the world in their game, and the world lives in your own cloud storage (Dropbox, Google Drive or an S3-compatible bucket).

### What if two people open the world at the same time?

Only one can become host. Both try to claim the lease with a compare-and-swap write; exactly one wins. The other sees that a host is starting (downloading, confirming or opening), waits, and connects to it once its routes are published.

### What if the host crashes?

Its heartbeats stop, so its lease expires after the TTL of 120 seconds and another player can claim the world with a new epoch. Changes made after the last upload are not in the cloud. If the crashed host comes back after someone else took over, it is told "Another player took over the world" and can click **Join again** to join with the good version; its old copy can not overwrite the world.

### Does it work with cracked (non-premium) accounts?

Yes. The default access setting is **Premium and non-premium** (offline mode), so players without an official account can join. Because anyone can then use any name, turn on the whitelist or player passwords. Offline accounts keep their inventory, and each player keeps one identity per world.

### Which mods must match?

All players need PermaLAN and the world's mods. Before joining, your mod list is compared with the world's:

- A mod the world uses that you lack blocks joining (and opening the world, since that would delete its blocks).
- A different version of a world mod warns you; you can continue anyway.
- An extra content mod warns you when you are about to host, because from then on everyone needs it.

Purely visual or optional mods (Sodium, Iris, Mod Menu, Lithium…) do not count.

### How much cloud space does it need?

Only changed chunks are uploaded, identical chunks are stored once, and old snapshots are pruned automatically (the newest one of each hour for 48 hours and of each day for 14 days). Distant Horizons LOD files are never uploaded. Your provider's limits and the free space left are shown in the **PermaLAN** panel. If one account runs short, [add another cloud](Cloud-Providers#several-clouds-per-world) to the world.

### My friend and I can't connect directly. Can we still play?

Yes. When hole punching can't get through your networks, PermaLAN plays through an encrypted relay and keeps trying to switch to a direct path. The relay is a bit slower when loading new terrain. See [Connecting](Connecting#the-relay-fallback).

### Can I go back to an older version of the world?

There is no screen to load an old cloud snapshot. The mod does keep older snapshots in the cloud for a while (see previous answer), and when a download replaces your local world, the previous local copy goes to **PermaLAN backups**, where you can recover it as a Singleplayer world. See [Backups](Backups).

### Does it work with Simple Voice Chat?

Yes, on every connection path. Install Simple Voice Chat on the host and on every guest who wants voice. When the host has it, PermaLAN carries the voice packets inside the encrypted P2P session (direct or through the relay), and over UPnP it also opens the voice UDP port on the router. Nothing to configure.

### Does it work with Distant Horizons?

Yes. Distant Horizons LOD cache files are not uploaded to the cloud: they stay local and are left out of every snapshot.

### What happens when the host leaves?

The host uploads the final snapshot and releases the lease. Players still online are asked **Do you want to keep playing?**; those who say yes enter a draw and one becomes the new host (preferred hosts first, otherwise random). If nobody says yes, the world stays saved in the cloud until someone joins again with the invite.

### I forgot my player password. What now?

There is no way to recover it in the game. Ask the world's host to reset it from the world settings; the next time you join, you will be asked to create a new one. Player passwords can also be turned off in the world settings.
