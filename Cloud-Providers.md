PermaLAN stores the world in a cloud account of yours. Your provider holds the world data and coordinates hosting: no central server runs the world. Three provider families are supported: **Google Drive** (three modes), **Dropbox**, and any **S3-compatible** bucket such as Cloudflare R2, Backblaze B2, or MinIO.

## At a glance

| | Google Drive (one click) | Google Drive (each friend's account) | Google Drive (Apps Script) | Dropbox | S3-compatible (R2, B2, MinIO) |
|---|---|---|---|---|---|
| Provider id | `gdrive` | `gboxes` | `gscript` | `dropbox` | `s3` |
| Setup time (in wizard) | ~1 min | ~1 min (+ friend Picker once) | ~4 min | ~5 min | ~3 min |
| What you need | Google account | Google account (+ friends' e-mails) | Apps Script web app you deploy | Your own Dropbox app key | Endpoint (or Cloudflare account ID), bucket, access key, secret |
| Sign-in | OAuth PKCE via broker → loopback `127.0.0.1` | OAuth PKCE via broker (+ friend Google Picker) | Web app URL ending in `/exec` | OAuth PKCE → loopback `127.0.0.1:53682` | Access key ID and secret access key |
| Access scope | `drive.file` (files PermaLAN created) | `drive.file` (folder's 97 pre-created files) | `drive.file` + `script.external_request` | App folder only (`Apps/…`) | Your bucket, optional prefix |
| Invite carries credentials? | Yes (owner refresh token) | **No** (index id `m:<indexId>` only) | Yes (script URL) | Yes (app key + refresh token) | Yes (S3 credentials) |
| Compare-and-swap | Version + `appProperties.plw` nonce + 2 s settle | Version + `appProperties.plw` nonce + 2 s settle (on `dir` and boxes) | LockService + version counter | Dropbox rev + update mode | `If-Match` / `If-None-Match: *` (required) |

## Google Drive

Since 1.3.0, choosing **Google Drive** opens a second screen with three options:

1. **One click (recommended)** (`gdrive`) — Sign in with Google in your browser; PermaLAN stores the world in your `PermaLAN` folder with no Apps Script setup.
2. **Each friend's own account (most secure)** (`gboxes`) — Invites carry no token or password; add or remove friends by Google e-mail from **PermaLAN → Share with friends…**. Each friend grants access once via the Google Picker.
3. **Apps Script (advanced)** (`gscript`) — Deploy your own Google Apps Script web app if you prefer not to use PermaLAN's sign-in broker.

See the dedicated **[Google Drive](Google-Drive)** page for the full flow, `drive.file` scope details, broker explanation, file layouts, Picker flow, revocation, and migration from one-click Drive to Apps Script.

## Dropbox

- Create a Dropbox app in the Dropbox App Console (the wizard has an **Open Dropbox console** button). Choose **Scoped access → App folder**, tick `files.content.read` and `files.content.write` (metadata ticks automatically), save changes, and add the redirect URI `http://127.0.0.1:53682/callback` (the wizard has a copy button). Leave **Allow public clients** enabled.
- Paste your **App key** into the wizard and click **Connect**. You do not need the App secret.
- PermaLAN signs in with OAuth PKCE; the callback arrives on `127.0.0.1:53682/callback` and shows a styled confirmation page in your game's language.
- Access is limited to the app folder (`Apps/…`): nobody with the invite can see your other Dropbox files. Always choose **App folder**.
- Dropbox supports atomic conditional writes, which PermaLAN uses for the lease (conditional on the file's `rev`, in update mode).
- Free tier is 2 GB.

Step-by-step with screenshots: [Dropbox step by step](https://github.com/Gnevoo/permalan/blob/main/docs/GUIDE.md#dropbox-step-by-step).

## S3-compatible buckets and Cloudflare R2

Any S3-compatible storage works. PermaLAN talks to it with path-style URLs (`<endpoint>/<bucket>/<prefix><path>`) signed with AWS Signature Version 4 (SigV4).

The S3 screen asks for:

| Field | Notes |
|---|---|
| Cloudflare account ID or endpoint URL | For R2 you can paste just your account ID; the endpoint becomes `https://<accountId>.r2.cloudflarestorage.com` and the region `auto` |
| Region | Leave blank for R2 (`auto`) |
| Bucket | The bucket that holds the world |
| Access key ID / secret access key | From your provider |
| Prefix (optional) | Subfolder inside the bucket |

### Conditional writes are required

PermaLAN uses `If-Match` and `If-None-Match: *` for compare-and-swap on the lease. When you click **Test and save**, the setup screen probes the bucket: it writes a probe object, tries a second create that must be rejected, reads the content back, and deletes the probe. A bucket without conditional writes is refused, because without them two players could host the world at the same time.

### Cloudflare R2, quick setup

1. In the Cloudflare dashboard, create an R2 bucket (10 GB free).
2. Create an R2 API token with **Object Read & Write** permission on that bucket.
3. Copy the **Account ID**, **Access Key ID**, and **Secret Access Key**.
4. Enter them in the mod's S3 screen (leave region as `auto`; prefix is optional).
5. Click **Test and save**. On success, the status confirms conditional writes are supported.

## Several clouds per world

A world can spread its packs across more than one cloud account. Open **World settings → Cloud → Clouds for more space…**:

- **Add a cloud** to add up free space. New packs go to the cloud with the most free space; the main cloud keeps the lease, settings, and manifests. The extra cloud list is stored in `volumes.json` in the main cloud so players find them without new invites.
- **Remove a cloud** moves its packs back to the other clouds first, then removes it.
- **Move world** changes the world's main cloud. The move happens the next time you open the world to LAN, before friends can join. The old cloud keeps a copy plus a `moved.json` note so old invites follow it to the new cloud.

Adding space is **not** a backup: if one of the clouds loses access, the world is incomplete. Every player needs PermaLAN 1.2.0 or newer to play a world using several clouds. The world's old main cloud cannot be added back as an extra cloud, so the backup copy it keeps is never deleted by mistake.

## Tips

- Ideally, use a dedicated cloud account made just for PermaLAN (see [Security and Privacy](Security-and-Privacy)).
- Already connected accounts (other than single-world `gboxes` accounts and accounts received inside an invite) can be reused from the wizard.
- Free space in the connected cloud is shown in the **PermaLAN** panel.
- Note: OneDrive appears disabled ("Coming soon") in the provider list and is not yet available.
