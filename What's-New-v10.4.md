# What's New in Proclaim 10.4

*Released 2026-07-27*

Proclaim 10.4.0 brings two headline capabilities: **YouTube live broadcasts
managed from inside Proclaim**, and **WCAG 2.2 Level AA accessibility across
the entire component**, verified by automated scans that now gate every
release.

## YouTube Live Broadcasts

For churches that stream directly to YouTube (no restreaming service in
between), Proclaim now owns the weekly broadcast end to end.

### Setting up (once)

1. Connect the YouTube server's account under **YouTube OAuth 2.0** (existing
   connections work as-is — no re-authorisation needed).
2. In the server's new **Live Streaming** tab, set *How do you stream to
   YouTube?* to **Direct (Proclaim manages)**. Restreaming churches (Resi,
   Restream, …) leave it on **External** and none of this appears.
3. Pick a **Default Broadcast Privacy** (unlisted out of the box — nothing
   goes public by surprise).
4. After the first broadcast is created, the **Encoder Connection** appears in
   the same tab: the RTMP address and stream key (masked, reveal-on-click).
   Configure OBS or your hardware encoder with it once — Proclaim provisions
   one persistent stream per server and reuses it for every broadcast.
5. Optional: switch on **"Go live when the encoder starts"** and starting the
   encoder starts the stream — no YouTube Studio at any step. Off by default
   so a sound check can't go live by accident.

### Each week

1. Create the media file for the upcoming sermon, set its **Media Date** to
   the stream time, and switch on **Create Live Broadcast** (with per-broadcast
   privacy override if wanted).
2. Save — the broadcast is scheduled on YouTube, titled after the study, and
   its watch URL becomes the media file's URL.
3. Start your encoder at stream time.

The recording takes care of itself: YouTube keeps the same video for the
scheduled event, the live stream, and the recording — so when the stream
ends, the sermon page plays the recording, and playlist assignment and
description sync treat it like any other video.

**Safety by construction:** a broadcast is only created when the platform
supports it, the server is Direct, the account is connected (otherwise the
form shows a link to the server settings instead of the toggle), and you
explicitly switched the record on. Deleting the media file before the stream
removes the scheduled broadcast from YouTube; anything live or recorded is
never touched.

## Accessibility — WCAG 2.2 Level AA

Every administrator screen (36 views, 13 edit forms, 3 wizards, the
dashboard module) and every public page now passes automated WCAG 2.2 AA
scans, and the scans run in `composer test:release` so regressions block
releases.

- **Non-drag reordering everywhere**: Move Up / Move Down buttons beside the
  drag handle on every orderable list, and movement buttons on layout-editor
  blocks and landing-page sections — full keyboard and single-pointer
  support (SC 2.5.7).
- Contrast, labelling, and accessible-name fixes across the admin, the
  landing page, and detail views.
- Three Joomla core issues found in the process are repaired locally on
  Proclaim's screens and reported upstream:
  [joomla-cms#48151](https://github.com/joomla/joomla-cms/issues/48151)
  (subform tooltips),
  [joomla-cms#48152](https://github.com/joomla/joomla-cms/issues/48152)
  (modal iframe titles),
  [joomla-cms#48153](https://github.com/joomla/joomla-cms/issues/48153)
  (CodeMirror accessible name).

## Fixes

- Stray, non-functional *Live Broadcast* section removed from the media file
  Options tab.
- PHP deprecation notice opening a brand-new Topic; PHP warnings on the
  Terms of Use page without a media file.
- Spelling corrections in admin text (including a long-standing
  "Squeezbox").

## For Developers

- **REST API acceptance gate**: a disposable Joomla + MySQL is stood up in
  GitHub Actions (nightly, on dispatch, and on API-touching PRs), the real
  release package is installed by Joomla's own CLI, and the API is exercised
  over the wire — plugin visible in the admin UI, 401-not-404 without a
  token, 200 + JSON:API with one, `public_reads` round-tripped through the
  plugin form. The same chain runs locally via `composer test:api` and gates
  releases via `composer test:release`.
- **Addon capability contract grew live events**: `supportsLiveEvents()`,
  `createLiveEvent()`, `cancelLiveEvent()` on `CWMAddon` — platform-neutral,
  so Vimeo Live or Wistia can opt in by implementing three methods.
- Addon media-form fieldsets can claim the general tab with
  `addon_section="general"` (skipped by `renderOptionsFields`).
- E2E infrastructure: login retry with session reuse, site-aware
  authentication, `tests/e2e/README.md` documenting local prerequisites.
- Worth knowing: Joomla's `Form::bindLevel()` silently drops scalar params
  keys that have no matching field definition — custom display fields must
  read the record directly.

## Upgrade Notes

Standard upgrade — install over 10.3.x. No schema changes in this release.
Existing YouTube servers default to **External** streaming mode, so nothing
changes for any site until an administrator deliberately switches a server
to Direct.