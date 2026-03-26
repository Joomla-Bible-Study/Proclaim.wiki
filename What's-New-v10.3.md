# What's New in Proclaim 10.3

**In Development** — Debug mode expansion, ordering fixes, error logging improvements.

For the previous release, see [What's New v10.2](What's-New-v10.2).

---

## Bug Fixes

### Quick Stats Modal Spacing *(#1190)*

The analytics Quick Stats modal content was too tight against the edges. Added proper padding to the modal body and increased spacing between KPI cards and the media files table.

### Teacher Batch Reordering Fix

Batch "Move to Position" for teachers caused random shuffling when multiple teachers shared the same ordering value (e.g., all at 0). Added a `teachername` tiebreaker to the sort query for deterministic ordering. Also fixed the `ordering` property type from `string` to `int` in `CwmteacherTable`.

### Series Drag-and-Drop Ordering

The series list controller was reading the wrong POST field (`'ordering'` instead of `'order'`) for AJAX ordering saves. Drag-and-drop reordering was silently broken — it appeared to work but never saved. Fixed by removing the redundant `saveOrderAjax` override (along with messages, locations, and teachers) so all four controllers now use Joomla's core implementation, which also adds CSRF validation that was previously missing.

### Test Bootstrap Fix

PHPUnit tests could not find the Joomla CMS framework because the bootstrap only checked `builder.joomla_dir` (empty). It now falls back to `builder.joomla_paths` (the actively used config property), restoring test functionality.

### Test Assertion Updates

- Updated `BibleProviderFactoryTest` to include the `biblebrain` provider added in 10.2
- Updated `sermon-filters` JS test to match current error behavior (inline error with retry button, not native form submit fallback)

### NPM Vulnerability Resolution

Added `brace-expansion` override to resolve 20 moderate vulnerabilities in Jest's transitive dependencies (dev-only, never shipped to production).

---

## Enhancements

### Expanded Debug Mode *(#1194)*

The `JBSMDEBUG` debug system has been significantly expanded with a new centralized `CwmDebug` helper class.

**Two output modes:**
- **`log()` / `startTimer()` / `stopTimer()`** — Timing and diagnostics, only active when debug is enabled. Zero overhead when off.
- **`error()`** — Always logs to `com_proclaim.errors.php`, capturing exceptions from previously silent catch blocks.

**Timing instrumentation added to:**
- AJAX sermon filters (total request, DB query, template rendering)
- Admin dashboard stats (cache hit/miss detection)
- Scripture passage rendering (provider selection, fallback chain)
- Frontend listing rendering (type, item count, elapsed time)

**Error logging added to 20 silent catch blocks:**
- Schema.org plugin (13 silent `\Throwable` catches)
- Schema.org helper (2 catches)
- Message model schema generation (5 catches)
- MIME type detection and download failures

**Output destinations:**
- Dedicated `com_proclaim.debug.php` log file (only created when debug is on)
- On-screen messages for super admins via Joomla message queue
- `_debug` key in AJAX JSON responses when debug is enabled

### AI Writing Voice & Bible Brain Provider *(#1200)*

- AI writing voice options for study text generation
- Bible Brain (DBP4) provider for text and audio retrieval
- Study text improvements

---

## Investigation

### Score / format_popular *(#1195)*

Investigated and confirmed this is a **functional feature**, not dead code. The `format_popular` admin setting controls how message popularity scores are calculated (combinations of hits, plays, downloads, and platform stats). Used on the admin dashboard and frontend popular messages dropdown. Closed with documentation.