# Release Process

How a Proclaim version is cut. **The validation gate in Step 1 is required** — it exists because the entire 10.3.0–10.3.2 line shipped with broken *fresh* installs that no automated check would have caught ([issue #1306](https://github.com/Joomla-Bible-Study/Proclaim/issues/1306)).

## Step 1 — Validate the release candidate (REQUIRED)

Build the package, install it into a real test site, upgrade from the previous release, and confirm the schema migrations actually landed. Do **not** run `composer release` until this is green.

```bash
composer test:release        # clean-install + upgrade + migration assertions
```

or the pieces:

| Command | What it does |
|---|---|
| `composer test:install` | Reset test site → build pkg → install fresh → assert migrations |
| `composer test:upgrade` | Reset → install last-release baseline → install new build → assert migrations |
| `composer test:migrations` | Assert-only, against an already-installed test site |
| `composer test:reset-testsite` | Clean slate on the `role = test` install |

**What "green" means:** the install/upgrade completes with **no fatal and no spurious warnings**, and `build/verify-migrations.php` reports every expected table/column/index for the version, with `#__schemas` advanced.

### Prerequisites & current limitations

- A **`role = test`** install must be declared in `build.properties` (a real, non-symlinked Joomla install, separate from your dev sites). See the `j6-test` example in `build.dist.properties`.
- **Reset with a DB snapshot** for a truly clean baseline — MAMP Pro snapshot or a `mysqldump` reload. Row/file deletion alone leaves Joomla treating the extension as *installed* (it keys on on-disk manifests and the `api/` component dir, not just `#__extensions`), which makes a "fresh" install run the update SQL and fail.
- The **install step is not yet headless.** Joomla's CLI `extension:install` fails opaquely for this package, so drive the actual install/upgrade through the **web admin** (Extensions → Install → *Install from Folder*, pointing at the extracted pkg), then run `composer test:migrations` to assert the DDL.
- **Upgrade baseline is 10.2.x**, not 10.3.x — no shipped 10.3.x version fresh-installs cleanly (#1306), so use the last pre-split release as the "before" state.
- When adding migrations in a release, add a matching entry to the `$EXPECTATIONS` map in `build/verify-migrations.php`.

## Step 2 — Cut the release

```bash
composer release -- X.Y.Z     # version bump → build → GitHub release → ARS publish
composer release:wiki         # sync Home.md version table (cwm-release does NOT touch the wiki)
```

Must be on `main` with a clean working tree. Add a changelog entry first if missing: `composer changelog -- X.Y.Z`.

## Step 3 — Post-release

- Write / update `What's-New-vX.Y.md` (manual — the tooling doesn't create it).
- Check off completed items in `Tasks.md`.

## Delivering updates to component-only sites

Sites that installed the old standalone `com_proclaim` **component** (rather than the `pkg_proclaim` **package**) don't match the package update and are stranded. The [[ARS Migration Plugin|ARS-Migration-Plugin]] runs on the download server and injects a component update entry into the stream‑1 feed so those sites are offered the package and auto-migrate. Keep it enabled until the fleet has migrated.
