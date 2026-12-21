## An invite is a key (except `gboxes`)

Invite codes start with `permalan1:`. What an invite carries depends on the cloud provider:

| Provider | What the `permalan1:` invite carries | Risk if leaked |
|---|---|---|
| **Google Drive — one click (`gdrive`)** | Root `PermaLAN` folder id + owner's refresh token | Read/write/delete access to your `PermaLAN` folder (all PermaLAN worlds on that Google account). Cannot access the rest of your Drive (`drive.file`). |
| **Google Drive — each friend's account (`gboxes`)** | Member index id (`m:<indexId>`) only — **no token or password** | Anyone with it can see the random Drive file IDs in `index`, but **cannot** read or edit the world unless you also shared the folder with their Google e-mail. |
| **Google Drive — Apps Script (`gscript`)** | Your deployed web app URL | Read/write/delete access to the script's `PermaLAN` folder. Cannot access the rest of your Drive. |
| **Dropbox (`dropbox`)** | Your Dropbox app key + refresh token | Read/write/delete access to the app folder (`Apps/…`) only. |
| **S3 / R2 (`s3`)** | Bucket endpoint/region/bucket/prefix + access key & secret | Access granted by that API token (scope it to one bucket with Object Read & Write only). |

- If a world uses [several clouds](Cloud-Providers#several-clouds-per-world), extra clouds' access is stored in `volumes.json` inside the world folder, so authorized members can use them too.
- Share invites only with trusted friends through a private channel.
- Invites are masked in text boxes, never written to logs, and shown in chat as a **Copy invite** button rather than raw text.

## Use a dedicated cloud account (recommended)

For providers where the invite carries credentials (`gdrive`, `gscript`, `dropbox`, `s3`), using a dedicated cloud account keeps everything isolated. For Dropbox, always choose **App folder** when creating the app. For Google Drive, consider **[Each friend's own account (`gboxes`)](Google-Drive#access-sharing-and-the-google-picker-gboxes)** so you can add and remove individual friends by e-mail.

## The Google Drive sign-in broker

For one-click (`gdrive`) and per-friend (`gboxes`) Google Drive setup:

- The broker **only** handles the OAuth code exchange and access-token refresh (using PKCE during sign-in) so PermaLAN does not embed an OAuth client secret inside the mod.
- It **never** sees or proxies your world files. All Drive traffic goes directly between your PC and Google.
- Refresh tokens are stored **only on your PC** (local PermaLAN config); the broker keeps nothing persistent.
- Dropbox, S3/R2, and Apps Script do not contact the broker at all.

See [Google Drive](Google-Drive) for details and how to revoke access.

## Encryption

| What | Protection |
|---|---|
| P2P data channel & relay traffic | Handled by **Hopline** with end-to-end encryption (X25519 + HKDF + ChaCha20-Poly1305 / SecureChannel). Relays never see readable game traffic. See the [Hopline wiki](https://github.com/Gnevoo/hopline/wiki). |
| P2P join request (relay, ntfy.sh, or cloud folder) | Encrypted with **AES-GCM** using a key derived from the world id and host public key; plaintext requests are rejected. |
| Player passwords | Managed by **Hopline**; the password never leaves your PC and only a public key is stored in the cloud. |
| World files in the cloud | Stored as normal packs, manifests, and JSON in your cloud account. PermaLAN adds no encryption layer of its own, so your cloud provider can read them. |

## What is logged and what is not

- **Never logged:** invite codes, OAuth access/refresh tokens, PKCE verifiers, handoff IDs, encryption keys, ntfy topics/URLs/keys/messages, or full Apps Script bridge URLs.
- **Logged:** uploads and generations, connection routes, handoff events, broker-down warnings (without secrets), torn-region warnings (B53), and errors.
- **Debug mode** (**Hopline settings → PermaLAN → Debug mode**) shows extra technical details for troubleshooting. It is off by default.

## Update check

Once a day, **Hopline's** update checker makes a single request to GitHub Releases (`api.github.com`) for the latest **PermaLAN** and **Hopline** release versions (`User-Agent: Hopline/<version>`). No account, world, invite, or usage data is sent. The result is cached for 24 hours in `<gameDir>/hopline/update-check.json`.

You can disable it in **World settings → Cloud → Check for updates** (applies to all worlds) or launch with `-Dhopline.updateCheck=false`.

## Third-party services

PermaLAN collects **no telemetry**. The external services talked to during normal play are:

| Service | When | What it sees |
|---|---|---|
| **Your cloud provider** (Google Drive, Dropbox, or S3/R2) | Always | The world folder: packs, manifests, settings, lease, identities, and skins |
| **Google Drive sign-in broker** | Only `gdrive` / `gboxes` sign-in and token refreshes | OAuth handoff / PKCE verification and refresh requests; never world files |
| **iroh relays** (n0 public relays + built-in Heroku EU/US relays via Hopline, or your own with `-Dhopline.relays`) | While hosting and during P2P joins | Your IP, relay public key, and encrypted packets only |
| **ntfy.sh** (optional, or your own with `-Dhopline.ntfy.base`) | P2P joins | Encrypted join request on a derived topic |
| **STUN servers** | P2P hole punching (via Hopline) | Your public UDP address |
| **Mojang** | Skins (host only, via Hopline) | Premium username skin lookups |
| **GitHub Releases** | Once a day (opt-out) | Request for latest PermaLAN / Hopline release tag |

Related: [Getting Started](Getting-Started) · [Google Drive](Google-Drive) · [Connecting](Connecting) · [Hopline wiki](https://github.com/Gnevoo/hopline/wiki)
