# Backup & Restore

## Description

The Backup & Restore utility exports and imports Proclaim database content. Use it for regular backups, disaster recovery, and migrating content between Joomla installations.

## How to Access

**Components → Proclaim → Administration**, then select the **Backup** tab.

## Screenshot

![The cwmbackup screen](images/help-cwmbackup.png)

## Export (Backup)

| Method | Description |
|--------|-------------|
| **Download Backup** | Generates an SQL file and downloads it to your computer immediately. |
| **Save to Server** | Saves the SQL file to `/media/com_proclaim/backup/` on the server. |

Backup filename format: `proclaim-backup_sitename_YYYY-MM-DD_vX.X.X.sql`

## Import (Restore)

| Method | Description |
|--------|-------------|
| **Upload File** | Upload a `.sql` or `.zip` backup file from your computer. |
| **Select from Server** | Choose from backups in `/media/com_proclaim/backup/`. |
| **Advanced (tmp folder)** | For large files: upload to the server's `tmp` folder via FTP, then select from here. |

## What's Included

### Database (included in backup)

Messages, Teachers, Series, Topics, Locations, Media file records, Servers, Podcasts, Templates, Template Codes, Comments, Component Settings.

### Files (NOT included)

Images, audio files, video files, thumbnails, and all files in `/media/com_proclaim/`. These must be backed up separately via FTP or file manager.

## Migration Between Sites

1. Export a backup on the source site
2. Install Proclaim on the destination site
3. Import the backup file
4. Copy `/media/com_proclaim/` folder via FTP
5. Verify content and media files

## Version Compatibility

Backups from version 9.x and later are supported. The database schema is automatically upgraded during import if the backup is from an older version.

## What You Can Do Here

| I want to… | Go to |
|---|---|
| Take a backup before an update | [Back up](#back-up) |
| Put a backup back | [Restore](#restore) |
| Move a site to a new server | [Move between sites](#move-between-sites) |

## Back up

1. Run the export.
2. Download the file and keep it somewhere that is not the same server.

> [!IMPORTANT]
> This covers Proclaim's records — messages, teachers, series, media *records*,
> templates and Custom CSS. It does not copy the audio and video files
> themselves. Back those up separately.

Take one before every Proclaim update, every large import, and every upgrade.

## Restore

1. Upload the backup file.
2. Run the import and let it finish without navigating away.
3. Run **DataBase Fix** afterwards, then spot-check a few messages on the site.

## Move between sites

Export from the old site, import on the new one, then check media paths — media
that lived on the old server will need its server settings updating.

> [!TIP]
> A backup you have never restored is only a guess. Try restoring one to a test
> site once, before you need it.

## Quick Tips

- Schedule regular backups — at minimum, before upgrades and after bulk content changes.
- Keep both the SQL backup and a copy of `/media/com_proclaim/` for complete disaster recovery.
- The Advanced (tmp folder) method bypasses PHP upload limits, making it ideal for large databases.

## If Something Goes Wrong

| Issue | Solution |
|-------|----------|
| **Timeout during import** | Increase `max_execution_time` in PHP settings |
| **Upload file too large** | Check `upload_max_filesize` and `post_max_size` in PHP. Use the Advanced (tmp folder) method for large backups. |
| **Missing media after restore** | Copy `/media/com_proclaim/` from the source site via FTP |

## Related Information

- [[Help-cwmarchive]] — Archive utility
- [[Help-admin]] — Admin Center
