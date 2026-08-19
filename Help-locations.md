# Locations

## Description

The Locations list view displays all campus/venue locations in Proclaim. Locations indicate where sermons and studies were delivered and enable multi-campus content isolation.

## How to Access

**Components → Proclaim → Locations**

## Screenshot

![The locations screen](images/help-locations.png)

## What You Can Do Here

| I want to… | Go to |
|---|---|
| Add a campus or venue | [Add a location](#add-a-location) |
| Understand what locations do | [What locations control](#what-locations-control) |
| Look up a column or filter | [Screen Reference](#screen-reference) |

## Add a location

1. Select **New**.
2. Enter the location name — usually a campus or venue.
3. Set the **Access** level that decides who may work with its content.
4. **Save & Close**.

Full detail: [[Help-location]] · [[Multi-Campus-Admin-Guide]]

## What locations control

A location scopes **records** — which messages, series, servers and podcasts a
user sees and can edit. Non-admin users only see content for the locations they
are authorised for.

> [!IMPORTANT]
> A location does not protect the media files themselves. It controls who sees
> the record in Proclaim, not who can reach a file by its direct URL.

## Screen Reference

<details>
<summary><b>Toolbar</b></summary>

| Button | Action |
|--------|--------|
| **New** | Opens a blank location form |
| **Actions** | Dropdown: Publish, Unpublish, Archive, Check In, Trash, Batch |
| **Help** | Opens this help page |

</details>

<details>
<summary><b>Columns</b></summary>

| Column | Description |
|--------|-------------|
| **Checkbox** | Select items for batch operations |
| **Status** | Publication status icon |
| **Location Name** | Name of the location (click to edit) |
| **Access** | Joomla view access level |
| **ID** | Unique database identifier |

</details>

<details>
<summary><b>Filters</b></summary>

| Filter | Description |
|--------|-------------|
| **Search** | Free-text search by location name |
| **Status** | Published, Unpublished, Archived, Trashed, or All |
| **Access** | Filter by view access level |

</details>

<details>
<summary><b>Batch Operations</b></summary>

| Option | Description |
|--------|-------------|
| **Access Level** | Change the view access level |

</details>

## Quick Tips

- In multi-campus deployments, non-super-admin users only see locations matching their authorized view levels.
- Archive locations that are no longer active rather than deleting them — this preserves historical associations.

## Related Information

- [[Help-location]] — Location edit form
- [[Help-messages]] — Messages list (location filter)
- [[Multi-Campus-Admin-Guide]] — Multi-campus configuration guide
