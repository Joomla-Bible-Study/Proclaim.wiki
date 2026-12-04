# What's New in Proclaim 10.5

## 10.5.11

*Not released as 10.5.11: this fix shipped in 10.6.0. Template import worked again from 10.6.0, but put template code on the wrong template until [10.7.10](What's-New-v10.7).*

### Exporting a template failed outright

Templates → Export produced nothing at all. The export asked the database for a
column that Proclaim itself removed from every site several releases ago — one
that templates carried but never displayed — and the request stopped there rather
than returning a file.

Two more faults sat on the same path and are fixed with it. The export also
reached for a stylesheet table that current installs do not have, which would
have ended the request one step later even once the column was dealt with. And
choosing **Export** without picking a template first went ahead anyway, looking
up a template that could not exist and failing on the empty result instead of
telling you to choose one.

**What you will see:** Templates → Export now produces the file. Selecting
nothing returns you to the list with a notice rather than an error page. If a
template refers to a stylesheet your site no longer stores, the export skips that
part and gives you the rest instead of stopping.

One thing this does not change: importing a template file is still unreliable for
reasons of its own, and that side is being rebuilt rather than patched. Export is
the half that works again.

## 10.5.10

*Released 2026-08-19*

Everything in this release is about the update itself — how it is delivered, what
it tells you, and what happens when part of it goes wrong.

### Sites were being subscribed to an update channel that ends at 9.2.8

Proclaim's installer finished by deleting the component's update-site entries and
writing a replacement that pointed at the release channel for 9.x. That channel
stops at **9.2.8** by design — 9.x to 10.x is a migration, not an in-place update
— so a site that ran the installer came out subscribed to a channel that can
never offer it a 10.x release.

The address it wrote was also HTML-escaped, which in a web address turns `&` into
a parameter of its own. Two values never arrived, and the channel returned nothing
at all — even for the 9.x site it was aimed at. The step ran on essentially every
pass, including the one taken when there was nothing to change.

Updates belong to the **Proclaim package**, which declares its own channel and has
it registered at install. Where the package is present the component now keeps no
update-site entry of its own; a site running the component without the package
still gets one, pointing at the channel that carries current releases.

**What you will see:** if your site had been checking for updates twice, or
reporting Proclaim as a *component* update rather than a package one, that stops.

### The cleanup could delete the channel that was working

The package also retires leftover entries registered against the component. It
decided it was safe to do that whenever the package had an entry of its own — and
an entry on the dead 9.x channel satisfied that while announcing nothing. So the
entries actually delivering updates could be deleted on the strength of one that
could not deliver anything.

It now requires the package's own entry to be on the channel carrying current
releases. Addresses are stored both plain and HTML-escaped, and both forms are
recognised — the escaped one is what a site written by the old installer carries.

Verified against a built package in all three states: with the package on the
current channel the stale entry is removed; with it on the 9.x channel nothing is
touched and the site keeps its working channel; and the next install puts the
package back on the current channel and clears the stale entry, so a site repairs
itself.

⚠️ **Which update repairs what.** Updating Proclaim clears the component's own
entries and writes a correct one only where the site actually needs it — so a
component-only site repairs itself. Entries left registered against the component
on a site that *has* the package are retired by the package's own installer, so if
a site is still checking twice, updating **pkg_proclaim** is what settles it.

### An update no longer undoes itself because a finishing step stumbled

Joomla treats an error escaping the final stage of an install as grounds to abort
and roll back — *after* the files have been copied and the database updated. So an
unexpected failure in Proclaim's housekeeping could undo an update that had
otherwise succeeded, and only one kind of error was being caught at all; anything
else escaped as a fatal.

None of those fourteen finishing steps was ever written to abort an install. Eight
of the eleven that could fail already handled it themselves; the three that did not
were unprotected by oversight rather than by decision. All of them now behave the
same way.

Non-fatal does not mean unnoticed: a failure is reported to the administrator,
written to the install log, and checked for by the release gate.

**What you will see:** nothing, when nothing fails. If a finishing step does fail,
you get a message naming it and your update stands, where before it could be rolled
back.

### The update report now covers all of the finishing work

Gating the migrations in 10.5.9 took them off the clock entirely — on a production
update they came to **0.002s of a 6.89s** finishing stage. That left the report
attributing 72% of the update to a stage whose real cost nobody was measuring:
roughly 6.9 seconds passed before the first migration line was even reached.

Fourteen points are now timed and named — installing the bundled extensions,
copying language files, clearing the cache, building the permission assets, the
scripture work, and the rest. On a clean install they account for the whole of the
stage, so nothing is left unattributed.

**What you will see:** the summary line now carries a task count alongside the
migration count, and the install log names where the time actually went.

### A repeated update no longer stops on work it had already done

Update SQL runs one statement at a time, and a statement that fails aborts the
whole update and rolls it back. Statements that add a column or an index can be
marked as allowed to fail, for the case where the thing they add is already
there — but only **8 of 140** carried that mark.

Every one of the other 132 adds something a fresh install also creates. So on any
site whose recorded schema version reads older than its real schema — which is any
site where that record has gone missing, since Proclaim then replays its entire
history — the update collided on the first one and stopped. This is not
hypothetical: the 10.5.3 update file records exactly this abort on a real
10.5.2 → 10.5.3 upgrade.

All 140 now carry the mark, so a replay skips what is already in place instead of
aborting.

**What you will see:** nothing on a healthy site. On a site that has lost its
schema record — after some restores, or a database repaired by hand — an update
that used to fail now completes.

### Under the hood

- The 140 statements are held in place by a test, so a new migration that adds a
  column or an index without the mark fails the build rather than a customer's
  update.
- The mark is invisible to Joomla's own **System → Maintenance → Database** check,
  which strips comments before reading each statement, so the check it derives is
  unchanged.
- ⚠️ Marking a *unique* index as allowed to fail also suppresses a duplicate-entry
  error. If the de-duplication that runs immediately before it were ever to fail,
  the constraint would be silently absent rather than aborting the update. That
  trade was taken deliberately — an aborted update is the worse outcome — but it
  is the thing to check first if a uniqueness bug is ever traced back here.

## 10.5.9

*Released 2026-08-14*

### The download button now matches the setting that describes it

If you never chose a **Button Type** for media downloads, Proclaim drew an
outline button — a style that setting does not actually offer. Picking one of
the six styles it does offer left you no way back, because the original was not
in the list.

The default is now **Primary**, which is one of the listed choices.

**What you will see:** on a site that never picked a style, the download button
changes from an outline to a solid button. Everything else about it — the text,
the icon, the colour you may have set — is unchanged, and any site that did pick
a style keeps it.

That combination was also hard to read. With the button colour left at its
default, the label sat at about 3.3:1 against its own background, below the
4.5:1 that normal text needs to be legible. It now measures 21:1.

### Comment moderation respects the permission it was already showing

On the Comments screen, the **Approved** / **Pending Approval** / **Trashed**
badge is a button you click to change the state. For an administrator without
**Edit State** permission it was drawn greyed out — and clicking it worked
anyway.

It is now a real disabled control.

**What you will see:** no change if you hold that permission. If you do not, the
badge no longer responds, which is what it always looked like it was doing.

### Two selection pop-ups have been removed

The **message type** and **location** selection pop-ups are gone. Neither was
reachable from anywhere in Proclaim — no field opened either of them, and the
message type one had been broken since Joomla 4 in any case, pointing at a view
that does not exist.

**What you will see:** nothing. Message types and locations are chosen from
their drop-down lists exactly as before.

### Updates no longer redo work they finished years ago

Proclaim carried eight data migrations from 10.0 and 10.1 — moving image paths,
converting podcast fields, matching podcast links to menu items. Nothing recorded
that they had run, and nothing checked which version you were coming from, so
**every update ran all of them again**, each reading whole tables to discover
there was nothing to do.

They now run only for sites old enough to need them.

**What you will see:** the "N podcast link(s) could not be matched to a menu item"
notice stops appearing. It was a 10.3.0 migration re-reporting on records it had
already declined to match, once per update, ever since.

⚠️ **This will not make your update dramatically faster.** Measured on a site with
838 studies and 1,645 media files, all eight together accounted for about
30 milliseconds. They should not have been running, and now they are not — but if
your updates feel slow, the cause is elsewhere, which is what the next two
changes are for.

### The update now tells you what it did

Where an update used to finish in silence, it now reports which migrations ran,
which were skipped and why, and how long each took. From a real site updating
10.5.7 → 10.5.9:

```
Proclaim migrations
1 ran, 7 skipped in 0.0s, upgrading from 10.5.7.
 – Media file paths         not needed past 10.1.0
 – Study images             not needed past 10.1.0
 – Template columns         not needed past 10.3.2
 – Orphaned tables          not needed past 10.1.0
 – Podcast alternate links  not needed past 10.1.0
 – Podcast images           not needed past 10.1.0
 – Podcast menu links       not needed past 10.3.0
 ✓ Scripture settings       0.00s
```

The one that ran shipped in 10.5.8, and that site was coming from 10.5.7 — so it
was genuinely needed. The other seven were not.

### And it keeps a record you can go back to

Every install and update now writes to **com_proclaim.install.php** in your site's
log folder. It records the version you came from, each migration step, and — the
useful part — **how long Joomla itself spent unpacking and copying files before
Proclaim's own code ran at all**.

If an update feels slow, that number is what tells you where the time went. It is
often not the database.

⚠️ It does not include downloading the package, which Joomla fetches before any
Proclaim code exists.

The first log from a live site put the whole 10.5.7 → 10.5.9 update at **9.6
seconds** — 2.7s for Joomla to unpack and copy files and replay the schema, and
the rest inside Proclaim's own finishing work. The eight migrations, the thing
everyone assumed was the cost, came to **0.002s** of it.

### Under the hood

- An old landing-page layout, `administrator/components/com_proclaim/layouts/landing/showhide.php`,
  has been removed. Nothing had used it since the show/hide control moved to the
  site side, but **if you copied that file into a template override, the override
  no longer has anything to override** — the current control lives at
  `components/com_proclaim/layouts/landing/showhide.php`.
- Proclaim's admin controls no longer use `javascript:` links or inline
  `onclick` handlers. This matters if you run a Content Security Policy — see
  [Content Security Policy](Content-Security-Policy).
- Comments in the source no longer cite issue numbers, and a CI check keeps them
  out. This is invisible in use; it is noted because it touched a large number
  of files.
- The bundled scripture stack moves to **library 1.1.18 / package 1.2.10**. Its translations panel no
  longer assumes which extension serves its requests, and now says so plainly if
  the Content — CWM Scripture Links plugin is disabled, instead of showing a
  spinner that never resolves.
- A test now checks that everything Proclaim calls in the scripture library still
  exists at the version it is pinned to, so a library update cannot quietly
  remove something Proclaim depends on.

## 10.5.8

*Released 2026-08-14*

The largest 10.5 release. Three things stand out: permissions can now be set per
area rather than for the whole component, media files can be genuinely protected
rather than merely hidden, and a study's scripture references are all treated as
real references instead of only the first two.

### Permissions per area

Until now, "Edit" meant edit *everything* in Proclaim. You can now grant it for
messages but not servers, or teachers but not podcasts, from a **Section
Permissions** screen alongside the usual Options.

**What you will see:** nothing changes on upgrade. Every section is created
empty, which means it inherits from the component exactly as before — on a
development database, 1190 permission cells were compared before and after and
none of them moved. The new screen is there when you want it.

⚠️ If you have more than a handful of user groups, check your PHP
`max_input_vars`. The permissions grid can submit well over a thousand form
fields, and PHP's default of 1000 silently truncates the rest — including the
`task` field, so the save appears to work and does nothing.

### Media files can be protected, not just hidden

Setting a media file's access level has always controlled who sees the *link*.
It never stopped anyone who had the URL from downloading the file.

- A media file now **inherits the access of its message and series**, so
  restricting a sermon restricts its media without setting it twice.
- Downloads are served through Proclaim rather than linked directly, with proper
  support for seeking and resuming.
- The **podcast feed no longer lists items the reader cannot see**.
- Self-hosted files can be moved into a **protected directory**, and Proclaim
  **checks whether your server actually refuses to serve it** rather than
  assuming. If your host ignores the protection, Proclaim tells you so instead
  of implying a boundary that is not there.

**What you will see:** an administrator panel reporting what this server
actually does, per server type.

### Every scripture reference counts

A study could always carry more than two scripture references, but only the
first two were stored in a way the rest of Proclaim could use. Book filters,
landing-page book lists, search relevance and the schema.org output all saw only
those.

They now read from the reference table, so a study filed under five books
appears under all five.

**What you will see:** studies appearing in book filters and landing-page book
lists where they did not before. Nothing is removed — this only adds the
references that were already recorded but not being read.

### Custom CSS

Proclaim now accepts your own CSS site-wide, per template, and per landing-page
section, without editing a template file that an update will overwrite.

### Working under templates other than Cassiopeia

Several fixes for sites using a template with its own colour scheme — Gantry,
Helium and similar. Buttons whose label matched their own background, an
unreadable landing page, and outline buttons that vanished against a coloured
header are all corrected.

### Also fixed

- The media pop-out window works again, and every embedded player frame carries
  a title, which screen readers need.
- A series podcast page for a series that does not exist now returns a proper
  404 instead of an empty page that search engines would index.
- Requesting Proclaim with no view now serves the landing page instead of an
  error.
- Comment moderation state is decided on the server rather than in the browser.
- **API:** six fields that the API said it returned but never did are now
  returned, and five list filters that were accepted and then ignored now
  filter. If you built anything against those, it will start behaving as
  documented.
- Teachers moved to the same reference-table treatment as scripture, so a study
  with several teachers is handled properly throughout. Batch → Teacher now
  **adds** a teacher rather than replacing the existing ones.

### Under the hood

- `#__bsms_books` is retired; the scripture library already held those names.
- Seven unused columns on `#__bsms_studies` were dropped, along with the flat
  scripture columns and `teacher_id` once their data had been moved.
- Media controls no longer render as `javascript:` URLs.

## 10.5.7

*Released 2026-08-10*

A tidying-up release. Most of it is about uninstalling Proclaim cleanly —
something that had been quietly wrong since 10.3.0 — plus two display fixes
that some sites will have seen and others never will.

### Removing Proclaim no longer takes other extensions with it

Uninstalling Proclaim used to remove the scripture library, the Scripture
Links plugin and every Bible translation you had downloaded. Those are
**shared**: Scripture Links and Living Word use the same library, so removing
Proclaim was taking pieces out from under extensions that were still running,
along with translation data that can run to hundreds of megabytes.

They are now left in place. A message after the uninstall names what remains,
so you can remove it yourself if nothing else needs it.

### Removing Proclaim now removes Proclaim

The opposite problem, in the same place. Nine extensions — Proclaim's four
modules and its finder, Schema.org, system, task and web services plugins —
stayed registered after every uninstall, along with any module positions you
had set. Reinstalling then inherited them. That has been true since 10.3.0.

Two smaller pieces of the same fix: the uninstaller no longer reinstalls parts
of Proclaim on its way out, and it no longer shows the "installation complete"
page when you are removing it.

> **Your own data is untouched.** Proclaim's tables are still kept on
> uninstall unless you set **Drop Tables on Uninstall** to Yes, which remains
> the default. Four uninstall changes in one release invites the assumption
> that data handling changed too. It did not.

### Sites that installed before 10.4.0 were checking for updates twice

Those sites carried a leftover update address, so Joomla polled for Proclaim
updates twice on every check. Some of them carried an address that only ever
served 9.2.x and could never have offered them anything. The leftover is now
removed and the duplicate entry disappears.

> **Expect to still see "Component".** Extensions → Update lists Proclaim as a
> Component rather than a Package. That is deliberate and is not a sign the
> update failed: the component entry is what reaches sites installed before
> 10.3.0, which have no package to match against. It is the same update either
> way.

### The Books section on a landing page

On MySQL, the Books section failed with a database error and showed nothing
where the list of Bible books should be. Sites on MariaDB were unaffected —
which is why the same setup could work on one host and not another.

### Podcast episode titles showing an internal code

Episodes using the **Book Chapter** title format showed `JBS_BBK_JOHN 3`
instead of `John 3`. Only that one title format was affected and the episodes
themselves were fine; the titles correct themselves the next time the feed is
built.

The underlying cause is worth knowing if you run Scripture Links or Living
Word **without** Proclaim: the Bible book names lived in Proclaim's language
file, so anything else using the scripture library had nothing to read them
from. The names now ship with the library itself.

### Playlist syncs that overlapped

A scheduled playlist sync running while you started one by hand — or an
impatient second click — could stop partway through with a database error, or
quietly drop the rest of a media file's playlist assignments on a save. Each
video is now recorded in a single step, so two runs agree instead of
colliding.

### Under the hood

- Proclaim now bundles the CWM Scripture package as a whole rather than
  installing its pieces individually, so the scripture extensions are managed
  and updated as one unit whether you install them with Proclaim or on their
  own.
- That package now brings the Scripture **task** and **system** plugins
  alongside the library. You will see two extensions you did not have before.
  The task plugin downloads Bible translations in the background instead of
  adding around forty seconds to every install.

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
