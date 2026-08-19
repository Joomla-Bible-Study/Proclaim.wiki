# Server Addons

## Description

A **server** tells Proclaim where your media lives. Sixteen addons are included,
one per hosting platform, and each adds its own fields to both the Server form
and the Media File form.

This page compares them. Each has its own page for the detail.

## How to Access

**Components → Proclaim → Servers → New**, then pick a type from the picker.

> [!IMPORTANT]
> The server type cannot be changed after the server is created. Choose
> carefully — switching later means creating a new server and moving media with
> **Administration → Server Migration**.

## Which one do I need?

| If your media is… | Use | Setup needed |
|---|---|---|
| On YouTube | [[Server-Addon-YouTube]] | API key; OAuth for write access |
| On Vimeo | [[Server-Addon-Vimeo]] | Access token to browse; embedding works without |
| On Wistia | [[Server-Addon-Wistia]] | API token to browse; embedding works without |
| Streamed through Resi | [[Server-Addon-Resi]] | Account ID, client ID and secret |
| Uploaded to your own site | [[Server-Addon-Local]] | Upload path |
| At a direct URL elsewhere | [[Server-Addon-Direct-Link]] | Server path and protocol |
| On a platform with an embed snippet | [[Server-Addon-Embed-Code]] | None |
| On a Facebook page | [[Server-Addon-Facebook]] | None |
| On Dailymotion | [[Server-Addon-Dailymotion]] | None |
| On Rumble | [[Server-Addon-Rumble]] | None |
| On SoundCloud | [[Server-Addon-SoundCloud]] | None |
| In Google Drive | [[Server-Addon-Google-Drive]] | None, but files must be shared publicly |
| A Joomla article on this site | [[Server-Addon-Article]] | None |
| A VirtueMart product | [[Server-Addon-VirtueMart]] | None |
| A DOCman document | [[Server-Addon-DOCman]] | None |
| From a pre-Proclaim install | [[Server-Addon-Legacy]] | Do not use for new media |

## Levels of configuration

Every addon works at the first level. API keys and OAuth are **optional** — they
do not make a server work, they expand what it can do.

```mermaid
flowchart LR
  L0[Level 1 — no credentials<br/>Embed and play] --> L1[Level 2 — API key or token<br/>Browse, sync in, stats]
  L1 --> L2[Level 3 — OAuth<br/>Write back to the platform]
```

### Level 1 — no credentials

Paste a URL, or an embed snippet, and the media plays on your site. **Every one
of the sixteen addons works this way**, including YouTube, Vimeo and Wistia.

For many sites this is all that is ever needed.

### Level 2 — an API key or access token

Adds convenience and data that the platform will only hand over to an
identified caller:

- **Browse your library** from inside Proclaim, instead of copying URLs
- **Pull metadata in** — titles, descriptions, durations
- **Play and view statistics** on the Analytics dashboard

Applies to YouTube (API key), Vimeo (access token), Wistia (API token) and Resi
(account and client credentials).

### Level 3 — OAuth

Adds the ability to **change things on the platform**, not just read from it.
YouTube only:

- push descriptions and titles back up
- download captions
- create and manage live broadcasts
- playlist write-back, so a series drives the playlist

> [!IMPORTANT]
> Level 3 is the only level that writes to your platform account. Everything
> below it is read-only, so a mistake cannot change anything on YouTube.

## What each level unlocks, per addon

Read from the addons' own capability declarations.

| Addon | Description sync | Chapters | Captions | Stats | Playlists | Playlist write-back | Live events |
|---|---|---|---|---|---|---|---|
| **YouTube** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Vimeo** | ✅ | — | — | ✅ | ✅ | — | — |
| **Wistia** | ✅ | — | — | ✅ | — | — | — |
| **Dailymotion** | ⚠️ | — | — | — | — | — | — |
| **Facebook** | ⚠️ | — | — | — | — | — | — |
| **Rumble** | ⚠️ | — | — | — | — | — | — |
| **SoundCloud** | ⚠️ | — | — | — | — | — | — |
| All others | — | — | — | — | — | — | — |

> [!NOTE]
> ⚠️ These four advertise description sync but have no implementation behind it,
> so it does not work. Tracked as
> [#1920](https://github.com/Joomla-Bible-Study/Proclaim/issues/1920).
>
> The same issue covers YouTube description sync, which is implemented but not
> currently offered in the Sync Description modal — YouTube descriptions can
> still be pushed through playlist write-back.

## What every addon shares

Whichever you pick, the same block of display settings appears: the player,
popup behaviour, and the media button's text, colour, icon, size and image.
Those behave identically across addons and are documented on [[Help-server]] and
[[Help-mediafile]].

What differs per addon is a handful of fields — credentials, a path, and the
playback options that platform supports.

## Quick Tips

- One server covers a whole platform. Ten years of sermons on one YouTube
  channel need one YouTube server, not one per video.
- You can mix freely. Old sermons on Local and new ones on YouTube is a normal
  arrangement.
- A message can carry several media files on different servers — video on
  YouTube, audio local, notes as an article.

## Related Information

- [[Guide-Add-Audio-and-Video]] — choosing a host and attaching media
- [[Help-server]] · [[Help-servers]] — the server screens
- [[Help-mediafile]] — the media file form
- [[Vimeo-API-Setup]] — Vimeo credentials, step by step
