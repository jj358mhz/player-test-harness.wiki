# Getting Started

## 1. Sign in
Open the app (for example `https://player.example.com`) and sign in with the admin account created on first start from `BOOTSTRAP_ADMIN_EMAIL` / `BOOTSTRAP_ADMIN_PASSWORD`. Reset a password any time with:

```bash
docker exec -it player-test-harness flask --app app set-password you@example.com
```

Behind an Authentik forward-auth gate with single sign-on set up (v3.36.0+), there's no second sign-in: once you're signed in to Authentik, the player signs in the account with the same email. See [[Deployment]].

## 2. Add an Uplynk account
**Uplynk Accounts → New account**

| Field | What to enter |
|---|---|
| Label | Any name you'll recognise, e.g. the workspace name |
| Workspace (owner) ID | The workspace's user/owner ID from the Uplynk CMS |
| API key | The workspace's **API key**. It signs playback tokens and authenticates channel sync |
| Scoped API Key `.env` (optional) | Paste the `.env` Uplynk gives you for a scoped key. Needs the `video.services.channels:read` scope. If present, sync uses it instead of the API key |

Keys are encrypted in the database and are never sent to the browser.

## 3. Sync channels
Click **Sync** on the account (or **⟳ Sync all** on the dashboard). All of the workspace's live channels appear on the **Channels** dashboard. See [[Uplynk Accounts and Channel Sync]].

## 4. Play
Click **▶ Play HLS** on a channel. The player signs a fresh URL on the server, checks Uplynk serves it, and starts playback. For a **Studio DRM** channel in Chrome, choose **DRM → Widevine** in the player's load bar ([[DRM Playback]]).

## 5. Look around
- **Vitals** under the video: latency, live-edge drift, buffer, ray, rebuffers, errors.
- **Timeline**: the last 5 minutes of latency and drift, with events below.
- **Tabs** on the right: Latency, ABR, DRM & keys, Metadata, Tracks, Manifest, Network, Log.

[[Using the Player]] explains each part.
