# Upgrading from Proclaim 9.x to 10.x

This guide covers the full migration path from Proclaim 9.x (running on Joomla 3) to Proclaim 10.x (Joomla 5+).

---

## Overview

Proclaim 10.x introduces a modernised architecture built on Joomla 5/6 MVC, PHP 8.3+, and a significantly improved database schema. Direct in-place database upgrade is supported via the built-in **Upgrade Wizard** in the Admin Center.

**Minimum requirements before upgrading:**

| Requirement | Minimum |
|---|---|
| Proclaim 9.x version | 9.2.0 |
| Joomla (new site) | 5.1.0+ |
| PHP (new site) | 8.3+ |

> **Important:** You must upgrade your Proclaim 9.x installation to at least **9.2.0** on your Joomla 3 site before migrating. Earlier 9.x versions use a schema that is not compatible with the upgrade wizard.

---

## Recommended Path: Upgrade Wizard

For most sites, the easiest approach is:

1. Install a fresh Joomla 5 site with Proclaim 10.x installed
2. Migrate your Joomla 3 database to the Joomla 5 database (standard Joomla migration)
3. Run the Proclaim **Upgrade Wizard** from the Admin Center

### Step-by-step

**1. Back up everything**

Before starting, take a full backup of your Joomla 3 site:

- Full database dump (`.sql`)
- All media files from `images/` and `images/com_biblestudy/` (or wherever your images are stored)

**2. Install Joomla 5 + Proclaim 10.x**

Set up a new Joomla 5 site. Install Proclaim 10.x from the Joomla Extension Manager.

> Do not run the Joomla installation or Proclaim setup wizard — you will be migrating data into this site.

**3. Migrate the Joomla 3 database tables**

Use a standard Joomla migration tool (e.g. JMigration, Akeeba Kickstart, or manual SQL import) to copy the Joomla 3 database tables into the Joomla 5 database.

After the migration, both the Joomla 3-era `bsms_*` tables and the Proclaim 10.x tables will coexist. The Upgrade Wizard handles the conversion.

**4. Run the Upgrade Wizard**

1. Go to **Components → Proclaim → Admin Center**
2. Click the **9.x Upgrade** tab
3. The wizard detects your legacy schema and shows the version and record counts
4. Click **Start Upgrade**

The wizard runs six sequential steps:

| Step | What it does |
|---|---|
| **Safety Backup** | Creates a full database backup before any changes |
| **Convert Parameters** | Converts legacy INI-style parameters to JSON format |
| **Schema Migration** | Adds new 10.x tables, columns, and indexes |
| **Data Migration** | Fixes menus, access levels, languages, templates, teachers, scripture references, and media paths |
| **Rebuild Assets** | Rebuilds ACL permissions for all Proclaim records |
| **Verify** | Checks all tables are present and removes legacy 9.x artifacts |

Each step shows a status badge (Pending / Running / Done / Error). If a step fails, you can use the **Retry** button next to that step to re-run it without starting over.

**5. Run Image Migration**

After the database wizard completes, click **Go to Image Tools**. This takes you to the Image Tools tab where you should:

1. Click **Start Migration** in the **Image Migration** section
2. Wait for the migration to complete — this moves images from the old `images/com_biblestudy/` folder structure to the new `images/com_proclaim/` layout

> This step is only needed if your 9.x site stored images in the legacy folder path. If you always used absolute server paths or a CDN, you can skip this.

**6. Review templates**

After migration, visit **Components → Proclaim → Templates** and open each template. Verify that your layout and display settings are correct. The wizard preserves all template parameters, but it is worth confirming visually.

**7. Test the frontend**

Visit your site's frontend and test:

- Message/sermon listings
- Individual message detail pages
- Teacher pages
- Series pages
- Any Proclaim modules (mod_proclaim)

---

## Manual Migration (Advanced)

If the Upgrade Wizard fails at a specific step, you can run each step individually using its **Retry** button. If a step continues to fail, you can also run the PHP migration logic manually.

### Running steps individually

Each wizard step maps to a controller task. You can trigger them directly via the browser URL bar (with a valid session token):

```
index.php?option=com_proclaim&task=cwmadmin.upgradeBackupXHR&TOKEN=1
index.php?option=com_proclaim&task=cwmadmin.upgradeParamsXHR&TOKEN=1
index.php?option=com_proclaim&task=cwmadmin.upgradeSchemaXHR&TOKEN=1
index.php?option=com_proclaim&task=cwmadmin.upgradeDataXHR&TOKEN=1
index.php?option=com_proclaim&task=cwmadmin.upgradeAssetsXHR&TOKEN=1
index.php?option=com_proclaim&task=cwmadmin.upgradeVerifyXHR&TOKEN=1
```

Replace `TOKEN` with the form token from the page source (`<input type="hidden" name="...">` in the admin form).

### What each PHP helper does

| Step | PHP class | Key method |
|---|---|---|
| Backup | `CwmbackupController` | `upgradeBackupXHR()` |
| Params | `CwmmigrationHelper` | `migrateParams()` |
| Schema | `CwmmigrationHelper` | `runSchemaMigrations()` |
| Data | `CwmmigrationHelper` | `runDataMigrations()` |
| Assets | `CwmmigrationHelper` | `rebuildAssets()` |
| Verify | `CwmmigrationHelper` | `verifySchema()` |

All helpers are located in `admin/src/Helper/`.

### Known migration issues

**9.x version too old**

If you see "Your 9.x installation must be at version 9.2.0 or later", update your Joomla 3 site to the latest 9.x release before migrating.

**Schema step fails: table already exists**

This is safe to retry. The schema migration uses `IF NOT EXISTS` guards for all table creation. Re-running it will not cause duplicate data.

**Data step warns about missing teachers or scriptures**

These are warnings, not errors. The data step logs sub-step results and continues. After the wizard completes, check the Proclaim message list and verify that teacher assignments and scripture references appear correctly.

**Backup file not created**

The backup writes to `administrator/components/com_proclaim/backups/`. Ensure this directory is writable. If it is not, either fix permissions or skip the backup step (not recommended) — the Upgrade Wizard will still proceed.

---

## Post-Upgrade Checklist

- [ ] Wizard completed all 6 steps with "Done" badges
- [ ] Image Migration run from the Image Tools tab
- [ ] All templates reviewed in the template editor
- [ ] Frontend sermon listing loads correctly
- [ ] Frontend message detail page loads correctly
- [ ] Teachers and series pages load correctly
- [ ] mod_proclaim module displays correctly (if used)
- [ ] Analytics tab shows play/view counts as expected

---

## Rollback

If the migration fails and you need to roll back:

1. The **Safety Backup** step creates a full database backup. You can find the backup file in `administrator/components/com_proclaim/backups/`.
2. Use the Proclaim Backup/Restore feature (**Admin Center → Backup/Restore tab**) to restore this backup.
3. Or manually restore the `.sql` backup file via phpMyAdmin or the CLI.

---

## Getting Help

- **GitHub Issues**: https://github.com/Joomla-Bible-Study/Proclaim/issues
- **GitHub Discussions**: https://github.com/Joomla-Bible-Study/Proclaim/discussions
- **Wiki**: https://github.com/Joomla-Bible-Study/Proclaim/wiki
