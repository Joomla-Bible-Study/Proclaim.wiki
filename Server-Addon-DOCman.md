# Server Addon: DOCman

## Description

A document held in DOCman.

**When to choose it:** Sites using DOCman to manage downloads.

## How to Access

**Components → Proclaim → Servers → New**, then choose **DOCman** in the server
type picker.

> [!NOTE]
> The server type cannot be changed after the server is created. To switch
> platforms later, create a new server and move media across with
> **Administration → Server Migration**.

## Set Up the Server

1. Optionally set the **DOCman Base URL**, used to resolve relative document
   links.
2. **Save & Close**.

## Add a Media File

1. Enter the document URL.
2. Choose whether to **Show Download Icon**, and set the **Mime Type**.
3. **Save & Close**.

## No credentials needed

This addon has no API key or OAuth level. Paste a URL and it works.

## Screen Reference

<details>
<summary><b>Fields on the server</b></summary>

| Field | What it is for |
|---|---|
| **DOCman Base URL** | Your site's DOCman base URL (optional, used for resolving relative document links) |
| **Choose a Mime Type** | If you can't find the mime type here, please refer to Mime type standards W3C. |

</details>

<details>
<summary><b>Fields on a media file</b></summary>

| Field | What it is for |
|---|---|
| **DOCman Document URL** | Enter the DOCman document download URL |
| **Show Download Icon** | Download icon can be hidden, shown in conjunction with media, or only the download icon. |
| **Choose a Mime Type** | If you can't find the mime type here, please refer to Mime type standards W3C. |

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
