# Servers

## Description

The Servers list view displays all configured media hosting platforms in Proclaim. Each server defines how a type of media is stored, embedded, and played on the frontend.

## How to Access

**Components → Proclaim → Servers**

## Screenshot

![The servers screen](images/help-servers.png)

## What You Can Do Here

| I want to… | Go to |
|---|---|
| Tell Proclaim where my media lives | [Add a server](#add-a-server) |
| Move media to a different host | [Move media between servers](#move-media-between-servers) |
| Look up a column or filter | [Screen Reference](#screen-reference) |

## Add a server

You need one server per place your recordings live — one for your YouTube
channel, one for files on your own site, and so on.

1. Select **New** and choose a **Server Type** from the picker.
2. Give it a **Server Name** you will recognise in a dropdown.
3. Fill in what that type asks for, and **Save & Close**.

> [!WARNING]
> **Server Type** cannot be changed after the server is created. To switch
> platforms, create a new server and migrate the media across.

Full detail: [[Help-server]] · [[Guide-Add-Audio-and-Video]]

## Move media between servers

Use **Administration → Server Migration** rather than editing files one by one.
It repoints media records from one server to another in bulk.

Full detail: [[Guide-Import-and-Migrate]]

## Screen Reference

<details>
<summary><b>Toolbar</b></summary>

| Button | Action |
|--------|--------|
| **New** | Opens a blank server form |
| **Actions** | Dropdown: Publish, Unpublish, Archive, Check In, Trash, Batch |
| **Help** | Opens this help page |

</details>

<details>
<summary><b>Columns</b></summary>

| Column | Description |
|--------|-------------|
| **Checkbox** | Select items for batch operations |
| **Status** | Publication status icon |
| **Server Name** | Name of the server (click to edit) |
| **Location** | Associated location (when location filtering is enabled) |
| **ID** | Unique database identifier |

</details>

<details>
<summary><b>Filters</b></summary>

| Filter | Description |
|--------|-------------|
| **Search** | Free-text search by server name |
| **Status** | Published, Unpublished, Archived, Trashed, or All |
| **Location** | Filter by location (multi-campus) |

</details>

<details>
<summary><b>Batch Operations</b></summary>

| Option | Description |
|--------|-------------|
| **Access Level** | Change the view access level |
| **Location** | Assign to a different location |

</details>

## Quick Tips

- Create one server per hosting platform you use. Multiple media files can share the same server.
- In multi-campus deployments, assign servers to locations if different campuses use different media hosting.

## Related Information

- [[Help-server]] — Server edit form
- [[Help-mediafiles]] — Media files that use servers
