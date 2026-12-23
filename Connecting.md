Since **PermaLAN 1.3.0**, all player-to-host networking lives in its own mod, **[Hopline](https://github.com/Gnevoo/hopline)**, which comes inside the PermaLAN jar since 1.3.3. PermaLAN handles **choosing who hosts** via the cloud lease; Hopline handles **connecting you to that host**.

For deep networking details (LAN, UPnP, UDP hole punching, KCP/SecureChannel, iroh-compatible relays, ntfy signaling, `hop1:` invites, skins, `/ping`, and voice chat), see the **[Hopline wiki](https://github.com/Gnevoo/hopline/wiki)**.

## How PermaLAN decides what to do when you join

When a guest joins a `permalan1:` invite (from Direct Connection, the server list, or **Join via PermaLAN**), PermaLAN reads `worlds/<cloudId>/lease.json` and decides:

```mermaid
flowchart TD
    A["Guest joins invite (permalan1:...)"] --> B["Read worlds/cloudId/lease.json"]
    B --> C{"Lease status?"}
    C -->|"absent, idle, or expired"| D["Claim lease, download world,<br/>become the host"]
    C -->|"HANDOFF"| W["Wait for handoff to finish,<br/>then retry"]
    C -->|"STARTING, closing, or no routes yet"| W
    W --> B
    C -->|"HOSTING with routes published"| E["Connect to host via Hopline"]
```

- **Host is online (`HOSTING` with routes published):** PermaLAN hands the host's published routes to Hopline to connect.
- **Host is saving before leaving (`startPhase == "closing"`):** Added in 1.3.0 — guests wait with a "host is saving the world" message instead of trying to connect to a server that is shutting down.
- **Host is starting (`STARTING` or no routes yet):** PermaLAN waits for the host to finish downloading/confirming/opening and retries. (If the host only has indirect routes right after opening, guests wait up to 45 seconds for the P2P route to appear.)
- **Nobody is hosting (`absent`, `idle`, or `expired`):** The guest claims the lease, downloads any missing packs, opens the world, and becomes the new host.

## Summary of Hopline's connection routes

Hopline tries these automatically, fastest first:

| # | Route | Summary |
|---|---|---|
| 1 | **Same network (LAN)** | Direct connection when host and guest share a local network. |
| 2 | **Router port mapping (UPnP)** | Opens a port on the host's router (and the UDP ports of Simple Voice Chat and Plasmo Voice). |
| 3 | **Direct peer-to-peer (P2P)** | UDP hole punching (STUN) with KCP reliable transport and an end-to-end encrypted SecureChannel. |
| 4 | **Encrypted relay fallback** | Relays compatible with iroh (n0's four public relays plus PermaLAN/Hopline's built-in Heroku relays in Europe and the US). Everything remains end-to-end encrypted; Hopline keeps trying to upgrade back to a direct path. |

Join requests travel encrypted through the relay and ntfy.sh — and for PermaLAN worlds, PermaLAN also plugs the world's cloud folder (`worlds/<cloudId>/p2p/`) in as an extra fallback signaling store through `StorageSignalStore`.

**Full networking documentation:** [Hopline wiki](https://github.com/Gnevoo/hopline/wiki) (and [Hopline README](https://github.com/Gnevoo/hopline/blob/main/README.md)).

## System properties (JVM arguments)

Since 1.3.0, networking properties use the `hopline.*` prefix. The old 1.2.x `permalan.*` names for transports and ntfy still work with a deprecation warning when the matching `hopline.*` property is unset.

| Property (example) | Owned by | Effect |
|---|---|---|
| `-Dhopline.transports=upnp,p2p` | Hopline | A joining guest only tries these transport types |
| `-Dhopline.host.transports=p2p` | Hopline | A host only publishes these transport types |
| `-Dhopline.ntfy.base=https://ntfy.example.org` | Hopline | Use your own ntfy server for P2P signaling |
| `-Dhopline.relays=https://relay.example.org` | Hopline | Use your own iroh relays (comma-separated); `off` disables relays |
| `-Dhopline.relay.token=...` | Hopline | Access token sent only to the relays given in `hopline.relays` |
| `-Dhopline.p2p.relayOnly=true` | Hopline | Skip direct paths and play through the relay (testing) |
| `-Dhopline.updateCheck=false` | Hopline | Disable the daily GitHub Releases update check |
| `-Dpermalan.uploadIntervalSeconds=60` | PermaLAN | Periodic upload every N seconds (minimum 30) |
| `-Dpermalan.compressLooseFiles=false` | PermaLAN | Disable deflate compression for compressible loose files |
| `-Dpermalan.drive.broker=<url>` | PermaLAN | Override the Google Drive sign-in broker URL |

Related: [Lease and Handoff](Lease-and-Handoff) · [How It Works](How-It-Works) · [Hopline wiki](https://github.com/Gnevoo/hopline/wiki) · [FAQ](FAQ)
