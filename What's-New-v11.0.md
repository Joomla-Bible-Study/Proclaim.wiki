# What's New in Proclaim 11.0

*In beta. [11.0.0-beta1](https://github.com/Joomla-Bible-Study/Proclaim/releases/tag/v11.0.0-beta1)
was released 2026-12-24. Proclaim 10.7 remains the stable release.*

Proclaim 11 is a major release. It needs PHP 8.4, it updates sites from
10.5.8 or later, and it drops the 9.x upgrade path. Read
[Before you upgrade](#before-you-upgrade) first.

---

## Trying the beta

11.0.0-beta1 is for testing. Try it on a copy of your site, not the live one,
and take a backup first.

- **From Joomla's updater:** open System > Extensions: Update, choose
  **Options** and set **Minimum Extension Stability** to **Beta**. Joomla then
  offers 11.0.0-beta1 to sites that meet the requirements below. Set it back
  to **Stable** to stop being offered betas.
- **By hand:** download `pkg_proclaim-11.0.0-beta1.zip` from the
  [release page](https://github.com/Joomla-Bible-Study/Proclaim/releases/tag/v11.0.0-beta1)
  and install it in System > Install > Extensions.

The beta includes everything fixed in 10.7.17, with CWM Scripture library
1.1.34 and ScriptureLinks 1.2.30. Please report problems in the
[issue tracker](https://github.com/Joomla-Bible-Study/Proclaim/issues).

---

## Before you upgrade

- **PHP 8.4 or later is required.** Proclaim 10.x is the last line that runs
  on PHP 8.3. The update feed offers 11.0 only to sites on PHP 8.4 or later,
  so a site on 8.3 stays on 10.x until it moves to a newer PHP. If you install
  the package by hand on PHP 8.3, it is refused before anything changes, with
  the message "CWM Proclaim requires PHP 8.4.0 or later".
- **Joomla 5.4 or later, or Joomla 6**, as for 10.x.
- **Update from Proclaim 10.5.8 or later.** 10.5.8 is the release that moved
  the old scripture columns into the scripture references table. An older site
  updates to the latest 10.x first, then to 11.0. If you try to install 11.0
  over anything older, the installer refuses it and changes nothing: neither
  Proclaim nor the CWM Scripture package is touched.
- **Proclaim 9.x can't update to 11.0 directly.** The 9.x Upgrade Wizard is
  gone. Install 10.5.8 or later, let it finish the migration, then update to
  11.0. See [Upgrading from 9.x](Upgrading-From-9x).
- **Back up first**, as with any update. A backup from any 10.x release
  restores on 11.0. A backup made on 9.x doesn't: 11.0 refuses it before it
  changes anything, and says to restore it on 10.5.8 or later first.
- **Legacy servers still work.** Servers carried over from 9.x keep playing
  their media, and no new media can be added to them. System Health lists any
  that are left, and the Admin Center's server migration moves their media to
  a supported server type.

---

## New

### Demo content you choose to import

A fresh install no longer comes with a sample message. Instead, the setup
wizard offers **Import rich demo content (downloaded)**: a complete example to
look around in, which you can leave out.

- **What it adds:** three fictional teachers with illustrated pictures, two
  campuses, two series (one with four messages, one on the Psalms), a
  standalone message, and two YouTube videos, each with its credit under the
  player. Between them they show a co-taught message, an unpublished and an
  archived one, ten topics in use, and scripture references that cross
  chapters.
- **Its own server.** The videos play from a "Demo YouTube" server the demo
  creates, with no API key. Your own servers are never used, and if you add
  your own YouTube server in the wizard, it's created beside the demo one,
  with your key.
- **Downloaded and checked.** The wizard downloads the release of the
  [demo content](https://github.com/Joomla-Bible-Study/proclaim-demo-content)
  that your Proclaim version names, over HTTPS, and imports it only if its
  checksum matches. If the site can't reach the internet, setup finishes
  without it.
- **Never twice, never over your content.** Running the wizard again doesn't
  import the demo a second time. If your site already has a teacher, series,
  message, location, server or file the demo would duplicate, nothing is
  imported, and the wizard names the record: for example, "this site already
  has a teacher named "Rebecca Lawson". Rename or delete that teacher, then
  run the setup wizard again."
- **Tracked.** Everything the demo adds is recorded as one set, so the setup
  checklist doesn't count demo messages as your own.
- **Removable.** While the demo content is installed, the Control Panel shows
  a **Demo content is installed** card. **Remove demo content…** lists what
  will be deleted and what will stay; **Remove demo content now** removes it.
  It needs the same permission as the setup wizard. Anything from the demo
  that you've edited, or that your own content uses, stays and becomes your
  own: an edited teacher keeps its picture, for example.

([#2145](https://github.com/Joomla-Bible-Study/Proclaim/issues/2145),
[#2620](https://github.com/Joomla-Bible-Study/Proclaim/issues/2620))

### A credit line under the player

Media files have two new fields on the **General** tab: **Credit** and
**Credit link**.

- The credit is shown directly under the player, in simple mode as well as
  full mode, or in the popup's footer when the player opens in a popup. Use it
  to name who made or owns a recording, as its terms often ask.
- The credit is plain text, up to 255 characters. Markup is removed when you
  save.
- The credit link is optional and must start with `https://`. A link that
  doesn't is left out when you save, with a warning, and the credit is shown
  without it.

([#2554](https://github.com/Joomla-Bible-Study/Proclaim/issues/2554))

---

## Changed

- **"Squeezebox" is now "Popup (Lightbox)"** in the popup type settings. It's
  the same option: it has opened in a lightbox for a long time, and the old
  name no longer described it. Translations keep their label until they're
  updated.
- **The Legacy Player is no longer offered.** "Use MP3 Player" / "Legacy
  Player" is gone from the template media settings, the bulk change-players
  tool and the legacy server's media form. Media and settings that already use
  it keep working; series podcast episodes still play in the compact audio
  player.
- **Podcast artwork is checked when you pick it with the image picker.** The
  rule that podcast artwork must be JPEG or PNG and at least 1400 × 1400
  pixels was skipped for images chosen through the media field. It now applies
  to them too.
- **Updating from 10.x is called an update.** The post-install screen called
  every update from 10.x a "Migration"; that word is now kept for 9.x data.

---

## Removed

Nothing here loses data that was still in use.

- **The 9.x Upgrade Wizard** and the Admin Center's 9.x Upgrade tab. See
  [Before you upgrade](#before-you-upgrade).
- **JW Player settings.** JW Player hasn't been bundled for a long time.
  Where a site had customized one of the four JW Player display settings the
  front end still read (image, mute, logo and logo link), the value is copied
  to the matching player setting on update before the old one is removed.
- **The alternate podcast subscribe link** (alternate link, image and words).
  Since 10.1, each alternate link has been copied into the podcast's platform
  links, which is what the subscribe buttons show. 11.0 copies any that were
  missed, then removes the old fields.
- **Four unused podcast fields:** subtitle, search keywords, episode subtitle
  and custom subtitle. They were iTunes tags Apple dropped in 2018, and
  nothing read them.
- **The "Legal Image Extensions (File Types)" option.** It had no effect:
  uploads are checked by the Legal Extensions and Check MIME options beside
  it.
- **The access level on comments.** A comment has always followed its
  message's access level; the separate value was never used.

---

## Fixes

These were found while testing upgrades to 11.0. All four are also in
10.7.17.

- **Updates no longer delete the site's pages on a case-insensitive
  filesystem.** On macOS, Windows and some Docker setups, an update removed
  the current site views along with old ones that differed only in letter
  case, and the front end returned "page not found". Linux hosting wasn't
  affected. An update to a fixed version puts any lost files back.
- **Backups from before 10.5.8 restore with their scripture references.** The
  references are moved into the scripture references table during the
  restore, as an update does, instead of staying hidden. On 11.0 this also
  stops a restored old backup from blocking the next update.
- **Backups that still contain the Bible translations table restore.** The
  Admin Center's restore rejected them as "not a CWM-Proclaim SQL File". That
  table is now skipped, and your site's own translations are kept.
- **The series podcast page** no longer shows a PHP notice for a media file
  without a create date.

---

## For developers

- **PHP 8.4** is the minimum in every gate: the component, the dispatcher, the
  system plugin, both installer scripts and `composer.json`.
- **Removed `Cwmmedia::convertVimeo()`**, deprecated since 10.1.0. Use
  `CWMAddonVimeo::convertVimeo()`. A template override that still calls the
  old method fails on 11.0.
- **REST API:** comments no longer have an `access` attribute. It was always
  `0` for comments left on the site.
- **Database:** `11.0.0-20260922.sql` adds `#__bsms_import_manifest` and drops
  the four unused podcast columns and `#__bsms_comments.access`. The alternate
  podcast columns are dropped in postflight, after their links are copied.
- **Content import.** `php cli/joomla.php proclaim:import <payload.json> <tag>
  [--user <id or username>]` imports a JSON payload additively, the same way
  the demo content arrives. The payload's sections are `servers`, `teachers`,
  `series`, `locations`, `messages`, `mediafiles` and `files`. Each record is
  saved through its admin model and recorded under the tag in
  `#__bsms_import_manifest`. Records refer to each other by ids that only mean
  something inside the payload.
  - A payload brings its own YouTube or Direct servers, with no params; its
    media files can use only those.
  - An image must be one of the payload's own files.
  - A clash with an existing record is refused before anything is written.

  The [demo content repository](https://github.com/Joomla-Bible-Study/proclaim-demo-content)
  is a complete example.
- **Removing an import.** `php cli/joomla.php proclaim:import:remove [tag]
  [--dry-run] [--user <id or username>]` removes a tagged import the way the
  Control Panel removes the demo content. With no tag it lists the import sets;
  `--dry-run` shows what would be deleted and kept. Records kept because they
  were edited or are used elsewhere are released to the site; a record a
  model refuses to delete stays part of the import for a later run.
- **Installer:** `preflight` runs against the installed release's classes, so
  it uses Joomla's database driver rather than Proclaim helpers. Obsolete files
  and folders are deleted only when their name matches exactly, case included.
