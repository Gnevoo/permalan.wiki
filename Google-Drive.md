PermaLAN offers **three ways** to use Google Drive (15 GB free on a standard Google account). When you choose **Google Drive** in the setup wizard, a second screen lets you pick which mode fits your group:

| Mode | Provider id | Who signs in | What the invite carries | Best for |
|---|---|---|---|---|
| **One click (recommended)** | `gdrive` | Only the owner | Root folder id + owner's refresh token | Fast setup (~1 min) with trusted friends |
| **Each friend's own account (most secure)** | `gboxes` | Owner + each friend once | Public index id (`m:<indexId>`) — **no token or password** | Groups where you want per-person access and easy removal |
| **Apps Script (advanced)** | `gscript` | Only the owner | Your deployed web app URL | Avoiding PermaLAN's sign-in broker completely |

All three modes work with the Google Drive `drive.file` scope (plus `script.external_request` for the Apps Script bridge).

---

## The `drive.file` OAuth scope

In the one-click and per-friend modes, PermaLAN requests only the **`drive.file`** Google Drive scope.

What this means:

- PermaLAN can **only** see, read, write, and delete files **that it created itself** or **that the user explicitly picked** with the Google Picker.
- It **cannot** list, read, modify, or delete the rest of your Google Drive (your personal documents, photos, other folders, etc.).

Because `drive.file` is strictly scoped per file and per app:

- In **One click (`gdrive`)** mode, every invited friend acts through the owner's refresh token (embedded in the invite), so they see the exact `PermaLAN` folder PermaLAN created — no Picker step is needed.
- In **Each friend's own account (`gboxes`)** mode, each friend signs in with their *own* Google account. Sharing a Drive folder normally does not automatically grant another user's app token access under `drive.file`, so friends run a **one-time Google Picker step** to grant their own PermaLAN token access to the world's specific files (explained below).

---

## The Google Drive sign-in broker

Google OAuth desktop apps require an OAuth client secret when exchanging authorization codes and refreshing access tokens. PermaLAN does not embed an OAuth client secret in the mod. Instead, the **one-click (`gdrive`)** and **per-friend (`gboxes`)** modes use a small sign-in broker service:

