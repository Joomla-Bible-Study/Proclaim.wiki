# Server Addon: Google Drive

## Description

Files shared from Google Drive.

**When to choose it:** Occasional files — a PDF outline, a recording — you already keep in Drive.

## How to Access

**Components → Proclaim → Servers → New**, then choose **Google Drive** in the server
type picker.

> [!NOTE]
> The server type cannot be changed after the server is created. To switch
> platforms later, create a new server and move media across with
> **Administration → Server Migration**.

## Set Up the Server

No API key is required.

1. Name the server and **Save & Close**.

> [!IMPORTANT]
> Google Drive embeds only work on **publicly shared** files. In Drive, set link
> sharing to *Anyone with the link can view*, or visitors will see nothing.

## Add a Media File

1. Paste the Drive share link. Drive files, Docs, Sheets and Slides all work.
2. **Save & Close**.

## No credentials needed

This addon has no API key or OAuth level. Paste a URL and it works.

## Screen Reference

<details>
<summary><b>Fields on the server</b></summary>

| Field | What it is for |
|---|---|
| **Google Drive** | No API key is required. Google Drive embeds work with publicly shared files. Ensure your Drive files have link sharing enabled (Anyone with the link can view). |

</details>

<details>
<summary><b>Fields on a media file</b></summary>

| Field | What it is for |
|---|---|
| **Google Drive Document URL** | Paste the sharing URL from Google Drive, Docs, Sheets, or Slides. The URL will be automatically converted to the embed format. |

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
