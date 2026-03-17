# Setting Up Your Development Environment

This guide covers how to set up a development environment for contributing to Proclaim.

## Prerequisites

- PHP 8.3.0 or higher
- [Composer](https://getcomposer.org/download/)
- [Node.js](https://nodejs.org/) 20.0.0+ and npm 10.1.0+
- Git
- A local Joomla 5.1+ installation (or use the installer below)

## Quick Start

### 1. Fork and Clone

[Fork the repository](https://github.com/Joomla-Bible-Study/Proclaim/fork), then clone your fork:

```bash
git clone https://github.com/YOUR-USERNAME/Proclaim.git
cd Proclaim
```

### 2. Install Dependencies

Composer dependencies are installed to `libraries/vendor/` (non-standard location):

```bash
composer install --dev
npm install
```

This will automatically:
- Create `build.properties` from the template if it doesn't exist
- Clone [joomla-cms](https://github.com/joomla/joomla-cms) as a sibling directory (`--depth 1` shallow clone, ~500MB)
- Install Composer dependencies inside the joomla-cms clone

The joomla-cms clone provides real Joomla CMS classes for unit testing. Tests validate against actual Joomla signatures instead of stubs, catching compatibility issues between Joomla versions automatically.

> **Disk space:** The joomla-cms clone is a one-time shallow download (~50MB) plus its Composer
> dependencies (~96MB). Total development environment is approximately 1GB excluding git history.
>
> **Custom location:** If you already have a joomla-cms clone elsewhere, set `builder.joomla_dir` in
> `build.properties` to its path before running `composer install`.
>
> **About the shallow clone:** The joomla-cms repo is cloned with `--depth 1`, which downloads only
> the latest commit (~50MB) instead of the full git history (~378MB). This is all we need — the clone
> is only used for autoloading Joomla CMS classes during testing, not for Joomla development.
> If you ever need full history (e.g., to bisect a Joomla issue), run `git fetch --unshallow` inside
> the joomla-cms directory.

### 3. Run the Setup Wizard

The easiest way to configure your environment is using the interactive setup wizard:

```bash
composer setup
```

This will prompt you for:
- Path to your Joomla installation
- Joomla version (with option to install latest)
- Whether to download and install Joomla automatically

### 4. Alternative: Manual Configuration

If you prefer manual setup, edit `build.properties`:

```properties
builder.joomla_path=/path/to/your/joomla
joomla.version=5.4.2
```

Then create symbolic links:

```bash
composer symlink
```

## Composer Commands

| Command | Description |
|---------|-------------|
| `composer setup` | Interactive setup wizard |
| `composer joomla-install` | Download and install Joomla (choose version) |
| `composer joomla-latest` | Show latest available Joomla version |
| `composer symlink` | Create symbolic links to Joomla |
| `composer clean` | Remove symbolic links (clean dev state) |
| `composer test` | Run PHPUnit tests |
| `composer test:js` | Run JavaScript tests (Jest) |
| `composer test:all` | Run all tests (PHP + JS) |
| `composer lint:syntax` | Check PHP syntax errors |
| `composer lint` | Check code style (dry-run) |
| `composer lint:fix` | Fix code style issues |
| `composer cs` | Run PHPCS |
| `composer check` | Run syntax + lint + PHP tests |
| `composer check:all` | Run all checks + all tests |
| `composer build` | Build component package (zip) |
| `composer build:assets` | Build frontend assets (JS/CSS) |
| `composer build:full` | Run all checks then build |
| `composer sync-languages` | Sync and translate language files |
| `composer sync-languages-force` | Force re-translate ALL language keys |
| `composer sync-languages-setup` | Store Google Translate API key in 1Password |
| `composer version -- -v X.Y.Z` | Bump version for release |

## npm Commands

| Command | Description |
|---------|-------------|
| `npm test` | Run JavaScript tests (Jest) |
| `npm run test:watch` | Run JS tests in watch mode |
| `npm run test:coverage` | Run JS tests with coverage report |
| `npm run build` | Build JS and CSS assets |
| `npm run build:js` | Build JavaScript only |
| `npm run build:css` | Build CSS only |
| `npm run watch` | Watch and rebuild JS on changes |

## Project Structure

| Directory | Description | Namespace |
|-----------|-------------|-----------|
| `admin/src/` | Administrator component code | `CWM\Component\Proclaim\Administrator` |
| `site/src/` | Frontend component code | `CWM\Component\Proclaim\Site` |
| `libraries/vendor/` | Composer dependencies | - |
| `modules/` | Joomla modules (site and admin) | - |
| `plugins/` | Joomla plugins (finder, task) | - |
| `media/` | CSS, JS, and assets | - |
| `build/` | Build scripts and configuration | - |

### MVC Pattern

Each section (admin/site) follows Joomla 4's MVC structure:

- `Controller/` - Request handlers
- `Model/` - Business logic and data access
- `View/` - View classes (HtmlView.php)
- `Helper/` - Utility classes
- `Table/` - Database table classes (admin only)
- `Field/` - Custom form fields (admin only)
- `tmpl/` - PHP template files

## Language Synchronization & Translation

Proclaim includes a language synchronization tool that can automatically translate missing strings using Google Translate.

### Setup (One-time)

The easiest way to set up translation is to store your Google Translate API key in 1Password:

```bash
composer sync-languages-setup
```

This will:
1. Prompt for your Google Translate API key
2. Test the key is valid
3. Store it securely in 1Password as "Google Translate API - Proclaim"

**Requirements:**
- [1Password CLI](https://1password.com/downloads/command-line/) installed and authenticated (`op signin`)
- [Google Cloud Translation API](https://console.cloud.google.com/apis/library/translate.googleapis.com) enabled with an API key

### Running Translation Sync

Once configured, sync languages with:

```bash
composer sync-languages
```

This will:
- Add missing keys from `en-GB` to all other language files
- Automatically translate new strings using Google Translate
- Detect when English source values have changed and re-translate affected keys
- Remove obsolete keys no longer in the source
- Cache translations to avoid re-translating (stored in `build/.translation_cache.json`)
- Track source values to detect changes (stored in `build/.source_cache.json`)

### Force Re-Translation

If you need to refresh all translations (e.g., after major English content changes), use the force flag:

```bash
composer sync-languages-force
```

This re-translates ALL keys in all target languages, overwriting existing translations. Use this when:
- English source values have changed significantly
- You want to refresh machine translations with improved quality
- The source cache was not previously tracking changes

### Alternative: Environment Variable

If you don't use 1Password, set the API key directly:

```bash
GOOGLE_TRANSLATE_API_KEY="your-key" composer sync-languages
```

### Supported Languages

The tool supports these Joomla language codes:
- `de-DE` (German)
- `es-ES` (Spanish)
- `nl-NL` (Dutch)
- `hu-HU` (Hungarian)
- `no-NO` (Norwegian)
- `cs-CZ` (Czech)
- `fr-FR` (French)
- `it-IT` (Italian)
- `pt-BR` (Portuguese)
- And more...

## Testing

### PHP Tests

Tests are located in `tests/unit/` with a structure mirroring the source:

- `tests/unit/Admin/Helper/` - Admin helper tests
- `tests/unit/Site/Helper/` - Site helper tests
- `tests/unit/Admin/Table/` - Table tests
- `tests/unit/Site/Model/` - Site model tests

Base test class: `CWM\Component\Proclaim\Tests\ProclaimTestCase`

Run tests with:
```bash
composer test
```

### JavaScript Tests

JS tests are in `tests/js/` using Jest with jsdom for DOM testing.

Run tests with:
```bash
npm test
```

**PhpStorm Integration**: Jest is auto-detected. Use gutter icons next to tests, or right-click test files to run.

## Code Style

- PSR-12 with Joomla conventions
- PHP CS Fixer config: `.php-cs-fixer.dist.php`
- PHPCS ruleset: `build/psr12/ruleset.xml`
- Class naming: `Cwm` prefix (e.g., `CwmparamsModel`, `CwmteacherTable`)
- Template files in `tmpl/` and `layouts/` are excluded from linting

## Version Bumping (Releases)

When preparing a release, use the version command to update all version numbers, creation dates, and copyright years across the codebase.

```bash
# Stable release
composer version -- -v 10.2.0

# Beta release
composer version -- -v 10.2.0-beta1

# Release candidate
composer version -- -v 10.2.0-rc1

# Development version
composer version -- -v 10.2.0-dev

# With custom codename
composer version -- -v 10.2.0 -c "New Feature Name"

# With custom release date
composer version -- -v 10.2.0 -d "2026-03-15 12:00"
```

This updates:
- `libraries/src/Version.php` - All version constants
- All XML manifest files - version and creationDate
- `package.json` - version field
- Copyright years in all PHP, JS, SQL, and XML files

## Submitting Pull Requests

1. Create a topic branch for your feature or fix
2. Implement your changes
3. Add/update unit tests for new functionality
4. Run `composer check` to verify lint and tests pass
5. Commit your changes with a descriptive message
6. Push to your fork and submit a pull request

**Important:** Make specific contributions. If fixing multiple bugs, create separate branches and pull requests for each fix.