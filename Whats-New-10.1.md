# What's New in Proclaim 10.1

This document summarizes the new features and improvements in Proclaim version 10.1.

## New Features

### Archived Messages Display
Proclaim now supports displaying archived messages on the frontend. This allows you to archive older messages while still making them available to visitors.

- **Template Settings**: Each template has new settings to control archived message display
- **Display Options**: Choose to show Published Only, Archived Only, or Both
- **Archive Badge**: Optional badge indicator for archived messages

### Visual Layout Editor
A new drag-and-drop Layout Editor for templates makes it easy to arrange display elements:

- **Drag-and-Drop Interface**: Visually arrange elements across 6 rows
- **Element Settings**: Click the gear icon to configure element type, link type, and custom CSS
- **Per-Element Options**: Configure show_verses and date_format per element
- **Context Tabs**: Separate layouts for Messages, Details, Teachers, and Series views
- **AJAX Loading**: Layout Editor loads asynchronously for faster page rendering
- **Module Support**: The Layout Editor now works inside the Proclaim module (`mod_proclaim`) configuration via a reusable `LayoutEditorField` form field
- **Classic Compatibility**: Changes sync with the traditional dropdown configuration

### Improved Control Panel
The administrative Control Panel has been redesigned with improved interactions:

- **Hover Effects**: Visual feedback when hovering over CPanel buttons
- **Dark Mode Support**: Full compatibility with Joomla's dark mode theme
- **Improved Layout**: Better organization of navigation elements
- **Podcast Task Warning**: Dashboard shows a warning alert when the Podcast scheduled task is not enabled (only when published podcasts exist), with a direct link to the Scheduler
- **Organized Settings Panels**: Administrative Parameters, System Defaults, Image Tools, and Scripture tabs now use consistent card-style panels with clear section headings and spacing
- **Text Filters Tab**: Fixed truncated Filter Type dropdowns and replaced internal jargon description with user-friendly wording

### Batch Processing
New batch processing capabilities for bulk operations:

- Servers batch processing
- Podcasts batch processing
- Templates batch processing

### Color Picker Field
A new color picker replaces the old hex input for all color settings:

- **Named Colors Tab**: Choose from 140+ CSS named colors with search filter
- **Custom Color Tab**: Native browser color picker for any custom color
- **Automatic Migration**: Legacy `0x` hex values are automatically converted to modern CSS format on upgrade

### Simple Mode
A new Simple Mode streamlines the admin interface for users who don't need advanced options:

- **Enabled by default** on fresh installs
- **Post-install message** guides users on how it works and how to disable it
- **Preserved on upgrade** - respects existing settings

### Integration Toggle
Auto-detection fields for third-party integrations:

- **VirtueMart Integration**: Automatically detects if VirtueMart is installed
- **DOCman Integration**: Automatically detects if DOCman is installed

### System Plugin
A new system plugin (`plg_system_proclaim`) provides global admin functionality:

- **PHP Version Check**: Displays a warning on all admin pages when PHP < 8.3 is detected
- **Graceful Degradation**: On PHP < 8.3, the component returns a safe stub instead of crashing with parse errors
- **Smart Rate Limiting**: AJAX batch endpoints (Image Tools XHR tasks) are automatically exempt from rate limiting to prevent false positives during batch operations
- **Extensible**: Framework for future automation features

