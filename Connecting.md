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
    C -->|"yes: routes published"| E{"Route 1: direct<br/>LAN / Tailscale / UPnP"}
    E -->|"answers within 2.5 s"| OK["Connect to the host"]
    E -->|"no answer"| F{"Route 2: P2P<br/>UDP hole punching"}
    F -->|"path confirmed within 15 s"| OK
    F -->|"fails"| G{"Route 3: e4mc"}
    G -->|"host has e4mc"| OK
    G -->|"not available"| X["Host is online but unreachable"]
```

### Route 1: direct

The host publishes every direct address a friend could use, and the guest probes them **in parallel**, connecting with the first that answers (2.5 s probe window):

| Address | What it needs on the host |
|---|---|
| **LAN** | Guest and host on the same local network; the host publishes up to 3 LAN IPv4 addresses |
| **Tailscale** | The host has Tailscale running; its `100.64.0.0/10` address is published |
| **UPnP** | A router with UPnP that gives the host a public IPv4; the mod asks it to map the LAN TCP port |

### Route 2: P2P hole punching

If no direct address answers, the guest tries PermaLAN's own P2P transport: both sides gather UDP candidates and punch through their NATs. STUN servers are queried to learn the public UDP address:

- `stun.cloudflare.com:3478`
- `stun.l.google.com:19302`

P2P runs entirely in the mod (no external binaries). If the host no longer publishes a P2P offer or punching fails within 15 s, the guest moves on.

### Route 3: e4mc

Only if the host has the **e4mc** mod installed: the host publishes its `*.e4mc.link` address and the guest connects to it. This is the last resort when neither direct nor P2P worked.

## The P2P join request

To start punching, the guest must tell the host its candidates and keys. The request goes **guest → host** in one of two ways:

| Path | How it works |
|---|---|
| **ntfy.sh** (optional, faster) | The guest publishes the sealed request to an ntfy.sh topic derived from the world; the host subscribes to the same topic while hosting |
| **Cloud folder** (fallback) | The guest writes `worlds/<cloudId>/p2p/<clientId>.json`; the host lists that folder every 2 s |

Both paths carry the same payload, encrypted with **AES-GCM**. The key is the SHA-256 of:

```
permalan-ntfy-key-v1|<cloudId>|<hostPublicKey>
```

The ntfy topic is derived the same way (SHA-256 of `permalan-ntfy-topic-v1|<cloudId>|<hostPublicKey>`), so only people who can read the world's lease can compute them. **Plaintext requests are rejected**: the host only accepts encrypted requests. Whichever path delivers the request first wins; the second copy is ignored by its request id.

If ntfy.sh is down, blocked or rate-limited, nothing breaks: the request still arrives through the cloud folder. ntfy is never required.

## Special networks

These Java system properties (add them to the instance's JVM arguments) change which paths are tried:

| Property (example) | Effect |
|---|---|
| `-Dpermalan.transports=e4mc,p2p` | A joining guest only tries these transport types |
| `-Dpermalan.host.transports=p2p` | A host only publishes these transport types |
| `-Dpermalan.uploadIntervalSeconds=60` | Periodic upload every N seconds (minimum 30) |
| `-Dpermalan.ntfy.base=https://ntfy.example.org` | Use your own ntfy server for P2P signaling (empty string disables ntfy) |

Related: [Lease and Handoff](Lease-and-Handoff) · [How It Works](How-It-Works) · [FAQ](FAQ)
