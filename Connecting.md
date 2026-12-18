When a guest pastes an invite, the mod reads `worlds/<cloudId>/lease.json` and decides:

- **A host is online:** the guest connects to the host through its published routes, in the order below.
- **Nobody is hosting** (no lease, idle or expired): the guest becomes the host: it claims the lease, downloads the world, opens it and publishes its own routes.
- **A host is starting** (lease alive with state STARTING, or HOSTING without routes yet): the guest waits for it to open the world and retries.

## Connection order

```mermaid
flowchart TD
    A["Guest pastes invite (permalan1:...)"] --> B["Read worlds/cloudId/lease.json"]
    B --> C{"Live host?"}
    C -->|"no: absent, idle or expired"| D["Claim lease, download world,<br/>become the host"]
    C -->|"still starting"| W["Wait for the host to open<br/>the world, then retry"]
    W --> B
    C -->|"yes: routes published"| E{"Route 1: direct<br/>LAN / UPnP"}
    E -->|"answers within 2.5 s"| OK["Connect to the host"]
    E -->|"no answer"| F{"Route 2: P2P<br/>hole punching + relay"}
    F -->|"direct or relay path<br/>confirmed within 15 s"| OK
    F -->|"fails"| X["Host is online but unreachable"]
```

### Route 1: direct

The host publishes every direct address a friend could use, and the guest probes them **in parallel**, connecting with the first that answers (2.5 s probe window):

| Address | What it needs on the host |
|---|---|
| **LAN** | Guest and host on the same local network; the host publishes up to 3 LAN IPv4 addresses |
| **UPnP** | A router with UPnP that gives the host a public IPv4; the mod asks it to map the LAN TCP port |

### Route 2: P2P hole punching

If no direct address answers, the guest tries PermaLAN's own P2P transport: both sides gather UDP candidates and punch through their NATs. STUN servers are queried to learn the public UDP address:

- `stun.cloudflare.com:3478`
- `stun.l.google.com:19302`

P2P runs entirely in the mod (no external binaries). The guest also tries the host's **relay** at the same time (see below), so a session opens even when both NATs block hole punching. If the host no longer publishes a P2P offer or no path is confirmed within 15 s, the guest moves on.

### The relay fallback

Some networks never let hole punching through (symmetric NATs, CGNAT, strict firewalls). For those, PermaLAN uses **relays** that speak the [iroh](https://github.com/n0-computer/iroh) relay protocol, reimplemented in Kotlin inside the mod:

- While hosting, the host connects to the closest of n0's free public relays (Europe, US East, US West, Asia-Pacific) and names it in its P2P offer.
- The guest connects to the same relay. The P2P session starts on whichever path answers first: a direct one, or the relay.
- Everything through the relay is the same end-to-end encrypted P2P traffic; the relay only forwards packets between two public keys.
- The relay carries about 100 KB/s per player. PermaLAN keeps very little data waiting in front of it, so the ping stays around the relay's own latency (typically 0.1 s) and only rises to a few tenths of a second while new terrain loads. `/ping` shows the round trip measured at that moment.
- While on the relay, the session keeps trying to punch a direct path (every 60 s) and moves to it as soon as one works. If a direct path goes silent, the session falls back to the relay without dropping the game.
- n0's public relays are meant for hobby use and are rate-limited (around 1 Mbit/s per player). PermaLAN paces relay traffic below that limit, so the game stays smooth but loading new terrain is slower than on a direct path. The status screen shows the relay and whether it is busy, and each player's path ("direct P2P (LAN)" or "P2P via relay").

You can run your own relay ([iroh-relay](https://github.com/n0-computer/iroh/tree/main/iroh-relay), MIT/Apache) and point PermaLAN at it with `-Dpermalan.relays`.

## The P2P join request

To start punching, the guest must tell the host its candidates and keys. The request goes **guest → host** through every available path at once:

| Path | How it works |
|---|---|
| **Relay** (fastest) | The guest sends the sealed request through the relay named in the host's P2P offer; it arrives in milliseconds |
| **ntfy.sh** (optional, faster) | The guest publishes the sealed request to an ntfy.sh topic derived from the world; the host subscribes to the same topic while hosting |
| **Cloud folder** (fallback) | The guest writes `worlds/<cloudId>/p2p/<clientId>.json`; the host lists that folder every 2 s |

Both paths carry the same payload, encrypted with **AES-GCM**. The key is the SHA-256 of:

```
permalan-ntfy-key-v1|<cloudId>|<hostPublicKey>
```

The ntfy topic is derived the same way (SHA-256 of `permalan-ntfy-topic-v1|<cloudId>|<hostPublicKey>`), so only people who can read the world's lease can compute them. **Plaintext requests are rejected**: the host only accepts encrypted requests. Whichever path delivers the request first wins; the second copy is ignored by its request id.

If the relay or ntfy.sh is down, blocked or rate-limited, nothing breaks: the request still arrives through the cloud folder. Neither is required. If a host has just taken over and has not published its P2P offer yet, the guest retries as soon as the new routes appear.

## Special networks

These Java system properties (add them to the instance's JVM arguments) change which paths are tried:

| Property (example) | Effect |
|---|---|
| `-Dpermalan.transports=p2p` | A joining guest only tries these transport types |
| `-Dpermalan.host.transports=p2p` | A host only publishes these transport types |
| `-Dpermalan.uploadIntervalSeconds=60` | Periodic upload every N seconds (minimum 30) |
| `-Dpermalan.ntfy.base=https://ntfy.example.org` | Use your own ntfy server for P2P signaling (empty string disables ntfy) |
| `-Dpermalan.relays=https://relay.example.org` | Use your own iroh relays (comma-separated) instead of n0's public ones; `off` turns the relay off |
| `-Dpermalan.relay.token=...` | Access token for a relay that requires one |
| `-Dpermalan.p2p.relayOnly=true` | A joining guest skips every direct path and plays through the relay (for testing) |

Related: [Lease and Handoff](Lease-and-Handoff) · [How It Works](How-It-Works) · [FAQ](FAQ)
