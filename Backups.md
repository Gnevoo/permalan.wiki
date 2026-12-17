Whenever a download replaces your local copy of a world — or PermaLAN saves progress that was never uploaded, or removes mods from a world — the old copy is kept on your PC in **PermaLAN backups** instead of being deleted.

## Where to find them

- The **PermaLAN backups** button on the Singleplayer screen.
- Inside the in-game **PermaLAN** menu (Esc → PermaLAN).

Backups are kept locally in `<gameDir>/permalan/backups` and are never uploaded.

## What creates a backup

| Kind | When it happens |
|---|---|
| **Previous copy** | A download from the cloud replaces the world that was already on this PC |
| **Unsaved progress** | PermaLAN saves local progress that was never uploaded before replacing the world |
| **Before removing mods** | A zip of the world is saved before mods are removed from it; if the backup fails, no mod is removed |

## What you can do with a backup

- **Recover as world** — puts it back in Singleplayer under its own name, so you can play it normally.
- **Keep** — protects it from auto-delete.
- **Delete** — removes it from your disk (the mod asks for confirmation first).

At most 5 previous copies that are not marked **Keep** are retained per world name.

## Auto-delete

- Backups that are not marked **Keep** are deleted automatically after **15 days** by default.
- The retention can be set to **7, 15, 30, 60 or 90 days**, or to **never**.
- The list shows how many days each backup has left; a backup marked **Keep** is never auto-deleted.

## When a backup is made

Typical cases:

- You were hosting, went offline, and another player took over and uploaded newer changes. Next time you host, the world downloaded from the cloud replaces your local copy: your old copy goes to PermaLAN backups.
- Your local copy had progress that never reached the cloud when a download replaced it: it is backed up first as unsaved progress.
- The world needs mods you lack and you choose to remove them from the world: a backup zip is made before anything is removed.

Related: [Storage Format](Storage-Format) · [Getting Started](Getting-Started) · [FAQ](FAQ)
