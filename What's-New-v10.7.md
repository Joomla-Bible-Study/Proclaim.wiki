# What's New in Proclaim 10.7

## 10.7.17

*Released 2026-12-23*

### Updates and backups

- **Updates no longer delete the site's pages on a case-insensitive
  filesystem.** On macOS, Windows and some Docker setups, an update removed
  the current site views along with old ones whose names differed only in
  letter case, and the front end returned "page not found". Linux hosting
  wasn't affected. Updating to 10.7.17 puts back any files that were lost.
- **Backups from before 10.5.8 restore with their scripture references.** The
  references are moved into the scripture references table during the
  restore, as an update does, instead of staying hidden.
- **Backups that still contain the Bible translations table restore.** The
  Admin Center's restore rejected them as "not a CWM-Proclaim SQL File". That
  table is now skipped, and your site's own translations are kept.

### Scripture

- **API.Bible passages credit API.Bible.** They show "Scripture provided by
  API.Bible", linked to api.bible, after the copyright line: on message
  pages, in tooltips, and after changing the Bible version. API.Bible asks for
  this on its free Starter plan, the plan the setup wizard's free key gives.
  Passages from other sources look as before.
- **API.Bible passages are cached for 30 days at most,** whatever the cache
  setting says, as API.Bible's terms require. Passages cached for longer are
  fetched again once they are older than 30 days. Other sources keep the full
  setting.
- Includes CWM Scripture library 1.1.34 and ScriptureLinks 1.2.30.

### Other fixes

- **The series podcast page** no longer shows a PHP notice for a media file
  without a create date.
- **The YouTube add-on's Google API client** is updated to 2.20.3.

## 10.7.16

*Released 2026-12-15*

### Servers

- **A Connection column on the Servers list.** It shows a badge for each
  credential a server has filled in: "API key" and "OAuth connected" for
  YouTube, "Access token" for Vimeo, "API token" for Wistia, and "Client
  credentials" for Resi. Nothing is shown for a missing credential, and no
  key, secret or token value appears in the list.
- **The YouTube server form shows the right OAuth status.** After a
  successful connection it always said "Not Connected" with a Connect button,
  although the connection worked. It now shows **Connected** with
  **Disconnect**.

### Series

- **Renumber a series' episodes in one step.** Select one or more series on
  the Series list and choose **Actions → Renumber episodes**, or use the
  **Renumber episodes** link beside a duplicate in the Episode Number Audit.
  A preview lists every message's current and new number. You choose the
  order (message date or the manual ordering), the first number and which
  states to include. Trashed messages are never numbered.
- Applying writes what the preview showed. It's refused if the series changed
  since the preview, or if a message whose number would change is checked out
  or is one you can't edit. A combined number such as `2+3` keeps one number
  per part, and messages left out have their numbers cleared so the new
  numbers can't collide with them.
- **Renumber over the REST API.** `POST
  /api/index.php/v1/proclaim/series/{id}/renumber` takes the same options.
  `{"preview": true}` returns the plan and writes nothing. Send its
  `fingerprint` back to apply the plan only if the series hasn't changed.
- **An overlapping episode number is refused.** Saving a message whose number
  overlaps another one in its series, such as `5` beside `5+6`, or `4+5` beside
  `4`, is now refused, as an exact duplicate already was. The message names the
  number it overlaps and links to that message. The CSV import refuses an
  overlapping number in the same way, for a new row or for an update. An update
  that keeps the number and series it already had still imports.

### Media files

- **YouTube media files get their duration.** A YouTube media file's duration
  showed as "—", because it was only read when a media file was saved with a
  new filename or server. Now:
  - **Sync from YouTube** on the message edit screen reads the duration in the
    same request, shows it, and saves it to the media file when it has none.
  - A new **Fill missing durations** button on the Media Files list fills
    every YouTube media file you can see and edit that has no duration. It
    asks YouTube about 50 videos per request and handles up to 500 files per
    run. It says what it couldn't fill and why: a video YouTube gave no
    duration for (removed, private or still live), a file that doesn't name a
    video, a server without an API key, a failed request, or a used-up quota.
  - The **Proclaim Platform Stats Sync** task fills missing durations from the
    request it already makes, at no extra quota.

  A duration you set by hand is never replaced.

### Images

- **A save no longer drops an image that fails its check.** Before, any save
  of a message, series or teacher whose image failed validation lost the
  image, even a save that only fixed a typo in the title. The image the record
  already has is now kept, with a warning. A new image that fails is still
  refused, and the record keeps the image it had. Most of these images were
  JPEG files named `.png`: thumbnails that Proclaim made before 10.1.
- **Fix Image File Names, in Image Tools.** A new panel in the Admin Center's
  Image Tools finds images whose file name doesn't match their type, such as
  a JPEG named `.png`. It renames each to its real type and updates the
  messages, series, teachers, podcasts and locations that use it. It doesn't
  rename a file outside Proclaim's image folders, or one whose new name
  another file already has, and it says which those are.
- **Save as Copy keeps the original's image.** Saving a copy of a message,
  series or teacher that has an image used to delete the original's image
  file. A save now copies the image and leaves the original in place. It moves
  a file into the record's folder only when the file was just uploaded to
  Proclaim's image folders. Choosing another record's image, or one from
  elsewhere in the media library, no longer deletes it either.

### Setup

- **A new site gets the setup wizard again.** Every new site starts with the
  install's sample message, and the control panel took that to mean the site
  wasn't new, so it never offered the setup wizard. It does now.
- **AI Assist in the setup wizard.** The wizard's AI step asks for the
  provider, the API key, the writing voice, your church's faith tradition and
  the other sources it may cite. Picking a tradition fills in its usual
  writings. The key is never shown back, only whether one is saved.
