# Admin Center

## Description

The Admin Center is the central administration hub for Proclaim. It provides tools for database maintenance, backup and restore, content archiving, asset verification, analytics, CSV import, and YouTube API health monitoring.

## How to Access

**Components → Proclaim → Administration**

## Screenshot

![The admin screen](images/help-admin.png)

## Screen Reference

<details>
<summary><b>Toolbar</b></summary>

| Button | Action |
|--------|--------|
| **Options** | Opens Component Options for configuring global settings |
| **Help** | Opens this help page |

</details>

<details>
<summary><b>Database tab</b></summary>

Check and repair Proclaim database tables. Use this after upgrades or if you encounter data inconsistencies.

- **Check Tables** — Verifies all Proclaim database tables have the correct structure
- **Fix Tables** — Repairs any structural issues found during the check
- **Reset Hits** — Resets the hit counter for all messages to zero. Displays a confirmation dialog before proceeding since this action cannot be undone.

</details>

<details>
<summary><b>Backup tab</b></summary>

Export and import Proclaim data. See [[Help-cwmbackup]] for full details.

- **Download Backup** — Generates an SQL file and downloads it
- **Save to Server** — Saves the backup to `/media/com_proclaim/backup/`
- **Import** — Restore from uploaded file, server backup, or tmp folder

</details>

<details>
<summary><b>Archive tab</b></summary>

Bulk-archive older messages by timeframe. See [[Help-cwmarchive]] for full details.

</details>

<details>
<summary><b>Assets tab</b></summary>

Verify and fix Joomla asset permissions for all Proclaim items. Use this if you encounter permission errors on specific records.

</details>

<details>
<summary><b>Analytics tab</b></summary>

![The Analytics tab](images/help-admin-analytics.png)

Dashboard showing message views, media plays, downloads, and engagement trends. Features include:
- Chart.js visualizations with date range selection
- Five drill-down levels (overview, category, item, detail, event)
- Printable report (Print Report button opens clean HTML)
- GDPR opt-out support
- Archived item indicators with status filter

</details>

<details>
<summary><b>CSV Import tab</b></summary>

![The CSV Import tab](images/help-admin-csv-import.png)

Bulk import messages from CSV files. Supports 15 fields including title, date, teacher, series, topics, scripture, and more. Processes in batches of 25 records with automatic entity creation for teachers, series, and topics that don't already exist.

</details>

<details>
<summary><b>YouTube Status tab</b></summary>

![The YouTube Status tab](images/help-admin-youtube-status.png)

YouTube API health card showing:
- Current quota usage and remaining quota
- API key status and connectivity
- Self-correcting quota detection
- Usage-based quota display
- API call log viewer

</details>

The Options button opens the component configuration with these sections:

<details>
<summary><b>General Settings</b></summary>

Upload settings (allowed extensions, MIME types, size limits), Help URL template, media defaults, thumbnail sizes, scripture providers, AI assistant configuration (provider, API key, model).

</details>

<details>
<summary><b>Location Management</b></summary>

Enable location-based content filtering, location-to-access-level group mapping.

</details>

<details>
<summary><b>Integrations</b></summary>

Toggle VirtueMart and DOCman integration.

</details>

<details>
<summary><b>Access Control</b></summary>

Standard Joomla ACL configuration for the component.

</details>

<details>
<summary><b>Text Filters</b></summary>

HTML filtering settings for editor content.

</details>

## Related Information

- [[Help-cwmbackup]] — Backup & Restore details
- [[Help-cwmarchive]] — Archive utility details
- [[Help-proclaim]] — Component overview
