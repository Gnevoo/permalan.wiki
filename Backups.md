Whenever a download replaces your local copy of a world — or PermaLAN saves progress that was never uploaded, or removes mods from a world — the old copy is kept on your PC in **PermaLAN backups** instead of being deleted.

## Where to find them

- The **PermaLAN backups** button on the Singleplayer screen.
- Inside the in-game **PermaLAN** menu (**Esc → PermaLAN**).
- Outside a world: **Hopline settings → PermaLAN → PermaLAN backups**.

Backups are stored locally in `<gameDir>/permalan/backups` (with metadata in `backups.json`) and are never uploaded.

## What creates a backup

| Kind | When it happens |
|---|---|
| **Previous copy** | A download from the cloud replaces the world already on this PC |
| **Unsaved progress** | PermaLAN saves local progress that was never uploaded before replacing the world with the cloud copy |
| **Before removing mods** | A zip of the world is saved before mods are removed from it; if the backup fails, no mod is removed |

## What you can do with a backup

- **Recover as world** — restores it to Singleplayer under its own name so you can play it normally.
- **Keep** / **Don't keep** — protects it from auto-delete.
- **Delete** — removes it from your disk (asks for confirmation first).
- **Open folder** — opens `<gameDir>/permalan/backups` in your file manager.

At most **5** previous copies that are not marked **Keep** are retained per world name.

## Auto-delete

- Backups not marked **Keep** are deleted automatically after **15 days** by default.
- Retention can be set to **7, 15, 30, 60, or 90 days**, or **never**.
- Each entry shows how many days remain; a backup marked **Keep** is never auto-deleted.

## Typical situations

- You were hosting, went offline, and another player took over and uploaded newer changes. Next time you host, your older local copy moves to PermaLAN backups when the newer cloud copy is downloaded.
- Your local copy had progress that never reached the cloud when a download replaced it: it is saved first as **Unsaved progress**.
- A world requires mods you do not have and you choose **Remove these mods…**: a backup zip is created before any mod is removed.

Related: [Storage Format](Storage-Format) · [Requirements and Compatibility](Requirements-and-Compatibility) · [Getting Started](Getting-Started) · [FAQ](FAQ)
