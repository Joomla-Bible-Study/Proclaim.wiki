# What's New in Proclaim 10.6

## 10.6.3

*Released 2026-09-01*

A patch release fixing three faults on the Servers screens, one of which stopped you setting up a server at all. If you manage servers in Proclaim, take this one.

### You could not choose a server type

Picking a type when creating or editing a server replaced the screen with an error page. There was no way past it, so a new server could not be set up and an existing one could not be changed.

Two separate faults were behind it, and both are fixed. The type you choose is now stored correctly, and the form returns to your server with that platform's own settings ready to fill in.

### Publishing a server from the list did nothing but show an error

Changing a server's status from the Servers list — publishing, unpublishing, archiving, trashing, or bringing a trashed server back — produced an error page instead. Checking in a server someone had left open did the same.

Every other list in Proclaim was unaffected; the Servers list alone was pointing at something that did not exist. It now works as the other lists do.

### Health checks no longer report content you have thrown away

System Health counted trashed messages, media files and images as work still to do. Most visibly, a **restricted media** warning could be raised about a sermon that had been deleted — a security notice about content nobody can reach.

Trashed content is no longer counted. Unpublished and archived content still is, because that is content that will show again.

### Findings now tell you what to do about them

Several health findings described a problem and stopped. They now say what the remedy is, and where it does not lie with Proclaim they say that too — an unenforced protected media folder is a web server setting, and the finding says so rather than implying a switch exists somewhere in the component.

The protected media folder also no longer warns that files kept there are publicly downloadable when nothing is kept there.

### Finding the media a warning is about

When Proclaim reported that restricted recordings were reachable by anyone holding their address, the button opened the whole media library. On a site with thousands of files that is not something you can act on.

It now opens the list filtered to restricted media, with a **Visibility** filter you can see and clear like any other. On our test data that is the difference between 112 rows and 14.

### Settings that were never reachable

Two fields were asked for by a screen but never declared by its form, so they simply did not appear:

- The site-wide **Custom CSS** tab showed a description and no editor. It never worked, no site could have saved anything in it, and it has been removed. Custom CSS on a **template** is unaffected and is where styling belongs.
- The Comments screen offered an **Access** field that could not appear. Comments take their visibility from the message they belong to, which is now also how the moderation list decides what to show you — previously it could hide comments left by visitors from anyone who was not a Super User.

### Requirements

Joomla 5.4 or later, PHP 8.3 or later. Unchanged.

## 10.6.2

*Released 2026-08-29*

A patch release fixing a permissions problem introduced in 10.5.8. If you use Proclaim's per-section permissions, or if the Assets screen has been showing large numbers in the **Parent Drifted** column, this one matters.

### The Assets screen was reporting healthy records as broken

Proclaim's Permissions → Assets screen lists, per table, how many records inherit their permissions and how many carry rules of their own. Since 10.5.8 it has also been reporting almost all of them under **Parent Drifted**, alongside a row of **Section permission records** marked as needing cleanup.

Nothing was actually wrong with those records. The screen was checking them against the wrong expectation: it asked whether each record's permissions hang directly off Proclaim, when since 10.5.8 they correctly hang off their section — Messages, Teachers, Media Files and so on. Everything filed correctly was reported as misfiled.

The giveaway, if you saw it, was that the Parent Drifted number matched the Custom Rules number exactly on every row.

### ⚠️ Clean Up was undoing your per-section permissions

This is the part worth reading if you have pressed that button.

Because every record looked misfiled, **Clean Up** set about "repairing" them. It deleted the section permission records — the ones that hold your per-section settings — and moved every record's permissions back onto Proclaim itself. A rule set on, say, Messages then had nothing left to apply to.

It did this quietly, and it could run during an update as well as from the button.

Clean Up now leaves correctly filed records alone, keeps your section permission records, and repairs only what is genuinely misfiled.

### If your permissions were already flattened

Updating restores the section permission records by itself. Records that were moved off them are put back the first time you run **Clean Up** on the Assets screen, or the migration wizard — it is not done automatically, so nothing changes underneath you without being asked for.

Your per-section settings themselves are not recoverable if the records holding them were deleted, so it is worth checking Permissions after updating and re-applying anything that has gone.

### Requirements

Joomla 5.4 or later, PHP 8.3 or later. Unchanged.

## 10.6.1

*Released 2026-08-29*

A patch release fixing three problems. If you have installed 10.6.0, this is worth taking.

### The "servers waiting to be migrated" notice would not go away

If Proclaim told you that servers were waiting to be migrated, migrating them did not clear the message. Neither did unpublishing or deleting the servers it was pointing at. The notice appeared on the dashboard, in System Health, and at the end of a restore, and it stayed there.

