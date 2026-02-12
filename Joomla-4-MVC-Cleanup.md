# Joomla 4 MVC Pattern Cleanup

This page documents all remaining Joomla 4-era MVC and API patterns in the Proclaim codebase that need updating for Joomla 5.1+/6 compatibility. These patterns work on Joomla 5 via the backward compatibility layer but will break on Joomla 6.

**Tracking PR:** #1057 (legacy JS/CSS cleanup + WAM migration — completed)
**Target version:** 10.1.0

---

## CRITICAL -- Removed in Joomla 6

### 1. Static `getInstance()` Calls (5 occurrences)

Static factory methods on Models and Tables are removed in Joomla 6.

| File | Line | Pattern | Replacement |
|------|------|---------|-------------|
| `admin/src/Helper/CwmdbHelper.php` | 268 | `BaseDatabaseModel::getInstance('Cwmadmin', 'Model')` | Use MVCFactory to create model |
| `admin/src/Model/CwmadminModel.php` | 341 | `Table::getInstance('Extension')` | Use DI container or MVCFactory |
| `admin/src/Model/CwmadminModel.php` | 389 | `Table::getInstance('Extension')` | Use DI container or MVCFactory |
| `admin/src/Model/CwmadminModel.php` | 432 | `Table::getInstance('Extension')` | Use DI container or MVCFactory |
| `admin/src/Model/CwmadminModel.php` | 233 | `ChangeSet::getInstance(...)` | Constructor injection or schema service |

### ~~2. Removed `HTMLHelper` Behavior Methods (9 occurrences)~~ DONE (PR #1057)

~~These behavior helpers no longer exist in Joomla 5/6.~~

All 9 occurrences resolved:
- `Cwmsqueezebox` view deleted (was using `behavior.framework`)
- `Cwmupload` view deleted (was using `jquery.framework`, `addIncludePath`)
- `modal.php` — removed `behavior.framework`, `formbehavior.chosen`
- `default_simple.php` — removed `dropdown.init`, `behavior.multiselect`, `formbehavior.chosen`
- `default_simple2.php` — removed `dropdown.init`, `behavior.multiselect`, `formbehavior.chosen`

---

## HIGH -- Deprecated, Removed Without B/C in J6

### 3. `Factory::getDate()` (1 occurrence)

| File | Line | Pattern | Replacement |
|------|------|---------|-------------|
| `plugins/task/proclaim/src/Extension/Proclaim.php` | 204 | `Factory::getDate()->modify(...)` | `new Date()` from `Joomla\CMS\Date\Date` |

### 4. `triggerEvent()` with Array Args (~18 occurrences)

Content events should use named Event classes in J6 (e.g., `ContentPrepareEvent`). The `PluginHelper::importPlugin()` + `$app->triggerEvent()` with array arguments pattern is deprecated.

**Note:** Typed event classes are NOT available in Joomla 5. This migration is blocked until Joomla 6 is the minimum target.

| File | Lines | Events |
|------|-------|--------|
| `site/src/View/Cwmsermon/HtmlView.php` | 360-381, 437-445 | `onContentPrepare`, `onContentAfterTitle`, `onContentBeforeDisplay`, `onContentAfterDisplay` |
| `site/src/Helper/Cwmpagebuilder.php` | 451-471 | Same 4 content events |
| `site/src/Helper/Cwmlisting.php` | 2503-2523 | Same 4 content events |
| `site/src/Controller/CwmsermonController.php` | 187 | `onCheckAnswer` (captcha) |
| `admin/src/Helper/Cwmuploadscript.php` | 108-130 | Upload events |

### ~~5. Legacy Document API -- `addScript()` / `addStyleSheet()` / `addScriptDeclaration()` (~25 occurrences)~~ DONE (PR #1057)

All legacy document API calls migrated to WebAssetManager:
- **Deleted** (dead code): `Cwmdir/HtmlView.php`, `Cwmupload/HtmlView.php`, `PluploadField.php`
- **Migrated to WAM `registerAndUseScript`/`registerAndUseStyle`**: `CWMFancyBox.php` (fancybox vendor JS/CSS), `Cwmlisting.php` (AddToAny), `default_custom.php` (template stylesheet)
- **Migrated to WAM `addInlineScript`/`addInlineStyle`**: `UploadField.php`, `Cwmlandingpage/HtmlView.php`, `Proclaim.php` (system plugin), `cwmpopup/default.php`
- **Remaining `HTMLHelper::_('stylesheet')`/`HTMLHelper::_('script')` calls** (2-3 occurrences in `Cwmsermon/HtmlView.php`, `default_main.php`, `CWMAddonYoutube.php`) use Joomla's HTMLHelper which internally delegates to WAM — these are acceptable.

### 6. `addHelperPath()` / `loadHelper()` (3 occurrences)

J3-era view helper loading methods, removed in J6.

