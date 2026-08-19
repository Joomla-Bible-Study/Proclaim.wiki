# Server Addon: Embed Code

## Description

Any platform that gives you an HTML embed snippet.

**When to choose it:** A host Proclaim has no dedicated addon for, but which gives you an iframe.

## How to Access

**Components → Proclaim → Servers → New**, then choose **Embed Code** in the server
type picker.

> [!NOTE]
> The server type cannot be changed after the server is created. To switch
> platforms later, create a new server and move media across with
> **Administration → Server Migration**.

## Set Up the Server

1. Optionally set a **Default Embed Template** — the iframe code new media files
   start from, so you are not pasting the same wrapper every time.
2. **Save & Close**.

## Add a Media File

1. Paste the platform's embed snippet into **Embed Code**.
2. **Save & Close**.

> [!NOTE]
> Use this when Proclaim has no dedicated addon for your host. If there is one —
> YouTube, Vimeo, Wistia — prefer it, because the dedicated addons can read
> titles, durations and thumbnails that a raw iframe cannot.

## No credentials needed

This addon has no API key or OAuth level. Paste a URL and it works.

## Screen Reference

<details>
<summary><b>Fields on the server</b></summary>

| Field | What it is for |
|---|---|
| **Default Embed Template** | Optional default embed/iframe code template for new media files |

</details>

<details>
<summary><b>Fields on a media file</b></summary>

| Field | What it is for |
|---|---|
| **Source URL** | Enter the source URL (optional if using embed code directly) |
| **Embed Code** | JBS_CMN_AVR_DESC |

</details>

<details>
<summary><b>Display settings shared by every addon</b></summary>

Every server type also carries the same block of display settings — player
choice, popup behaviour, the media button's text, colour, icon and size, and the
image shown beside it. They work the same way whichever addon you pick, and are
documented on [[Help-server]] and [[Help-mediafile]].

</details>

## Related Information

- [[Help-server]] — the server form in general
- [[Help-servers]] — the servers list
- [[Help-mediafile]] — the media file form
- [[Guide-Add-Audio-and-Video]] — choosing a host and attaching media
- [[Server-Addons]] — all sixteen addons compared
