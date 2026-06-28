# Vimeo API Setup

This guide explains how to obtain a Vimeo API access token and configure a Vimeo
server in Proclaim. Proclaim's Vimeo addon authenticates with a **personal access
token** (Bearer auth) — no OAuth round-trip is required for a single account. You
generate the token once in Vimeo's developer portal and paste it into the server
configuration.

The token unlocks the Vimeo video browser, stats sync, and the
**playlist import** feature (Vimeo *Showcases*).

## Prerequisite: a paid Vimeo plan

The playlist feature uses Vimeo **Showcases** (the API calls these *albums*,
endpoint `/me/albums`). Showcases exist only on **paid plans (Plus, Pro,
Business, or Premium)**. A free account has no Showcases, so a playlist import
returns zero playlists even with a valid token.

## Step 1 — Create a Vimeo app

1. Sign in to Vimeo with the account that owns the videos and showcases.
2. Go to **https://developer.vimeo.com/apps** and click **Create an app**.
3. Give it a name (for example, "Proclaim"), add a description and a URL (your
   site URL is fine), accept the terms, and click **Create app**.

## Step 2 — Generate a personal access token

1. Open the app and select the **Authentication** tab.
2. Under **Generate an access token**, choose **Authenticated** (not
   "Unauthenticated").
3. Select the scopes you need. The table below maps Proclaim features to the
   Vimeo endpoints they call and the scope each requires:

   | Proclaim feature              | Vimeo endpoint                              | Scope required   |
   |-------------------------------|---------------------------------------------|------------------|
   | Connection / identity check   | `GET /me`                                   | Public           |
   | **Playlist import**           | `GET /me/albums`, `/me/albums/{id}/videos`  | **Private**      |
   | Video browser (folders)       | `GET /me/projects`, `/me/videos`            | Private          |
   | Stats sync                    | `GET /videos`                               | Private + Stats  |
   | Description write-back         | `PATCH /videos/{id}`                         | Edit             |

   - **Minimum for playlist import:** `Public` + `Private`.
   - **Recommended for full addon use:** `Public`, `Private`, `Stats`, `Edit`
     (add `Video Files` if you later need direct file URLs).
4. Click **Generate** and copy the token immediately — Vimeo displays it only once.

## Step 3 — Configure the Vimeo server in Proclaim

1. In the Joomla administrator, go to **Components -> Proclaim -> Servers**.
2. Open your Vimeo server (or create a new one with type **Vimeo**).
3. Under **Vimeo API Settings**, paste the token into **Access Token**.
4. The **User ID** field is informational for these endpoints — the `/me/...`
   calls operate on the token's own account. If you need your numeric user ID,
   it is the number in `GET /me` (`uri: /users/{ID}`).
5. Click **Save & Close**.

## Step 4 — Verify

- Use the **Test Connection** button on the server form (calls `GET /me`).
- Run a playlist import; it should list your Showcases and match videos already
  in Proclaim to the showcases they belong to.

## Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| 0 playlists, no error | Free plan (no Showcases), missing `Private` scope, or showcases owned by a different account than the token |
| `no access_token` error | The token field did not save — re-open the server and confirm it persisted |
| `401 Unauthorized`, error code `8003` ("didn't receive the user's credentials") | The token was generated as **Unauthenticated**. Regenerate it as **Authenticated** so it carries a user identity — every `/me/...` call requires one. |
| `401 Unauthorized` (other) | Token typo, revoked, or wrong account |
| `403` on `/me/albums` | Missing `Private` scope |

## See also

- [[Server Edit|Help-server]]
- [[Servers List|Help-servers]]