| File | Line | Pattern |
|------|------|---------|
| `site/src/View/Cwmsermon/HtmlView.php` | 386-387 | `$this->addHelperPath(...)` + `$this->loadHelper('params')` |
| `site/tmpl/cwmsermon/default_main.php` | 28-29 | `$this->loadHelper('title')` + `$this->loadHelper('teacher')` |

---

## MEDIUM -- Should Modernize

### 7. `Toolbar::getInstance()` (14 views)

Still standard in Joomla 5 core. Not urgent — `$this->getDocument()->getToolbar()` is the modern alternative but both work.

| File | Line |
|------|------|
| `admin/src/View/Cwmservers/HtmlView.php` | 123 |
| `admin/src/View/Cwmteachers/HtmlView.php` | 133 |
| `admin/src/View/Cwmpodcasts/HtmlView.php` | 124 |
| `admin/src/View/Cwmcomments/HtmlView.php` | 120 |
| `admin/src/View/Cwmtemplatecodes/HtmlView.php` | 142 |
| `admin/src/View/Cwmmessages/HtmlView.php` | 162 |
| `admin/src/View/Cwmassets/HtmlView.php` | 93 |
| `admin/src/View/Cwmlocations/HtmlView.php` | 129 |
| `admin/src/View/Cwmmessagetypes/HtmlView.php` | 124 |
| `admin/src/View/Cwmbackup/HtmlView.php` | 153 |
| `admin/src/View/Cwmarchive/HtmlView.php` | 74 |
| `admin/src/View/Cwmtemplates/HtmlView.php` | 140 |
| `admin/src/View/Cwmtopics/HtmlView.php` | 131 |
| `admin/src/View/Cwmmediafile/HtmlView.php` | 190 |

### 8. Custom Modal Fields Using `bootstrap.renderModal` (6 fields)

Joomla 5.1 introduced `ModalSelectField` as the modern replacement. Each field creates 3 modals (Select/New/Edit).

| File | Render Modal Lines |
|------|-------------------|
| `admin/src/Field/Modal/SeriesField.php` | 210, 228, 256 |
| `admin/src/Field/Modal/LocationField.php` | 218, 236, 264 |
| `admin/src/Field/Modal/StudyField.php` | 211, 229, 257 |
| `admin/src/Field/Modal/TeacherDisplayField.php` | 210, 228, 256 |
| `admin/src/Field/Modal/ServerTypeField.php` | 191, 209, 237 |
| `admin/src/Field/ServerField.php` | 222, 240, 268 |

### 9. `$this->document = Factory::getApplication()->getDocument()` (2 occurrences)

Should use `$this->getDocument()` directly.

| File | Line |
|------|------|
| `admin/src/View/Cwmmessage/HtmlView.php` | 128 |
| `site/src/View/Cwmteacher/HtmlView.php` | 262 |

### 10. `BaseDatabaseModel` Direct Extension (1 occurrence)

| File | Line | Notes |
|------|------|-------|
| `site/src/Model/CwmlatestModel.php` | 28 | Extends `BaseDatabaseModel` directly |

---

## LOW -- Still Working, Phase Out Eventually

### 11. `HTMLHelper::_('select.option')` / `HTMLHelper::_('select.options')` (~60 occurrences)

The static callable pattern `HTMLHelper::_('prefix.method')` is being phased out in favor of direct helper class usage.

### 12. `HTMLHelper::_('content.prepare')` (~12 occurrences)

Found across site templates and helpers. Still functional in J5 but uses old event dispatch internally.

---

## Summary

| Category | Severity | Count | Status |
|----------|----------|-------|--------|
| Static `getInstance()` | CRITICAL | 5 | TODO |
| ~~Removed HTMLHelper behaviors~~ | ~~CRITICAL~~ | ~~9~~ | **DONE** (PR #1057) |
| `Factory::getDate()` | HIGH | 1 | TODO |
| `triggerEvent()` array args | HIGH | ~18 | Blocked (J5 compat) |
| ~~Legacy document API (addScript etc.)~~ | ~~HIGH~~ | ~~25~~ | **DONE** (PR #1057) |
| `addHelperPath()`/`loadHelper()` | HIGH | 3 | TODO |
| `Toolbar::getInstance()` | MEDIUM | 14 | Deferred (works in J5) |
| Modal fields `bootstrap.renderModal` | MEDIUM | 6 fields | TODO |
| `$this->document` assignment | MEDIUM | 2 | TODO |
| `BaseDatabaseModel` extension | MEDIUM | 1 | TODO |
| `HTMLHelper::_('select.*')` | LOW | ~60 | Deferred |
| `HTMLHelper::_('content.prepare')` | LOW | ~12 | Deferred |

**Remaining actionable items (CRITICAL + HIGH + MEDIUM): ~27 instances** (down from ~80 after PR #1057)