- **A one-time prompt after updating.** On a site that updates, Proclaim's
  control panel shows a **Set up AI Assist** notice while AI Assist has no API
  key or no faith tradition, unless the site is in Simple Mode, which hides AI
  Assist. It opens the same step on a page of its own, and goes away once you
  save it or choose **Not now**.

### AI Assist

- **Fetch models works again.** On the AI settings, **Fetch models** had
  failed for every provider since 10.7.1 with "The most recent request was
  denied because it had an invalid security token". If the settings page was
  open before the update, reload it with a hard refresh.
- **The model list comes back when the settings load** whenever an API key is
  set. With "Provider Default" chosen it used to come back empty, as if its
  cache had been cleared.
- **Gemini lists all its models**, not only the first 50. With no model
  chosen it now uses `gemini-flash-latest`, Google's name for its newest
  Flash model, instead of `gemini-2.0-flash`, which Gemini no longer lists.
- **A new voice takes effect at once.** Generating again within a few minutes
  of changing the AI Assist voice returned the text written in the old voice.
- **Chapters fit the video.** Suggested chapters now use the video's length and
  follow YouTube's rules: the first at 0:00, each at least 10 seconds long, the
  last before the end. When the length isn't known, AI Assist skips chapters and
  says so. Use **Sync from YouTube**, or set the media file's duration, then try
  again. A message without a media file asks for none.
- **Fixed: chapters on newer Gemini models.** With chapters ticked, AI Assist on
  `gemini-flash-latest` often failed with "Response was cut off", or showed
  chapter titles ending in "undefined". 10.7.15 has the same problem if that
  model is chosen.
- **Your church's faith.** Three new settings tell AI Assist about your church:
  - **Faith tradition:** AI Assist writes within it.
  - **Beliefs to keep to:** it keeps its own explanations consistent with them.
  - **Other sources it may cite:** it may point readers to them by name, but
    says what one teaches only when the message itself does.

  Pick a tradition from the suggestions and its usual writings fill in. For
  example, Lutheran fills the Book of Concord, and Seventh-day Adventist the 28
  Fundamental Beliefs.
- **Your own instructions.** **Additional instructions** are added after AI
  Assist's built-in guidance, for your audience, tone or anything else. They
  can't change the format AI Assist replies in. Clear the box to go back to the
  built-in guidance alone.
- **Study text length.** Choose **Standard** (800 to 1,500 words) or **Short**
  (300 to 600 words). Short is quicker on slower models.
- **The message's Bible translation.** When AI Assist quotes a short phrase of
  scripture, it uses the message's own Bible version. A message with no
  scripture gets the site's default translation.
- **It works only from what it's given.**
  - It no longer recaps points or stories it hasn't been told about.
  - It prefers your site's existing topics.
  - It writes in the message's language.
  - It points to scripture rather than quoting long passages.
  - A message with nothing to go on gets a request for a title, a scripture
    reference or a video.
- **Simpler setup.** The AI settings are now in two panels, **AI Provider** and
  **How AI Assist writes**. Until an API key is entered, only the provider and
  the key show.

## 10.7.15

*Released 2026-12-12*

### Fixes

- **AI Assist has two minutes to generate, not 20 seconds.** Generating the
  Study Text could fail with "Operation timed out after 20002 milliseconds
  with 0 bytes received". Every request to the AI provider was cut off after
  20 seconds, though the screen says the Study Text may take one to two
  minutes. Generation now has 120 seconds. Fetching the provider's model list
  and looking up a video keep the 20-second limit.
- **AI Assist no longer depends on one long browser request.** On servers that
  run PHP through PHP-FPM or LiteSpeed, AI Assist answers the browser at once
  and generates in the background, and the edit screen checks back every two
  seconds until the content is ready. Other servers generate while the request
  waits, as before. The AI Assist button is disabled while it works, and a
  different request started meanwhile, from another tab for example, gets a
  message asking you to wait for the first to finish.
- When the provider takes longer than two minutes, or the server stops the
  request, AI Assist says what happened and what to try, instead of showing
  the connection library's message.

## 10.7.14

*Released 2026-12-11*

### Security