### Wiki-Based Help System
Migrated help from 28 local HTML files to the [GitHub wiki](https://github.com/Joomla-Bible-Study/Proclaim/wiki). Help buttons now open wiki pages via a configurable `helpURL` component parameter with `{keyref}` substitution. Admins can customize the URL in Component Options or clear it to disable remote help. (PR #1134)

### Template Code Snippet Panel
The Template Code editor now includes a smart snippet insertion panel:

- **Sidebar Panel**: Scrollable panel with organized PHP code snippet buttons
- **Type Filtering**: Automatically shows only relevant snippets for the selected template type (7 types supported)
- **Cursor Insertion**: Click any snippet to insert code at the current cursor position in the CodeMirror editor
- **Visual Feedback**: Clicked buttons briefly flash green to confirm insertion

### Link to Series from Detail Page
A new "Link to Series" option (link type 10) enables series elements on the sermon detail page to link back to the series listing:

- **New Link Type**: Select "Link to Series" from any element's link type dropdown in the Layout Editor
- **Works on Detail Page**: Links are now functional on the sermon detail view (previously only worked on the list view)
- **Series Navigation**: Visitors can easily navigate from a sermon back to its parent series

### Media File Server Selection
The media file edit view now uses a streamlined dropdown for server selection instead of the previous modal picker:

- **Dropdown Selector**: Standard `<select>` dropdown replaces the modal popup for faster server switching
- **Type-Change Warning**: A confirmation dialog appears when switching between different server types (e.g., Local → YouTube), since addon-specific settings are reset on save
- **Same-Type Silent Switch**: Switching between servers of the same type (e.g., Local A → Local B) proceeds without a warning
- **Server Type Badges**: Media file listings now show the server type alongside the server name

### Check-In/Checkout Record Locking
Joomla's native record locking is now enabled across all 12 admin entity types, preventing concurrent editing conflicts:

- **Lock Indicators**: A padlock icon appears next to records being edited by another user
- **Toolbar Check-In**: Each list view has a "Check In" button to release locked records
- **Global Check-In**: Locked Proclaim records now appear in Joomla's `com_checkin` global check-in
- **All Entities Covered**: Messages, teachers, series, topics, locations, media files, message types, servers, podcasts, templates, template codes, and comments
- **Database Migration**: Adds `checked_out` and `checked_out_time` columns to 9 tables that were missing them

### Fancybox Media Player Fix
The Fancybox video/audio player has been fixed and updated for Fancybox v6:

- **Video Player**: YouTube and local video embeds open correctly in a lightbox overlay
- **Audio Player**: Custom audio overlay with playback controls (Fancybox v6 has no native audio support)
- **WAM Dependency Chain**: Vendor UMD bundle and custom handler loaded via declarative dependency chain in `joomla.asset.json` with correct path resolution
- **Error Handling**: Graceful error messages when media files cannot be loaded

### Play Count Tracking Fix
Play counts are now tracked across all player types, not just direct link redirects:

- **AJAX Tracking**: New `playHitAjax()` endpoint records plays without page redirects
- **All Player Types**: Fancybox lightbox, inline HTML5 audio/video, popup windows, and embedded iframes all track plays
- **Deduplication**: Per-page-load deduplication prevents the same media from being counted twice on a single visit
- **Event-Based**: Inline audio/video tracks on the `play` event (not click), so browsing past a player doesn't count as a play

### Print-Friendly Sermon View
A new print feature for the sermon detail page creates clean, paper-optimized output:

- **Print Button**: Appears in the top-right of the sermon detail view
- **Smart Hiding**: Automatically hides media players, social sharing, comments, podcast subscribe, and navigation in print
- **Paper-Optimized**: 12pt typography, proper page breaks, black-on-white output
- **Link URLs**: External links show their full URL in parentheses for paper reference
- **Custom Templates**: Add `proclaim-no-print` CSS class to any element to hide it in print
- See [Print-Friendly View](Print-Friendly-View) for full documentation

### Bible API Provider Architecture
A new multi-provider Bible scripture system with GDPR-compliant translation management:

- **Three Providers**: GetBible (free, no key required), API.Bible (2500+ translations, free API key), and Local (offline, always available)
- **Two-Level Config**: Provider settings in admin center, per-message bible_version selection
- **Local Translation Management**: Download, cache, and manage Bible translations locally with estimated size display before download
- **Frontend Version Switcher**: AJAX-powered scripture version switching on the sermon detail page
- **BibleImporter**: GetBible v2 API book-by-book download with progress tracking
- **GDPR Annotations**: All external API fields document privacy implications; Local provider always available as offline default
- **Layout Editor Integration**: Centralized script options into reusable layout, dynamic dropdown extraction from form fields
- **Smooth Refresh**: Local Translations list maintains page position during refresh (no layout bounce)

### Scripture Entry Redesign
A completely redesigned scripture entry system replacing the legacy 10-field input with a modern autocomplete interface:

- **Natural Text Entry**: Type references like "Luke 7:36-38" with autocomplete book name suggestions and progressive hints
- **Unlimited References**: New `#__bsms_study_scriptures` junction table supports any number of scripture references per message (replaces the old 2-slot limit)
- **Per-Reference Bible Version**: Each scripture reference can specify its own Bible version via a searchable dropdown
- **Drag-to-Reorder**: Rearrange scripture references with drag handles
- **Dark Theme Support**: Full compatibility with Joomla's dark mode
- **Layout Editor Integration**: New "All Scriptures" rendering replaces deprecated scripture1/scripture2 elements
- **Configurable Display**: Scripture separator (default " | "), optional passage headings, and Display Defaults tab on template editor
- **Backward Compatible**: First 2 junction refs sync back to legacy columns; existing messages render unchanged
- **Smart Search**: Finder plugin indexes all junction table scriptures
- **Module Support**: mod_proclaim batch-loads junction table scriptures for identical rendering

### Multiple Teachers per Sermon
Messages can now have multiple teachers assigned, replacing the single-teacher limitation:

- **Repeatable Subform**: The admin message edit form uses a Joomla subform to add, remove, and reorder teachers
- **Junction Table**: New `#__bsms_study_teachers` table links messages to teachers with an `ordering` column
- **All Queries Updated**: 20+ query files (models, helpers, plugins) JOIN through the junction table with COALESCE fallback to the legacy `teacher_id` column
- **Teacher Filter**: Uses EXISTS subquery to match any teacher on a message, not just the primary
- **Layout Editor**: New `teachers-list` element displays all teachers as a comma-separated list
- **Batch Loading**: `CwmstudyteacherHelper` with static cache follows the same pattern as `CwmscriptureHelper`
- **Backward Compatible**: Legacy `teacher_id` column is kept and synced from the primary teacher (ordering=0)
- **Auto-Migration**: Existing `teacher_id` data is automatically populated into the junction table during migration and DB restore
- **Duplicate Teacher Cleanup**: Migration merges duplicate teachers (same name), deduplicates aliases, and adds a UNIQUE KEY on the alias column

### Message Body in Layout Editor
The full sermon body (`studytext`) is now available as a Layout Editor element on the sermon detail page:

- **Details Context Element**: New `dstudytext` element appears in the Layout Editor for the details context
- **Drag-and-Drop Placement**: Position the message body anywhere in your detail page layout
- **Consistent with Other Elements**: Same element settings UI (element type, link type, custom CSS) as other Layout Editor elements
- **Module Query Support**: `mod_proclaim` now loads `studytext` in its query when the module's Layout Editor includes the element

### Module Query Consolidation
The `mod_proclaim` module now shares a single query code path with the component:

- **Shared Model**: Module delegates to `CwmsermonsModel` via `setModuleState()` instead of duplicating ~150 lines of query logic
- **Scripture Cache**: Static cache in `CwmscriptureHelper` prevents duplicate DB queries when both the component view and a module render on the same page
- **Consistent Results**: Module and component always produce identical query results, eliminating divergence bugs

### Image Optimization
Comprehensive image handling overhaul with WebP generation, modern `<picture>` elements, and admin migration tools:

- **WebP Thumbnails**: New images automatically generate both JPEG and WebP variants; existing images can be batch-converted via the Image Tools tab
- **`<picture>` Elements**: Frontend images use `<picture>` with `<source type="image/webp">` and JPEG `<img>` fallback for ~30% smaller images on modern browsers
- **Lazy Loading**: All frontend images use `loading="lazy"` with explicit `width`/`height` attributes to prevent layout shift
- **Image Migration Tool**: Admin Image Tools tab with batch migration from old folder structure (ID-only) to new alias-ID format, progress bar, error categorization (missing files vs processing errors), relocated file detection
- **Recover Orphaned Images**: Detects bare numeric ID folders (e.g., `528/`) left by incomplete migrations, migrates their images to the proper alias-ID format (e.g., `title-528/`), updates DB columns, and cleans up old folders. When the alias-ID folder already has properly migrated images, the bare-ID folder is simply cleaned up without re-migration. WebP-only folders are supported as fallback sources. Only counts folders with valid DB records (orphan folders are handled separately). Error details are now displayed in the UI instead of being silently swallowed.
- **Thumbnail & WebP Regeneration**: Force-regenerate thumbnails at configured sizes and create fresh WebP variants for all studies, teachers, and series images in a single batch operation
- **WebP Batch Conversion**: Converts all existing JPEG/PNG thumbnails to WebP with output verification and timeout protection
- **Clear Unresolvable Images**: Preview and bulk-clear DB references to missing source files, with CSV recovery log download
- **Legacy Files Cleanup**: Scan and selectively delete old image files from pre-migration folder structures with checkbox selection; empty directories and `index.html`-only stubs are automatically removed
- **Orphan Folder Cleanup**: Find and remove image folders not linked to any database record (supports both alias-ID and bare numeric ID folder formats)
- **Image Migration Pipeline**: One-click "Run Pipeline" button at the top of the Image Tools tab chains Migration → Bare-ID Recovery → WebP Generation automatically in sequence; per-step badges (Pending / Running / Done / Skipped / Error), a progress bar, and a Cancel button for graceful mid-pipeline stops; individual tools remain available on-demand below, now organized under "Migration Tools" and "Cleanup & Maintenance" section headings
- **Relink Broken Image References**: Scans image folders for files belonging to records that have empty or broken image paths in the database, then batch-updates the DB references to point to the existing files — no files are moved or renamed. A new "Relink Images" panel in the Migration Tools accordion shows counts of relink candidates per entity type (studies, teachers, series) with a one-click batch relink button
- **Core Image Protection**: Component-shipped images in `media/com_proclaim/images/` are excluded from migration, deletion, and regeneration operations
- **Series Image Column**: Added `image` column to series table for full-size original storage alongside `series_thumbnail`
- **Dead Field Removal**: Removed unused `studyimage` param field, `StudyImageField.php`, rotating images fallback, and empty `stockimages`/`rotating` directories
- **HTML Fix**: Fixed a long-standing malformed closing tag in `Cwmlisting::getFluidData()` that produced `<!--</p-->` comment artifacts in frontend output

### Auto-Archive Scheduled Task
A new Joomla scheduled task for automatically archiving old messages:

- **Configurable Age Threshold**: Set how many days before messages are automatically archived
- **Task Plugin Integration**: Runs via Joomla's built-in Task Scheduler (System > Scheduled Tasks)
- **Safe Operation**: Only archives published messages past the threshold; does not affect already archived or trashed items



### Infinite Scroll / Load More Pagination
Sermon and series listings now support three pagination styles for improved browsing experience:

- **Standard Pagination**: Traditional numbered page links (default)
- **Load More Button**: Click a button to append the next page of results
- **Infinite Scroll**: Automatically load more results as you scroll down
- **Auto-Load Threshold**: Configure how many pages to auto-load (2, 3, 5, 10, or unlimited) before pausing infinite scroll and showing a Load More button
- **Cross-Browser Compatible**: Works seamlessly in Safari, Firefox, and Chrome with proper Content-Type headers and credentials
- **Template Configurable**: Each template can specify its pagination style independently for sermons and series listings
- **Results Counter**: "Showing X of Y" message displays the current visible results count
- **AJAX Integration**: Sermons reuse the existing `filterAjax` endpoint; series have a new `paginateAjax` endpoint
- **IntersectionObserver**: Modern API for efficient scroll detection without polling
- **Initial Count from PHP**: Total result count rendered server-side for immediate display
### Frontend HTML Rendering Fixes
Comprehensive cleanup of the frontend message listing HTML output, fixing 11 issues that produced invalid or broken markup:

- **Malformed Table Rows**: Fixed corrupted separator `<tr>` tags that produced `<tr style="..."</tr>` — replaced with clean `.proclaim-row-separator` CSS class
- **Missing `<tbody>`**: Added proper `<thead>`/`<tbody>` structure to all listing table output
- **Invalid Scope Attributes**: Removed `scope="col"` from `<td>` and `scope="row"` from `<tr>` elements
- **Bootstrap Grid Fix**: Fixed `col1-12` typo to `col-12` in sermons and series templates
- **Teacher Title Deduplication**: Fixed "Dr. Dr. Name" when the teacher name already includes the title prefix
- **Empty Link Tags**: Removed orphaned empty `<a></a>` tags and element wrappers on null data
- **Teacher Name Trimming**: Removed leading/trailing whitespace from teacher names in listing output
- **Media Container Styles**: Replaced inline `style="float:left;position:relative;..."` with CSS class, removed `clear:both` divs
- **CSS Class Typo**: Fixed `bsms_media_contaner` → `bsms_media_container` across all stylesheets
- **Smart Element Wrapper**: Auto-upgrades `<p>` to `<div>` when content contains block-level elements (media buttons, editor HTML), preventing invalid `<p><div>...</div></p>` nesting
- **Layout Editor Block Content**: Media, study intro, study text, and description elements now default to DIV wrapper and exclude Paragraph from the wrapper dropdown (since their content is block-level HTML)
- **YouTobe Typo**: Fixed "YouTobe" → "YouTube" in media file button text across all database records

## Improvements

### Admin Panel Fixes
- **List Page Header Image**: Fixed broken `show_page_image` condition (comparison was inside the param name string), removed dead `openbible.png` fallback, added 80px max-height constraint, `showon` conditional display, and Bootstrap utility classes
- **Default Images Panel**: Reorganized fields — header display toggle and header image grouped together, consistent naming ("List page header display", "List page header image", "Default message thumbnail")
- **Image Resize Fix**: Fixed PHP 8.1+ implicit float-to-int deprecation in `Cwmimagelib::resizeImage()`
- **Legacy Link Types Removed**: Removed obsolete "Link to Details with ToolTip" link types 4 and 5 with DB migration converting existing uses to standard links

### Deprecated API Removal
Complete removal of all deprecated Joomla API patterns:

- Replaced `getError()`/`setError()` with proper exception handling
- Replaced `$this->_db` and `getDbo()` with `getDatabase()`
- Replaced `jimport()`, `getErrorMsg()`, `new Input()`, `getSession()->get('user')` with modern equivalents
- Wrapped all raw SQL identifiers with `quoteName()` for cross-database safety
- Removed Joomla 3 legacy markup (Bootstrap 2/3 classes, `row-fluid`, `getLabel`/`getInput`)
- Replaced `getLabel()`/`getInput()` with `renderField()` across all admin edit templates

### Accessibility Enhancements
Significant improvements to meet WCAG 2.1 Level A standards:

- Improved screen reader support
- Better keyboard navigation
- Enhanced focus management
- ARIA attributes for interactive elements

### Modern JavaScript
Complete migration from jQuery to vanilla JavaScript:

- Reduced dependencies
- Improved performance
- Better compatibility with modern browsers
- Native DOM manipulation
- Removed dead jQuery/MooTools/plupload views (Cwmdir, Cwmupload, Cwmsqueezebox, PluploadField)
- All `addScript`/`addStyleSheet`/`addScriptDeclaration`/`addStyleDeclaration` calls migrated to WebAssetManager
- Removed deprecated HTMLHelper calls (`dropdown.init`, `behavior.multiselect`, `formbehavior.chosen`, `behavior.framework`)

### Joomla 5/6 Compatibility
Codebase updates for forward compatibility:

- Migrated `$app->input` to `$app->getInput()` across all models, views, helpers, and templates
- Replaced `$user->get('id')`/`$user->get('guest')` with direct property access (`$user->id`, `$user->guest`)
- Replaced `$this->_rules` with `$this->getRules()` in all Table classes
- Replaced `Table::getInstance('Extension')` with direct `ExtensionTable` instantiation
- Replaced `BaseDatabaseModel::getInstance()` with MVCFactory `createModel()`
- Removed direct `$_POST` superglobal access in favor of Input class
- Modern session handling via `getIdentity()`
- Dependency injection improvements via MVCFactory and DI container

### PHP 8.3 Modernization
Complete codebase modernization for PHP 8.3:

- **Return Type Declarations**: All methods now have explicit return types
- **Typed Properties**: Class properties use PHP 8.3 typed declarations
- **Typed Constants**: Class constants with type declarations
- **#[\Override] Attributes**: Methods overriding parent classes use the `#[\Override]` attribute
- **Modern Syntax**: Uses match expressions and other PHP 8.3+ features

### Code Quality
- Full PSR-12 coding standards compliance
- Focused unit test suite (270 PHPUnit behavior tests, 630 assertions; 150 Jest tests)
- PHP CS Fixer integration
- JavaScript linting with ESLint 10 (native flat config, matches Joomla CMS standards)
- JavaScript testing with Jest + Playwright E2E
- Replaced direct Model and Table instantiation with Joomla 4 MVCFactory patterns
- CSRF token checks and session timeout handling added to all controllers
- Zero deprecated Joomla API calls remaining in own code
- All SQL identifiers properly quoted with `quoteName()` for injection safety

### Playwright E2E Test Suite
A new end-to-end test suite verifies that real Joomla pages render correctly across both Joomla 5 and Joomla 6:

- **4 Test Projects**: Admin (authenticated) and Site (unauthenticated) against both j5-dev (Joomla 5 + PHP 8.3) and j6-dev (Joomla 6 + PHP 8.5) — differences in rendering surface as test failures
- **7 Spec Files**: Admin dashboard, messages, teachers, series, and templates; site sermon listing and detail page
- **29 Passing Smoke Tests**: Covers page load, key structural selectors, form field presence, and link navigation; data-conditional tests skip gracefully when the DB has no records
- **Browser-Based Auth**: Global setup logs into both Joomla backends using a real Chromium browser context (matching the PHP session user-agent fingerprint) and saves `storageState` for reuse across all admin specs
- **Two-Layer Config**: `build.dist.properties` supplies generic `admin`/`admin` defaults so fresh clones work without setup; `build.properties` (gitignored) overrides credentials and URLs for local installs
- **4 npm Scripts**: `npm run test:e2e`, `test:e2e:ui`, `test:e2e:headed`, `test:e2e:report`
- **PR**: #1104

## Guided Tour
A new guided tour is available after updating to help you discover the new features. Access it from the Joomla Guided Tours menu or it will appear automatically after installation.

### Post-Install Messages
Improved post-install message handling:

- Messages preserve their read/hidden state across reinstalls and upgrades
- Legacy messages are cleaned up automatically during migration

### Migration Bridge Package
A lightweight installer package for safely migrating from Joomla 3 to Joomla 4/5:

- **Pre-Migration Safety**: Install on Joomla 3 before migrating to disable all Proclaim/BibleStudy 9.x extensions that would cause fatal errors on Joomla 4+
- **12 Extensions Covered**: Disables all legacy BibleStudy plugins (finder, search, system) and modules, plus Proclaim 9.x plugins and modules
- **Status Report**: After install, shows a summary of which extensions were disabled, already disabled, or not found
- **PHP 5.6–8.2+ Compatible**: Works on any Joomla 3.x PHP version
- **Build Command**: `composer build:bridge` generates the installable ZIP

### Scripture Popup Cross-Browser Fix
The scripture passage popup has been rewritten for reliable cross-browser behavior:

- **Universal Compatibility**: Uses a new-window approach that works across Chrome, Safari, and Firefox (replaces Blob URLs which failed on Safari)
- **Standalone Document**: Popup renders as a complete styled HTML document with proper language tag and RTL/LTR support
- **Print Button**: Each popup includes a print button for paper output of the scripture passage
- **Hidden Template Pattern**: Server-rendered `<template>` element holds the popup HTML; JavaScript opens a new window on click

### Migration & Restore Resilience
Database restore and migration operations are now more robust and preserve critical data:

- **Bible Verse Preservation**: Downloaded Bible verse data (`bsms_bible_verses`) is preserved during restore instead of being dropped and requiring re-download
- **Bible Translation Seeding**: `seedBibleTranslations()` runs as a PHP migration step (Joomla's SQL ChangeSet skips INSERT/UPDATE statements), ensuring all 20 canonical translations are present after install, restore, or migration
- **Template Param Defaults**: New template parameters (`show_passage_view`, `showpassage_icon`, `allow_version_switch`, `listheadertype`, `scripture_separator`) are populated with correct defaults during migration, so features work immediately without requiring a manual template re-save
- **Post-Restore Data Fixes**: Both legacy and AJAX restore paths now run teacher alias fixes, junction table population, scripture junction migration, mediafile path fixes, Bible translation seeding, and template param migration after restore completes
- **Tmp File Cleanup**: Import SQL files, extracted ZIP directories, and stale export files are automatically cleaned up after migration and template import operations
- **v9.x Backup Restore Fixes**: Restoring a v9.2.8 backup now correctly handles all migration gaps:
  - **Scripture Junction Population**: `CwmscriptureMigration::migrate()` runs during restore to populate the `study_scriptures` junction table from legacy flat columns
  - **Template Filter Param Renames**: Legacy filter params (`teacher_id`, `series_id`, `booknumber`, `topic_id`, `messagetype`, `locations`) are renamed to the `l`-prefixed names (`lteacher_id`, etc.) that the frontend model expects
  - **Component Media Path Rewriting**: Template params referencing `media/com_biblestudy/` are converted to `media/com_proclaim/` (fixes broken popup images)
  - **Mediafile Path Rewriting**: Mediafile params referencing `media/com_biblestudy/` are converted to `media/com_proclaim/`
  - **Color Format Conversion**: Legacy `0x` hex color values are converted to standard `#` CSS format

## Upgrade Notes
- **Minimum PHP version: 8.3.0** - Sites running PHP 8.2 or lower will see a warning in the admin panel; the frontend will gracefully skip Proclaim output
- **Minimum Joomla version: 5.1.0** - Joomla 4.x is no longer supported
- Color fields (template and admin settings) are automatically migrated from legacy `0x` hex to CSS named colors
- A new system plugin is installed automatically - do not disable it while Proclaim is installed
- BibleGateway provider has been removed - reconfigure to GetBible, API.Bible, or Local
- jQuery has been completely removed - custom JS using jQuery must be updated
- Recommended: Clear cache after updating
- See [Backward Compatibility Breaks](Backward-Compatibility-Breaks-10.1) for full details on schema changes, removed classes, and renamed parameters

### AJAX Sermon Filtering
The frontend sermon listing now updates dynamically without full page reloads:

- **Progressive Enhancement**: Filter changes, search queries, sort changes, and pagination all load results via AJAX; falls back to standard form POST when JS is disabled or on error
- **Search Debounce**: 350ms debounce prevents excessive requests while typing in the search box
- **Pagination Interception**: Pagination links load the next page via AJAX with smooth scroll to results
- **URL State Management**: Browser URL updates via `pushState` on each filter change; back/forward navigation restores previous filter states
- **Loading Indicator**: Semi-transparent overlay with Bootstrap spinner during AJAX requests
- **Abort Controller**: In-flight requests are cancelled when a new filter change occurs, preventing stale results
- **Joomla Searchtools Compatible**: Works with Joomla's searchtools `form.submit()` override and session state management

### Enhanced Related Studies
The sermon detail page now displays related messages using a weighted scoring algorithm and a modern card layout:

- **Multi-Dimension Scoring**: Matches by series (3pts), teacher (2pts), shared topics (2pts each), scripture book (1pt each), and metakey overlap (1pt each)
- **Card Grid Layout**: Responsive Bootstrap 5 cards (1 col mobile, 2 col tablet, 3 col desktop) replace the old dropdown
- **Configurable Limit**: Template setting controls how many related messages to show (1-20, default 5)
- **Clickable Cards**: Each card shows title, teacher, date, and optional thumbnail with a direct link to the sermon detail

### Scripture Verse Tooltips
Hovering over scripture references on the frontend now shows the actual verse text in a popover:

- **Per-Element Control**: Enable tooltips per scripture element in the Layout Editor (defaults to off)
- **Bootstrap 5 Popover**: Verse text loads via the existing Bible provider AJAX endpoint with a loading spinner
- **SessionStorage Cache**: Fetched passages are cached per session to avoid duplicate API requests
- **Mobile Support**: Tap to toggle on touch devices
- **Keyboard Accessible**: Enter/Space to show, Escape to dismiss, Tab navigation
- **Graceful Fallback**: Shows "Passage unavailable" on error; without JS, plain text displays as-is
- **GDPR Compliant**: Uses the configured Bible provider (Local provider makes no external requests)

### Per-Element Scripture Settings
Scripture display options are now configured per-element in the Layout Editor instead of globally:

- **Show Bible Version**: Per-element toggle to append the version abbreviation (e.g. "KJV") to references
- **Show Verse Tooltip**: Per-element toggle to enable hover/tap verse popover
- **Scripture Separator**: Per-element override for how multiple references are joined
- **No Global Defaults**: These settings default to off and are controlled entirely from the Layout Editor element settings modal

### Series Podcast Display Performance
The series podcast display page has been significantly optimized by eliminating an N+1 query pattern:

- **Batch Media Loading**: New `getMediaRowsBatch()` method loads all media files in a single `WHERE IN(...)` query instead of one query per media file
- **Query Reduction**: A typical page with 20 studies averaging 3 media files each drops from ~62 DB queries to ~3
- **Query Caching**: The studies query is cached so the pagination count query clones it instead of rebuilding from scratch
- **Pre-Parsed Registry**: Template parameters are parsed once in the view instead of per-item in the template

### Schema.org Structured Data
Frontend pages now include Schema.org JSON-LD structured data in the page head for search engine rich results:

- **Sermon Detail**: `CreativeWork` with name, description, datePublished, author (Person), series (isPartOf), topics (about), genre, location, and publisher
- **Sermons List**: `ItemList` with numbered entries linking to each sermon with title, date, and author
- **Teacher Detail**: `Person` with name, jobTitle, description, image, and sameAs social links
- **Series Detail**: `CreativeWorkSeries` with name, description, image, author, publisher, and hasPart listing all studies
- **Always Enabled**: Structured data is always output on frontend pages — no admin toggle required
- **GDPR Safe**: Outputs public metadata only (titles, dates, speaker names) — no visitor tracking or external requests
- **Print Excluded**: JSON-LD is not injected in print mode (`?print=1`)

### Dual-Mode Social Sharing (GDPR-Compliant)
Social sharing buttons now support three modes, controlled per-template via the "Use Social Media Links" setting:

- **Hide** (0): No share buttons displayed
- **AddToAny** (1, default): Full-featured sharing via the AddToAny service — loads external script from `addtoany.com` with Facebook, X, Email, Copy Link, and 100+ services
- **Local / Privacy** (2): Direct platform share links (Facebook, X, Email, Copy Link) using native URLs only — **no external scripts loaded**, fully GDPR compliant
- **Copy Link Button**: Clipboard handler with `navigator.clipboard` API and `execCommand('copy')` fallback, visual checkmark feedback on copy
- **GDPR Mode Integration**: When GDPR Compliance Mode is enabled in Proclaim Settings, AddToAny is automatically overridden to Local/Privacy mode at runtime — same pattern as Bible provider enforcement
- **Admin Warnings**: Template editor shows a `showon` warning note when AddToAny is selected, informing admins about the external script and GDPR override behavior
- **Backward Compatible**: Existing `socialnetworking=1` (old "Show") naturally maps to AddToAny; legacy `embedshare="TRUE"/"FALSE"` string values handled automatically — no database migration needed
- **Print Hidden**: Both share button modes are hidden in print output via `proclaim-print.css`
- **Module Support**: `mod_proclaim` embedshare field updated with the same three-mode options plus "Use Global" fallback

### Sermon Detail Page Performance
Server response time for the sermon detail page has been reduced through query optimization and caching:

- **Related Studies Book Scoring**: Two separate DB queries (junction table + legacy column) merged into a single `UNION` query
- **Related Studies Keyword Matching**: Replaced loading all published studies into PHP and deserializing every JSON params blob with per-keyword SQL `LIKE` queries that return only matching IDs
- **Bible Translations Cache**: The translations table is now queried once per page load instead of once per scripture reference via static request-scope caching
- **Menu Item Lookup**: Replaced raw DB query with Joomla's cached menu API (`$app->getMenu()->getItems()`)

### CSV Bulk Import for Messages
A new CSV Import tab in the admin center allows bulk importing messages from CSV or spreadsheet files:

- **Client-Side Parsing**: CSV files are parsed entirely in the browser with automatic delimiter detection (comma, tab, semicolon) and proper handling of quoted fields
- **Column Auto-Detection**: 15 fields (title, date, teacher, series, location, type, scripture, topics, intro, body, number, published, thumbnail, author, language) are auto-mapped from common header aliases
- **Preview & Mapping**: First 5 rows shown in a preview table with per-column mapping dropdowns to correct any mismatches
- **Import Settings**: Auto-create entities (teachers, series, locations, types, topics), duplicate handling (skip/update/create new), default published state
- **AJAX Batch Processing**: Rows are sent to the server in batches of 25 with a progress bar and navigation guard
- **Downloadable Template**: A pre-built CSV template with headers and example row is available for download
- **Multiple Teachers**: Semicolon-separated teacher names per row (e.g., "Pastor Smith; Rev. Jones") are resolved independently
- **Scripture References**: Semicolon-separated references parsed via the existing scripture system with full junction table support
- **Import Report**: Summary cards (imported/skipped/errors), auto-created entity table with admin edit links, and detailed error table

### Modernized Teacher Form
The teacher edit form has been completely redesigned with international phone handling and flexible social media management:

- **International Phone Input**: New phone field uses intl-tel-input library (v26.4.1) with country picker dropdown, flag icons, auto-formatting as you type, and automatic conversion to international format on form submit
- **Country Search**: Search countries by name in the picker dropdown for faster selection
- **Preferred Countries**: Common church-ministry regions (US, CA, GB, AU, NZ, etc.) appear at the top of the country list
- **Dark Mode Support**: Full CSS overrides for Joomla's Atum dark theme
- **Unlimited Social Links**: New JSON subform field replaces the old fixed link fields (Facebook, Twitter, Blog, Link1-3) with unlimited platform-specific links
- **42 Platform Types**: Support for all major social networks (Facebook, Instagram, X/Twitter, YouTube, TikTok, LinkedIn, Threads, etc.), audio/video platforms (Spotify, Apple Podcasts, SoundCloud, etc.), church platforms (Subsplash, Church Center, Faithlife), developer platforms (GitHub), and general links (Website, Blog, Email, RSS)
- **Custom Labels**: Each social link can have an optional custom label
- **Platform Icons**: Automatic FontAwesome icon assignment per platform type
- **Legacy Link Preservation**: Old Facebook/Twitter/Blog/Link1-3 fields preserved in a collapsible Bootstrap accordion for backward compatibility
- **Clean Layout Flow**: Simplified tab structure with Website → Social Links → Legacy Links hierarchy
- **Messages Tab**: View all messages by this teacher directly from the teacher edit form
- **Database Migration**: Adds `social_links` TEXT column to store JSON array of unlimited links

### Statistics Access Rights Security Fix
Multi-campus view-level filtering now applies to all dashboard statistics to prevent unauthorized data exposure:

- **Multi-Campus Isolation**: Non-super-admin users now see statistics only for messages/media in their authorized access levels
- **7 Methods Updated**: All statistics methods in the dashboard (`getTotalMessages`, `getTotalTopics`, `getTopStudies`, `getTopThirtyDays`, `getTopDownloads`, `getDownloadsLastThreeMonths`, `getTopScore`) now respect user access rights
- **Security Pattern**: Implements the same `!$user->authorise('core.admin')` + `whereIn(user->getAuthorisedViewLevels())` pattern used in list models
- **User-Aware Caching**: Statistics cache keys now include user context to prevent cross-user cache pollution
- **Before/After**: Campus A admins previously saw statistics for ALL messages; they now see only messages in their authorized view levels
- **Super Admin Unaffected**: Users with `core.admin` permission continue to see all statistics across all campuses
- **Privacy Compliance**: Closes a data exposure gap in multi-tenant deployments where different organizations share a single Proclaim installation

### Persistent Cross-Request Caching
Admin dashboard statistics and frontend filter dropdowns now survive across HTTP requests, dramatically reducing repeated DB load without any new invalidation logic:

- **Two-Layer Cache**: L1 (existing static in-memory cache, per-request) + new L2 (Joomla `CallbackController`, persistent across requests) via the `com_proclaim` cache group
- **Cwmstats Dashboard** (15 min TTL): `getTopStudies`, `getTopThirtyDays`, `getTopDownloads`, `getDownloadsLastThreeMonths`, `getTopScore`, `getTotalTopics` — complex multi-table queries now run once per 15 minutes instead of on every admin page load
- **Filter Dropdowns** (1 hour TTL): `getTeachers`, `getYears`, `getBooks`, `getSeries` in `CwmsermonsModel` — these rarely-changing lists are now cached across all frontend page requests
- **Multi-Campus Safe**: Cache keys for stat methods include user access levels so non-super-admin users never see cross-campus data; `getSeries` similarly uses a user-aware key to preserve PHP-side access filtering
- **Zero New Invalidation**: All 12 admin models already call `cleanCache('com_proclaim')` on every save/delete; the Asset Tools "Clear Cache" button also clears both groups — no wiring changes needed
- **PR**: #1099

### Critical Rendering Path Optimization
Four targeted improvements that eliminate render-blocking and inline script/style patterns from the page critical path:

- **Print Stylesheet**: `com_proclaim.print` now registers with `media="print"` so browsers skip it entirely for non-print rendering; switched to the minified file (2.8 KB vs 7.9 KB)
- **Podcast Audio JS**: Extracted the `loadVideo()` function from a raw `<script>` block injected before page content in the podcast display template into a new WAM-deferred `podcast-audio.es6.js`; PHP `Text::_()` calls migrated to `Joomla.Text._()` registered via `Text::script()`
- **List Template Styles**: Raw mid-body `<style>img { border-radius: 4px; }</style>` tags in `default_simple.php` and `default_easy.php` replaced with `$wa->addInlineStyle()`, consistent with the existing accent-color variable pattern
- **Podcast Validation Script**: End-of-body raw `<script>` in the podcast validation template replaced with `$wa->addInlineScript()` using a PHP heredoc; Joomla now controls script placement

### Media File UX Improvements
Comprehensive enhancements to the media file editing experience with AJAX server switching and streamlined file selection:

- **AJAX Server Switching**: Changing the server in a media file now loads addon-specific fields (path, size, height, width, etc.) via AJAX without requiring a full page reload
- **Server Picker Modal**: New media files now display a card-based server picker modal for intuitive server selection, using the same input-group field pattern as the message/study_id field
- **Local File Browser**: Media files using the Local server type now have a file browser button that opens a modal with folder navigation, file type filtering (audio/video/document), and search functionality
- **Type-Change Warning**: Switching between different server types (e.g., Local to YouTube) shows a confirmation dialog since addon-specific settings are reset on save
- **Improved Media Section**: The message edit view's media section shows server type badges alongside server names, duration display for media files, and a card-based layout with counts

### Video Platform Support
Three new video hosting platform addons enable churches to embed videos from additional major services:

- **Vimeo Integration**: Full support for Vimeo video hosting with URL detection and conversion to embed format, oEmbed API metadata retrieval, and configurable button/icon display options
- **Wistia Integration**: Business video platform support with media hash URL pattern recognition, oEmbed API integration, and professional presentation options
- **Resi.io Integration**: Church-focused live streaming and VOD platform support distinguishing between live streams (account-only URLs) and on-demand videos (account+video URLs), with API connection testing
- **Consistent Architecture**: All three addons follow the established YouTube addon pattern for maintainability
- **Self-Contained**: Each addon has its own directory with XML config, PHP class, and 60+ language keys for full internationalization
- **Frontend Integration**: Automatic inline player rendering, Fancybox lightbox popup support, and Font Awesome icon detection in simple mode
- **GDPR Compliant**: All iframe embed fields document privacy implications in field descriptions

### 9.x → 10.x Migration Wizard
A new in-place upgrade wizard for sites migrating from Proclaim 9.x (Joomla 3) to 10.x (Joomla 5/6):

- **Automatic Detection**: System plugin shows a persistent warning banner on all admin pages when legacy 9.x schema tables are detected, with a direct link to the admin center upgrade tab
- **Install-Time Warning**: Fresh installs that detect 9.x data show a one-time warning message guiding users to the upgrade wizard
- **6-Step AJAX Wizard**: Sequential steps with progress bar and step indicators — backup, INI→JSON params conversion, schema migration, data fixes (11 sub-steps), asset rebuild, and verification
- **Per-Step Retry Buttons**: Each step has its own Run/Retry button so a single failed step can be re-run without repeating the full sequence
- **Post-Upgrade Next Steps**: On successful completion the wizard shows a guided next-steps panel pointing to Image Migration, template review, and frontend testing
- **Go to Image Tools**: One-click button navigates directly to the Image Tools tab after the database upgrade, with a contextual notice explaining that Image Migration should be run first
- **Safety First**: Automatic backup before any changes; all steps are idempotent (safe to retry); cancel support at any point
- **Data Fixes Pipeline**: Runs the same comprehensive pipeline as backup restore — menu fixes, access/language defaults, deprecated player migration, template param migration, Bible translation seeding, multi-teacher population, scripture junction migration, media file path fixes, guided tours registration
- **Verification & Cleanup**: Final step checks all required tables exist and drops legacy 9.x artifact tables (`#__bsms_version`, `#__bsms_schemaversion`, `#__bsms_timeset`); upgrade tab and warnings disappear automatically
- **Minimum Version**: Requires 9.2.0+ to ensure prior 9.x data migrations already ran on Joomla 3
- **Full documentation**: See [Upgrading from 9.x](Upgrading-From-9x) for the step-by-step migration guide

### Div Grid Listing Layout
The sermon listing has been modernized from a `<table>` layout to a semantic div-based CSS Grid:

- **Responsive Grid**: Div-based layout with CSS Grid replaces the legacy `<table>` markup for sermon listings
- **Podcast Subscribe Cards**: Modernized card layout for podcast subscription links
- **Improved Infinite Scroll**: New div structure simplifies AJAX append logic for Load More and Infinite Scroll pagination

### Scripture Version Switcher Improvements
The Bible version switcher on the frontend has been significantly improved:

- **Deferred UI Commits**: Dropdown text and select value only update after a successful API response — no more broken state on failure
- **Automatic Rollback**: On API failure, the original scripture text and version label are fully restored
- **Client-Side Cache**: Previously fetched versions are cached and restore instantly without a network call
- **Same-Version Short-Circuit**: Clicking the currently displayed version is a no-op (no spinner, no fetch)
- **Non-Destructive Error Banner**: Failures show a dismissible alert with diagnostic details (provider name, error message) below the restored content instead of replacing it
- **GetBible URL Encoding Fix**: Corrected URL encoding for the GetBible API (requires `%20` for spaces and literal colons)

### Consistent "Message" Terminology
All user-facing text now consistently uses "Message/Messages" instead of the legacy "Study/Studies" terminology:

- **Language Files**: 8 English language files updated across admin, module, plugin, and guided tour strings
- **Form Defaults**: Page title, return link text, and comment subject defaults updated
- **Layout Editor**: Element and context labels updated ("Message Intro", "Message Number", "Message Details")
- **CSV Import**: "message title/date/text/number" added as preferred column aliases (legacy "study" aliases kept for backward compatibility)
- **Translation Sync**: All non-English translations updated automatically

### Series Podcast Card Layout Fix
The series podcast card grid has been polished to display images consistently (PR #1102):

- **Uniform Card Width**: All cards are a fixed 200px wide so the grid is consistent regardless of image dimensions or placeholder content
- **16:9 Aspect Ratio**: Each card uses `aspect-ratio: 16/9` — the image area is always 200×112px
- **Letterboxed Thumbnails**: Portrait and non-16:9 images are letterboxed (scaled to fit, centred, grey fill on sides) rather than cropped — `resizeImage()` now uses scale-to-fit + centred placement instead of clip-at-canvas-edge
- **Full Image Preserved**: `object-fit: contain` ensures no cropping in the browser; the grey background fills any remaining space
- **Overlay Removed**: The hover `+` expand button has been removed; the entire card is a direct link to the series
- **Hover JS Removed**: `mouseenter`/`mouseleave` event listeners removed from `cwmcore.js`
- **Thumbnail Regeneration**: New thumbnails use the `-fit` suffix; old `-200x112` files become orphans cleaned up by the Image Tools orphan scan

### Multi-Campus Location System
A new location-based system lets a single Proclaim installation serve multiple campuses with proper content isolation — campus staff see only their own messages, series, and podcasts:

- **Location Records**: New `#__bsms_locations` table and Locations admin view; each location represents one campus or congregation
- **Three-Source Access Model**: A user's accessible locations are the union of (1) locations mapped to their Joomla groups, (2) teacher-linked locations *(planned)*, and (3) unrestricted locations with no group mapping
- **Setup Wizard**: Step-by-step wizard maps Joomla user groups to locations; CPanel shows an onboarding prompt when filtering is enabled but not configured
- **Admin List Filtering**: All 11 admin list models filter by location — non-super-admin users see only records belonging to their accessible campuses
- **Content Location Fields**: Location dropdown added to message, series, podcast, and server edit forms; shows only locations the current user is authorized to access
- **Server Shared-Resource Pattern**: Servers with no location assigned (`NULL`) are visible to all campus users; campus-specific servers are visible only to that campus's users
- **Module Integration**: `mod_proclaim` supports three location filter modes — All Locations, Specific Location, or Current User's Locations (dynamic per-visitor filtering)
- **Smart Search Integration**: Location name is indexed as a Finder taxonomy facet; Smart Search results can be filtered by campus via the taxonomy sidebar
- **Empty State Messaging**: Admin lists show a friendly "No locations accessible" alert (with a link to the Locations view) when a user's groups have no location mapping, instead of a generic "no results" message
- **Super Admin Bypass**: Super administrators always see all campuses regardless of mapping configuration
- **Migration Support**: Migration helper assigns `location_id` to existing content based on series-level access level patterns; restore paths preserve location data

See [Multi-Campus Admin Guide](Multi-Campus-Admin-Guide) for setup instructions and [Location API Reference](Location-API-Reference) for developer details.

### Analytics Dashboard & Campus Reports (PR #1105)

Two-tier GDPR-aware event tracking with a full analytics dashboard and drill-down navigation:

- **Raw event log** (`#__bsms_analytics_events`) — page_view, play, download, outbound_click events; configurable 90-day retention, then rolled into permanent monthly aggregates
- **Monthly aggregates** (`#__bsms_analytics_monthly`) — kept forever for year-over-year trends
- **Series attribution** — every event carries `series_id` for accurate series-level reporting; auto-resolved from `study_id` at log time when not supplied by the caller
- **GDPR by design** — no IP addresses stored; UA and country classified at log-time; DNT header + opt-out cookie respected; personal-data columns suppressed on opt-out
- **Analytics dashboard** (`view=cwmanalytics`) — date presets (7d/30d/90d/1y/custom), campus filter, all-time KPI cards (views/plays/downloads), Chart.js line/bar/doughnut charts (engagement over time, top sermons, traffic sources, device breakdown), browser/OS/language/UTM tables
- **Four-level drill-down**: Overview → By Series → Series Detail (messages within one series) → Message Detail (KPI strip, time-series chart, per-media-file breakdown)
- **Breadcrumb navigation** — contextual breadcrumb trail on all drill-down levels with back-links that preserve the active date preset and campus filter
- **CSV export** — one-click download of all raw events for the selected date range and campus; streamed directly as a file download bypassing the Joomla admin template
- **Legacy data seed** — "Import Legacy Counters" button imports existing hit/play/download totals from study and media-file records into the aggregates table for continuity; idempotent (safe to run multiple times)
- **Admin center Analytics tab** — quick 30-day KPIs, tracking settings, link to full dashboard
- **Scheduled task** (`proclaim.analytics`) — monthly rollup, configurable event retention purge, optional HTML email report with campus-aware filtering
- **Site integration** — page_view events logged on sermon detail, series detail, and series podcast display pages; play and download events logged in controllers with full series attribution


### Backward Compatibility Verification Test Suite (2026-02-19)

73-test PHPUnit suite that verifies the 10.0.x → 10.1.0 upgrade migration path executes correctly:

- **Data completeness** — all 11 documented new default params, 14 param renames (including 6 teacherimag**e**rrow typo fixes), 7 color conversion fields, and `media/com_biblestudy/` → `media/com_proclaim/` path mapping are present in the helper
- **Rename logic** — old param name removed, value transferred to new name; six `l`-prefix renames (teacher_id, series_id, booknumber, topic_id, messagetype, locations) and search filter renames all verified
- **Color conversion** — `0xRRGGBB` format → `#RRGGBB`; all seven color fields; leaves `#` format and empty values untouched
- **Path conversion** — raw JSON string replacement updates `media/com_biblestudy/` paths without corrupting surrounding params
- **Apply-if-missing** — new defaults added only when absent; existing custom values preserved
- **Rowspan image migration** — four image elements mapped, Bootstrap 2→5 CSS class updates, six context prefixes, already-placed elements skipped
- **Version filtering** — correct migration set selected for any `fromVersion`; `migrateAll()` equivalent to `migrateFromVersion('0.0.0')`
- **Public API** — `getMigrations()`, `addMigration()`, `migrateAll()` tested
- Registry stub enhanced: `toString()` (was missing), `remove()` (was missing), `loadString()` parses JSON correctly, `JSON_UNESCAPED_SLASHES` flag for realistic path string matching

### JavaScript Linting Migration: JSHint → ESLint 10 (PRs #1106, #1107, 2026-02-19)

Full retirement of JSHint in favour of ESLint 10 with native flat config, matching Joomla CMS standards:

- **ESLint 10 flat config** (`build/eslint.config.mjs`) — uses `defineConfig` + `js.configs.recommended` from `@eslint/js`; no FlatCompat shim, no airbnb-base, matching Joomla CMS's own ESLint approach
- **4 npm packages removed** — `@eslint/eslintrc`, `eslint-config-airbnb-base`, `eslint-plugin-import`, `eslint-plugin-vue`
- **116 code quality issues fixed** across all 46 JS source files: unused variables, missing `radix` parameters, `++`/`--` operators, hoisting violations, `for..in` loops without `hasOwnProperty`, `Object.prototype.builtin` usage, inconsistent returns, parameter reassignment
- **JSHint test infrastructure deleted** — `tests/js/helpers/jshint-helper.js` removed; JSHint describe blocks removed from all 11 test files; `setup.js` cleaned up; `.jshintrc` retired
- **Semantic NaN fix** — `Number.isNaN(value)` → `Number.isNaN(Number(value))` in `cwmcore.es6.js` to preserve type-coercion behaviour (`isNaN('abc') === true`, `Number.isNaN('abc') === false`)
- **`npm run lint:js` scope expanded** (PR #1107) — now covers `build/media_source/js/` (46 source files), `tests/js/` (11 Jest test files), and `tests/e2e/` (8 Playwright specs); Node.js build tooling (`rollup.config.js`, `jest.config.js`) intentionally excluded (CommonJS, different runtime)
- **145 test-file issues fixed** — `var` → `const`/`let` throughout, unused variables removed, default parameter syntax, `+= 1` instead of `++`; `prefer-destructuring` disabled in test override (nested `mock.calls` destructuring hurts readability)
- All **150 Jest tests passing**, `npm run lint:js` reports **0 errors, 0 warnings**

### Build Pipeline: Source Assets Consolidated into `build/media_source/` (PR #1108, 2026-02-19)

Adopts the Joomla CMS pattern: source files live in `build/media_source/`, the `media/` output directory is gitignored, and `npm run build` generates it. Eliminates the "4 file diffs per JS change" noise in git history and removes ~18,000 committed generated files.

- **Source files moved to `build/media_source/`** — 13 CSS source files, 83 images, fancybox, chart.js, and intl-tel-input vendor libraries all removed from `media/` and committed under `build/media_source/` alongside the existing JS sources
- **Generated `media/` directories gitignored** — `/media/js/`, `/media/css/`, `/media/images/`, `/media/vendor/` are now gitignored; only `joomla.asset.json`, `backup/`, and `index.html` remain committed
- **New `build/build-assets.js`** — copies vendor libraries and images from `build/media_source/` to `media/`; also copies `node_modules/sortablejs/` so Sortable is a proper npm dependency instead of a hand-managed committed file
- **`build/build-css.js` rewritten** — reads CSS from `build/media_source/css/`, writes minified output to `media/css/`; source maps point back to `build/media_source/css/` for accurate debugging
- **`npm run build` extended** — `build:js && build:css && build:assets`; all three steps run together
- **Vendor library consolidation** — all four third-party libraries (chart.js, fancybox, intl-tel-input, sortable) now live exclusively under `media/vendor/`; eliminated the duplicate `media/fancybox/` top-level directory
- **sortablejs added as npm dependency** — `sortablejs@^1.15.0` in `package.json`; was previously a hand-committed minified file
- **WAM paths updated** — `joomla.asset.json` fancybox URIs updated from `media/com_proclaim/fancybox/` to `media/com_proclaim/vendor/fancybox/`; Sortable updated from auto-resolved `com_proclaim/vendor/Sortable.min.js` to full literal `media/com_proclaim/vendor/sortable/Sortable.min.js`
- **Developer setup** — after `git clone`: `npm install && npm run build` generates the full `media/` tree before running `composer symlink`

### Printable Analytics Report (PR #1114, Discussion #848)

A new "Print Report" button on the analytics dashboard generates a clean, pastor-ready report suitable for sharing with staff:

- **Print Report Button**: Appears next to the CSV export button on the analytics dashboard filter bar
- **Popup Window**: Opens a `tmpl=component&print=1` popup with a paper-optimized layout — no Chart.js canvases, no interactive UI
- **All Drill-Down Levels**: Supports overview (KPI summaries, top messages, traffic sources, devices, browsers, OS), series list, series detail, message detail, and media type breakdown
- **Professional Header**: Report includes the Joomla site name, default study image as logo, date range, and campus name (when filtered)
- **KPI Summary Boxes**: All-time and period totals displayed in prominent inline boxes with large numbers
- **Clean Tables**: Zebra-striped tables with proper column alignment for all data sections
- **Landscape Print**: `@page` rule sets landscape orientation for better table readability
- **Print/PDF**: Click the "Print Report" button in the popup or use browser's native Print/Save as PDF
- **Empty State**: Graceful "No data available" message when no events exist for the selected period

### Teacher Detail — Multiple Message Display Modes (PR #1113, Discussion #923)

The teacher detail page now offers three ways to display a teacher's messages, replacing the single full-grid option that required configuring 30+ params:

- **Card Grid** (mode 3): Responsive Bootstrap card layout — thumbnail (16:9 aspect), linked title, date, scripture, series name, and truncated intro excerpt. 1 column on mobile, 2 on tablet, 3 on desktop.
- **Simple List** (mode 4): Compact text-focused rows with date, title, and scripture columns. Column headers on desktop, stacked layout on mobile.
- **Grid Layout** (mode 2): Existing full `Cwmlisting` configurable grid (unchanged)
- **Hide** (mode 0): No messages shown (unchanged; now the correct default — was previously `1` which was not a valid option)
- **Section Heading**: All non-hidden modes display the `label_teacher` param as a section heading (defaults to "Latest Messages")
- **Language Fix**: Fixed "Messagess" typo in `JBS_TPL_SHOW_STUDIES_STUDIESLIST`
- **No New Queries**: Both new modes render from the existing `teacherstudies` data prepared by `studyBuilder()` + `buildPage()`

### Batch Location Assignment + Task Routing Fix (PR #1117)

Batch processing now supports location assignment across all entity types that have `location_id`, and fixes broken batch routing that affected 4 entity types:

- **Batch Location for Series, Podcasts, Templates**: New `batchLocation()` method on `CwmserieModel`, `CwmpodcastModel`, and `CwmtemplateModel` with `CwmlocationHelper` access checks — non-admin users can only assign locations they're authorized for
- **Batch Body Templates Updated**: `Cwmhtml::location()` dropdown added to Series, Podcasts, and Templates batch modals alongside existing access level selector
- **Fixed 4 Broken Batch Footers**: Series (`serie.batch` → `cwmserie.batch`), Teachers (`techer.batch` → `cwmteacher.batch`), Comments (no JS loaded at all), MessageTypes (reused wrong JS). All four were silently failing — the submit button did nothing
- **Generic Batch Footer JS**: New `cwmadmin-batch-footer.es6.js` replaces 8 entity-specific duplicate files. Accepts any `*.batch` task via `data-submit-task` attribute with a `.batch` suffix guard. All 10 batch footers now use this single handler
- **LocationListField Auto-Default**: Only fires for new records (`empty($this->form->getValue('id'))`), preventing existing records from having their location silently changed on edit
- **Table check() Normalization**: `-1` sentinel from "Select Location" dropdown normalized to `NULL` in `CwmserieTable` and `CwmmessageTable`
- **Series Edit Form**: Location field added between Published and Access Level fields

### Addon Metadata Detection & DatabaseInterface Migration (PR #1121)

Two related refactors improving addon architecture and Joomla 6 forward-compatibility:

**Metadata Detection Delegation**
- **Polymorphic Detection**: Moved `autoDetectMetadata()` and its 3 private helpers out of `CwmmediafileModel` into per-addon `detectMetadata()` overrides — each of the 15 server addons now handles its own metadata strategy
- **oEmbed Integration**: Vimeo and Wistia addons use their free oEmbed APIs (no auth required) to fetch duration, title, and set MIME type
- **YouTube API**: YouTube addon uses Google Data API v3 with ISO 8601 duration parsing; fixed non-standard `video/youtube` MIME to `video/mp4`
- **Local File Detection**: Local addon uses `filesize()`, `mime_content_type()`/`finfo`, and FFprobe for full metadata
- **Shared Helpers**: Base `CWMAddon` class provides `needsDetection()` (checks what's missing) and `detectRemoteMetadata()` (HTTP HEAD + extension MIME + FFprobe) for reuse
- **Platform Defaults**: Streaming-only platforms (Dailymotion, Rumble, Facebook, Resi) set `video/mp4`; Soundcloud sets `audio/mpeg`
- **240 Lines Removed**: `CwmmediafileModel` replaced its monolithic detection method with a 4-line addon dispatch

**DatabaseInterface Migration**
- **280 Container Lookups**: All `get('DatabaseDriver')` calls replaced with `get(DatabaseInterface::class)` across 98 files — the Joomla 6 recommended DI pattern per `Factory::getDbo()` deprecation notice
- **Import Cleanup**: Removed all `use DatabaseDriver` imports (except 2 files using the static `DatabaseDriver::splitSql()` utility), removed redundant `@var` annotations
- **Table Constructor Types**: Updated PHPDoc and `CwmcommentTable` type hint from `DatabaseDriver` to `DatabaseInterface`
- **proclaim.script.php**: Simplified `$dbo` property from `DatabaseDriver|null|DatabaseInterface` to `DatabaseInterface|null`

**Language Sync Fix**
- **Auto-Locale Detection**: `sync_languages.py` now discovers all project locales from `admin/language/` and creates missing locale directories for new addons automatically
- **Full Coverage**: All 15 server addons now have translations for all 7 supported locales

### Site Model & HtmlView Optimization (PR #1124)

Comprehensive bug-fix and cleanup pass across 25 site-side files, removing ~300 net lines of code.

**Critical Bug Fixes**
- **Cartesian Product**: Fixed double `#__bsms_mediafiles` JOIN in 3 models (CwmsermonsModel, CwmseriesdisplayModel, CwmseriespodcastdisplayModel) that inflated play/download counts — replaced with batch-load pattern using separate grouped query
- **CwmlandingpageModel Input Bug**: `Factory::getApplication()` was assigned to `$input`, calling `Application::get()` instead of `Input::get()` — template ID parameter was silently ignored
- **CwmsermonModel Media JOIN**: Same Cartesian product fix, plus corrected `Text::_()` call signature and error handler caching bug
- **Cwmsermon HtmlView Fatal Call**: Removed `_displayPagebrake` (non-existent method with underscore prefix) — the correct `displayPageBrake` check already existed later
- **Cwmseriesdisplay Undefined Variable**: `$studies` was only assigned inside expert-mode `if` block but used unconditionally
- **Search SQL Precedence**: Added missing parentheses around OR conditions in CwmsermonsModel search filter

**Filter Deduplication (CwmsermonsModel)**
- Extracted 3 helper methods (`addParamFilter`, `addTeacherFilter`, `addBookFilter`) replacing 14 copy-paste filter blocks (~280 lines → ~60 lines)
- Teacher filter now uses `EXISTS` subquery against `#__bsms_study_teachers` junction table for proper multi-teacher support
- Removed `$$filterid` variable-variable dead code and merged 3 `getItems()` loops into 1

**PageBuilder enrichStudies()**
- Extracted `enrichStudies()` method in Cwmpagebuilder to replace duplicated property-copy loops across 5 call sites (3 views, 1 module dispatcher, 1 helper)

**Code Quality**
- Removed deprecated `Factory::getApplication('site')` calls, `date()` → `Date::toSql()`, `@` error suppression → null coalescing
- Fixed loose comparisons, added strict `in_array()`, removed unused variables and imports
- Moved `UpdateFiltersTrait` from `Site\View` to `Site\Helper` namespace
- Removed dead code: scripture links plugin variables, duplicate meta keywords blocks, pointless `getItems()` override
