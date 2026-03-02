# Location (Edit)

## Overview

The Location edit screen creates or edits a campus/venue location. Locations support multi-campus deployments by linking content to specific campuses and using Joomla's access level system to control visibility.

## How to Access

**Components -> Proclaim -> Locations**, then click **New** or click an existing location name.

Alternatively, use the **Location Wizard** for guided setup: **Components -> Proclaim -> Location Wizard**.

## Toolbar

| Button | Action |
|--------|--------|
| **Save** | Saves and stays on the edit screen |
| **Save & Close** | Saves and returns to the locations list |
| **Save & New** | Saves and opens a blank form |
| **Cancel** | Discards changes and returns to the list |
| **Help** | Opens this help page |

## Fields

| Field | Description |
|-------|-------------|
| **Location Name** | Required. The campus or venue name. |
| **Status** | Published, Unpublished, or Trashed. |
| **Access** | Joomla view access level. Key for multi-campus content isolation. |
| **Landing Page** | Controls visibility on the Proclaim landing page. |
| **Language** | Language assignment. |

### Publishing Tab

Created Date, Created By, Modified Date, Modified By.

### Permissions Tab

Per-item access control for Delete, Edit, Edit State.

## Multi-Campus System

The Location system enables content isolation across multiple campuses:

1. Create a Joomla view access level for each campus (e.g., "Campus A", "Campus B").
2. Assign each location the matching access level.
3. Assign users to the appropriate view access level for their campus.
4. Enable location filtering in **Component Options -> Location Management**.
5. Non-super-admin users will only see content from their authorized locations.

Locations can be assigned to Messages, Series, Podcasts, and Servers.

## Tips

- For multi-campus churches, create a location per campus and assign matching Joomla view access levels.
- Super administrators bypass location filtering -- they can see all content across all campuses.
- Use the Location Wizard for a guided walkthrough of the initial setup.

## Related

- [[Help-locations]] -- Locations list view
- [[Help-messages]] -- Messages list (location filter)
- [[Multi-Campus-Admin-Guide]] -- Full multi-campus configuration guide
- [[Multi-Campus-User-Guide]] -- End-user guide for multi-campus setups
