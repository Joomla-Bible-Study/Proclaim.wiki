# What's New in Proclaim 10.2

This page tracks features and improvements for Proclaim 10.2.x, currently in development.

For the previous release, see [What's New v10.1](What's-New-v10.1).

---

## New Features

### Google Drive Server Addon

A new server addon for Google Drive enables embedding documents, spreadsheets, and presentations directly in sermon/message pages. This replaces the previous behavior where Google Drive URLs were caught by the generic Direct Link addon.

**Supported URL formats:**
- `drive.google.com/file/d/{ID}/view` — Generic Drive files
- `drive.google.com/open?id={ID}` — Legacy sharing links
- `docs.google.com/document/d/{ID}/edit` — Google Docs
- `docs.google.com/spreadsheets/d/{ID}/edit` — Google Sheets
- `docs.google.com/presentation/d/{ID}/edit` — Google Slides

**Key features:**
- Automatic URL normalization to embed/preview format on save
- Document type detection (Docs, Sheets, Slides, generic Drive files)
- Responsive iframe embedding with type-appropriate aspect ratios (16:9 for presentations, 4:3 for documents)
- MIME type auto-detection per document type
- No API key required — works with publicly shared files
- Button/icon customization with Google blue (#4285f4) default
- Full migration support for existing media files using Drive URLs

**Setup:** Create a new Server, choose "Google Drive" as the type. No configuration needed — just start creating media files with Google Drive URLs.

### Admin Performance Optimization *(PR #1138)*

Removed redundant database schema queries and file I/O from admin list models, improving page load times for the admin interface:

- Eliminated `getTableColumns()` calls from 7 list models (no longer needed post-10.1.0 migration)
- Added static config cache to `CwmserverModel::getConfig()` to prevent repeated XML parsing
- Replaced `GROUP BY` aggregation with scalar subqueries in the messages list query

---

## Improvements

### URL Normalization on Save

Media file URLs are now normalized to their canonical embed format when saved. Each platform addon implements `normalizeFilename()` to ensure consistent URLs in the database regardless of what URL variant the user pastes (e.g., YouTube watch URLs, Vimeo links, Drive sharing URLs).

### Reset Hits Confirmation Dialog

The "Reset Hits" toolbar button on the message edit form now shows a confirmation dialog before resetting the hit counter, preventing accidental resets.

### Default Teacher Auto-Fill

New messages now automatically seed the teachers subform from the admin default teacher setting, saving a step when creating messages.

### Modal Series Field

The series field on the message edit form has been modernized from a simple dropdown to a full modal field with Select, New, Edit, and Clear buttons, matching Joomla's native article category field pattern.

---

## Developer Changes

See the [Developer Changelog](What's-New-v10.2-Developer-Changelog) for technical details.
