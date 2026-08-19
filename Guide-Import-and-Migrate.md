# Import and Migrate

## Description

Getting existing content into Proclaim: bulk import from a spreadsheet, moving
media between hosts, and bringing an older Proclaim or Biblestudy site forward.

## How to Access

All of these live under **Components → Proclaim → Administration**, on their own
tabs.

## Bulk import from a spreadsheet

Use this when you have a back catalogue in a spreadsheet rather than entering
hundreds of messages by hand.

1. Export your spreadsheet as CSV.
2. Go to **Administration → CSV Import**.
3. Upload the file and map your columns to Proclaim's fields.
4. Run the import.

Proclaim creates teachers, series and other entities it does not already have,
rather than failing on them.

> [!IMPORTANT]
> Take a backup before a large import. An import that maps a column wrongly is
> far easier to undo from a backup than to unpick record by record.

> [!TIP]
> Test with ten rows before importing three hundred. The mapping mistakes show
> up immediately and cost nothing to fix.

## Move media to a different host

Use this when you are changing where your recordings live — moving off your own
server onto YouTube, for instance, or between accounts.

1. Go to **Administration → Server Migration**.
2. Choose the server you are moving from and the one you are moving to.
3. Review what will change before running it.

Full detail: [[Help-servers]]

## Upgrade from Biblestudy 9.x

Older installs upgrade through **Administration → Proclaim Conversion**, which
brings across the data an older schema held.

The dedicated page covers this properly, including what changes and what to
check afterwards: [[Upgrading-From-9x]]

> [!WARNING]
> Back up both your database and your site files before any major-version
> upgrade. This is the one operation where a backup is not optional.

## After any import or migration

1. **Administration → Database** — run the table check.
2. Spot-check a handful of messages on the front end.
3. Check media actually plays, not just that records exist.
4. If permissions look odd, run **Check Assets** — see [[Help-cwmassets]].

## Quick Tips

- Imports create missing teachers and series. Tidy up near-duplicates afterwards
  rather than trying to prevent them during the import.
- Keep the original spreadsheet. If an import goes wrong, re-importing a
  corrected file beats hand-editing.
- Alias fields are generated from titles. Two messages with the same title get
  distinct aliases automatically.

## If Something Goes Wrong

| What you see | What to check |
|---|---|
| Import created duplicate teachers | Names differ by spelling or punctuation — merge afterwards |
| Some rows silently skipped | Usually a missing required field, most often the date |
| Media records exist but nothing plays | The server or path did not come across — check one media file by hand |
| Site errors after an upgrade | Run the database check, then **Check Assets** |

## Related Information

- [[Upgrading-From-9x]] — the full upgrade path
- [[Help-admin]] — the Administration screen these tools live on
- [[Guide-Maintain-Your-Site]] — backups, and what to run afterwards
