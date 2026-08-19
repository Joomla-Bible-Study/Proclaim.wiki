# Template (Edit)

## Description

The Template edit screen uses a visual Layout Editor to configure how Proclaim content displays on the frontend. Each template manages 7 view contexts, allowing you to arrange elements, set link behaviors, and control display options through drag-and-drop.

## How to Access

**Components → Proclaim → Templates**, then click **New** or click an existing template title.

## Screenshot

![The template screen](images/help-template.png)

## What You Can Do Here

| I want to… | Go to |
|---|---|
| Arrange what appears on the page | [Use the Layout Editor](#use-the-layout-editor) |
| Restyle it with my own CSS | [Add custom CSS](#add-custom-css) |
| Show only some messages | [Filter what this template shows](#filter-what-this-template-shows) |
| Look up one field | [Screen Reference](#screen-reference) |

## Use the Layout Editor

1. Open the **Layout Editor** tab.
2. Pick the context you want — message list, message details, teacher pages,
   series pages, or the landing page.
3. Drag elements into rows and columns.
4. Use the gear on an element for its own settings — heading level, CSS class,
   whether it links.
5. **Save & Close**.

## Add custom CSS

The **Custom CSS** field under Template Overrides styles only the pages using
this template. It is stored with the template, so an update leaves it alone.

For styling every Proclaim page, use **Administration → Custom CSS** instead.

Full detail: [[Guide-Control-How-Proclaim-Looks]]

## Filter what this template shows

The **Filters** section limits which messages appear — by teacher, series, book,
topic, message type, location or year.

> [!WARNING]
> Filters are the usual reason a page shows nothing. If a template renders an
> empty list, check here first.

## Screen Reference

<details>
<summary><b>Toolbar</b></summary>

| Button | Action |
|--------|--------|
| **Save** | Saves and stays on the edit screen |
| **Save & Close** | Saves and returns to the templates list |
| **Save & New** | Saves and opens a blank form |
| **Cancel** | Discards changes and returns to the list |
| **Help** | Opens this help page |

</details>

<details>
<summary><b>General Items tab</b></summary>

![The General Items tab](images/help-template-general-items.png)

The General tab contains the template settings, terms & conditions, and filter configuration all in one view.

#### Template Settings

| Field | Description |
|-------|-------------|
| **Template Title** | Required. Descriptive name for this template. |
| **Text** | Optional descriptive text for the template. |
| **Status** | Published, Unpublished, or Trashed. |
| **ID** | Auto-generated identifier (read-only). |

#### Content Scope

Settings that control which content is included in this template's output.

#### Terms & Conditions

A section within the General tab for configuring terms displayed on the frontend:

| Field | Description |
|-------|-------------|
| **Use Terms** | Toggle to enable/disable terms display. |
| **Terms** | Rich text editor for the terms content. |

#### Filter Settings

Configure which search and filter tools appear on frontend list views. Located at the bottom of the General tab.

</details>

<details>
<summary><b>Layout Editor tab</b></summary>

![The Layout Editor tab](images/help-template-layout-editor.png)

The Layout Editor provides 7 context tabs, one for each view type:

| Context | Prefix | Description |
|---------|--------|-------------|
| **Messages List** | (none) | How messages appear in list views. 20+ available elements. |
| **Message Details** | d | How a single message displays on its detail page. |
| **Teachers List** | ts | How teachers appear in list views. |
| **Teacher Details** | td | How a single teacher displays on their detail page. |
| **Series List** | s | How series appear in list views. |
| **Series Details** | sd | How a single series displays on its detail page. |
| **Landing Page** | (none) | Section ordering for the Proclaim landing page. |

The Layout Editor loads via AJAX when you switch to this tab for faster initial page load.

#### Element Configuration

Each context contains a list of display elements that can be:
- **Reordered** by dragging up/down
- **Enabled/disabled** via toggle
- **Configured** with properties:

| Property | Description |
|----------|-------------|
| **Element** | What to display (Title, Scripture, Teacher, Date, Image, Media, etc.) |
| **Link Option** | How the element links: No Link, Sermon Link, Popup, Teacher Link, Series Link, Direct Download, etc. |
| **Display Settings** | Show/hide toggles, text formatting, color (via ColorPicker) |
| **Scripture Settings** | Per-element settings for scripture display: show Bible version, verse tooltip on hover, and scripture separator character. These are configured individually for each element that displays scripture. |

#### View Settings

Each context has a gear icon for additional view-level settings including filter display, pagination, and verse rendering options.

</details>

<details>
<summary><b>Media tab</b></summary>

![The Media tab](images/help-template-media.png)

Configure media button appearance for this template:

| Setting | Description |
|---------|-------------|
| **Button Style** | Bootstrap button type (Primary, Success, Info, etc.) |
| **Button Color** | Custom color via ColorPicker |
| **Icon Type** | Icon displayed on media buttons |
| **Button Size** | Button dimensions |
| **Player Settings** | Default player width, height, popup behavior |

</details>

<details>
<summary><b>Display Defaults tab</b></summary>

![The Display Defaults tab](images/help-template-display-defaults.png)

Configure default verse and scripture display settings for this template.

</details>

<details>
<summary><b>Access Control tab</b></summary>

![The Access Control tab](images/help-template-access-control.png)

Per-item access control for Delete, Edit, and Edit State. Only visible to users with `core.admin` permission.

</details>

## Quick Tips

- **Template ID 1** is the default and cannot be unpublished. It serves as the fallback template.
- Drag elements to reorder them — the editor order matches the render order on the frontend.
- Use the **Landing Page** context to control which sections (Teachers, Series, Topics, Locations) appear and in what order.
- For pixel-perfect control, use custom Template Codes (see [[Help-templatecode]]).
- In multi-campus deployments, create separate templates per campus and assign via menu items.
- The Layout Editor loads on demand — switch to the tab and wait briefly for it to initialize.

## Related Information

- [[Help-templates]] — Templates list view
- [[Help-templatecode]] — Template code editing
- [[Help-templatecodes]] — Template codes list
