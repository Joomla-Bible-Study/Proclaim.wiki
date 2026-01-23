# Setting Up Your Development Environment

This guide covers how to set up a development environment for contributing to Proclaim.

## Prerequisites

- PHP 8.3.0 or higher
- [Composer](https://getcomposer.org/download/)
- Git
- A local Joomla 4+ installation (or use the installer below)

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
```

This will automatically create `build.properties` from the template if it doesn't exist.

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
| `composer test` | Run PHPUnit tests |
| `composer lint` | Check code style (dry-run) |
| `composer lint:fix` | Fix code style issues |
| `composer cs` | Run PHPCS |
| `composer check` | Run lint + tests together |

## Phing Commands

| Command | Description |
|---------|-------------|
| `./libraries/vendor/bin/phing build` | Full build (lint, phpcs, tests, package) |
| `./libraries/vendor/bin/phing lint` | PHP syntax check only |
| `./libraries/vendor/bin/phing phpunit` | Run PHPUnit tests |
| `./libraries/vendor/bin/phing dev.setup` | Interactive setup wizard |
| `./libraries/vendor/bin/phing joomla.install` | Install Joomla |
| `./libraries/vendor/bin/phing dev.full-setup` | Full setup in one command |
| `./libraries/vendor/bin/phing dev.Setup_Symbolic_Links` | Create symlinks to Joomla |

## Project Structure

| Directory | Description | Namespace |
|-----------|-------------|-----------|
| `admin/src/` | Administrator component code | `CWM\Component\Proclaim\Administrator` |
| `site/src/` | Frontend component code | `CWM\Component\Proclaim\Site` |
| `libraries/vendor/` | Composer dependencies | - |
| `modules/` | Joomla modules (site and admin) | - |
| `plugins/` | Joomla plugins (finder, task) | - |
| `media/` | CSS, JS, and assets | - |

### MVC Pattern

Each section (admin/site) follows Joomla 4's MVC structure:

- `Controller/` - Request handlers
- `Model/` - Business logic and data access
- `View/` - View classes (HtmlView.php)
- `Helper/` - Utility classes
- `Table/` - Database table classes (admin only)
- `Field/` - Custom form fields (admin only)
- `tmpl/` - PHP template files

## Testing

Tests are located in `tests/unit/` with a structure mirroring the source:

- `tests/unit/Admin/Helper/` - Admin helper tests
- `tests/unit/Site/Helper/` - Site helper tests
- `tests/unit/Admin/Table/` - Table tests
- `tests/unit/Site/Model/` - Site model tests

Base test class: `CWM\Component\Proclaim\Tests\ProclaimTestCase`

## Code Style

- PSR-12 with Joomla conventions
- PHP CS Fixer config: `.php-cs-fixer.dist.php`
- PHPCS ruleset: `build/psr12/ruleset.xml`
- Class naming: `Cwm` prefix (e.g., `CwmparamsModel`, `CwmteacherTable`)
- Template files in `tmpl/` and `layouts/` are excluded from linting

## Submitting Pull Requests

1. Create a topic branch for your feature or fix
2. Implement your changes
3. Add/update unit tests for new functionality
4. Run `composer check` to verify lint and tests pass
5. Commit your changes with a descriptive message
6. Push to your fork and submit a pull request

**Important:** Make specific contributions. If fixing multiple bugs, create separate branches and pull requests for each fix.
