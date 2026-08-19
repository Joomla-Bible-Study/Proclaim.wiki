# Server Addon: Legacy

## Description

Path-based references from older Biblestudy installs.

**When to choose it:** Nothing new. It exists so media from a pre-Proclaim install keeps working.

## How to Access

**Components → Proclaim → Servers → New**, then choose **Legacy** in the server
type picker.

> [!NOTE]
> The server type cannot be changed after the server is created. To switch
> platforms later, create a new server and move media across with
> **Administration → Server Migration**.

## Set Up the Server

> [!WARNING]
> Do not choose Legacy for anything new. It exists so that path-based media from
> a pre-Proclaim Biblestudy install keeps playing after an upgrade. For new
> media use **Local**, or the addon matching your host.

If you have inherited one, its **Server URL Path**, **Protocol** and **Upload
Path** describe where the old files were kept. Leave them as the upgrade set
them unless the files have moved.

## Add a Media File

Existing records carry their filename, size and duration from the old install.
New media should go on a modern server type instead.

## No credentials needed

This addon has no API key or OAuth level. Paste a URL and it works.

## Screen Reference

<details>
<summary><b>Fields on the server</b></summary>

| Field | What it is for |
|---|---|
| **Server URL Path** | The Server URL Path to the url not including the http or https |
| **Protocol** | Protocol of the server that needs to be used. http:// or https://, Default is (http://) |
| **Upload Path: ** | Path to where the files will be located from the root of the host website. like http://www.example.com/path... |
| **Show Download Icon** | Download icon can be hidden, shown in conjunction with media, or only the download icon. |
| **Embed Code** | Embedded code: Paste embed code for your media. Choose 'Embed Code' for the player. Nothing else is needed.Video player plugin All Videos or JPlayer: Enter opening and closing codes like {mp3remote}-{/mp3remote}. Be SURE |
| **Choose a Mime Type** | If you can't find the mime type here, please refer to Mime type standards W3C. |

</details>

<details>
<summary><b>Fields on a media file</b></summary>

| Field | What it is for |
|---|---|
| **Filename** | Use file name as entire path if you wish. Just don't select a server or path. (Don't use this option if uploading) |
| **Embed Code** | Embedded code: Paste embed code for your media. Choose 'Embed Code' for the player. Nothing else is needed.Video player plugin All Videos or JPlayer: Enter opening and closing codes like {mp3remote}-{/mp3remote}. Be SURE |
| **Filesize** | File size is in bytes |
| **Target** | — |
| **Show Download Icon** | — |
| **Hours** | — |
| **Minutes** | — |
| **Seconds** | — |
| **Use Article** | — |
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