- The YouTube server add-on's own copy of the Guzzle HTTP library is updated
  from 7.15.2 to 7.18.0, which fixes five advisories. The two rated medium
  were a malformed proxy URL that could silently bypass the configured proxy,
  and a malformed bracketed host that could get past host-based checks. The
  [release notes](https://github.com/Joomla-Bible-Study/Proclaim/releases/tag/v10.7.14)
  link all five.
- Two of the libraries Guzzle relies on are updated with it: guzzlehttp/psr7
  to 2.13.7, which also fixes a medium-rated advisory, and guzzlehttp/promises
  to 2.6.2.
- The add-on only sends requests to Google's servers, and Proclaim sets no
  proxy for them, so the practical risk was low. There are no database
  changes, and nothing to do after updating.

## 10.7.13

*Released 2026-12-10*

### Bible translations

Proclaim now bundles CWM Scripture 1.2.29, with library 1.1.33.

- Turning off the ScriptureLinks content plugin, for example to stop
  `{scripture}` tags in articles, no longer turns off translation management
  in the Admin Center. Its requests now go to the CWM Scripture Protection
  system plugin, which the installer enables, and System Health warns if it is
  disabled. System Health still warns about the content plugin too, because
  message pages use it for their `{scripture}` tags.
- Messages from downloading, updating and removing translations show text
  instead of language keys on the ScriptureLinks settings page.
- The count under the translations list, such as "Showing 36 of 245
  translations", and the usage badge show their numbers instead of "%d".

### Scripture links

- **Automatic linking works again.** With ScriptureLinks' Mode set to Auto,
  pages with content failed with an error, because the pattern that finds
  references didn't compile. Tag mode, the default, was never affected.
- **Automatic linking finds book names in the site's language,** such as
  "Johannes 3:16" on a German site, and names that begin with an accented
  letter, such as "Ésaïe".
- **A reference such as "Jude 5"**, in a book with only one chapter, means
  verse 5, as those books are cited. Before, it asked for a chapter the book
  doesn't have.

### Fixes

- The Proclaim task plugin's description in the Plugins manager reads
  "Offers task routines for Proclaim" again. Since 10.1, in every language, it
  ran on into the next line and showed that line's text as well.
- The description of the Landing Page option that places an item above or
  below the "more" button now shows the word "more" in quotes. In English and
  five translations it showed `"_QQ_"` around the word, which Joomla 4 and
  later display as typed.
- The Czech, German and Hungarian descriptions of the scripture text source
  close the quotes they open around Local, GetBible.net and BibleGateway.
- Updating removes a sample backup that 10.7.x releases up to 10.7.12 shipped
  by mistake. It appeared in the list of backups to restore, and restoring it
  would have replaced the site's messages, series and teachers with sample
  data. It also made the Recent Backup health check pass on a site that had
  never been backed up.

### Also

- The analytics charts use Chart.js 4.6.3, a maintenance release of the chart
  library.

## 10.7.12

*Released 2026-12-07*

### Bible book names

Proclaim now bundles CWM Scripture 1.2.26, with library 1.1.31. ScriptureLinks
keeps its name in every language: its title had been machine-translated in
Czech, German, Norwegian and Dutch, which made it hard to find in the plugin
list.

- French, Italian, Brazilian Portuguese, Russian, Japanese, Korean and
  Simplified Chinese sites show the Bible book names in their own language.
  They showed the English names before.
- The Czech, German, Spanish, Hungarian, Dutch and Norwegian translations
  correct 40 book names that had been a translated English word, such as
  "work" for Job.
- Norwegian sites now show the Bible book names in Norwegian, and references
  typed with Norwegian names are recognized. The library's Norwegian
  translation shipped under a language tag Joomla doesn't use, so those sites
  saw the English names until now.
- The names used before still work in their own language. A reference saved
  with one, such as "Akte 2:1" on a German site, keeps its book when you save
  the message again.

### Fixes

- Saving a message again keeps the book of a scripture reference typed in
  another language. Before, a reference such as "Johannes 3:16", typed by a
  German editor, lost its book when an English editor saved the message. It
  then dropped out of the book filter, the books landing page and related
  messages.
- Saving a message no longer deletes a scripture reference that was stored
  without its text. An update that moved references out of the old message
  columns, typically one coming from 9.x, left them without text until the
  next update, and saving such a message in between removed them. Those
  references now get their text when they're moved, and the edit form shows
  any that still lack it.
- Norwegian sites now see Proclaim in Norwegian. The translation shipped under
  the language tag no-NO, but Joomla's Norwegian (Bokmål) language pack uses
  nb-NO, so Joomla never loaded it. The update removes the old no-NO copies.
- The Schema.org, Web Services and ScriptureLinks plugins now install their
  Czech, German, Spanish, Hungarian, Dutch and Norwegian translations. Before,
  they showed English on every site.
- A scripture reference written as a range of whole chapters, such as
  "John 3-4", is recognized as chapters 3 to 4. Before, the message form saved
  it without its book, and a ScriptureLinks tag written that way didn't link.
  Bible Brain passages now include every chapter of a reference that spans
  chapters, where they showed only the first.
- A scripture reference that is just a book's name, such as "Psalms", is saved
  as the whole book. Before, the message form saved it without its book, and
  the CSV import left it out.
- Save as Copy keeps the book of a scripture reference typed in another
  editor's language, such as "Johannes 3:16". Before, the copy saved it
  without its book.
- Translations call Proclaim by its name. Machine translation had renamed
  it in over 300 places: the component appeared as "CWM-Proclamar" in Spanish
  and "CWM-Proklamer" in Norwegian, and plugin titles read "Aufgaben -
  Verkündet" or "Sistema - Proclamar". Later translation updates keep the
  name as written.
- Extensions: Manage shows the package's name and description in Czech,
  German, Spanish, Hungarian, Dutch and Norwegian. The package's translations
  were never installed, so it showed English on every site.
- The task plugin is now called "Task - Proclaim", as Joomla's own task
  plugins are named. It was "Tasks - Proclaims".
- Translations keep the names of the services and extensions Proclaim works
  with, such as Apple Podcasts, Podcast Index, TuneIn and Sermon Speaker.
  Machine translation had turned Sermon Speaker into the Czech name of the
  book of Ecclesiastes, and the Spanish podcast settings told admins to
  register at "pódcastindex.org", a domain that doesn't exist.
- The warning shown on sites that still have 9.x data links to the Admin
  Center again. The link led nowhere in every language but German.
- Translations say "series" where they showed the English word "Theme", such
  as German "Link to Theme" for Link to Series. 54 of those strings had never
  been translated, and now are.
- Some translated labels no longer show stray quotes or a translated note, such
  as Czech "Nastavit oprávnění" ; recenze, and the English Upload button no
  longer shows an opening quote.

## 10.7.11

*Released 2026-12-04*

### Fixes

- Importing a template stops with its message when no file is chosen or the
  upload fails. Before, it carried on and showed PHP warnings. A file with
  nothing to import now says so, and the upload no longer stays behind in the
  temp folder.
- Upgrading from before 10.1.0 no longer shows "Error Updating Update version"
  for 10.1.0-20260209 and 10.1.0-20260303. Nothing had failed: those two update
  files hold only comments.
- The clean-up after a backup keeps as many backups as "Number of backup files
  to keep" says. Before, the backup folder's `web.config` counted as a backup,
  so one fewer was kept, and of two backups made on the same day, the newer one
  could be deleted.
- The CSV import matches the columns "Message Date", "Message Type", "Message
  Series" and "Message Notes" to their own fields. Before, all of them matched
  Title. Headers written with underscores or hyphens, such as `message_type`,
  match too.
- Deleting a playlist also removes Proclaim's list of the videos on it. Before,
  that list stayed in the database after the playlist was gone. Media files,
  and the playlist on YouTube, are not touched.
- Typing the name of a built-in topic, such as "Prayer", as a message's topic
  uses that topic instead of creating a second "Prayer". A CSV import's topic
  column now does the same.
- The message links in the Control Panel's statistics open the message editor.
  Before, they led to an error page.

### Also in this release

- The YouTube addon's Google API library is updated to 2.20.2. Its fixes are
  for service-account sign-in and custom API domains, which the addon doesn't
  use, so nothing changes in how the addon behaves.
- The phone number field on the teacher form uses intl-tel-input 29.5.13, with
  updated phone-number data.
- The Analytics charts use Chart.js 4.6.2, a bug-fix release for chart
  resizing, legends and axis labels.

## 10.7.10

*Released 2026-12-04*

This release fixes eight security problems, and several ways Proclaim could
change or remove data it shouldn't: importing a template, archiving, saving a
media file without its playlists, a failed migration step, and a finished
restore. Each of those sections says how to check whether your site was
affected.

### Security fixes

This release fixes eight security problems. Each item below links to its
advisory.

- **Backups** get a random part in their names, so a backup's address can't
  be guessed. Backups already in the backup folder are renamed when you
  update, with the old name kept in front.
  ([GHSA-43p3-wvxf-24vq](https://github.com/Joomla-Bible-Study/Proclaim/security/advisories/GHSA-43p3-wvxf-24vq))
- **Backup, restore and asset repair** need Proclaim's **Configure**
  permission, as the Administration screen already does. A user who could
  only open Proclaim's administration can no longer use them.
  ([GHSA-p6c4-rx97-g964](https://github.com/Joomla-Bible-Study/Proclaim/security/advisories/GHSA-p6c4-rx97-g964))
- **A restore upload** is taken only as a `.sql` or `.zip` file.
  ([GHSA-p6c4-rx97-g964](https://github.com/Joomla-Bible-Study/Proclaim/security/advisories/GHSA-p6c4-rx97-g964))
- **Titles, names and labels** are printed as text everywhere. Markup typed
  into a message title or a topic name is removed when it's saved, and markup
  in other names and labels shows as typed instead of being applied.
  ([GHSA-vgpf-h4h8-gw8c](https://github.com/Joomla-Bible-Study/Proclaim/security/advisories/GHSA-vgpf-h4h8-gw8c))
- **Media file settings**, such as link text and player sizes, are printed as
  text, and an address that isn't a web or media address isn't used.
  ([GHSA-vgpf-h4h8-gw8c](https://github.com/Joomla-Bible-Study/Proclaim/security/advisories/GHSA-vgpf-h4h8-gw8c))
- **Podcast feed filenames** must end in `.xml` or `.rss` and stay in the site
  root or a folder of the site's own, outside Joomla's folders. If **Validate
  Podcasts** reports a podcast's filename, give it a new one.
  ([GHSA-mgww-fwp9-8vrv](https://github.com/Joomla-Bible-Study/Proclaim/security/advisories/GHSA-mgww-fwp9-8vrv))
- **Media files** are served, deleted or moved into protected storage only
  from places media can be. A media file whose recorded filename points at the
  site's own files or private folders is refused.
  ([GHSA-4m9r-vfg9-hxwx](https://github.com/Joomla-Bible-Study/Proclaim/security/advisories/GHSA-4m9r-vfg9-hxwx))
- **The YouTube API key** no longer appears in error messages when a request
  to YouTube fails.
  ([GHSA-j522-f7mc-2qhq](https://github.com/Joomla-Bible-Study/Proclaim/security/advisories/GHSA-j522-f7mc-2qhq))
- **The media files list** checks its sort order where the query is built.
  ([GHSA-cx3v-qf8m-g787](https://github.com/Joomla-Bible-Study/Proclaim/security/advisories/GHSA-cx3v-qf8m-g787))
- **Archive** takes only a day, month or year as its time frame's unit, so the
  unit can't change the database query. Before 10.2.0, any user who could open
  Proclaim's administration could send one.
  ([GHSA-q42w-c8jc-f2hj](https://github.com/Joomla-Bible-Study/Proclaim/security/advisories/GHSA-q42w-c8jc-f2hj))

Another advisory published at the same time,
[GHSA-mm9v-82cp-hmmc](https://github.com/Joomla-Bible-Study/Proclaim/security/advisories/GHSA-mm9v-82cp-hmmc), covers a problem fixed in
[10.7.2](#1072). Sites on 10.7.2 or later already have that fix.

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

### Restoring from the backup folder

A backup is zipped unless you turn compression off. Choosing a zipped backup
from the backup folder, or from tmp, stopped the restore with "not a Proclaim
database". It now restores: Proclaim reads the dump inside the zip and leaves
the zip where it is.

A finished restore also deleted the file it had read. For a backup chosen from
the backup folder, that was the backup itself. A restore now deletes only the
copies it made.

**If you've restored a backup from the backup folder:** it may have been
deleted afterward. Make a new backup with **Administration > Backup /
Restore**.

### Other fixes

- **Protecting and unprotecting media files** works on Windows servers. Before,
  it was always refused there.
- **Deleting a media file on a Local server** deletes its file when the stored
  filename starts with a slash, such as `/images/biblestudy/media/talk.mp3`.
  Before, the file stayed on disk.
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

## 10.7.9

*Released 2026-11-25*

Proclaim 10.7.9 makes the REST API work with the Access Web Services
permission that Joomla 5.4.11 and 6.2.1 added, and closes the API's public
mode. It also makes the comment captcha work again, and keeps podcast feeds
building when one podcast can't be.

### The REST API and Joomla's Access Web Services permission

Joomla 5.4.11 and 6.2.1 added a permission, Access Web Services, that a user
needs on a component before any API request to it is accepted. Proclaim now
declares it:

- You can grant it on Proclaim alone, in **Components > Proclaim > Options >
  Permissions**. Before, the only place to grant it was Global Configuration,
  where a grant opens the API of every component.
- Saving Proclaim's Options no longer removes it. When you updated Joomla, it
  gave Access Web Services to every group with the Manage permission, and the
  next save of Proclaim's Options could take that away again.
- Proclaim doesn't grant it to anyone when it installs, just as Joomla doesn't
  for its own components, so giving an account API access stays a deliberate
  step.

If an API client gets "403 Forbidden" after you update Joomla, grant its user
group Access Web Services on Proclaim. The
[REST API page](https://github.com/Joomla-Bible-Study/Proclaim/wiki/REST-API)
on the wiki has the steps.

### The API has no public mode

The **Allow public reads** option on the Web Services - Proclaim plugin is
removed. Every API request now needs a token. To publish your messages for
anyone to read, use Proclaim's RSS and podcast feeds, which don't use the API.

If you had public reads turned on, a client that reads without a token now
gets "401 Unauthorized". Give it a token for a user that has API access.

### Other API changes

- A delete that Joomla refuses, such as for an item that isn't trashed yet,
  now answers "409 Conflict" on every supported Joomla version. On Joomla 5.4,
  and on 6.0 to 6.2.0 when a plugin vetoed the delete, it answered "204 No
  Content", and the action log recorded a deletion that didn't happen.
- Proclaim's API log records requests refused for lacking a permission,
  including the ones Joomla refuses before Proclaim sees them.
- Action log entries for messages changed through the API name the message,
  not just its number.

### The comment captcha works again

The comment form on a message shows a captcha again when Proclaim's
**Options > Captcha**, or your site's default captcha, names an enabled
captcha plugin. Before, a site with a default captcha refused every comment.
To turn the captcha off for comments only, set Proclaim's Options > Captcha to
None.

When a comment fails the captcha check, the message now says so, instead of
"Incorrect Key".

### Podcasts

- One podcast that can't be built no longer stops the others. The remaining
  feeds are still written, and the one that failed is named and logged.
- A podcast needs a title, a website and a file name to be saved, including
  through a batch edit.
- A new System Health check, **Podcast feed settings**, lists the published
  podcasts that are missing settings their feed needs.
- An episode whose media file has no date takes its message's date, and is
  ordered by it. Before, it stopped the whole feed build, or was the first
  episode the episode limit left out even when it was the newest.
- The podcast the setup wizard creates now builds.

### Control panel

- **Start Tour** appears only while Joomla's System - Guided Tours plugin is
  enabled.
- The Getting Started post-install message's link starts the Getting Started
  tour.

## 10.7.8

*Released 2026-11-18*

Proclaim 10.7.8 brings the bundled CWM Scripture up to 1.2.21, with its security fix, and fixes PHP warnings on admin pages and on newer PHP versions.

### Security fix in the bundled CWM Scripture

Proclaim now bundles CWM Scripture 1.2.21, up from 1.2.18. It includes the security fix from CWM Scripture 1.2.20. The translation tools in the plugin's settings, and on the Scripture tab of Proclaim's Admin Center, could be used by anyone visiting your site, without logging in. A visitor could delete your downloaded Bible translations (all except KJV and WEB), or keep starting large downloads. These tools now work only in your site's administrator, for users who can manage and edit plugins. Details are in [GHSA-g2v4-h5q3-xcwh](https://github.com/Joomla-Bible-Study/CWMScriptureLinks/security/advisories/GHSA-g2v4-h5q3-xcwh).

If you already updated CWM Scripture to 1.2.20 or later on its own, your site has this fix.

### Fixes

- The media files list, the message edit form and the message picker no longer print a PHP "Deprecated" warning for a media file or message without a date.
- On PHP 8.4 and 8.5, downloading the CSV import template no longer raises a deprecation notice. On PHP 8.5, neither do streamed media downloads.
- The Validate Podcasts report no longer says "Podcast image not found" for artwork chosen with the media field.
- The setup wizard's sample message now shows its teacher.

### PHP

On a PHP version older than 8.3, Proclaim now switches itself off instead of breaking your site. That can happen when a host moves a site to an older PHP after Proclaim was installed. In the administrator, a notice explains why, and opening Proclaim returns to the dashboard. On the site, Proclaim's pages report "service unavailable" until PHP is upgraded.

PHP 8.3 is supported until Proclaim 11 is released. Proclaim 11, and the other CWM extensions from then on, require PHP 8.4 or later.

## 10.7.7

*Released 2026-11-17*

Proclaim 10.7.7 fixes links in the format of older Proclaim versions, so they
open the right message, teacher or series at its current address.

### Old links reach the right page

Sites upgraded from Proclaim 9 or earlier still get visitors on links in the
old format, from search engines, bookmarks and shared posts. Proclaim sends
those visitors on to the current page, but some of the links failed:

- An old link that did not start with a menu item's address, such as
  `/sermon/671-title/1`, ended on "page not found".
- An old link that carried only a message's number, such as
  `/sermons/sermon/671`, was not recognized and also ended on "page not found".
- Old download links went to a plain `index.php?...` address instead of the
  site's search engine friendly one.

Old links now go to the same address the site uses for that message, teacher
or series everywhere else, built from the site's own URL settings: search
engine friendly URLs, URL rewriting and the URL suffix. A link to a message
that is unpublished or no longer exists still shows "page not found".

If you added a rule to your server's configuration, such as `.htaccess`, to
redirect old Proclaim links yourself, those links never reach Proclaim. Update
to 10.7.7 first, then remove the rule.

## 10.7.6

*Released 2026-11-17*

Proclaim 10.7.6 fixes the message list's filters and paging on sites that use
Joomla's cache.

### The message list filters and pages on cached sites

On a site with Joomla's system cache turned on, the message list's filters,
search and page links showed "Could not load results. Please try again." for
nearly every visitor, from 10.5.6 on. The cached list carried a security token
that belonged to whichever visit filled the cache, and Proclaim refused every
other visitor's request.

The list now filters, searches and pages for every visitor, whether the page
comes from the cache or not. Nothing needs to change in your site's settings.

If your site was also affected by the problem 10.7.5 fixed, where the list's
menu item has an alias such as `sermons`, this is the second half of the same
symptom: after 10.7.5 the list's requests reached Proclaim, and on a cached
site they were then refused.

## 10.7.5

*Released 2026-11-17*

Proclaim 10.7.5 is a maintenance release. It fixes filtering, searching and
paging on the message list for sites whose list has an address ending in a
name like `sermons`, and updates the libraries Proclaim bundles.

### The message list filters and pages again

Proclaim redirects links left over from the old Bible Study component to the
pages that replaced them. Since 10.2.0, that redirect also caught some of
Proclaim's own requests. If the menu item for your message list has the alias
`sermons`, or another name the old component used for a page, such as
`latest`:

- choosing a filter, searching, or moving to another page showed "Could not
  load results. Please try again.";
- only the first page of the list could be reached.

Proclaim now leaves its own requests alone, and the list filters, searches and
pages as it should. Old Bible Study links, including old download links, still
redirect.

*On sites using Joomla's system cache it still failed until 10.7.6; see above.*

Two related fixes:

- On a site installed in a subfolder, such as `example.org/church/`, old
  message and landing-page links were sent to an address that named the folder
  twice, and failed. They now stay within the folder.
- An old landing-page link on a site whose message list is the home page now
  goes to the home page.

### Also in this release

- The YouTube addon's Google API library is updated to 2.20.1, with its
  authentication library at 1.55.3. These are maintenance updates, and nothing
  changes in how the addon behaves.
- The bundled CWM Scripture package is updated to 1.2.18, with library 1.1.25.
  Both are maintenance releases, and nothing changes in how scripture behaves.

## 10.7.4

*Released 2026-11-13*

Proclaim 10.7.4 is a maintenance release. It gives every message and series an
address of its own, lets Save as Copy start the next episode in a series, sends
the comment emails that were not going out, and makes the YouTube module's live
status update by itself.

### Every message and series gets its own address

Proclaim's search-engine-friendly addresses leave out record IDs, so a message
or series is found by its alias alone. Two messages, or two series, could end
up with the same alias. They then shared one address, and only one of them
could be reached.

When you update:

- Where records share an alias, the one the address already showed keeps it:
  the published (or archived) record with the lowest ID. Links that worked
  before keep working.
- Each of the others gets a numbered alias, such as `christmas-program-2`, and
  with it an address of its own.
- A message or series with no alias gets one made from its title.
- Proclaim lists every record it renamed, with a link to edit each one. The
  same list is emailed to the Super Users who receive system emails, so you get
  it even when the update ran from a site-management service, where nobody sees
  the messages on screen.

Go through that list and give each renamed record a clearer title and alias,
for example `christmas-program-2023` rather than `christmas-program-2`.

From now on:

- A message can't be saved with an alias another message already has, and the
  same goes for series. In the administrator, if you can see the record that
  has it, the error names it and links to it.
- An alias made from the title takes the next free number, with a warning, as
  Joomla does for articles.
- Save as Copy gives the copy a numbered title and a matching alias: "The Road
  to Emmaus (2)", then "(3)" for the next copy.
- The setup wizard, the CSV import, and the PreachIt and SermonSpeaker
  converters give each message and series a free alias too.
- Restoring an older backup repairs shared aliases the same way, and lists its
  renames the same way.

### Save as Copy starts the next episode

Save as Copy on a message with an episode number in a series was refused with
"Episode number 4 is already used by … in this series", because the copy kept
the original's number. Copying last week's message is the usual way to start
this week's, so the most common copy was the one that failed.

The copy now becomes the next episode in the series. A number you type on the
copy yourself is kept, and refused only if another message in the series
already has it.

### Comment emails are sent

On Joomla 5 and 6, neither of Proclaim's comment emails had been sent since
10.1.0:

- The email to the template's **Moderation Notification Email** address when a
  comment is held for approval. Visitors whose comment was held were told
  "Comment saved, but notification email could not be sent."
- The email for each new comment when the template's **Email when comments
  entered** is on.

Both are sent now.

### The YouTube module's live status updates by itself

Around a scheduled stream, the YouTube module is meant to check whether the
stream has started and update itself without a reload. Those checks never
reached the site: each page tried once, got an error, and stopped. In every
release since 10.1.0, the live badge showed whatever was true when the page
loaded, and visitors who clicked **Notify me when live** were never notified.

Both work now. When the stream starts, the badge changes to LIVE NOW, visitors
who asked are notified, and the page reloads once to show the live stream.

- The checks run every **Status Poll Interval** (two minutes by default),
  starting **Poll Window Before Event** hours before the scheduled start and
  ending **Poll Window After Event** hours after it.
- Every visitor's checks share one answer for two minutes, so a busy page costs
  one unit of your YouTube quota every two minutes, not one per visitor.
- A check only answers about the video the page is showing, so it can't be
  used to spend your quota on other videos.

### Also in this release

Dependency updates.

## 10.7.3

*Released 2026-11-13*

Proclaim 10.7.3 is a maintenance release. It closes a gap that could put
restricted messages into your public podcast feed, ships a patched HTTP library
for the YouTube integration, repairs message links that led to the wrong page,
and fixes a set of faults that broke pages, discarded images, or sent migrated
media links to the wrong address.

### Rebuild your podcast feeds after updating

A podcast feed is written to a file that podcast apps read without logging in.
Since 10.5.8, the feed was filtered by the access of whoever *built* it, so a
feed rebuilt while an administrator was logged in could list messages meant
only for registered users or other restricted groups. The feed is now always
built as a guest would see it.

The scheduled podcast task also crashed whenever it ran from the command line
(for example from cron), so feeds on those sites may not have been updating.
Both are fixed. Rebuild each feed once after updating so the file on disk
reflects the corrected access rules.

### Security update for the YouTube integration

The YouTube server addon bundles its own copy of the Guzzle HTTP library. That
copy is updated to 7.15.2, which fixes GHSA-v5mv-p594-2x33 (a host check that
could be bypassed) and GHSA-f7vp-7xgx-4w4r (cookie scope). The addon only talks
to Google's own servers, so practical exposure was low, but the vulnerable
version is no longer shipped.

### Message links that led to the wrong page

With **Remove IDs from URLs** turned on (the default), some message links did
not open their message:

- Under a menu item whose alias is a word like `sermons` or `teachers`, a
  message whose alias starts with a number — "911 Rescue", or any title that
  begins with a numbered book such as "1 John" — was redirected to a page that
  did not exist.
- When two messages shared an alias and one of them was trashed or unpublished,
  the link could open the hidden one and show "Message Not Found".
- Older links that include the message number, such as
  `/sermons/588-911-rescue`, now forward to the message's current address with
  the full menu path. Teacher and series links do the same.

With caching turned on, a "Message Not Found" page now always tells search
engines the page does not exist, rather than only the first time it is shown.

Proclaim does not yet stop two messages from being saved with the same alias.
If two published messages share one, only one of them can be reached at that
address; give the other a different alias in its edit form.

*10.7.4 stops this; see above.*

### Images with spaces in their names

A message or series image whose filename contains a space — common for photos
uploaded straight from a phone or named like "Pastor John 2024.jpg" — failed
validation on save, and the image was cleared. Such images also failed to show
on the site, including the default images set in Administrative Settings. Both
are fixed; teacher images, which already worked, are unchanged.

### Media servers

- **Migrating legacy servers** could drop a file's remote host, so a migrated
  link to an MP3 on another site pointed at your own site instead and returned
  "not found", while the migration reported success. The host is now kept, and
  migrated servers get their permission records.
- **Legacy-type servers** can no longer be chosen for new media. Media already
  on one keeps working and can still be edited; the server picker simply stops
  offering them for new assignments.

### Pages that no longer break

- The **single message page** returned an error for a message with no teacher.
- The **custom series list layout** returned an error; the custom series
  layouts are retired in favor of the standard ones, which every template
  already supports.
- The **Proclaim module**, in its simple layout, showed blank scripture and
  media with warnings, and could return an error depending on how a setting
  had been saved. Its teacher filter also returned messages by other teachers.
- **Structured data (Schema.org)** for a message could be printed twice, or
  disagree between the edit form and the front end, depending on how the row
  was stored.
- The **REST API** now answers "not found" rather than a server error for a
  media file or server that does not exist.

### Admin forms

A round of fixes to individual form fields:

- Multi-select filters use the searchable chip picker again instead of a plain
  list box.
- Numeric settings were silently accepting any text; they are numeric fields
  again.
- Closing the series picker popup without choosing no longer leaves the series
  locked for editing.
- The multi-campus location default, and older stored icon choices, now show as
  selected.
- Two fields that displayed a raw language key, and the YouTube module's Yes/No
  switches, display correctly.

### Also in this release

Updated scripture library (lib_cwmscripture 1.1.24, ScriptureLinks 1.2.17),
API-originated action-log entries are now filterable, a broad modernization of
database query code, much fuller automated test data behind the release checks,
and dependency updates across the board.

## 10.7.2

*Released 2026-09-24*

### Security fix

- **Saving a message** in the administrator changes only that message.
  Before, a user who could edit one message could use its save to change
  another one, even a message they had been denied edit access to.
  ([GHSA-mm9v-82cp-hmmc](https://github.com/Joomla-Bible-Study/Proclaim/security/advisories/GHSA-mm9v-82cp-hmmc))

The advisory was published on 2026-12-04, with 10.7.10's.

### JPEG, WebP and AVIF images upload

Proclaim checks an upload against its own lists of allowed file types. On a
site whose lists came from an older version, a `.jpeg` image could be refused
while `.jpg` was allowed, and WebP images were refused unless you had added
them yourself.

The update adds `jpeg` where `jpg` is allowed, and `webp` and `avif` wherever
images are allowed, with their image types. It doesn't remove anything. New
installs allow all of them from the start.

Thumbnails of JPEG images are also saved under the name Proclaim looks for.
Before, they were saved as `.jpeg` and looked for as `.jpg`.

### Importing and exporting templates

Importing a template now needs the **Create** permission in the **Template
Codes** section of Proclaim's permissions, and exporting one needs **Edit**.

### Moving off legacy servers

The 9.x legacy server type is removed in Proclaim 11.0. To help you move off
it first:

- The Servers list has a **Server Type** column, and legacy servers carry a
  warning badge.
- When a published legacy server still holds media, the Servers list shows a
  **Migrate Legacy Servers** button that opens the migration wizard.
- Editing a legacy server shows a warning with a link to the same wizard.
- The System Health check for servers migrated from 9.x gives the deadline:
  migrate before you upgrade to 11.0.

The Servers list also loses its second **Trash** button. Trash is in the
**Actions** menu, as in Joomla's own lists.

### Writing media files through the REST API

- Changing a media file with `PATCH` no longer fails with a server error.
  Trashing is a `PATCH` too, so a media file can now be trashed and then
  deleted.
- Reading a media file returns its `podcast_id`. Before, it could be written
  but not read back.
- A media file's `createdate` no longer moves by the time-zone offset each time
  it is read and saved back.

## 10.7.1

*Released 2026-09-22*

Proclaim 10.7.1 is a maintenance release. It closes two ways credentials could
end up in server logs, hardens how template code is written to disk, fixes
three faults that only ever appeared on a freshly installed site, and stops two
places where the admin quietly discarded your work.

### Please rotate these keys after updating

Two settings screens used to send credentials as part of the web address rather
than in the request body. Web servers, proxies and analytics routinely record
full addresses, so those values may be sitting in log files.

- Your **AI provider API key**, if you use the AI assistant.
- **Server Test API credentials**, including the YouTube Data API key and the
  Resi client secret, if you have used the Test API button.

The release stops it happening. It cannot remove what was already written, so
issue new keys and retire the old ones.

### Template code is written more carefully

A template code record becomes a real PHP file in your site. Three faults in
how that file was named and placed are fixed: the filename is now validated on
every path that writes one, a record can no longer overwrite a layout the
package itself ships, and a template's title can no longer decide where an
export is written or what a download is called.

Permissions for template code are also clearer. Because those files are PHP
that your site runs, being allowed to create or edit them is as powerful as
being a Super User. The permissions screen now says so on the three settings
that carry it, the edit form says it above the editor, and System Health reports
any group that has it without being a Super User. Nothing is taken away — if
delegating this is deliberate, the finding can be dismissed.

### Fixed on newly installed sites

- The **Layout Editor** tab showed a Joomla error page instead of the editor.
  It affected every fresh install; a site that had been configured never saw it.
- Two accessibility faults: the control panel and location wizard now meet the
  WCAG AA contrast requirement, and article information lists are marked up so a
  screen reader can read them.

### The download button appears again

On a site with Simple Mode switched off that had never chosen a download button
style, the download control on a media file rendered as an empty link: nothing
to click, and nothing a screen reader could announce. The style is not one the
installer sets, so this was the state of any site that had not picked one
deliberately. It now falls back to a labelled download icon.

### The admin no longer discards your work

- **Saving Administrative Settings** removed every System Health finding you had
  dismissed, so they all came back. Settings that have no field on the form are
  now kept.
- **A save that fails validation** repopulated the form from the stored record
  rather than from what you had typed, silently reverting your edits. Eleven
  screens were affected, including messages, teachers, series, locations,
  podcasts, comments and templates.

### System Health

- The summary chips are now filters. Click *Needs attention* to see only what
  needs looking at; click again, or *Show all*, to go back. The panel still opens
  showing everything.
- A new check reports Schema.org records stored where the edit form cannot see
  them, which can happen on sites upgraded from older versions.
- A new check reports which user groups can write template code, as above.

### Also in this release

Better test coverage behind the scenes: the browser tests now run on every
change against both Joomla 5 and Joomla 6, the nightly checks can report their
own failures, and dependency updates across the board.

## 10.7.0

*Released 2026-09-15*

### Protected media storage works

10.6 advised moving restricted recordings into protected storage, but the
feature was only partly built. This release completes it:

- Proclaim serves files from protected storage instead of linking to them,
  and maps their addresses to the right place on disk.
- Proclaim can move a file into protected storage itself, instead of telling
  you to do it by hand.
- A podcast feed no longer lists a protected file as an episode's download,
  and System Health says so.
- System Health looks inside the protected folder, not just at its top level,
  so its count is right.
- The restricted-media list says why each file is on it and what state it's
  in.

### Fixes

- The setup wizard now creates its podcast. It stopped with an error, and on
  many upgraded sites it created no podcast without saying so.
- A guest opening an unpublished message no longer gets a server error.
- Titles containing characters such as À, Ô, œ, or Cyrillic Г and Д are no
  longer damaged by the description clean-up.
- Checking a media file's size and type for a podcast feed now verifies the
  remote server's TLS certificate, following Joomla's settings. Before, it
  didn't.
- Plays and downloads are counted only after the access check. Before, a
  visitor who was refused was counted too.
- Choosing a server type no longer submits the form and reloads the page,
  which lost what you had typed.

### Scripture

This release includes CWM Scripture library 1.1.21 and the Scripture Links
plugin 1.2.14:

- A passage that runs across chapters, such as Genesis 1:26–2:3, returns its
  verses from translations stored on your site. Before, it failed.
- **Remove all translations** and the provider clean-up work, and that screen
  reports failures instead of hanging.

### Translations

Translations are synced for six languages.
