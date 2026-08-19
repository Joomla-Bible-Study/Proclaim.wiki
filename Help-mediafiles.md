# Media Files

## Description

The Media Files list view displays all media file records in Proclaim. Media files represent audio, video, and document resources attached to messages, hosted across various server platforms.

## How to Access

**Components → Proclaim → Media Files**

## Screenshot

![The mediafiles screen](images/help-mediafiles.png)

## What You Can Do Here

| I want to… | Go to |
|---|---|
| Add a recording to a message | [Add a media file](#add-a-media-file) |
| See which recordings are being played | [Check the statistics](#check-the-statistics) |
| Look up a column or filter | [Screen Reference](#screen-reference) |

## Add a media file

Most of the time you add media from the message itself, using the **Media
Files** card. Coming here directly works too:

1. Select **New**.
2. Choose the **Study** the recording belongs to.
3. Choose the **Server** that hosts it — the form reloads with that server's
   fields.
4. Fill those in and **Save & Close**.

Full detail: [[Help-mediafile]]

## Check the statistics

The **Stats** column shows plays and downloads per file, so you can see which
recordings people actually use. Fuller reporting is on
**Administration → Analytics**.

> [!TIP]
> Filter by **Server** to check one platform at a time — useful when a host has
> changed something and you need to find everything affected.

## Screen Reference

<details>
<summary><b>Toolbar</b></summary>

| Button | Action |
|--------|--------|
| **New** | Opens a server picker modal, then the media file form |
| **Actions** | Dropdown: Publish, Unpublish, Archive, Trash, Batch |
| **Empty Trash** | Permanently deletes trashed items (shown when viewing trash) |
| **Help** | Opens this help page |

</details>

<details>
<summary><b>Columns</b></summary>

| Column | Description |
|--------|-------------|
| **Checkbox** | Select items for batch operations |
| **Ordering** | Drag-drop handle for manual ordering |
| **Status** | Publication status icon |
| **Resource Name** | Server type identifier (click to edit) |
| **Study Title** | The parent message title |
| **Media Type** | Content type (audio, video, document) |
| **Create Date** | When the media file was created |
| **Access** | Joomla view access level |
| **Stats** | Play count and download count |
| **ID** | Unique database identifier |

</details>

<details>
<summary><b>Filters</b></summary>

| Filter | Description |
|--------|-------------|
| **Search** | Free-text search (supports `id:` syntax) |
| **Status** | Published, Unpublished, Archived, Trashed, or All |
| **Year** | Filter by creation year |
| **Access** | Filter by view access level |
| **Language** | Filter by language |

</details>

<details>
<summary><b>Batch Operations</b></summary>

| Option | Description |
|--------|-------------|
| **Language** | Change language assignment |
| **Access Level** | Change view access level |
| **Player** | Change the player type |
| **Popup** | Change popup behavior |
| **Media Type** | Change the media type classification |
| **Link Type** | Change the link behavior |

</details>

## Quick Tips

- Use `id:123` in the search box to quickly find a media file by its database ID.
- The Stats column shows play and download counts — useful for identifying popular content.
- A lock icon on a row indicates the item is checked out by another user. Use **Check In** to release it.
- Sortable columns: Ordering, Status, Study Title, Create Date, Access, ID.

## Related Information

- [[Help-mediafile]] — Media file edit form
- [[Help-messages]] — Messages that media files attach to
- [[Help-servers]] — Servers list (hosting platforms)
