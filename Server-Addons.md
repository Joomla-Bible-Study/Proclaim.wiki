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

Nothing in the **To get started** column is an API key. Every addon plays media
without credentials; the last column is what you *may* add later.

| If your media is… | Use | To get started | Optional — adds |
|---|---|---|---|
| On YouTube | [[Server-Addon-YouTube]] | Nothing | API key → browse your channel, metadata, statistics. OAuth → write back, captions, live broadcasts |
| On Vimeo | [[Server-Addon-Vimeo]] | Nothing | Access token → browse your videos, metadata, statistics |
| On Wistia | [[Server-Addon-Wistia]] | Nothing | API token → browse your library, metadata, statistics |
| Streamed through Resi | [[Server-Addon-Resi]] | Nothing | Account and client credentials → connection testing |
| Uploaded to your own site | [[Server-Addon-Local]] | An upload path | — |
| At a direct URL elsewhere | [[Server-Addon-Direct-Link]] | A server path and protocol | — |
| On a platform with an embed snippet | [[Server-Addon-Embed-Code]] | Nothing | A default embed template, to save repetition |
| On a Facebook page | [[Server-Addon-Facebook]] | Nothing | — |
| On Dailymotion | [[Server-Addon-Dailymotion]] | Nothing | — |
| On Rumble | [[Server-Addon-Rumble]] | Nothing | — |
| On SoundCloud | [[Server-Addon-SoundCloud]] | Nothing | A profile URL |
| In Google Drive | [[Server-Addon-Google-Drive]] | Nothing — but share the files publicly in Drive | — |
| A Joomla article on this site | [[Server-Addon-Article]] | Nothing | — |
| A VirtueMart product | [[Server-Addon-VirtueMart]] | Nothing | A store URL |
| A DOCman document | [[Server-Addon-DOCman]] | Nothing | A base URL |
| From a pre-Proclaim install | [[Server-Addon-Legacy]] | Inherited from the upgrade | ⚠️ Do not choose for new media |

> [!NOTE]
> **Local** and **Direct Link** are the only two that need anything before they
> work, and what they need is a path — where your files are — not a credential.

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
