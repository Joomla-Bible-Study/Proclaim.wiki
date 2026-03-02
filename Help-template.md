# Template (Edit)

## Overview

The Template edit screen uses a visual Layout Editor to configure how Proclaim content displays on the frontend. Each template manages 7 view contexts, allowing you to arrange elements, set link behaviors, and control display options through drag-and-drop.

## How to Access

**Components -> Proclaim -> Templates**, then click **New** or click an existing template title.

## Toolbar

| Button | Action |
|--------|--------|
| **Save** | Saves and stays on the edit screen |
| **Save & Close** | Saves and returns to the templates list |
| **Save & New** | Saves and opens a blank form |
| **Cancel** | Discards changes and returns to the list |
| **Help** | Opens this help page |

## General Settings

| Field | Description |
|-------|-------------|
| **Template Title** | Required. Descriptive name for this template. |
| **Status** | Published, Unpublished, or Trashed. |
| **Access** | Joomla view access level. |
| **ID** | Auto-generated identifier (read-only). |

## Layout Editor Contexts

The Layout Editor provides 7 tabs, one for each view context:

| Context | Prefix | Description |
|---------|--------|-------------|
| **Messages List** | (none) | How messages appear in list views. 20+ available elements. |
| **Message Details** | d | How a single message displays on its detail page. |
| **Teachers List** | ts | How teachers appear in list views. |
| **Teacher Details** | td | How a single teacher displays on their detail page. |
| **Series List** | s | How series appear in list views. |
| **Series Details** | sd | How a single series displays on its detail page. |
| **Landing Page** | (none) | Section ordering for the Proclaim landing page. |

### Element Configuration

Each context contains a list of display elements that can be:
- **Reordered** by dragging up/down
- **Enabled/disabled** via toggle
- **Configured** with properties:

| Property | Description |
|----------|-------------|
| **Element** | What to display (Title, Scripture, Teacher, Date, Image, Media, etc.) |
| **Link Option** | How the element links: No Link, Sermon Link, Popup, Teacher Link, Series Link, Direct Download, etc. |
| **Display Settings** | Show/hide toggles, text formatting, color (via ColorPicker) |

### View Settings

Each context has a gear icon for additional view-level settings including filter display, pagination, and verse rendering options.

## Additional Tabs

### Terms & Conditions
Toggle and editor for displaying terms on the frontend.

### Template Code Overrides
Advanced users can link custom PHP template code files for each view type, overriding the Layout Editor output.

### Media Settings
Configure media button appearance (style, icon type, size, color) for this template.

### Filter Settings
Configure which search and filter tools appear on frontend list views.

## Tips

- **Template ID 1** is the default and cannot be unpublished. It serves as the fallback template.
- Drag elements to reorder them -- the editor order matches the render order on the frontend.
- Use the **Landing Page** context to control which sections (Teachers, Series, Topics, Locations) appear and in what order.
- For pixel-perfect control, use custom Template Codes (see [[Help-templatecode]]).
- In multi-campus deployments, create separate templates per campus and assign via menu items.

## Related

- [[Help-templates]] -- Templates list view
- [[Help-templatecode]] -- Template code editing
- [[Help-templatecodes]] -- Template codes list
