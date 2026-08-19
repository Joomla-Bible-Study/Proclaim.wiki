# Server (Edit)

## Description

The Server edit screen configures a media hosting platform. Servers define where and how media files are stored, embedded, and played. The form dynamically changes based on the selected server type, showing fields specific to each platform.

## How to Access

**Components → Proclaim → Servers**, then click **New** or click an existing server name.

## Screenshot

![The server screen](images/help-server.png)

## Screen Reference

<details>
<summary><b>Toolbar</b></summary>

| Button | Action |
|--------|--------|
| **Save** | Saves and stays on the edit screen |
| **Save & Close** | Saves and returns to the servers list |
| **Save & New** | Saves and opens a blank form |
| **Cancel** | Discards changes and returns to the list |
| **Help** | Opens this help page |

</details>

<details>
<summary><b>Details tab</b></summary>

![The Details tab](images/help-server-details.png)

| Field | Description |
|-------|-------------|
| **Server Name** | Required. A descriptive name for this server configuration. |
| **Server Type** | Required. The hosting platform. Opens a modal picker. Cannot be changed after creation. |
| **Status** | Published, Unpublished, or Trashed. |
| **Location** | Optional location assignment for multi-campus filtering. |

</details>

<details>
<summary><b>Server-Specific Fields</b></summary>

The form displays additional fields based on the selected server type. Each of the 16 addon types provides its own configuration:

| Server Type | Key Configuration |
|-------------|-------------------|
| **Local** | File path settings for locally-hosted media |
| **YouTube** | API key, quota tracking, video ID detection |
| **Vimeo** | oEmbed metadata auto-detection from video URL |
| **Facebook** | Page videos, Watch URLs, fb.watch short links, Reels |
| **Wistia** | oEmbed metadata auto-detection |
| **SoundCloud** | Audio embed settings |
| **Resi** | OAuth authentication configuration |
| **Rumble** | Rumble video embed settings |
| **Dailymotion** | Dailymotion video embed settings |
| **Google Drive** | Drive files, Docs, Sheets, and Slides embedding (no API key needed) |
| **Direct Link** | URL to media resource, MIME type |
| **Embed Code** | Raw HTML embed code |
| **Legacy** | Path-based file references (older installations) |
| **Article** | Links to Joomla articles |
| **VirtueMart** | VirtueMart product integration |
| **DOCman** | DOCman document integration |

Each addon also provides its own embed options that control how media files render on the frontend (player type, dimensions, autostart, popup behavior).

</details>

<details>
<summary><b>Publishing</b></summary>

Standard audit fields: Created Date, Created By, Modified Date, Modified By.

</details>

<details>
<summary><b>Access Control tab</b></summary>

![The Access Control tab](images/help-server-access-control.png)

Per-item access control for Delete, Edit, and Edit State.

</details>

## Quick Tips

- Create one server per hosting platform you use. Multiple media files can share the same server.
- The YouTube server includes API quota tracking — monitor usage in the Admin Center's YouTube Status tab.
- For Vimeo and Wistia servers, metadata (title, duration, thumbnail) is automatically detected when creating media files.
- The Google Drive server embeds documents, spreadsheets, and presentations directly in the page. Files must have link sharing enabled ("Anyone with the link can view").
- In multi-campus setups, assign servers to locations if different campuses use different media hosting.

## Related Information

- [[Help-servers]] — Servers list view
- [[Help-mediafile]] — Media file entry (links to a server)
- [[Help-admin]] — Admin Center (YouTube Status tab)