The count was looking at the wrong thing. When Proclaim finishes migrating a server it retires it, but the record keeps its original type — so the count went on including every server you had already dealt with. It could only ever have reached zero if you deleted the records outright.

It now counts servers that are genuinely still waiting. Migrating them clears the notice, and servers you have trashed or unpublished yourself are no longer counted against you.

If you have been looking at that message since updating to 10.6.0 and could not work out what was left to do: the answer may well be nothing, and this release will say so.

### The Assets screen showed a spinner that never finished

Opening Permissions → Assets showed a loading spinner and left it there. Pressing **Refresh** loaded the table, and it behaved from then on, so the problem only appeared on the first visit after an update or a new login.

Nothing was actually loading. The screen was waiting for information it had never asked for. It now requests it when you open the screen, which is what the spinner was always claiming.

### Browse opened without searching for your message

On a media file, **Browse** is meant to start by searching for the message you are working on, rather than showing you the whole channel. It had stopped doing that and opened on an unfiltered list, so you had to type the title in yourself every time.

This affected the YouTube, Vimeo and Wistia browsers, and the series box in the message wizard alongside them. All four now fill in the title again.

Unlike the two above, this one was not introduced by 10.6.0 — it broke when the underlying Joomla field changed, and had been quietly doing nothing for some time.

### Requirements

Joomla 5.4 or later, PHP 8.3 or later. Unchanged from 10.6.0.

## 10.6.0

*Released 2026-08-29*

### System Health

Proclaim now has a **System Health** panel on its Administration screen. It runs 24 checks and shows you what it found, including the ones that are passing.

Until now the dashboard carried eight separate notices with three different ways of dismissing them, and once you cleared one the information was gone rather than merely quiet. Health checks stay put. Clearing a notice on the dashboard never removes it from Health, so "why is that field missing?" or "why did nothing sync?" always has somewhere to be answered.

What it reports on: your database schema, scheduled tasks, permissions, media protection, template files, the scripture library, server connections, YouTube quota, and configuration settings whose effects are easy to mistake for a broken feature.

Three are worth calling out because nothing reported them before:

- **Restricted media that is still reachable.** An access level controls the *link*, not the *file*. A restricted recording stored under your site's web root is readable by anyone who has the address, and no screen said so.
- **YouTube daily quota.** The quota resets on a fixed schedule, so running out is not something that retries — a sync simply stops part way and looks like a sync that found nothing.
- **Backups.** How long since Proclaim last took one. A restore drops every Proclaim table before it writes anything, so that is worth knowing before you need it.

### Uninstalling Proclaim no longer leaves the job half done

⚠️ If you have "drop tables on uninstall" enabled, please read this.

Uninstalling would delete Proclaim's permission records and then stop, leaving every table in place. Your sermons were still there but nothing governed access to them, and the tables that should have gone remained. This had been the case since March.

It now drops the tables first and clears the permission records afterwards, so an interruption leaves the recoverable half of the job undone rather than the unrecoverable one. Three tables the uninstall had never removed are now cleaned up too.

The uninstall also no longer touches anything belonging to another extension whose name happens to begin the same way as Proclaim's.

### Restores tell you what is still outstanding

A finished restore used to report one line saying it worked. It now lists what was actually restored — tables, scheduled tasks, template files, configuration — and separately what still needs your attention, or says plainly that nothing does.

It will tell you if media records were restored without their files, which is the normal state after moving to a new server: a database backup carries the records, not the recordings.

### Template layouts

Custom template layouts were being written where the front end does not read them, so an edit could appear saved and change nothing. They are now written to the folder the site actually renders from, and exporting a template and importing it again produces the template you exported.

*The import still put template code on the first template on the site, until [10.7.10](What's-New-v10.7) fixed it.*

### Fixes

- Playlists are now included in Proclaim's permission maintenance. Their permission records were invisible to the Assets screen and to the clean-up tools, and a backup could not reattach them.
- The layout editor's element controls no longer run off the edge of a narrow card. They collapse into a menu instead, so every control stays reachable — including by keyboard.
- The permissions Clean Up screen now shows the section rows it would remove, instead of reporting fewer than it was about to act on.
- Simple Mode no longer discards a message's description, scripture references or teachers when saving.
- One copy of each translation is shipped, rather than two that could disagree.

### Accessibility

Element controls in the layout editor meet the minimum target size, and remain operable by keyboard when collapsed into a menu.

### Requirements

Joomla 5.4 or later, PHP 8.3 or later.
