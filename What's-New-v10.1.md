Proclaim 10.1 is the biggest release in the project's history — a ground-up modernization for Joomla 5/6 and PHP 8.3 with dozens of new features for churches of every size. This page covers the highlights and links to PRs for full details. Developer and code-level changes are in the [Developer Changelog](What's-New-v10.1-Developer-Changelog).

---

## Highlights

### Visual Layout Editor
A new drag-and-drop editor for templates lets you visually arrange display elements across 6 rows without touching code. Separate layout tabs for Messages, Details, Teachers, and Series views. The editor loads asynchronously, syncs with the classic dropdown config, and works inside the `mod_proclaim` module too. ([#1046](https://github.com/Joomla-Bible-Study/Proclaim/pull/1046))

### Scripture Entry Redesign
The legacy 10-field scripture input is replaced by a natural-text autocomplete interface. Type references like "Luke 7:36-38" with book name suggestions, add unlimited references per message via a new junction table, assign per-reference Bible versions, and drag to reorder. Backward compatible — the first two references sync to the legacy columns. ([#1055](https://github.com/Joomla-Bible-Study/Proclaim/pull/1055))

### Multi-Campus Location System
A single Proclaim installation can now serve multiple campuses with full content isolation. Location records map to Joomla user groups, all 11 admin list models filter by location, and non-super-admin users see only their own campus's messages, series, and podcasts. Includes a setup wizard, module integration, and Smart Search taxonomy. See the [Multi-Campus Admin Guide](Multi-Campus-Admin-Guide). ([#1103](https://github.com/Joomla-Bible-Study/Proclaim/pull/1103))

### Analytics Dashboard & Campus Reports
Two-tier GDPR-aware event tracking (page views, plays, downloads) with a full Chart.js dashboard, four-level drill-down (overview, series, message, media file), date presets, campus filtering, CSV export, and a printable pastor-ready report. A scheduled task handles monthly rollup and optional email reports. ([#1105](https://github.com/Joomla-Bible-Study/Proclaim/pull/1105), [#1114](https://github.com/Joomla-Bible-Study/Proclaim/pull/1114))

### CSV Bulk Import
Import messages in bulk from CSV or spreadsheet files. Client-side parsing with auto-detected delimiters, 15-field column mapping, preview table, auto-creation of teachers/series/locations, AJAX batch processing with progress bar, and a detailed import report. ([#1071](https://github.com/Joomla-Bible-Study/Proclaim/pull/1071))

### Bible API Provider Architecture
Three Bible providers — GetBible (free), API.Bible (2,500+ translations), and Local (offline/GDPR-safe) — with a two-level config (admin center + per-message), local translation management with download progress, and an AJAX version switcher on the frontend. ([#1043](https://github.com/Joomla-Bible-Study/Proclaim/pull/1043))

### Image Optimization Pipeline
WebP generation, `<picture>` elements with JPEG fallback, lazy loading, and a suite of admin Image Tools — batch migration, bare-ID recovery, WebP conversion, orphan cleanup, broken-reference relinking, and a one-click "Run Pipeline" button that chains them in sequence. ([#1058](https://github.com/Joomla-Bible-Study/Proclaim/pull/1058), [#1078](https://github.com/Joomla-Bible-Study/Proclaim/pull/1078))

### 9.x → 10.x Migration Wizard
An in-place upgrade wizard for sites migrating from Proclaim 9.x (Joomla 3). Automatic detection of legacy schema, 6-step AJAX wizard with per-step retry, comprehensive data fixes pipeline, verification, and guided next steps pointing to Image Tools. See [Upgrading from 9.x](Upgrading-From-9x). ([#1053](https://github.com/Joomla-Bible-Study/Proclaim/pull/1053))

---

## New Features & Improvements

### Content & Worship

- **Archived Messages Display** — Template settings to show Published Only, Archived Only, or Both, with an optional archive badge.
- **Multiple Teachers per Sermon** — Repeatable subform with junction table, drag-to-reorder, comma-separated list element in Layout Editor, and auto-migration of legacy single-teacher data. ([#1069](https://github.com/Joomla-Bible-Study/Proclaim/pull/1069))
- **Message Body in Layout Editor** — The full sermon body (`studytext`) is available as a draggable element on the detail page.
- **Template Code Snippet Panel** — Sidebar panel with type-filtered snippet buttons and cursor-position insertion in the CodeMirror editor.
- **Link to Series from Detail Page** — New link type lets series elements on the sermon detail view link back to the series listing.
- **Consistent "Message" Terminology** — All user-facing text now uses "Message/Messages" instead of "Study/Studies" across 8 language files.
- **Scripture Verse Tooltips** — Hover over scripture references to see verse text in a Bootstrap popover, with session caching and keyboard accessibility.
- **Per-Element Scripture Settings** — Show Bible version, verse tooltip, and scripture separator are now per-element in the Layout Editor.

### Media & Players

- **Video Platform Support** — New Vimeo, Wistia, and Resi.io addons with oEmbed metadata, inline players, and Fancybox lightbox support. ([#1119](https://github.com/Joomla-Bible-Study/Proclaim/pull/1119))
- **Facebook Video Embeds** — New addon for page videos, watch URLs, fb.watch, reels, and events. ([#1120](https://github.com/Joomla-Bible-Study/Proclaim/pull/1120))
- **Fancybox Media Player Fix** — Updated to Fancybox v6 with custom audio overlay, WAM dependency chain, and error handling.
- **Play Count Tracking** — AJAX tracking across all player types (lightbox, inline, popup, iframe) with per-page-load deduplication.
- **Media File UX** — AJAX server switching, card-based server picker modal, local file browser with folder navigation, and server type badges. ([#1060](https://github.com/Joomla-Bible-Study/Proclaim/pull/1060))

### Frontend Experience

- **AJAX Sermon Filtering** — Filter changes, search, sort, and pagination update via AJAX with URL state management and abort controller. Falls back to standard POST when JS is disabled.
- **Infinite Scroll / Load More** — Three pagination styles (standard, load more button, infinite scroll) with configurable auto-load threshold and IntersectionObserver. ([#1059](https://github.com/Joomla-Bible-Study/Proclaim/pull/1059))
- **Enhanced Related Studies** — Weighted multi-dimension scoring (series, teacher, topics, scripture, keywords) displayed as responsive Bootstrap cards. ([#1061](https://github.com/Joomla-Bible-Study/Proclaim/pull/1061))
- **Dual-Mode Social Sharing** — Three modes: Hide, AddToAny (full-featured), or Local/Privacy (no external scripts). GDPR mode auto-overrides to Local.
- **Schema.org Structured Data** — JSON-LD on sermon, teacher, series, and list pages for search engine rich results. Always enabled, GDPR-safe.
- **Print-Friendly Sermon View** — Clean paper-optimized output with smart hiding of media players and navigation. See [Print-Friendly View](Print-Friendly-View).
- **Div Grid Listing** — Sermon listings modernized from `<table>` to semantic div-based CSS Grid. ([#1079](https://github.com/Joomla-Bible-Study/Proclaim/pull/1079))
- **Scripture Popup Fix** — Rewritten for cross-browser compatibility (Chrome, Safari, Firefox) with print button and RTL support. ([#1070](https://github.com/Joomla-Bible-Study/Proclaim/pull/1070))
- **Scripture Version Switcher** — Deferred UI commits, automatic rollback on failure, client-side cache, and non-destructive error banners. ([#1079](https://github.com/Joomla-Bible-Study/Proclaim/pull/1079))
- **Frontend HTML Fixes** — 11 markup issues fixed: malformed table rows, missing `<tbody>`, invalid scope attributes, duplicate teacher titles, empty links, smart block-level element detection.
- **Teacher Detail Display Modes** — Three display modes for a teacher's messages: Card Grid, Simple List, or full configurable Grid. ([#1113](https://github.com/Joomla-Bible-Study/Proclaim/pull/1113))

### Administration

- **Improved Control Panel** — Dark mode support, podcast task warning, organized settings panels, and fixed text filter dropdowns.
- **Color Picker** — Tabbed interface with 140+ named CSS colors and a custom color picker, replacing the old hex input. Automatic `0x` → `#` migration.
- **Simple Mode** — Streamlined admin interface for users who don't need advanced options. Enabled by default on fresh installs.
- **Check-In/Checkout** — Record locking across all 12 entity types with lock indicators, toolbar check-in, and global check-in integration.
- **Auto-Archive Task** — Joomla scheduled task to automatically archive messages past a configurable age threshold.
- **Batch Processing** — Batch operations for servers, podcasts, templates, and location assignment across all entity types. Fixed 4 broken batch footers. ([#1117](https://github.com/Joomla-Bible-Study/Proclaim/pull/1117))
- **Modal Series Field** — The series picker on the message form now uses Joomla's modern ModalSelectField with **Select** (browse list), **New** (create inline), **Edit** (modify selected), and **Clear** buttons. No more leaving the message form to manage series.
- **Reset Hits Confirmation** — The Reset Hits button now shows a confirmation dialog before clearing the counter, preventing accidental resets.
- **URL Normalization on Save** — Media file URLs (YouTube, Vimeo, Facebook, etc.) are automatically converted to their canonical embed format when saved, ensuring consistent playback regardless of what URL format the user pastes.
- **Default Teacher Auto-Fill** — When creating a new message, the teacher subform automatically populates with the default teacher configured in Component Options.
- **Modernized Teacher Form** — International phone input with country picker (intl-tel-input v26.4.1), unlimited social links subform with 42 platform types, and legacy field accordion. ([#1081](https://github.com/Joomla-Bible-Study/Proclaim/pull/1081))
- **Statistics Access Rights** — All 7 dashboard statistics methods now respect multi-campus view-level filtering with user-aware cache keys. ([#1082](https://github.com/Joomla-Bible-Study/Proclaim/pull/1082))
- **Printable Analytics Report** — "Print Report" button generates a clean, pastor-ready report for all drill-down levels with landscape layout. ([#1114](https://github.com/Joomla-Bible-Study/Proclaim/pull/1114))
- **Analytics Archived Indicators** — Visual badges and status filter (All/Published/Archived) on the analytics dashboard. ([#1131](https://github.com/Joomla-Bible-Study/Proclaim/pull/1131))
- **Wiki-Based Help** — Migrated 28 help screens from local HTML to the [GitHub wiki](https://github.com/Joomla-Bible-Study/Proclaim/wiki) via a configurable `helpURL` parameter. ([#1134](https://github.com/Joomla-Bible-Study/Proclaim/pull/1134))
- **Persistent Caching** — Dashboard stats cached 15 minutes, filter dropdowns cached 1 hour, with multi-campus-safe user-aware keys. ([#1099](https://github.com/Joomla-Bible-Study/Proclaim/pull/1099))
- **Accessibility** — Improved screen reader support, keyboard navigation, focus management, and ARIA attributes (WCAG 2.1 Level A).

### Platform & Compatibility

- **System Plugin** — PHP version check, graceful degradation on PHP < 8.3, and smart rate limiting for AJAX batch endpoints.
- **Integration Toggle** — Auto-detection fields for VirtueMart and DOCman integrations.
- **Migration Bridge** — Lightweight installer package for safely migrating from Joomla 3 by disabling all legacy 9.x extensions before the platform upgrade.
- **Migration & Restore Resilience** — Bible verse preservation, template param defaults, post-restore data fixes, and v9.x backup restore handling. ([#1070](https://github.com/Joomla-Bible-Study/Proclaim/pull/1070))
- **Guided Tour** — Discover new features via Joomla's Guided Tours system after installation.
- **Post-Install Messages** — Read/hidden state preserved across reinstalls; legacy messages cleaned up automatically.
- **Dynamic Install Labels** — Progress screen shows "Installation", "Migration", or "Upgrade" based on detected install type.

---

## Upgrade Notes

- **Minimum PHP version: 8.3.0** — Sites running PHP 8.2 or lower will see a warning; the frontend will gracefully skip Proclaim output
- **Minimum Joomla version: 5.1.0** — Joomla 4.x is no longer supported
- Color fields are automatically migrated from legacy `0x` hex to CSS named colors
- A new system plugin is installed automatically — do not disable it while Proclaim is installed
- BibleGateway provider has been removed — reconfigure to GetBible, API.Bible, or Local
- jQuery has been completely removed — custom JS using jQuery must be updated
- Recommended: Clear cache after updating
- See [Backward Compatibility Breaks](Backward-Compatibility-Breaks-10.1) for full details on schema changes, removed classes, and renamed parameters

---

## For Developers

Proclaim 10.1 includes extensive code-level modernization: full PSR-12 compliance, PHP 8.3 typed properties/constants/`#[\Override]`, jQuery removal with WAM migration, Joomla 5/6 forward-compatible APIs, Playwright E2E tests, ESLint 10, and a consolidated build pipeline.

See the **[Developer Changelog](What's-New-v10.1-Developer-Changelog)** for the complete technical change list with PR links.
