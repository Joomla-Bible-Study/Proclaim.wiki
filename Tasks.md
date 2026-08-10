# Proclaim Improvement Tasks

This document contains actionable improvement tasks for the Proclaim Joomla component. Each task is organized by category with checkboxes for tracking progress.

For project requirements and goals, see [Requirements](Requirements).
For implementation strategy and phasing, see [Plan](Plan).
For detailed 10.1.0 implementation notes, see [What's New v10.1](What's-New-v10.1) and the [Developer Changelog](What's-New-v10.1-Developer-Changelog).

---

## 1. Technical Foundation Modernization

### 1.1 Codebase Restructuring
- [x] Audit and refactor code to fully utilize PHP 8.3+ features *(10.1)*
- [x] Implement consistent PSR-12 coding standards throughout the codebase *(10.1)*
- [x] Complete migration to Joomla 5/6 MVC pattern for remaining legacy code *(10.1)*
- [x] Implement proper namespacing for all classes following Joomla 4 conventions *(10.1)*
- [x] Remove deprecated Joomla API calls and replace with current equivalents *(10.1)*
- [x] Refactor JavaScript code to use ES6+ features and best practices *(10.1)*
- [x] Implement dependency injection where appropriate to improve testability *(10.1)*
- [x] Reduce technical debt by eliminating redundant or duplicate code *(10.1)*
- [x] Joomla 6 compatibility updates *(10.1/10.2 — all deprecated APIs removed, PSR-7 HTTP, DatabaseInterface, modern session/identity, SubscriberInterface plugin. Audited 10.2: no remaining J6 incompatibilities found)*
- [x] Dependency maintenance — drop unused runtime deps (php-diff, phar-stream-wrapper), upgrade phan v6 and intl-tel-input v29, patch/minor composer bumps *(10.3.3 — PR #1258)*; bump YouTube addon `google/apiclient` to v2.19.3 (refresh-path smoke-tested on j5-dev) *(PR #1259)* — closed vendor-check issue #1221

### 1.2 Database Optimization
- [x] Review and optimize database schema for performance *(10.1)*
- [x] Implement indexing strategy for frequently queried fields *(10.1)*
- [x] Refactor complex queries for better performance *(10.1)*
- [x] Implement query caching where appropriate *(10.1)*
- [x] Add database update scripts for smooth version transitions *(10.1)*
- [x] Normalize database tables where needed to reduce redundancy *(10.1)*
- [x] Implement prepared statements for all database queries *(10.1)*

## 2. User Experience Enhancements

### 2.1 Admin Interface Improvements
- [x] Redesign admin dashboard with key metrics and shortcuts *(10.1)*
- [x] Implement batch processing for common tasks *(10.1)*
- [x] Add inline help and tooltips for complex features *(10.1)*
- [x] Organize admin settings into logical grouped panels *(10.1)*
- [x] Create wizard-style interfaces for complex setup processes *(10.1)*
- [x] Improve media management interface *(10.1)*
- [x] Improve media file server selection UX *(10.1)*
- [x] Improve media file creation UX *(10.1)*
- [x] Add guided New Message Wizard for step-by-step sermon creation (title → teacher → series → scripture → media → description) *(shipped — `admin/tmpl/cwmmessage/wizard.php`, six steps, reached from the **Quick Create** toolbar button on the Sermons list and from the setup wizard)*
- [x] Redesign landing page with 3 selectable styles (Card Grid, Hero Sections, Dashboard) and data/presentation separation *(10.3 — [#1156](https://github.com/Joomla-Bible-Study/Proclaim/issues/1156)). All three ship as `site/layouts/landing/{cards,dashboard,hero}`, selected by the `landing_style` template field, which defaults to `hero`*
- [x] Improve multiple teachers subform UX with search/autocomplete instead of dropdown-per-row *(10.3 — `TeacherListField::setup()` honours `searchable="true"` by switching to the `joomla.form.field.list-fancy-select` layout, so each row is a Choices.js type-to-filter select rather than a native dropdown. `teacher_row.xml` and `playlist.xml` both request it. Rows added at runtime pick it up on their own — the fancy select is a custom element, and it upgrades when `joomla-field-subform` inserts the new row)*
- [x] Enhance form validation with clear error messages *(10.1)*
- [x] Implement drag-and-drop functionality for template layout *(10.1)*
- [x] Add keyboard shortcuts for common actions *(10.1)*
- [x] Redesign scripture entry UX *(10.1)*
- [x] Add studytext to Layout Editor *(10.1)*
- [x] Support multiple teachers per sermon *(10.1)*

### 2.2 Frontend Experience
- [x] Implement responsive design for all templates *(10.1)*
- [x] Add AJAX-powered filtering and searching *(10.1)*
- [x] Improve playback experience for audio and video *(10.1)*
- [x] Enhance social sharing capabilities *(10.1)*
- [x] Implement accessibility improvements (WCAG compliance) *(10.1)*
- [x] Optimize page load times for study listings *(10.1)*
- [x] Refactor Cwmlisting from `<table>` to semantic `<div>` grid layout *(10.1)*
- [x] Implement lazy loading for media content *(10.1)*
- [x] Add print-friendly versions of study content *(10.1)*
- [x] Archived messages display on frontend *(10.1)*
- [x] Fix frontend HTML rendering issues *(10.1)*
- [x] Enhance YouTube module with live stream countdown and mini-player *(10.1)*

## 3. Media Handling Enhancements

### 3.1 Media Processing
- ~~Implement automatic transcoding for different devices/bandwidths~~ *(Deferred — external platforms handle this natively; [Discussion #1142](https://github.com/Joomla-Bible-Study/Proclaim/discussions/1142))*
- [x] Add support for additional video platforms beyond YouTube *(10.1)*
- ~~Implement progressive loading for large media files~~ *(Not needed — HTML5 audio/video handles this natively; streaming platforms manage their own delivery)*
- [x] Add automatic thumbnail generation *(10.1)*
- [x] Improve media metadata extraction and display *(10.1)*
- [x] Implement video/audio chaptering functionality *(10.2 — PR #1142: chapter markers subform, clickable chapter list, HTML5+YouTube seek, import from YouTube descriptions)*
- [x] Add support for subtitles and closed captions *(10.2 — PR #1142: subtitle tracks subform, native `<track>` elements, YouTube OAuth caption download as VTT)*
- [x] Playlist sync + OAuth write-back — import channel playlists as first-class Proclaim entities, reconcile their videos against existing media (no duplicates), scheduled re-sync with a no-clobber conflict gate, a Browse Playlists picker, a platform-neutral capability contract (YouTube + Vimeo Showcases), and bidirectional OAuth write-back: locally-edited **titles and descriptions** plus series-driven and per-media **membership** pushed back to the platform. Each media file gets a searchable multi-select "Choose Playlist(s)" field (auto-filled from the Message's Series on new files), and an optional setting removes de-selected videos from the remote playlist too *(10.3.3 — #1273, PRs [#1282](https://github.com/Joomla-Bible-Study/Proclaim/pull/1282)–[#1293](https://github.com/Joomla-Bible-Study/Proclaim/pull/1293))*
- ~~Implement audio waveform visualization~~ *(Low ROI — requires FFmpeg backend + waveform library; niche benefit for self-hosted audio only)*

### 3.2 Storage and Delivery
- ~~Add support for CDN integration~~ *(Outside scope — Cloudflare/server-level proxies handle this; platform addons already use their own CDNs)*
- ~~Implement cloud storage options (AWS S3, Google Cloud Storage)~~ *(Outside scope — churches should use platform addons (YouTube, Vimeo, SoundCloud) or hosting provider storage; S3 SDK adds heavy maintenance for niche benefit)*
- ~~Add adaptive bitrate streaming for video~~ *(Outside scope — YouTube/Vimeo/Wistia handle this natively; self-hosted ABR requires FFmpeg transcoding infrastructure)*
- [x] Implement better caching mechanisms for media files *(10.1/10.2 — multi-level caching: Cwmstats 15min TTL, dropdowns 1hr TTL, user-aware cache keys, query caching, YouTube quota file cache)*
- ~~Add bandwidth management options~~ *(Outside scope — hosting/CDN concern, not controllable from a CMS component)*
- [x] Optimize media file organization and structure *(10.1)*
- [x] Implement media backup and recovery solutions *(10.1)*

## 4. Security Enhancements

### 4.1 Input Validation and Sanitization
- [x] Implement consistent input validation across all forms *(10.1)*
- [x] Add server-side validation to complement client-side checks *(10.1)*
- [x] Sanitize all output to prevent XSS attacks *(10.1)*
- [x] Implement CSRF protection on all forms *(10.1)*
- [x] Review and enhance SQL query security *(10.1)*
- [x] Implement content security policy (CSP) *(10.1)*
- [x] Protect public forms against automated submission *(the comment form runs Joomla's captcha plugins — `site/src/View/Cwmsermon/HtmlView.php` resolves the site's configured captcha and the template honours it. Rewritten 2026-08-10: this was recorded as "rate limiting for form submissions", and no rate limiting exists. Captcha is a different control, and true rate limiting is the web-server/WAF concern described in 5.1)*

### 4.2 Access Control
- [x] Implement role-based access control for admin functions *(10.1)*
- [x] Add granular permissions for content management *(10.1)*
- [x] Enhance frontend access controls for restricted content *(10.1)*
- [x] Implement audit logging for sensitive operations *(10.1)*
- ~~Add two-factor authentication for admin access~~ *(Joomla core, not component-level)*
- ~~Review and enhance password policies~~ *(Joomla core, not component-level)*
- [x] Implement secure session management *(10.1)*
- [x] Implement check-in/checkout record locking *(10.1)*
- [x] Implement multi-campus content isolation *(10.1)*

## 5. Integration and Extensibility

### 5.1 API Development
- [x] Develop RESTful API for accessing study content *(10.3.0 built it; 10.3.4 made it work — packaging defects meant every endpoint 404'd until then (#1309, #1310). Now 12 resources: sermons, teachers, series, podcasts, media, topics, locations, study types, plus read-only playlists, comments, servers, templates)*
- [x] Document API thoroughly with examples *(10.3.4 — [REST API](REST-API): endpoints, field lists, filters, the two permissions that both default to Super Users, least-privilege setup, and what the API will never return)*
- [x] Add versioning support for API endpoints *(routes are namespaced `v1/proclaim/*` from the outset)*
- [ ] Implement OAuth2 for secure API authentication *(Joomla API tokens cover the current need; OAuth2 only matters for third-party apps acting on a user's behalf)*
- [ ] Create webhooks for important events (new study published, etc.)
- [ ] Create SDK for common programming languages
- [ ] Implement rate limiting and throttling for API *(conventionally handled at the web server or WAF — Joomla provides none)*

### 5.2 Third-party Integrations
- ~~Develop integration with common church management systems~~ *(Deferred — no standard API exists across ChMS platforms; REST API (scaffolded) will enable custom integrations)*
- ~~Add support for popular calendar systems~~ *(Outside scope — Joomla calendar extensions handle this; sermons aren't calendar events)*
- ~~Implement integration with email marketing platforms~~ *(Outside scope — Joomla newsletter extensions like AcyMailing handle this)*
- ~~Add support for social media auto-posting~~ *(Outside scope — Joomla social sharing extensions and platform APIs handle this; Proclaim has manual social sharing)*
- [x] Create integration with Bible reference APIs *(10.1)*
- [x] Implement integration with streaming platforms *(10.2 — YouTube OAuth 2.0 write operations: sync descriptions, import chapters, download captions)*
- ~~Add support for payment gateways for donations~~ *(Outside scope — payment processing belongs in dedicated extensions like VirtueMart or Joomla donation plugins)*

## 6. Content Enhancement

### 6.1 Study Presentation
- [x] Add support for interactive transcripts *(10.2 — PR #1148: VTT-powered transcript panel with click-to-seek, active cue highlighting, search/filter, auto-scroll)*
- [x] Implement chaptered video/audio with navigation *(10.2 — PR #1142)*
- [ ] Add annotation capabilities for study notes
- [ ] Develop presentation mode for live settings
- [x] Add support for multilingual content *(10.1)*
- [x] Implement related studies suggestions *(10.1)*
- [x] Add Bible verse popup/tooltip functionality *(10.1)*
- [x] Implement print-to-PDF functionality *(10.1)*
- [x] Add Google structured data (Schema.org JSON-LD) *(10.1)*

### 6.2 Analytics and Insights
- [x] Implement view and engagement tracking *(10.1)*
- [x] Add download and sharing analytics *(10.1)*
- [x] Create a reporting dashboard for content performance *(10.1)*
- ~~Add heat mapping for video engagement~~ *(Outside scope — requires custom video player integration; YouTube/Vimeo provide their own analytics)*
- ~~Implement user feedback mechanisms~~ *(Outside scope — Joomla extensions like JComments or external services handle this better)*
- [x] Add export functionality for analytics data *(10.1)*
- ~~Implement automated insights and recommendations~~ *(Deferred — AI Assist already provides content suggestions; automated analytics insights are low ROI)*

## 7. Testing and Quality Assurance

### 7.1 Automated Testing
- [x] Implement unit testing for core functionality *(10.1)*
- [x] Add integration tests for key workflows *(10.1)*
- [x] Implement end-to-end testing for critical user journeys *(10.1)*
- [x] Set up continuous integration pipeline *(10.1)*
- [x] Add code coverage reporting *(10.1)*
- [x] Implement static code analysis *(10.1)*
- [x] Create performance benchmarking tests *(10.2 — database query audit with LIMIT optimizations; Joomla debug plugin provides per-page query profiling)*
- [x] Check that a released build actually renders, not only that it installs *(10.5.8 — [#1701](https://github.com/Joomla-Bible-Study/Proclaim/issues/1701)). The release gate stopped at the install boundary, so 10.5.7's two render-path bugs — a landing page whose Books section died on MySQL, and podcast titles printing a raw language key — would both have passed it, since both returned HTTP 200. `composer test:install` now seeds site menu items and fetches them back, asserting no error markers, no unresolved language keys, and that the Books section names the book the seeded study cites*

### 7.2 Manual Testing Procedures
- [x] Develop comprehensive test plans *(10.1/10.2 — PHPUnit unit + integration suites, Jest with jsdom, and a Playwright E2E suite across J5/J6 including an @a11y scan of every view. Counted 2026-08-10: PHPUnit runs **2,133 tests / 7,182 assertions** (1,110 test methods across 177 files, expanded by data providers), and Jest has 180 cases across 17 suites. The previous figures — 523 PHPUnit, 246 Jest — were wrong in both directions and are the reason this note now carries the date it was counted)*
- [x] Create user acceptance testing protocols *(10.1 — Playwright E2E smoke tests cover critical user journeys)*
- [x] Implement regression testing procedures *(10.1/10.2 — full test suite runs before every merge; lint + syntax + unit + integration)*
- [x] Add cross-browser compatibility testing *(10.1)*
- [x] Implement mobile device testing strategy *(10.1)*
- [x] Create accessibility testing procedures *(10.1/10.2 — WCAG AA compliance audit, aria attributes, keyboard nav, color contrast; CodeQL security scanning)*
- [x] Develop security testing protocols *(10.1/10.2 — CodeQL automated scanning, 4-area code quality scan, XSS/SQL injection/CSRF prevention verified)*

## 8. Documentation and Support

### 8.1 User Documentation
- [x] Create step-by-step getting started guide *(10.1)*
- [x] Develop comprehensive admin manual *(10.1)*
- [x] Add context-sensitive help throughout the interface *(10.1)*
- [ ] Create video tutorials for common tasks
- [x] Develop template customization guide *(10.1)*
- [x] Create troubleshooting and FAQ documentation *(10.1)*
- [x] Implement searchable knowledge base *(10.1)*

### 8.2 Developer Resources
- [x] Document code architecture and patterns *(10.1)*
- ~~Create plugin development guide~~ *(No public plugin API — internal addon system, not needed)*
- [x] Add inline code documentation *(10.2 — verified 100% PHPDoc coverage on all public/protected methods)*
- [x] Develop contribution guidelines *(10.1)*
- [ ] Create example extensions
- [x] Document database schema *(10.1)*
- [x] Provide API reference documentation *(the [REST API](REST-API) page documents endpoints, pagination, filtering, CORS, response format, writes and foreign keys; [Location API Reference](Location-API-Reference) covers the multi-campus calls)*
- [x] Close release-process wiki gap — `cwm-release` never updated the wiki, so the Home.md version table drifted 3 releases behind. Added `composer release:wiki` (`build/sync-wiki-version.sh`) as the post-release step that syncs the version table from the latest tag + versions.json *(10.3.3 — PR #1260)*. Note: `What's-New-vX.md` doc creation is still manual.

## 9. Performance Optimization

### 9.1 Frontend Performance
- [x] Optimize CSS and JavaScript loading *(10.1)*
- [x] Implement asset bundling and minification *(10.1)*
- [x] Add lazy loading for images and media *(10.1)*
- [x] Optimize database queries for frontend pages *(10.1)*
- [x] Implement caching for frequently accessed content *(10.1)*
- [x] Reduce server response time *(10.1)*
- [x] Optimize critical rendering path *(10.1)*

### 9.2 Backend Performance
- [x] Optimize admin interface loading times *(10.2 — PR #1138)*
- [x] Implement caching for admin dashboard data *(10.1)*
- [x] Optimize database queries for admin operations *(10.1)*
- [x] Add pagination for large data sets *(10.1)*
- [x] Implement asynchronous processing for time-consuming tasks *(10.2 — PR #1140: chunked export, async post-restore steps)*
- [x] Optimize media processing operations *(10.2 — PR #1141: skip redundant API calls, HEAD timeouts, streaming platform skip, per-request cache)*
- [x] Implement database query logging and optimization *(10.2 — Joomla's built-in debug plugin handles query logging; audited all queries: added SQL LIMIT to 7 landing page queries, narrowed SELECT * in getOtherlinks, capped chapter fallback query. Multi-join queries already optimized with scalar subqueries and batch loading.)*

## 10. Migration and Legacy Support

### 10.1 Content Workflow
- [x] Implement bulk import for messages from CSV/spreadsheet *(10.1)*
- [x] Add scheduled auto-archive for messages *(10.1)*
- [x] Add scheduled publishing for messages and series *(10.1)*
- [ ] Implement multi-site content synchronization *(Discussion #927)*

### 10.2 Migration Bridge Package
- [x] Create a lightweight install package that unpublishes all Proclaim 9.x plugins/modules *(10.1)*
- [x] `pkg_proclaim` unified installer (bundles `lib_cwmscripture` + `plg_content_scripturelinks` + `com_proclaim`) *(PR #1192, 10.3; clean-install verification closed by PR #1365 — `verify-scripture-install.php` asserts tables, seed data and plugin auto-enable inside `composer test:install`, and CI runs the same against a from-nothing Joomla nightly. Full `composer test:release` — clean install, upgrade and e2e — passed end to end for the first time at 10.5.6)*

### 10.3 Database Migration
- [x] Support restoring 9.x backup files with full migration to 10.x schema *(10.1)*
- [x] Add migration wizard for direct 9.x database upgrade *(10.1)*
- [x] Add migration status/progress UI for long-running migrations *(10.1)*
- [x] Create documentation for manual migration path (9.x → 10.x) *(10.2)*

### 10.4 Backward Compatibility Review
- [x] Review and test all B/C breaks documented in [Backward-Compatibility-Breaks-10.1](Backward-Compatibility-Breaks-10.1) *(10.1)*

### 10.5 Legacy Format Support (NOT PLANNED)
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
- [x] Create developer community forum *(10.1)*
- [x] Implement contribution recognition system *(10.1)*
- [ ] Develop plugin marketplace
- [ ] Create showcase for church implementations
- [x] Implement regular community feedback mechanisms *(10.1)*
- ~~Organize virtual meetups or conferences~~ *(Organizational, not a development task)*
- ~~Develop mentorship program for new contributors~~ *(Organizational, not a development task)*

### 11.2 Ecosystem Expansion
- [ ] Create template marketplace
- [ ] Develop plugin extension framework
- [ ] Implement theme customization system
- [ ] Create integration marketplace
- [ ] Develop certification program for developers
- [x] Implement translation contribution system *(10.1)*
- [ ] Create educational resources for developers