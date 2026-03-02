# Proclaim Improvement Tasks

This document contains actionable improvement tasks for the Proclaim Joomla component. Each task is organized by category with checkboxes for tracking progress.

For project requirements and goals, see [Requirements](Requirements).
For implementation strategy and phasing, see [Plan](Plan).

---

## 1. Technical Foundation Modernization

### 1.1 Codebase Restructuring
- [x] Audit and refactor code to fully utilize PHP 8.3+ features (typed properties, union types, match expressions) *(10.1)*
- [x] Implement consistent PSR-12 coding standards throughout the codebase *(10.1)*
- [x] Complete migration to Joomla 5/6 MVC pattern for remaining legacy code *(10.1 - Removed dead jQuery/MooTools/plupload views (Cwmdir, Cwmupload, Cwmsqueezebox, PluploadField), migrated all addScript/addStyleSheet/addScriptDeclaration/addStyleDeclaration to WAM, removed deprecated behavior.framework/formbehavior.chosen/dropdown.init/behavior.multiselect, replaced SqueezeBox.close() with Joomla.Modal — PR #1057. Remaining: Toolbar::getInstance stays (standard in J5 core), `$this->input`/`$this->app` stays on controllers (no getInput()/getApplication() on BaseController in J5), `$app->triggerEvent()` stays (typed event classes not in J5))*
- [x] Implement proper namespacing for all classes following Joomla 4 conventions *(10.1)*
- [x] Remove deprecated Joomla API calls and replace with current equivalents *(10.1 - `jimport()`, `getErrorMsg()`, `new Input()`, `getSession()->get('user')`, `getError()`/`setError()` → exceptions)*
- [x] Refactor JavaScript code to use ES6+ features and best practices *(10.1 - jQuery to vanilla JS)*
- [x] Implement dependency injection where appropriate to improve testability *(10.1 - Service providers, DI container)*
- [x] Reduce technical debt by eliminating redundant or duplicate code *(10.1 - MVCFactory for Models/Tables, Cwmassets static, Input/Session cleanups, `$this->_db`/`getDbo()` → `getDatabase()`, raw SQL identifiers → `quoteName()`, mod_proclaim query consolidated with CwmsermonsModel via `setModuleState()` — PR #1059; comprehensive site-side cleanup: CwmsermonsModel filter deduplication (280→60 lines via 3 helper methods), PageBuilder `enrichStudies()` replacing 5 duplicate property-copy loops, removed dead code/deprecated calls/loose comparisons across 25 files (−300 net lines) — PR #1124)*
- [ ] Joomla 6 compatibility updates *(Partial - `$app->getInput()` migrated, `$user->id`/`$user->guest` direct access, `$this->getRules()` in Tables, `Table::getInstance('Extension')` → `new ExtensionTable()`, `BaseDatabaseModel::getInstance()` → MVCFactory, `$_POST` → Input class, `get('DatabaseDriver')` → `get(DatabaseInterface::class)` across 280 calls/98 files — PR #1121. Remaining: typed event dispatcher, BaseController getter methods — blocked until J6 is stable. See [Joomla 4 MVC Cleanup](Joomla-4-MVC-Cleanup) for other J4-era patterns)*

### 1.2 Database Optimization
- [x] Review and optimize database schema for performance *(10.1 - Comprehensive query pattern audit, 17 new composite indexes)*
- [x] Implement indexing strategy for frequently queried fields *(10.1 - Composite indexes on published+access+series/teacher/location/messagetype/book/language/dates)*
- [x] Refactor complex queries for better performance *(10.1 - quoteName() refactoring, query builder cleanup)*
- [x] Implement query caching where appropriate *(10.1 - Static request-scope caching in CwmcountHelper, Cwmstats (8 methods), instance filterCache in CwmsermonsModel and CwmseriesdisplaysModel, CwmscriptureHelper scripture batch cache — PR #1059; persistent L2 cross-request cache via Joomla CallbackController added to 6 Cwmstats dashboard stat methods (15 min TTL) and 4 CwmsermonsModel filter dropdowns (1 hour TTL) — PR #1099)*
- [x] Add database update scripts for smooth version transitions *(10.1 - Color field migration, template migrations)*
- [x] Normalize database tables where needed to reduce redundancy *(10.1 - Schema follows 3NF with proper entity separation)*
- [x] Implement prepared statements for all database queries *(10.1 - Joomla query builder with parameterized queries throughout)*

## 2. User Experience Enhancements

### 2.1 Admin Interface Improvements
- [x] Redesign admin dashboard with key metrics and shortcuts *(10.1 - CPanel hover effects, dark mode)*
- [x] Implement batch processing for common tasks *(10.1 - All entity types: Messages, Servers, Podcasts, Templates, Series, Teachers, Locations, MediaFiles, Comments, MessageTypes. Batch location assignment for entities with location_id. Generic batch footer JS consolidated from 8 duplicate files — PR #1117)*
- [x] Add inline help and tooltips for complex features *(10.1 - Wiki-based help for all admin views via helpURL component parameter — PR #1134)*
- [x] Organize admin settings into logical grouped panels *(10.1 - cwmadmin-panel cards with section headings across Admin Parameters, System Defaults, Image Tools, Scripture tabs)*
- [x] Create wizard-style interfaces for complex setup processes *(10.1 - 9.x→10.x migration wizard with step-by-step AJAX progress UI — PR #1074)*
- [x] Improve media management interface *(10.1 - Enhanced message edit media section: server type badges, duration display, card layout with count, better empty states, server JOIN query — PR #1050)*
- [x] Improve media file server selection UX *(10.1 - Replaced modal server picker with dropdown, added type-change confirmation warning to prevent silent param loss when switching server types — PR #1050)*
- [x] Improve media file creation UX *(10.1 - AJAX server switching loads addon fields without page reload, server picker modal with card-based UI for new files, Local file browser with folder navigation/type filtering/search, type-change confirmation warning — PR #1061)*
- [x] Enhance form validation with clear error messages *(10.1 - ColorPicker, IntegrationToggle, LayoutEditor fields)*
- [x] Implement drag-and-drop functionality for template layout *(10.1 - Layout Editor)*
- [x] Add keyboard shortcuts for common actions *(10.1 - Ctrl+S save, Ctrl+Shift+S save & close, Ctrl+Shift+N save & new, Escape cancel)*
- [x] Redesign scripture entry UX *(10.1 - Single autocomplete text input for natural references, unlimited references via junction table, per-reference Bible version, drag-to-reorder, dark theme, Display Defaults tab, configurable separator — PR #1056, Discussion #846)*
- [x] Add studytext to Layout Editor *(10.1 - `dstudytext` element in details context, mod_proclaim query support — PR #1058)*
- [x] Support multiple teachers per sermon *(10.1 - Junction table, repeatable subform, 20+ query files updated, teacher filter, Layout Editor `teachers-list` element, batch loading via `CwmstudyteacherHelper`, auto-migration with duplicate teacher cleanup, DB restore support — PR #1069, Discussion #928)*

### 2.2 Frontend Experience
- [x] Implement responsive design for all templates *(10.1 - Flexbox podcast layout, mobile breakpoints in cwmcore/general/podcast CSS, col-lg→col-12 col-md-6 col-lg responsive grid across 10+ templates — PR #1041)*
- [x] Add AJAX-powered filtering and searching *(10.1 - Progressive enhancement: AJAX fetch with AbortController, search debounce, pagination interception, pushState URL updates, popstate back/forward, loading spinner overlay, graceful fallback to form POST on error — PR #1062)*
- [x] Improve playback experience for audio and video *(10.1 - Fancybox v6 lightbox player with `Fancybox.bind()` for proper slide creation, custom audio overlay handler, error handling — PR #1048)*
- [x] Enhance social sharing capabilities *(10.1 - Dual-mode sharing: Hide (0), AddToAny (1, default), Local/Privacy (2, GDPR safe). Local mode uses direct platform share links (Facebook, X, Email, Copy Link) with zero external requests. GDPR Compliance Mode auto-overrides AddToAny→Local at runtime. Template editor `showon` warnings for AddToAny. Clipboard handler with visual feedback. Backward compatible with legacy `socialnetworking`/`embedshare` values — PR #1125)*
- [x] Implement accessibility improvements (WCAG compliance) *(10.1 - WCAG 2.1 Level A)*
- [x] Optimize page load times for study listings *(10.1 - Template-configurable pagination_style: Standard Pagination (default), Load More Button, Infinite Scroll. Sermons reuse filterAjax endpoint; series get paginateAjax. IntersectionObserver auto-loading, "Showing X of Y" counter, initial count from PHP — PR #1076)*
- [x] Refactor Cwmlisting from `<table>` to semantic `<div>` grid layout *(10.1 - Replaced `<table>` markup with div-based CSS Grid layout, modernized podcast subscribe cards, updated series scroll and sermon filter JS/CSS for new markup — PR #1079)*
- [x] Implement lazy loading for media content *(10.1 - template-lazyload.js with IntersectionObserver patterns)*
- [x] Add print-friendly versions of study content *(10.1 - tmpl=component popup window, proclaim-print.css, text-based scripture passage for print, template-agnostic design — PR #1040)*
- [x] Archived messages display on frontend *(10.1)*
- [x] Fix frontend HTML rendering issues *(10.1 - 11 fixes: malformed `<tr>` separators, missing `<tbody>`, invalid scope attributes, col1-12 typo, teacher title dedup, empty link/wrapper tags, teacher name trimming, inline media styles→CSS, CSS class typo, smart `<p>`→`<div>` auto-upgrade for block content, YouTobe→YouTube DB fix)*
- [ ] Enhance YouTube module with live stream countdown and mini-player *(mod_proclaim_youtube enhancements: (1) **Countdown timer** — show "Live in 2 hours" / "Live in 30 minutes" with real-time decrement using `scheduledStartTime` already returned by CWMAddonYoutube; (2) **Scheduled date display** — "February 28 at 11:05 AM" formatted in visitor's locale below the countdown; (3) **Notify me button** — bell icon that registers a browser Notification API permission request and fires a push notification when the polling detects the stream went live; (4) **Picture-in-Picture mini-player** — when a live video is playing and the user scrolls away, collapse the iframe into a small draggable player anchored to the bottom-right corner (IntersectionObserver on the player wrapper, CSS `position:fixed` overlay with close/expand buttons). Data flow: `scheduledStartTime` is already extracted in `CWMAddonYoutube::fetchLiveVideos()` line 1296 and propagated through `YoutubeHelper::getLiveOrUpcomingVideo()` — pass it to the template as a `data-scheduled-start` attribute for JS countdown logic. Module params: `show_countdown` (radio, default yes), `show_notify_button` (radio, default yes), `enable_mini_player` (radio, default yes). GDPR note: Notification API requires explicit user opt-in, no external tracking involved.)*

## 3. Media Handling Enhancements

### 3.1 Media Processing
- [ ] Implement automatic transcoding for different devices/bandwidths
- [x] Add support for additional video platforms beyond YouTube *(10.1 - Vimeo, Wistia, and Resi.io addons following YouTube pattern, oEmbed API integration, GDPR-compliant iframe embeds — PR #1097, Discussion #845)*
- [ ] Implement progressive loading for large media files
- [x] Add automatic thumbnail generation *(10.1 - WebP + JPEG dual thumbnail generation, batch WebP conversion for existing images, `<picture>` elements with lazy loading — PR #1060; series podcast thumbnails now letterboxed (scale-to-fit + grey fill) instead of cropped — PR #1102)*
- [x] Improve media metadata extraction and display *(10.1 - Metadata and duration fix JS helpers; polymorphic `detectMetadata()` moved from CwmmediafileModel into all 15 server addon classes with oEmbed (Vimeo/Wistia), YouTube Data API, local file detection, and MIME defaults — PR #1121)*
- [ ] Implement video/audio chaptering functionality
- [ ] Add support for subtitles and closed captions
- [ ] Implement audio waveform visualization

### 3.2 Storage and Delivery
- [ ] Add support for CDN integration
- [ ] Implement cloud storage options (AWS S3, Google Cloud Storage)
- [ ] Add adaptive bitrate streaming for video
- [ ] Implement better caching mechanisms for media files
- [ ] Add bandwidth management options
- [x] Optimize media file organization and structure
- [x] Implement media backup and recovery solutions *(10.1 - Cwmbackup with SQL dump, gzip compression, restore functionality)*

## 4. Security Enhancements

### 4.1 Input Validation and Sanitization
- [x] Implement consistent input validation across all forms *(10.1 - URL `type="url"` + `validate="url"`, email `validate="email"`, `filter="int"` on numeric, `filter="trim"` on required text, `filter="string"` on free-text fields)*
- [x] Add server-side validation to complement client-side checks *(10.1 - `check()` overrides on all 9 entity Table classes with `\UnexpectedValueException` for required fields)*
- [x] Sanitize all output to prevent XSS attacks *(10.1 - `$this->escape()`, `Text::_()`, `htmlspecialchars()` used consistently across templates)*
- [x] Implement CSRF protection on all forms *(10.1 - Session token checks and timeout handling added to controllers)*
- [x] Review and enhance SQL query security *(10.1 - All SQL identifiers wrapped with `quoteName()`, prepared statement patterns)*
- [x] Implement content security policy (CSP) *(10.1 - CSP headers via system plugin onAfterRender, configurable enable toggle and extra trusted domains in admin settings, defaults allow self/inline/YouTube/Vimeo)*
- [x] Add rate limiting for form submissions *(10.1 - Session-based POST throttling with configurable max/window in admin settings; XHR batch endpoints exempt to prevent false positives — PR #1065)*

### 4.2 Access Control
- [x] Implement role-based access control for admin functions *(10.1 - `access.xml` defines 11 sections with granular permissions, `authorise()` checks in controllers)*
- [x] Add granular permissions for content management *(10.1 - Per-section permissions for messages, teachers, templates, etc. with asset tracking)*
- [x] Enhance frontend access controls for restricted content *(10.1 - `getAuthorisedViewLevels()` filtering, publish state checks, date-based filtering in site models)*
- [x] Implement audit logging for sensitive operations *(10.1 - Joomla com_actionlogs integration for messages, teachers, servers, podcasts, templates)*
- ~~Add two-factor authentication for admin access~~ *(Joomla core, not component-level)*
- ~~Review and enhance password policies~~ *(Joomla core, not component-level)*
- [x] Implement secure session management *(10.1 - 63 `Session::checkToken()` calls across controllers, `getIdentity()` used everywhere)*
- [x] Implement check-in/checkout record locking *(10.1 - Native Joomla record locking across all 12 entity types with DB columns, toolbar buttons, lock indicators, and `com_checkin` integration — PR #1049)*
- [x] Implement multi-campus content isolation *(10.1 - Location-to-user-group mapping system; all 11 admin list models filter by `getAuthorisedViewLevels()`; non-super-admin users see only their campus's content; setup wizard maps Joomla groups to campus locations; `CwmlocationHelper` provides shared access helper; Smart Search indexes location as taxonomy facet; module supports per-visitor dynamic location filtering — PR #1103)*

## 5. Integration and Extensibility

### 5.1 API Development
- [ ] Develop RESTful API for accessing study content
- [ ] Implement OAuth2 for secure API authentication
- [ ] Create webhooks for important events (new study published, etc.)
- [ ] Document API thoroughly with examples
- [ ] Create SDK for common programming languages
- [ ] Implement rate limiting and throttling for API
- [ ] Add versioning support for API endpoints

### 5.2 Third-party Integrations
- [ ] Develop integration with common church management systems
- [ ] Add support for popular calendar systems
- [ ] Implement integration with email marketing platforms
- [ ] Add support for social media auto-posting
- [x] Create integration with Bible reference APIs *(10.1 - Multi-provider architecture: GetBible, API.Bible, Local providers; two-level config; per-message bible_version; local translation management with download/cache; AJAX frontend version switcher; GDPR annotations — PR #1044)*
- [ ] Implement integration with streaming platforms
- [ ] Add support for payment gateways for donations

## 6. Content Enhancement

### 6.1 Study Presentation
- [ ] Add support for interactive transcripts
- [ ] Implement chaptered video/audio with navigation
- [ ] Add annotation capabilities for study notes
- [ ] Develop presentation mode for live settings
- [x] Add support for multilingual content *(10.1 - Joomla language system integrated, 7+ translations via sync-languages)*
- [x] Implement related studies suggestions *(10.1 - Weighted multi-dimension scoring: series 3pts, teacher 2pts, topic 2pts each, book 1pt each, metakey 1pt each. Responsive Bootstrap 5 card grid, configurable limit 1-20 — PR #1063, Discussion #931)*
- [x] Add Bible verse popup/tooltip functionality *(10.1 - Per-element Layout Editor setting, Bootstrap 5 popover via getPassageXHR AJAX, sessionStorage cache, mobile touch support, keyboard accessible, GDPR compliant — PR #1063)*
- [x] Implement print-to-PDF functionality *(10.1 - Already covered by the existing browser-print mechanism: `tmpl=component&print=1` popup, `proclaim-print.css` (296 lines, WAM-registered as `media="print"`), print-mode scripture text passage, and `$isPrint` branching across all sub-templates. Modern browsers (Chrome, Firefox, Edge, Safari) all offer native "Save as PDF" in the print dialog — no server-side PDF library needed)*
- [x] Add Google structured data (Schema.org JSON-LD) for sermons, series, teachers, and media *(10.1 - Schema.org JSON-LD in frontend page headers: CreativeWork for sermon detail, ItemList for sermons list, Person for teacher detail, CreativeWorkSeries for series detail. Admin toggle (default off), GDPR safe (public metadata only, no tracking/external requests), print mode excluded — PR #1075)*

### 6.2 Analytics and Insights
- [x] Implement view and engagement tracking *(10.1 - hits, plays, downloads fields tracked per media file; AJAX play counting across all player types with per-page deduplication — PR #1052)*
- [x] Add download and sharing analytics *(10.1 - Raw event log + monthly aggregates; play/download events logged in controllers; CSV export from dashboard — PR #1105)*
- [x] Create a reporting dashboard for content performance *(10.1 - cwmanalytics view: date presets, campus filter, KPI cards, Chart.js charts, browser/OS/language/UTM tables, CSV export — PR #1105)*
- [ ] Add heat mapping for video engagement
- [ ] Implement user feedback mechanisms
- [x] Add export functionality for analytics data *(10.1 - CSV export from analytics dashboard — PR #1105; printable pastor-ready report with KPI summaries, clean tables, site branding — PR #1114, Discussion #848)*
- [ ] Implement automated insights and recommendations

## 7. Testing and Quality Assurance

### 7.1 Automated Testing
- [x] Implement unit testing for core functionality *(10.1 - PHPUnit + Jest)*
- [x] Add integration tests for key workflows *(10.1 - 76 integration tests: Table check() validation, Cwmthumbnail helper logic, Cwmstats caching — PR #1039)*
- [x] Implement end-to-end testing for critical user journeys *(10.1 - Playwright 1.58.2 E2E suite: 4 projects (admin/site × Joomla 5/Joomla 6), browser-based auth with storageState, 7 spec files covering admin dashboard/messages/teachers/series/templates + site listing/detail; 29 passing smoke tests — PR #1104)*
- [x] Set up continuous integration pipeline *(10.1 - GitHub Actions CI workflow: PHP 8.3 lint+PHPUnit, Node 20 Jest, runs on push/PR to development and 10.x)*
- [x] Add code coverage reporting *(10.1 - Jest coverage)*
- [x] Implement static code analysis *(10.1 - PHP CS Fixer, JSHint)*
- [ ] Create performance benchmarking tests

### 7.2 Manual Testing Procedures
- [ ] Develop comprehensive test plans
- [ ] Create user acceptance testing protocols
- [ ] Implement regression testing procedures
- [x] Add cross-browser compatibility testing *(10.1 - Playwright E2E suite runs 4 projects: admin/site × Joomla 5/Joomla 6, covering Chrome — PR #1104)*
- [x] Implement mobile device testing strategy *(10.1 - Playwright supports viewport-based mobile testing; Proclaim templates use Bootstrap 5 responsive grid — PR #1104)*
- [ ] Create accessibility testing procedures
- [ ] Develop security testing protocols

## 8. Documentation and Support

### 8.1 User Documentation
- [x] Create step-by-step getting started guide *(10.1 - 12-step Joomla Guided Tour: CPanel→Teachers→Series→Messages→Templates→Menu Item, post-install message trigger — PR #1042)*
- [x] Develop comprehensive admin manual *(10.1 - 28 wiki help pages covering all admin views, migrated from local HTML to GitHub wiki — PR #1134)*
- [x] Add context-sensitive help throughout the interface *(10.1 - GitHub wiki help via helpURL param with {keyref} substitution, ToolbarHelper::help() on every view — PR #1134)*
- [ ] Create video tutorials for common tasks
- [x] Develop template customization guide *(10.1 - Template-Customization-Guide.md wiki page: Layout Editor, template code files, variables, settings, best practices)*
- [x] Create troubleshooting and FAQ documentation *(10.1 - Troubleshooting-FAQ.md wiki page: Installation, templates, media, backup, performance, common errors)*
- [x] Implement searchable knowledge base *(GitHub Wiki has built-in full-text search — no additional implementation needed)*

### 8.2 Developer Resources
- [x] Document code architecture and patterns *(10.1 - CLAUDE.md with directory structure, MVC patterns, custom fields, layout editor architecture)*
- [ ] Create plugin development guide
- [ ] Add inline code documentation *(Partial - PHPDoc blocks on main classes, some gaps)*
- [x] Develop contribution guidelines *(10.1 - CONTRIBUTING.md: PSR-12, Joomla 4+ APIs, branch strategy, PR process, testing — PR #1043)*
- [ ] Create example extensions
- [x] Document database schema *(10.1 - Comprehensive Database-Schema.md wiki page: 15 tables, ER diagram, all columns/indexes/relationships/Table class mappings)*
- [ ] Provide API reference documentation

## 9. Performance Optimization

### 9.1 Frontend Performance
- [x] Optimize CSS and JavaScript loading *(10.1 - All legacy addScript/addStyleSheet/addScriptDeclaration/addStyleDeclaration calls migrated to WAM; dead jQuery/MooTools/plupload views removed — PR #1043, PR #1057)*
- [x] Implement asset bundling and minification *(10.1 - Rollup + Terser build pipeline, 26 minified JS/CSS files; PR #1108: source assets consolidated into `build/media_source/`, generated `media/` gitignored, `npm run build` regenerates all JS/CSS/images/vendor from scratch)*
- [x] Add lazy loading for images and media *(10.1 - template-lazyload.js with IntersectionObserver, LayoutEditorField lazy="true", `<picture>` elements with `loading="lazy"` and width/height on all frontend images — PR #1060)*
- [x] Optimize database queries for frontend pages *(10.1 - quoteName() refactoring, proper query builder usage; fixed Cartesian product from double mediafiles JOIN in 3 models (CwmsermonsModel, CwmseriesdisplayModel, CwmseriespodcastdisplayModel) — replaced with batch-load pattern, fixed search SQL precedence bug — PR #1124)*
- [x] Implement caching for frequently accessed content *(10.1 - Persistent L2 cross-request cache: Cwmstats stat methods 15min TTL, CwmsermonsModel filter dropdowns 1hr TTL, all user-aware cache keys — PR #1099)*
- [x] Reduce server response time *(10.1 - UNION query for book scoring, SQL LIKE for metakey matching instead of PHP-side params deserialization, static cache for Bible translations query, Joomla menu API cache for menu item lookup — PR #1066)*
- [x] Optimize critical rendering path *(10.1 - Print CSS: `media="print"` + minified; podcast audio: extracted to WAM-deferred `podcast-audio.es6.js` with `Joomla.Text._()` + `Text::script()`; list template `<style>` tags → `addInlineStyle()`; podcast validation `<script>` → `addInlineScript()` — PR #1100)*

### 9.2 Backend Performance
- [ ] Optimize admin interface loading times
- [x] Implement caching for admin dashboard data *(10.1 - Cwmstats dashboard stats cached with 15min TTL via Joomla CallbackController, user-aware cache keys for multi-campus isolation — PR #1099)*
- [x] Optimize database queries for admin operations *(10.1 - quoteName() refactoring, prepared statements)*
- [x] Add pagination for large data sets *(10.1 - ListModel pagination across all list views)*
- [ ] Implement asynchronous processing for time-consuming tasks
- [ ] Optimize media processing operations
- [ ] Implement database query logging and optimization

## 10. Migration and Legacy Support

### 9.3 Content Workflow
- [x] Implement bulk import for messages from CSV/spreadsheet *(10.1 - CSV Import tab in admin center with client-side parsing, column auto-detection, preview with correctable mappings, auto-create entities, AJAX batch processing with progress bar, import report with auto-created entity links — PR #1071, Discussion #842)*
- [x] Add scheduled auto-archive for messages *(10.1 - Joomla Task Scheduler plugin with configurable age threshold, archives published messages past cutoff — PR #1045)*
- [x] Add scheduled publishing for messages and series *(10.1 - `proclaim.publish` Joomla Scheduler task auto-publishes/unpublishes both messages and series based on publish_up/publish_down dates; series publish dates with cascading date window filtering on messages like Joomla categories; configurable expired-content action: unpublish or archive — Discussion #935)*
- [ ] Implement multi-site content synchronization *(Discussion #927 - share sermon libraries across Joomla installations)*

### 10.1 Migration Bridge Package
- [x] Create a lightweight install package that unpublishes all Proclaim 9.x plugins/modules *(10.1 - `file` type extension in `build/migration-bridge/`, disables 12 legacy BibleStudy/Proclaim 9.x plugins and modules via `#__extensions` `enabled=0`, PHP 5.6–8.2+ compatible for Joomla 3 sites, build with `composer build:bridge`)*

### 10.2 Database Migration
- [x] Support restoring 9.x backup files with full migration to 10.x schema *(10.1 - Scripture junction population from legacy flat columns, template filter param renames to `l`-prefixed names, `media/com_biblestudy/` → `media/com_proclaim/` path rewriting in template and mediafile params, `listheadertype`/`scripture_separator` defaults, color format `0x` → `#` conversion — all run in both legacy and AJAX restore paths. Tested with v9.2.8 production backup.)*
- [x] Add migration wizard for direct 9.x database upgrade (without backup/restore) *(10.1 - Conditional admin center tab with 6-step AJAX wizard: backup, INI→JSON params, schema migration via DatabaseModel::fix(), 11 data fix sub-steps, asset rebuild, verification with 9.x artifact cleanup. System plugin persistent warning banner + install script one-time warning. Requires >= 9.2.0. — PR #1074)*
- [x] Add migration status/progress UI for long-running migrations *(10.1 - AJAX progress bar with step indicators, cancel support, beforeunload navigation guard, per-step error reporting — PR #1074)*
- [ ] Create documentation for manual migration path (9.x → 10.x)

### 10.3 Backward Compatibility Review
- [x] Review and test all B/C breaks documented in [Backward-Compatibility-Breaks-10.1](Backward-Compatibility-Breaks-10.1) *(10.1 - 73-test PHPUnit suite for CwmtemplatemigrationHelper: all 11 new 10.1.0 defaults, 14 param renames (incl. 6 typo fixes), 7 color conversions (0x→#), path replacement (com_biblestudy→com_proclaim), rowspan image migration, full migrateFromVersion() flow. Registry stub enhanced with toString()/remove()/JSON_UNESCAPED_SLASHES. — 2026-02-19)*

### 10.4 Legacy Format Support (NOT PLANNED)
The following legacy database formats are **unsupported** and cannot be directly imported:

| Version | Era | Reason |
|---------|-----|--------|
| 6.0.x and earlier | 2011 | Schema too different, embedded media in studies table |
| 6.1.x - 6.2.x | 2011 | Uses `#__bsms_schemaversion` table, INI params format |
| 7.0.x - 7.1.x | 2011-2012 | Major schema differences, removed tables |

**Recommended migration path for legacy databases:**
1. Install Proclaim 9.2.8 on Joomla 3.x
2. Import/restore the old database backup
3. Run the 9.x migration (handles 6.0.8+ automatically)
4. Export using 9.x backup function
5. Import into Proclaim 10.x on Joomla 5/6

---

## 11. Community and Ecosystem

### 11.1 Community Building
- [x] Create developer community forum *(GitHub Discussions already serves this purpose — no separate forum needed)*
- [x] Implement contribution recognition system *(GitHub contributor graphs, PR history, and release notes credit contributors automatically)*
- [ ] Develop plugin marketplace
- [ ] Create showcase for church implementations
- [x] Implement regular community feedback mechanisms *(GitHub Issues and Discussions provide structured feedback channels)*
- ~~Organize virtual meetups or conferences~~ *(Organizational, not a development task)*
- ~~Develop mentorship program for new contributors~~ *(Organizational, not a development task)*

### 11.2 Ecosystem Expansion
- [ ] Create template marketplace
- [ ] Develop plugin extension framework
- [ ] Implement theme customization system
- [ ] Create integration marketplace
- [ ] Develop certification program for developers
- [x] Implement translation contribution system *(10.1 - `composer sync-languages` / `sync-languages-force` pipeline: extracts EN-GB strings, machine-translates 7 languages (cs-CZ, de-DE, es-ES, hu-HU, nl-NL, no-NO), contributors submit PRs to language files)*
- [ ] Create educational resources for developers