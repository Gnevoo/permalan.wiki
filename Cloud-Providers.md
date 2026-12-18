PermaLAN stores the world in a cloud account of yours. Your provider is the only backend: no PermaLAN server is involved. Three kinds are supported: **Dropbox**, **Google Drive** (through a Google Apps Script web app you deploy) and any **S3-compatible** bucket such as Cloudflare R2, Backblaze B2 or MinIO.

## At a glance

| | Dropbox | Google Drive | S3-compatible (R2, B2, MinIO) |
|---|---|---|---|
| What you need | Your own Dropbox app key | A Google Apps Script web app you deploy | Endpoint (or Cloudflare account ID), bucket, access key, secret |
| How you sign in | OAuth PKCE with a loopback callback on `127.0.0.1:53682` | The `/exec` URL of your web app | Access key ID and secret access key |
| Access | The app folder only (`Apps/…`) | Only files the script creates (`drive.file`) | Your bucket, optional prefix |
| Compare-and-swap | Dropbox rev + update mode | Script LockService + version counter | `If-Match` / `If-None-Match: *` (required) |
| Setup time | ~5 min | ~4 min | ~3 min |

Setup times are the ones the wizard shows. The mod never embeds an app key: the Dropbox key, the Apps Script web app and the S3 token are all yours.

## Dropbox

- Create a Dropbox app in the Dropbox App Console (the wizard has an **Open Dropbox console** button). Choose **Scoped access → App folder**, enable `files.content.read` and `files.content.write`, and add the redirect URI `http://127.0.0.1:53682/callback` (the wizard has a copy button). Leave **Allow public clients** enabled.
- Paste your own **App key** into the wizard and click **Connect**. The app secret is not needed.
- PermaLAN signs in with OAuth PKCE; the callback arrives on the loopback address `127.0.0.1:53682`.
- Access is limited to the app folder (`Apps/…`): nobody with the invite can see your other Dropbox files. Always choose **App folder**.
- Dropbox supports atomic conditional writes, which PermaLAN uses for the lease (conditional on the file's rev, in update mode).

Step-by-step with screenshots: [Dropbox step by step](https://github.com/Gnevoo/permalan/blob/main/docs/GUIDE.md#dropbox-step-by-step).

## Google Drive

- PermaLAN ships a small Google Apps Script web app. The wizard offers **Open Apps Script** and **Copy script**.
- You paste the script into your own Apps Script project, run the `autorizar` function to grant permissions, deploy it as a web app with access **Anyone**, and paste the resulting `/exec` URL into the wizard.
- The script requests two scopes: `drive.file` and `script.external_request`. `drive.file` lets it touch only the files it created itself.
- The script gives PermaLAN compare-and-swap on the lease using LockService and a version counter.
- The `/exec` URL works like a key to your PermaLAN folder: share it only inside the world invite, never publicly.

Step-by-step with screenshots: [Google Drive step by step](https://github.com/Gnevoo/permalan/blob/main/docs/GUIDE.md#google-drive-step-by-step).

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

PermaLAN uses `If-Match` and `If-None-Match: *` for compare-and-swap on the lease. When you click **Test and save**, the setup screen probes the bucket: it writes a probe object, tries a second create that must be rejected, reads the content back and deletes the probe. A bucket without conditional writes is refused, because without them two players could host the world at the same time.

### Cloudflare R2, quick setup

1. In the Cloudflare dashboard, create an R2 bucket.
2. Create an R2 API token with **Object Read & Write** permission on that bucket.
3. Copy the **Account ID**, the **Access Key ID** and the **Secret Access Key**.
4. In the mod's S3 screen, enter the account ID (or the endpoint URL), leave the region as `auto`, and fill in the bucket, access key ID and secret access key. A prefix is optional.
5. Click **Test and save**. On success the status confirms that the bucket supports conditional writes.

## Several clouds per world

A world can use more than one cloud account. Open the world's settings → **Clouds for more space…**:

- **Add a cloud** to add up free space. New packs go to the cloud with the most free space; the main cloud keeps the lease, settings and manifests. The list is stored as `volumes.json` in the main cloud, so every player finds the extra clouds without new invites.
- **Remove a cloud** moves its packs back to the other clouds first, then forgets it.
- **Move world** changes the world's main cloud. The move happens the next time you open the world, before friends can join. The old cloud keeps a copy plus a `moved.json` note, so old invites (and players who already know the world) follow it to the new cloud.

Adding space is not a backup: if one of the clouds loses access, the world is incomplete. Every player needs PermaLAN 1.2.0 or newer to play a world that uses several clouds. The world's old main cloud cannot be added back as an extra cloud, so the copy it keeps is never deleted by mistake.

## Tips

- Ideally, use a cloud account made just for PermaLAN (see [Security and Privacy](Security-and-Privacy)).
- If you already connected a cloud account for another world, the wizard can reuse it.
- Free space in the connected cloud is shown in the **PermaLAN** panel.
