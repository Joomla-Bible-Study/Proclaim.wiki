# Server Addon: Local

## Description

Audio and video files uploaded to your own website.

**When to choose it:** Full control, no third party. Uses your own disk space and bandwidth.

## How to Access

**Components → Proclaim → Servers → New**, then choose **Local** in the server
type picker.

> [!NOTE]
> The server type cannot be changed after the server is created. To switch
> platforms later, create a new server and move media across with
> **Administration → Server Migration**.

## Set Up the Server

1. Set **Upload Path** to the folder where your audio and video are kept.
2. Choose **Show Download Icon** — whether visitors get a download link as well
   as a player, only a download link, or no download icon at all.
3. **Save & Close**.

> [!WARNING]
> **Delete Physical Files** makes deleting a media file record also delete the
> file from disk. That cannot be undone. Leave it off unless you are certain.

## Add a Media File

1. Pick the file with the file picker.
2. Fill in **Filesize** and the duration fields — visitors see both.
3. **Save & Close**.

> [!IMPORTANT]
> Files here use your own disk and bandwidth, and a Proclaim backup does **not**
> include them. Back the folder up separately.

## No credentials needed

This addon has no API key or OAuth level. Paste a URL and it works.

## Screen Reference

<details>
<summary><b>Fields on the server</b></summary>

| Field | What it is for |
|---|---|
| **Delete Physical Files** | When enabled, permanently deleting a media file record will also delete the physical file from disk. WARNING: This action is irreversible. Only enable if you are certain you want files removed when records are deleted. D |
| **Show Download Icon** | Download icon can be hidden, shown in conjunction with media, or only the download icon. |
| **Upload Path: ** | Path to where the files will be located from the root of the host website. like http://www.example.com/path... |
| **Choose a Mime Type** | If you can't find the mime type here, please refer to Mime type standards W3C. |

</details>

<details>
<summary><b>Fields on a media file</b></summary>

| Field | What it is for |
|---|---|
| **Filename** | Use file name as entire path if you wish. Just don't select a server or path. (Don't use this option if uploading) |
| **Filesize** | File size is in bytes |
| **Hours** | — |
| **Minutes** | — |
| **Seconds** | — |
| **Target** | Target for link (ie: _self, _blank etc) |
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
