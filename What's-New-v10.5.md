# What's New in Proclaim 10.5

## 10.5.6

*Released 2026-08-08*

The largest release in the 10.5 line — 141 issues closed. Most of it is a
security and robustness pass across the component, alongside one visible
functional fix and new tooling for episode numbers.

**One thing to do after updating:** if your site uses a third-party page
optimizer or cache (JCH Optimize, LiteSpeed, a CDN), clear it. Proclaim
clears Joomla's own caches and names any it cannot clear, but a cached page
can still reference the combined script files this update replaced, which
stops features such as the Bible version switcher from loading.

### A security pass across the component

Ten separate hardening fixes, none of which require any action from you:

- Backup and restore only touch Proclaim's own tables. A crafted request
  could previously name any table in the database for export, and a restore
  file could carry statements unlike anything the backup writer produces.
- The image cleanup and image migration tools stay inside Proclaim's own
  image directories. Both built delete paths from stored values without
  checking where they pointed.
- Schema.org output is escaped, so text entered on a message or teacher can
  no longer be carried into the structured-data block on the public page as
  markup.
- The Gemini API key travels as a request header rather than in the URL,
  where it was written to any log or proxy that records addresses.
- The debug SQL buffer is no longer reachable by anonymous visitors, and the
  YouTube file cache is no longer served from a publicly readable directory.
- The media-file and CSV-import endpoints check permissions before acting.
- Multi-campus location filtering can no longer be bypassed: when it could
  not resolve a user's campuses it allowed everything through instead of
  nothing.
- The delete-confirmation dialog sends a valid CSRF token again, so the
  warning modal is no longer silently skipped.

### Admin list columns sort again

Clicking a column header in any Proclaim list submitted a name the list
model did not recognise, so the click did nothing at all. This is the fix
most administrators will notice first.

### Episode numbers are unique within a series

Two concurrent saves could allocate the same episode number, which podcast
directories treat as one episode. Numbers are now unique within a series,
enforced by the database rather than by the application remembering to
check. Alongside that: numbers can be filled in automatically for a series,
duplicates are detected as you save, and a new **episode audit** report
lists every gap and collision across all series.

> **Note — a one-time data change.** Where two messages already shared a
> number, the update keeps it on the earliest message and clears it on the
> others, returning them to the unnumbered state the interface already
> handles. Those messages appear on the episode audit screen so you can
> renumber them deliberately. The alternative was letting the database
> invent an order that a number-sorted podcast feed would then follow.

The same treatment applies to playlists: a remote playlist can only be
linked once per server, and existing duplicate links are merged during the
update, carrying their items and any manual media-file assignments onto the
surviving playlist rather than discarding them.

### Analytics collects less

- Only the scheme, host and path of a referring address are kept. The query
  string is written by the referring site and routinely carries search
  terms, session tokens and newsletter recipient identifiers. Addresses
  already stored are trimmed during the update. UTM campaign tags are
  unaffected, being stored in their own columns.
- Opt-out is honoured on every write, detected from a `Sec-GPC` (Global
  Privacy Control) header, a `DNT` header, or a `proclaim_analytics_optout`
  cookie your consent extension sets. Outbound link clicks recorded the
  destination address and time outside that check; they no longer do.
  Proclaim ships no consent banner of its own.
- The session identifier is a keyed value that rotates daily, so one visitor
  cannot be traced across days. History written before this release held a
  plain unsalted hash, stable forever, and is re-keyed during the update.
  Session counts are unchanged.

### Fewer ways for one bad record to break a page

A single unreadable thumbnail no longer takes down the public podcast list.
Corrupt saved settings no longer produce a fatal error. Applying a media
display setting in a batch now applies the whole configuration rather than
leaving a combination no option on the form describes. Outbound requests to
YouTube, Bible providers and AI services time out instead of hanging the
request indefinitely. JSON read and write failures are reported instead of
being discarded — including a campus mapping failure that quietly made every
location unrestricted.

### Scripture and Getting Started corrections

The built-in Genesis verse counts were wrong from chapter 18 onward —
chapter 24 was recorded as having 13 verses rather than 67 — which made the
hints shown while typing a scripture reference misleading for most of the
book. References were never rejected on this basis. Counts follow KJV
numbering, which NKJV shares; translations that omit verses will read high
against them, which is why the hint names KJV.

The Getting Started checklist now reads the settings it is checking, so
completed steps stay ticked, and its podcast step — which could never appear
at all — now does.

### New

- **Episode number tooling** — auto-fill, duplicate detection on save, and
  an audit report across all series.
- **`GET /v1/proclaim/info`** — a REST endpoint reporting the installed
  version.

### Upgrade robustness

Updating no longer stops with a database error on a site whose sermon-topic
table is missing an index the update expected to remove. Retiring that index
is now cleanup that runs after the migration rather than a step that can
abort it — which matters most on a database restored from a backup, where
the tables and the recorded schema version can disagree.

## 10.5.5

*Released 2026-08-02*

A bug fix release. If your podcast has download tracking enabled, this
release fixes a defect that could cause Apple Podcasts to stop accepting new
episodes and remove previously-published ones from your show.

### Podcast download tracking broke Apple Podcasts compliance

When **Track Downloads** was enabled on a podcast, every episode's audio
link in the RSS feed pointed to a tracking URL with no file extension
(`...&task=cwmpodcast.track&media_id=123`) and could not itself answer the
"byte-range" requests Apple's crawler uses to validate a show. Apple's own
publishing guide states the file extension "determines whether or not
content appears in the podcast directory" — on at least one production
site this caused new episodes to stop appearing in Apple Podcasts, and
earlier episodes to be shown as "no longer available."

This release fixes both issues:

- Tracked episode links now carry a real file extension (e.g. `.mp3`),
  routed through a new, cosmetic-only URL path that still resolves to the
  exact same tracking/counting logic as before.
- The tracking link itself now correctly answers Range and HEAD requests —
  the way Apple Podcasts and podcast apps check that streaming/scrubbing
  works — instead of only working after being redirected to the real file.

No action needed beyond updating. If your podcast previously stopped
appearing correctly in Apple Podcasts, allow a few days after updating for
Apple to re-crawl and restore it.

### Podcast owner/identity fields were scattered and one was invisible

Author, Editor Name, Editor Email, Publisher, and Copyright — all fields
describing who is behind a show — were spread across three different tabs
with no indication of how they relate. The Copyright field was fully wired
into the database and feed since 10.5.1 but had no visible form control at
all, so it could only ever fall back to the site name. All five fields now
live together in the Feed Owner tab, and Copyright is editable.
