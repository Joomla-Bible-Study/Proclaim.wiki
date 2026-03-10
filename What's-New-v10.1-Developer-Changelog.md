Technical and code-level changes in Proclaim 10.1. For user-facing features, see [What's New v10.1](What's-New-v10.1).

---

## Deprecated API Removal

Complete removal of all deprecated Joomla API patterns. Replaced `getError()`/`setError()` with exceptions, `$this->_db`/`getDbo()` with `getDatabase()`, `jimport()` and legacy input/session calls with modern equivalents. All SQL identifiers wrapped with `quoteName()`. Removed Joomla 3 markup (Bootstrap 2/3 classes, `getLabel`/`getInput` → `renderField()`). ([#1035](https://github.com/Joomla-Bible-Study/Proclaim/pull/1035), [#1036](https://github.com/Joomla-Bible-Study/Proclaim/pull/1036))

## Modern JavaScript (jQuery Removal & WAM Migration)

Complete migration from jQuery to vanilla JavaScript. Removed dead jQuery/MooTools/plupload views (Cwmdir, Cwmupload, Cwmsqueezebox, PluploadField). All `addScript`/`addStyleSheet`/`addScriptDeclaration` calls migrated to WebAssetManager. Removed deprecated HTMLHelper behaviors (`dropdown.init`, `behavior.multiselect`, `formbehavior.chosen`, `behavior.framework`). ([#1057](https://github.com/Joomla-Bible-Study/Proclaim/pull/1057))

## Joomla 5/6 Compatibility

Migrated `$app->input` → `$app->getInput()` across all files. Replaced `$user->get('id')`/`$user->get('guest')` with direct property access. Replaced `$this->_rules` with `$this->getRules()` in Table classes. Replaced `Table::getInstance('Extension')` and `BaseDatabaseModel::getInstance()` with MVCFactory patterns. Removed direct `$_POST` access. Modern session handling via `getIdentity()`. ([#1022](https://github.com/Joomla-Bible-Study/Proclaim/pull/1022)–[#1061](https://github.com/Joomla-Bible-Study/Proclaim/pull/1061))

## PHP 8.3 Modernization

All methods have explicit return types. Class properties use PHP 8.3 typed declarations. Typed constants. `#[\Override]` attributes on all overriding methods. Modern syntax including match expressions.

## Code Quality

Full PSR-12 compliance via PHP CS Fixer. 523 PHPUnit tests / 1,138 assertions + 200 Jest tests. Replaced direct Model and Table instantiation with MVCFactory patterns. CSRF token checks and session timeout handling on all controllers. Zero deprecated Joomla API calls remaining. All SQL identifiers properly quoted. ([#1037](https://github.com/Joomla-Bible-Study/Proclaim/pull/1037))

## Playwright E2E Test Suite

29 smoke tests across 4 projects (Admin/Site x Joomla 5/6) covering 7 spec files. Browser-based auth with `storageState`, two-layer config (`build.dist.properties` for defaults, `build.properties` for local overrides). 4 npm scripts: `test:e2e`, `test:e2e:ui`, `test:e2e:headed`, `test:e2e:report`. ([#1104](https://github.com/Joomla-Bible-Study/Proclaim/pull/1104))

## Backward Compatibility Verification Test Suite

73-test PHPUnit suite verifying the 10.0.x → 10.1.0 upgrade migration path. Covers 11 new default params, 14 param renames (including 6 typo fixes), 7 color conversion fields, and `media/com_biblestudy/` → `media/com_proclaim/` path mapping. Tests rename logic, color conversion, path conversion, apply-if-missing, rowspan image migration, and version filtering.

## JavaScript Linting Migration: JSHint → ESLint 10

Full retirement of JSHint in favor of ESLint 10 with native flat config (`defineConfig` + `js.configs.recommended`). 4 npm packages removed. 116 code quality issues fixed across 46 JS source files. 145 test-file issues fixed. `npm run lint:js` now covers source, test, and E2E files. All 150 Jest tests passing with 0 errors, 0 warnings. ([#1106](https://github.com/Joomla-Bible-Study/Proclaim/pull/1106), [#1107](https://github.com/Joomla-Bible-Study/Proclaim/pull/1107))

## Build Pipeline: Source Assets Consolidated

Adopts the Joomla CMS pattern — source files in `build/media_source/`, `media/` output gitignored, `npm run build` generates everything. Moved 13 CSS source files, 83 images, and vendor libraries (chart.js, fancybox, intl-tel-input) out of `media/`. Added `build-assets.js` and rewrote `build-css.js`. Sortable added as proper npm dependency. Eliminated ~18,000 committed generated files. ([#1108](https://github.com/Joomla-Bible-Study/Proclaim/pull/1108))

## Addon-Owned Rendering & Metadata Detection

Moved frontend player rendering from hardcoded `Cwmmedia.php` blocks into per-addon classes with 42 embed option form fields across 7 platforms and a `resolveForUrl()` dispatcher. Separately, moved `autoDetectMetadata()` from `CwmmediafileModel` into per-addon `detectMetadata()` overrides — oEmbed for Vimeo/Wistia, YouTube Data API, `filesize()`/FFprobe for local files. 240 lines removed from the model. ([#1119](https://github.com/Joomla-Bible-Study/Proclaim/pull/1119), [#1121](https://github.com/Joomla-Bible-Study/Proclaim/pull/1121))

## DatabaseInterface Migration

280 `get('DatabaseDriver')` container lookups replaced with `get(DatabaseInterface::class)` across 98 files — the Joomla 6 recommended DI pattern. Removed all `use DatabaseDriver` imports except 2 files using the static `DatabaseDriver::splitSql()` utility. ([#1121](https://github.com/Joomla-Bible-Study/Proclaim/pull/1121))

## Site Model & HtmlView Optimization

Bug-fix and cleanup pass across 25 site-side files removing ~300 net lines of code. Fixed Cartesian product double-JOIN in 3 models that inflated play/download counts. Fixed `CwmlandingpageModel` input bug, `CwmsermonModel` media JOIN, fatal `_displayPagebrake` call, and undefined variable. Extracted `addParamFilter`/`addTeacherFilter`/`addBookFilter` helpers replacing 14 copy-paste filter blocks (~280 → ~60 lines). Extracted `enrichStudies()` in `Cwmpagebuilder`. ([#1124](https://github.com/Joomla-Bible-Study/Proclaim/pull/1124))

## Module Query Consolidation

`mod_proclaim` now delegates to `CwmsermonsModel` via `setModuleState()` instead of duplicating ~150 lines of query logic. Static cache in `CwmscriptureHelper` prevents duplicate DB queries when both the component and a module render on the same page.

## Series Podcast Display Performance

Eliminated N+1 query pattern with `getMediaRowsBatch()` — a single `WHERE IN(...)` query instead of one per media file. Typical page drops from ~62 DB queries to ~3. Studies query cached for pagination count. Template parameters pre-parsed once in the view. ([#1101](https://github.com/Joomla-Bible-Study/Proclaim/pull/1101))

## Sermon Detail Page Performance

Related Studies book scoring merged two DB queries into a single `UNION`. Keyword matching replaced full-table PHP scan with per-keyword SQL `LIKE` queries. Bible translations queried once per page load via static cache. Menu item lookup uses Joomla's cached menu API.

## Critical Rendering Path Optimization

Print stylesheet registers with `media="print"`. Podcast audio JS extracted from raw `<script>` into WAM-deferred ES6 module. Mid-body `<style>` tags replaced with `$wa->addInlineStyle()`. Podcast validation `<script>` replaced with `$wa->addInlineScript()`. ([#1100](https://github.com/Joomla-Bible-Study/Proclaim/pull/1100))

## Persistent Cross-Request Caching

Two-layer cache: L1 (static in-memory, per-request) + L2 (Joomla `CallbackController`, persistent). Dashboard stats cached 15 minutes, filter dropdowns cached 1 hour. Multi-campus-safe with user-aware cache keys. Zero new invalidation logic — existing `cleanCache('com_proclaim')` on save/delete handles it. ([#1099](https://github.com/Joomla-Bible-Study/Proclaim/pull/1099))

## Series Podcast Card Layout

Cards fixed at 200px wide with `aspect-ratio: 16/9`. Letterboxed thumbnails via scale-to-fit + centered placement. Hover overlay removed. Thumbnail regeneration uses `-fit` suffix. ([#1101](https://github.com/Joomla-Bible-Study/Proclaim/pull/1101), [#1102](https://github.com/Joomla-Bible-Study/Proclaim/pull/1102))

## Modern Modal Series Field (ModalSelectField)

Replaced the legacy 294-line `SeriesField` (deprecated Bootstrap modal + `field.modal-fields` JS) with Joomla's modern `ModalSelectField` pattern. Uses PostMessage + JoomlaDialog for inline series selection, creation, and editing from the message form. New `modal.php`, `modalreturn.php` templates and modal toolbar/redirect handling in the controller and view.

## URL Normalization on Save

Added `normalizeFilename()` to the base `CWMAddon` class and all 8 platform addons (YouTube, Vimeo, Wistia, Facebook, Dailymotion, Rumble, SoundCloud, Resi). Media file URLs are converted to canonical embed format at save time via `CwmmediafileModel::save()`, ensuring consistent storage regardless of input URL format (e.g., YouTube `/live/` URLs → standard `/watch?v=` format).

## NPM Security & Dependency Cleanup

Removed unused jshint, added `serialize-javascript` override, fixed 57 ESLint errors. ([#1132](https://github.com/Joomla-Bible-Study/Proclaim/pull/1132))
