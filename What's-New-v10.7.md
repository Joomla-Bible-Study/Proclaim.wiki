# What's New in Proclaim 10.7

Notes for 10.6.0 to 10.7.9 are on the
[GitHub releases page](https://github.com/Joomla-Bible-Study/Proclaim/releases).

## 10.7.10

*In development — not yet released*

Four of these fixes stop Proclaim changing or removing data it shouldn't:
importing a template, archiving, saving a media file without its playlists,
and a failed migration step. Each of those sections says how to check whether
your site was affected.

### Importing a template changed your first template

Importing a template set the **Template File** choices on the first template
on your site, usually Default, instead of on the template the import created.
That replaced Default's own choices, so its pages could use layout files you
never picked. When the file carried no template code, the import set those
choices from template code already on the site.

An import now attaches only the template code in the file, and only to the
template it creates.

An imported template also had no access level, because an export doesn't
include one, so administrators who aren't Super Users could miss it in the
Templates list. An imported template now gets the site's default access
level, as a new template does.

**If you've imported a template:**
- Open your first template, usually Default. In its Layout Editor, check the
  **Template File** for each layout, and set back any you didn't choose.
- As a Super User, select the templates you imported in the **Templates**
  list and use **Batch** to give them an access level. Templates imported
  before 10.7.10 still have none.

### Archive changes only published items

**Administration > Archive** archived every message and media file older than
the time frame you set, whatever its state. Visitors can open an archived
message from its link, and lists show archived messages where **Show Archived
Messages** includes them. So messages and media files you had trashed or
unpublished could be seen again.

Archive now changes only published messages and media files.

**If you've used Archive:** in **Messages** and **Media Files**, filter by
**Archived** and look for items you had trashed or unpublished. Proclaim
can't tell which ones they were, so set them back by hand.

### Saving a media file without its playlists removed them

A save that didn't include a media file's playlists, such as a REST API
request that changes only its title, took the media file out of every
playlist. With **Remove videos from remote playlists** on, the next push would
also have removed the video from those playlists on YouTube.

A save now changes a media file's playlists only when it includes them.
Clearing every playlist in the edit form still removes them all.

**If you save media files through the REST API:** check their playlists in
the edit form, and add back any they lost. Adding one back also cancels its
removal from YouTube at the next push. **Preview Push** shows what a push
would remove.

### A failed migration step no longer empties Proclaim's tables

When a step of Proclaim's database migration failed, Proclaim dropped all its
tables and created them again, holding only what a new install has. Now a
failed step stops the migration with "Database not migrated." The steps
before it stay applied, and the log names the step that failed.

The migration screen also said a backup is taken before migrating. None was.
It now asks you to make one with **Administration > Backup / Restore** before
you start.

### Other fixes

- **A playlist you create by hand** now saves. Before, saving one failed with
  "Field 'params' doesn't have a default value".
- **Preview Push** in Playlists now only reads. Before, it pulled titles and
  descriptions from YouTube into your playlists and refreshed their video
  lists, as a push does. It still counts against your YouTube API quota.
- **Removing every topic from a message** clears them. Before, topics named in
  the message's text came straight back. A new message saved without topics
  still gets them from its text.
- **The Player batch for media files** changes the player, including to
  Direct link. Before, it changed nothing.
- **A new item with no language** gets All. Before, creating a message, media
  file, series, teacher, location or comment without one, from code or through
  the REST API, failed with "Field 'language' doesn't have a default value".
  The update makes this change itself. If **System > Maintenance > Database**
  shows problems for Proclaim afterward, select Proclaim and choose **Update
  Structure**.

### Accessibility and translations

- On Joomla 6.2.1 and later, the help icon in a subform column header, such as
  on the message edit form, now has a role, so a screen reader announces its
  help text. On Joomla 5.4 and 6.1, keyboard users can focus the icon to see
  that text again.
- The Czech, German, Spanish, Hungarian, Dutch and Norwegian translations have
  the strings added since their last update. They are machine translations
  corrected by hand, and corrections from native speakers are welcome.

### Under the hood

- An Administration task that dropped every Proclaim table and created it
  again is removed, with the code behind it. Nothing in the admin linked to
  it.
- Archive accepts only the day, month and year units its form offers.
- The media files MIME type batch stores the type as text, and refuses a
  value not written as type/subtype. The batch form doesn't offer it; it
  serves code that sends one.
