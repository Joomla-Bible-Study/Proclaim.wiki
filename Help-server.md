# Server (Edit)

## Description

The Server edit screen configures a media hosting platform. Servers define where and how media files are stored, embedded, and played. The form dynamically changes based on the selected server type, showing fields specific to each platform.

## How to Access

**Components → Proclaim → Servers**, then click **New** or click an existing server name.

## Screenshot

![The server screen](images/help-server.png)

## What You Can Do Here

| I want to… | Go to |
|---|---|
| Set up a place for media to live | [Create the server](#create-the-server) |
| Understand the type-specific fields | [Fields change by type](#fields-change-by-type) |
| Look up one field | [Screen Reference](#screen-reference) |

## Create the server

1. Choose the **Server Type** from the picker.
2. Give it a **Server Name** you will recognise in a dropdown later.
3. Fill in the fields that appear for that type.
4. **Save & Close**.

> [!WARNING]
> **Server Type** cannot be changed once the server exists. If you picked the
> wrong one, create a new server and migrate media across with
> **Administration → Server Migration**.

## Fields change by type

The form reloads when you pick a type, because each platform needs different
things — an API key for YouTube, a file path for Local, an embed snippet for
Embed Code. Fill in whatever the chosen type shows.

Full detail: [[Guide-Add-Audio-and-Video]]

## API keys are optional

A server works without any credentials: paste a URL and the media plays. An API
key or OAuth connection **expands** what the addon can do — browsing your
library, pulling metadata in, and for YouTube, writing back to the platform.

See [[Server-Addons]] for the three levels and what each unlocks.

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

The form displays additional fields based on the selected server type. Each of the sixteen addon types provides its own configuration. Each has its own page — see [[Server-Addons]] for the comparison:

| Server Type | Key Configuration |
|-------------|-------------------|
| [Local](Server-Addon-Local) | File path settings for locally-hosted media |
| [YouTube](Server-Addon-YouTube) | API key, quota tracking, video ID detection |
| [Vimeo](Server-Addon-Vimeo) | Access token and user ID, to browse your library. Embedding works without |
| [Facebook](Server-Addon-Facebook) | Page videos, Watch URLs, fb.watch short links, Reels |
| [Wistia](Server-Addon-Wistia) | API token and project ID, to browse your library. Embedding works without |
| [SoundCloud](Server-Addon-SoundCloud) | Audio embed settings |
| [Resi](Server-Addon-Resi) | OAuth authentication configuration |
| [Rumble](Server-Addon-Rumble) | Rumble video embed settings |
| [Dailymotion](Server-Addon-Dailymotion) | Dailymotion video embed settings |
| [Google Drive](Server-Addon-Google-Drive) | Drive files, Docs, Sheets, and Slides embedding (no API key needed) |
| [Direct Link](Server-Addon-Direct-Link) | URL to media resource, MIME type |
| [Embed Code](Server-Addon-Embed-Code) | Raw HTML embed code |
| [Legacy](Server-Addon-Legacy) | Path-based file references (older installations) |
| [Article](Server-Addon-Article) | Links to Joomla articles |
| [VirtueMart](Server-Addon-VirtueMart) | VirtueMart product integration |
| [DOCman](Server-Addon-DOCman) | DOCman document integration |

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

<details>
<summary><b>General Items tab</b></summary>

![The General Items tab](images/help-server-general-items.png)

The server name, type and status. Everything below the type changes with it.

</details>

<details>
<summary><b>Media Settings tab</b></summary>

![The Media Settings tab](images/help-server-media-settings.png)

Playback settings for media hosted on this server.

</details>

## Quick Tips

- Create one server per hosting platform you use. Multiple media files can share the same server.
- The YouTube server includes API quota tracking — monitor usage in the Admin Center's YouTube Status tab.
- For Vimeo and Wistia servers, metadata (title, duration, thumbnail) is automatically detected when creating media files.
- The Google Drive server embeds documents, spreadsheets, and presentations directly in the page. Files must have link sharing enabled ("Anyone with the link can view").
- In multi-campus setups, assign servers to locations if different campuses use different media hosting.

## Related Information

- [[Server-Addons]] — all sixteen addons compared
- [[Help-servers]] — Servers list view
- [[Help-mediafile]] — Media file entry (links to a server)
- [[Help-admin]] — Admin Center (YouTube Status tab)
