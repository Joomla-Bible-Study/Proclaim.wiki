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

## How much setup each one needs

```mermaid
flowchart TD
  Q{Where is your media?} --> A[YouTube / Vimeo / Wistia / Resi]
  Q --> B[Your own site or a direct URL]
  Q --> C[Everywhere else]
  A --> A1[Credentials from the platform]
  B --> B1[A path, and nothing else]
  C --> C1[Just a name — paste a URL per file]
```

> [!NOTE]
> For YouTube, Vimeo and Wistia, credentials are only needed to **browse** your
> library from inside Proclaim and to sync titles and descriptions. Plain
> embedding works without any.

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
