## An invite is a key

- Invite codes start with `permalan1:`. They carry the cloud access the world needs: for Dropbox, your app key and a refresh token limited to the app folder; for Google Drive, the `/exec` URL of your script; for S3, your bucket credentials.
- Anyone who holds the invite has read, write and delete access to the world's folder in the cloud — the whole world. They cannot reach your other files (Dropbox: app folder only; Google Drive: only files the script created), but they can change or delete the world.
- Share the invite only with trusted people, through a private channel.
- Invites are masked in text boxes. They are never written to logs, and the chat shows a copy button instead of the code itself.

- If a world uses [several clouds](Cloud-Providers#several-clouds-per-world), the extra clouds' access is stored in the world folder (`volumes.json`), so invite holders can use those clouds too.

## Use a dedicated cloud account

Ideally, use a cloud account made just for PermaLAN. Then everything an invite grants access to lives in that one account's PermaLAN folder. For Dropbox, always choose **App folder** when creating the app.

## Encryption

| What | Protection |
|---|---|
| P2P join request (ntfy.sh or cloud folder) | AES-GCM. The key is the SHA-256 of `permalan-ntfy-key-v1|cloudId|hostPublicKey`; the ntfy topic is derived the same way from `cloudId` and the host's public key, so only invite holders can compute them. Plaintext requests are rejected. |
| P2P data channel | Keys agreed with X25519 and HKDF at the handshake; data frames are encrypted with ChaCha20-Poly1305. The same encryption applies when the session goes through a relay, so the relay never sees game data |
| Join request via the relay | Same AES-GCM sealing as the ntfy and cloud-folder paths |
| Player passwords | The password never leaves your PC and is never sent to the cloud; only a public key is stored with the world |
| World files in the cloud | Stored as normal files (packs, manifests, JSON) in your cloud account. PermaLAN adds no encryption layer of its own, so your provider can read them. |

## What is logged and what is not

- **Never logged:** invite codes, OAuth tokens and refresh tokens, encryption keys, the ntfy topic, URL, key or messages, and the Google bridge URL in full (only its last characters).
- **Logged:** uploads and their generations, connection routes, handoff events and errors.
- **Debug mode** (PermaLAN → Debug mode) shows detailed information about every upload and connection on screen and in chat, which is useful when asking for help. It is opt-in.

## Third-party services

PermaLAN runs no server of its own and collects no telemetry. The only third parties the mod talks to:

| Service | When | What it sees |
|---|---|---|
| Your cloud provider (Dropbox, Google, or your S3 provider such as Cloudflare R2) | Always | The world folder: packs, manifests, settings, lease, identity and skin files |
| **ntfy.sh** (or your own ntfy server, with `-Dpermalan.ntfy.base`) | Only for P2P joins; optional | An encrypted message on a derived topic; anonymous, no account |
| **iroh relay** (n0's public relays, or your own with `-Dpermalan.relays`) | While hosting, and when joining over P2P | Your IP address, the relay key the mod generated for you, and encrypted packets; nothing readable |
| **STUN servers** `stun.cloudflare.com:3478` and `stun.l.google.com:19302` | P2P connections | Your public UDP address, used to find connection candidates |
| **Mojang** | Skins | Skin lookups for premium account names, done by the host only |
| **e4mc** | Only if the host has the e4mc mod installed | An extra connection route |

If the relay or ntfy.sh is unreachable, nothing breaks: the same encrypted join request also travels through your cloud folder.

Related: [Getting Started](Getting-Started) · [Connecting](Connecting) · [Cloud Providers](Cloud-Providers) · [World Settings](World-Settings)