- **What the broker does:** Only the OAuth code exchange (turning Google's sign-in handoff into tokens) and later access-token refreshes (`POST /drive/claim` and `POST /drive/refresh`), plus a redirect helper (`GET /drive/start`) and health check (`GET /health`).
- **What the broker does NOT do:** It does **not** proxy or see your world data. All Drive traffic (uploads, downloads, leases, metadata, sharing) goes **directly between your PC and Google's Drive v3 API** (`googleapis.com`).
- **Where tokens live:** Refresh tokens are stored **only on the player's PC** (in the local PermaLAN configuration, never logged). The broker keeps nothing persistent — it only holds the short-lived handoff during sign-in while the mod claims the tokens with PKCE.
- **PKCE protection:** Each sign-in generates a fresh 32-byte random PKCE **verifier** (RFC 7636, S256). Only its SHA-256 **challenge** is sent in the browser URL. The verifier stays in the mod and is sent directly in the claim call so nobody else can claim the handoff.
- **Override for self-hosting or testing:** Advanced users can point PermaLAN at a different broker with `-Dpermalan.drive.broker=<url>`.

*(For security, this wiki does not list the broker URL, OAuth client credentials, or any personal Apps Script URL.)*

---

## One-click Google Drive setup flow (`gdrive`)

1. Open a world to LAN (or go to **PermaLAN settings → Cloud accounts → Connect a Google account**), choose **Google Drive**, and select **One click (recommended)**.
2. Click **Sign in with Google**.
3. PermaLAN generates a PKCE verifier/challenge pair and starts a temporary **local HTTP listener on loopback IPv4 (`127.0.0.1`)** using a random high port in `49152–65000` (if a port is busy or reserved by the OS — common on Windows — it retries up to 25 times).
4. Your default browser opens to the broker's Google sign-in flow. Sign in with the Google account you want to store the world in and approve the requested `drive.file` permission.
5. After consent, Google returns to the broker, which redirects your browser back to `http://127.0.0.1:<port>/permalan/drive?handoff=<id>` (or `?error=<code>` on failure).
6. Your mod's local callback receiver answers with a **styled self-contained confirmation page** in the game's language (English or Spanish). Because browsers block scripts from closing tabs that were not opened by a script, the page does not auto-close — it tells you that you can close the tab with **Ctrl+W** and return to Minecraft.
7. The mod immediately stops the loopback listener and calls the broker's `/drive/claim` endpoint with the handoff id and its PKCE verifier to receive the access and refresh tokens.
8. PermaLAN connects directly to Google Drive, finds or creates the **`PermaLAN`** folder in **My Drive**, stores the refresh token and root folder id locally, and shows **Connected**.

### Timeouts and cancellation

- The sign-in wait times out after **5 minutes** (`300,000` ms).
- Closing the setup screen or clicking **Cancel** stops the loopback listener immediately and cancels the attempt.

### What happens on failure

PermaLAN classifies broker and sign-in failures into four clear categories:

| Failure kind | Typical cause | What the player sees |
|---|---|---|
| **Sign in again** | `access_denied`, `scope_not_granted`, `invalid_grant`, `verifier_mismatch`, or expired handoff | Prompt to retry and allow access (or reconnect the account from Cloud accounts) |
| **Broker down** | DNS failure, connection refused, timeout, HTTP 5xx, bad `/health`, or `google_unreachable` | Error message plus a **Use the advanced method** button on the setup screen; when opening/joining an existing world, opens the **Broker down** screen |
| **Rate limited** | HTTP 429 | "Too many attempts, wait a minute." |
| **Other** | Browser failed to open, no free loopback port, cancelled, timeout, or unexpected response | Error message showing the short error code |

### The "broker down" screen

If the sign-in service does not answer while you are opening or joining an existing `gdrive` world:

- Your world remains completely safe in Google Drive (`PermaLAN` folder).
- The server list MOTD displays **Google Drive sign-in service not responding**.
- Opening or joining opens the **Broker down** screen with:
  - **Try again** — pings `GET /health` in the background; retries automatically if the service answers.
  - **Switch to Apps Script (guide)** *(shown only to the owner who has the world bound on this PC)* — opens the [migration screen](#migrating-from-one-click-drive-to-apps-script). Guests see a hint asking them to get a new invite once the host switches.
  - **Back** — returns to the previous screen.

---

## Files and folders created in Drive

PermaLAN uses two different Drive layouts depending on which mode you chose.

### Layout 1: One click (`gdrive`) and Apps Script (`gscript`)

Both share the **exact same folder structure**, which is why migrating a world from `gdrive` to `gscript` requires no copying:

```text
My Drive/
  PermaLAN/
    worlds/
      <cloudId>/
        lease.json             holder, epoch, head, routes, heartbeat, start phase
        settings.json          world settings
        mods.json              world mod list (incl. detected client-only mods)
        identities.json        stable player identities + password public keys
        skins.json, skins/     player skins
        icon.png               server-list icon
        manifests/<gen>.json   snapshot indexes
        packs/<gen>-<seq>.pack immutable world data packs
        handoff/<id>.json      handoff candidates
        p2p/<clientId>.json    encrypted P2P join requests
        volumes.json           extra clouds, if configured
        moved.json             redirect note, if the world moved away
```

- Max blob size: **32 MiB** per pack file (`uploadParallelism = 4`).
- Because Google Drive v3 has no conditional `If-Match` / ETag writes, PermaLAN implements **compare-and-swap** by checking the file's `version`, tagging writes with a random per-call nonce in `appProperties.plw`, waiting a **2-second settle delay**, and re-reading to verify the winning nonce. Create-if-absent checks that the created file is the oldest same-name file in the folder and deletes duplicates otherwise.

### Layout 2: Each friend's own account (`gboxes`)

Because each friend signs in with their own Google account under `drive.file`, the mod **cannot create new Drive files per virtual path** (otherwise every friend would have to run the Google Picker again every time a new pack was uploaded). Instead, PermaLAN emulates a path filesystem on a **fixed pool of pre-created Drive files ("boxes")**:

```text
My Drive/
  PermaLAN - <worldName>/      (worldName truncated to 60 characters)
    dir                        virtual directory mapping paths -> box id, size, timestamp (+ quota)
    box-000                    empty box file (claimed dynamically for world files/packs)
    box-001
    ...
    box-095                    96 boxes total (dir + 96 boxes = 97 files, under Picker's 100-file limit)
    index                      JSON listing {v, folder, dir, boxes[]} — shared as "anyone with the link: reader"
```

What each file is for:

- **`index`** — Immutable JSON containing the Drive file IDs of the folder, `dir`, and all 96 boxes. Shared on Drive as **"anyone with the link: reader"** so invited friends can read the file IDs anonymously (without any token) before opening the Google Picker. It contains only random Drive IDs, **never** world data.
- **`dir`** — CAS-protected directory file (`{"v":1,"files":{path:{"box":id,"size":n,"at":ms}},"quota":{...}}`). Creating a virtual path performs a two-phase claim (reserve a free box with `size: -1`, upload its content, publish its size) so two writers never reuse the same box. Deleting a virtual path removes it from `dir` and clears the box back to 0 bytes.
- **`box-000` to `box-095`** — Fixed storage slots reused for `lease.json`, `settings.json`, `mods.json`, manifests, packs, handoff entries, etc. Max blob size: **512 MiB** (`uploadParallelism = 2`).

Account key prefixes keep invites safe:

- The **creator's** local account key is `c:<indexId>`.
- Every **invited friend's** invite and local account key is `m:<indexId>`.
- `gboxes` accounts belong to a single world and are never offered for reuse with other worlds.

---

## Access, sharing, and the Google Picker (`gboxes`)

In **Each friend's own account (`gboxes`)** mode:

1. **Creator sets up the world:** Signs in with Google (normal sign-in, 5-minute timeout). PermaLAN creates the `PermaLAN - <worldName>` folder, `dir`, `box-000`..`box-095`, and the link-shared `index`.
2. **Creator adds friends by e-mail:** Open **PermaLAN → Share with friends…** (`GboxesShareScreen`). Type a friend's Google e-mail and click **Share**. PermaLAN grants that account `writer` permission on the world folder (no notification e-mail is sent).
3. **Creator sends the `permalan1:` invite:** This invite carries **only** `m:<indexId>` and the world metadata — **no refresh token or password**.
4. **Friend joins and completes the one-time Google Picker step:**
   - The mod detects the player has no local `gboxes` account for that world and opens **Google Drive — join with your account**.
   - The mod fetches `index` anonymously to get the list of 97 file IDs (`dir` + 96 boxes).
   - It resolves Google's authorization URL through the broker and appends Google Picker parameters (`trigger_onepick=true&allow_multiple=true&file_ids=...`).
   - In the browser: choose your Google account, click **Allow**, then in the Google Picker window click one file, press **Ctrl+A** (or Shift+click the last file), and click **Insert**.
   - **Why the Picker is needed:** Under `drive.file`, Google only lets the friend's own app token access Drive files they explicitly picked (up to **100 files per selection**, which is why the pool is 96 boxes + `dir` = 97 files).
   - **Timeout:** The Picker sign-in waits up to **20 minutes** (longer than the 5-minute normal sign-in, to give time to select the files).
   - **Verification & retry:** After returning, PermaLAN checks read access to every file ID (8 checks in parallel).
     - If **all** IDs are readable, the friend's own refresh token is saved locally and the join continues automatically.
     - If **none** are readable, the screen tells you the creator has not shared the world with your Google e-mail yet.
     - If **some** are missing (for example, Ctrl+A was skipped), pressing **Open Google** again offers **only the missing IDs**.

### What a friend can and cannot see

| Mode | Can see in owner's Drive | Cannot see |
|---|---|---|
| **One click (`gdrive`)** | Everything inside the owner's `PermaLAN` folder (all PermaLAN worlds on that Google account) | Everything else in the owner's Drive |
| **Each friend's own account (`gboxes`)** | Only the shared `PermaLAN - <worldName>` folder and its 97 world files (`dir` + boxes) + `index` | Other PermaLAN worlds and everything else in the owner's Drive |
| **Apps Script (`gscript`)** | Whatever paths the owner's script exposes inside its `PermaLAN` folder | Everything else in the owner's Drive |

---

## Revoking access

How to revoke depends on the mode:

- **One click (`gdrive`):** Every invite carries the owner's refresh token. To revoke access for someone, you must revoke the token at Google:
  - From inside the world: **Esc → PermaLAN → World settings → Cloud → Revoke invite access…** (calls Google's OAuth revoke endpoint directly, invalidating old invites across all worlds using that Google account, then lets you sign in again with the same Google account and share new invites).
  - Or remove an account in **PermaLAN settings → Cloud accounts** (when no world uses it; revokes its Google token too).
  - Or revoke PermaLAN's third-party access in your Google Account security settings.
- **Each friend's own account (`gboxes`):** Open **PermaLAN → Share with friends…** and click **Remove** next to a friend's e-mail. That immediately removes their Google Drive permission on the folder without affecting any other player or requiring new invites for everyone else.
- **Apps Script (`gscript`):** Redeploy or delete the web app deployment in Google Apps Script, then connect a new deployment URL.

---

## Migrating from one-click Drive to Apps Script

If the sign-in service is unavailable and you do not want to wait, you can move an existing **One click (`gdrive`)** world to your own **Apps Script (`gscript`)** bridge without copying or deleting world data:

1. From the **Broker down** screen (only available when the world is bound on your PC), click **Switch to Apps Script (guide)**.
2. **Important:** If your Drive already contains an older `PermaLAN` folder created by an Apps Script, rename the older one first so both point to the same folder.
3. Click **Set up Apps Script** and complete the Apps Script wizard using the **same Google account**.
4. PermaLAN rebinds the existing world (keeping the same `cloudId` and `PermaLAN/worlds/<cloudId>` folder) to your Apps Script account. Because the Apps Script runs with your own Drive permissions, it can immediately read the files that one-click Drive created.
5. **Share the new invite:** Old `gdrive` invites stop working. Copy the new invite from the PermaLAN status screen (or `/permalan invite`) and send it to your friends. Nobody needs to re-share folders.

Related: [Cloud Providers](Cloud-Providers) · [Security and Privacy](Security-and-Privacy) · [Getting Started](Getting-Started)
