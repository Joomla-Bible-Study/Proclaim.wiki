# Help Screenshots Plan

Screenshots to capture for wiki help pages once the dev site is sanitized.

## Prerequisites

1. Running Joomla dev site with Proclaim installed
2. Sample data: a few messages, teachers, series, media files, servers, topics, locations
3. Sanitized content (no personal data, real emails, or API keys visible)
4. Browser automation (`claude-in-chrome`) or manual capture

## Priority 1 — Complex Screens (High Value)

These screens benefit most from screenshots because they have non-obvious UI elements:

| Help Page | Screenshot(s) Needed |
|-----------|----------------------|
| Help-template | Layout Editor with drag-drop elements, context tabs, element properties panel |
| Help-admin | Admin Center showing all tabs (Database, Backup, Archive, Assets, Analytics, CSV Import, YouTube Status) |
| Help-message | Message edit form showing: teachers subform, scripture subform, AI Assist button |
| Help-mediafile | Server picker modal + dynamic form after selecting YouTube vs Local |
| Help-server | Server type modal picker showing available addon types |
| Help-templatecode | CodeMirror editor with snippet panel sidebar |

## Priority 2 — List Views (Medium Value)

One representative list screenshot showing toolbar, columns, filters, and batch modal:

| Help Page | Screenshot(s) Needed |
|-----------|----------------------|
| Help-messages | Full list view with filters expanded + batch modal open |
| Help-mediafiles | List view showing Stats column and server type indicators |

## Priority 3 — Entity Forms (Lower Value)

These forms are fairly standard Joomla — screenshots are helpful but not critical:

| Help Page | Screenshot(s) Needed |
|-----------|----------------------|
| Help-teacher | Social links subform with 42+ platform options |
| Help-podcast | iTunes settings section + image requirements callout |
| Help-location | Form with access level field highlighted (multi-campus context) |
| Help-cwmbackup | Export/import interface |
| Help-cwmarchive | Three-step archive interface |

## Image Guidelines

- **Format**: PNG, 1200px wide max (GitHub wiki renders well at this size)
- **Naming**: `help-{keyref}-{description}.png` (e.g., `help-template-layout-editor.png`)
- **Storage**: Upload to wiki `images/` folder or drag-drop in GitHub wiki editor
- **Markdown**: `![Layout Editor showing message list context](images/help-template-layout-editor.png)`
- **Annotations**: Use browser dev tools or a screenshot tool to add red arrows/boxes for callouts if needed
- **No personal data**: Ensure sample content uses generic names, no real emails/phones/API keys

## Capture Process

When ready:
1. Navigate to the admin screen
2. Expand relevant sections (filters, batch modals, subforms)
3. Capture at 1200px width
4. Crop to remove browser chrome (URL bar, bookmarks)
5. Add to wiki repo and update the corresponding Help-*.md page
