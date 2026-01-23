# Setting Up Your Development Environment

This guide covers how to set up a development environment for contributing to Proclaim.

## Prerequisites

- PHP 8.3.0 or higher
- [Composer](https://getcomposer.org/download/)
- A local Joomla 4+ installation
- Git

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

### 3. Configure Local Joomla Path

Create or edit `build.properties` with your local Joomla path:

```properties
builder.joomla_path=/path/to/your/joomla
```

### 4. Set Up Symbolic Links

Link the component to your Joomla installation:

```bash
./libraries/vendor/bin/phing dev.Setup_Symbolic_Links
```

## Build Commands

```bash
# Run tests
./libraries/vendor/bin/phpunit

# Run a single test file
./libraries/vendor/bin/phpunit tests/unit/Admin/Helper/CwmparamsTest.php

# PHP CS Fixer - check for issues
./libraries/vendor/bin/php-cs-fixer fix --dry-run

# PHP CS Fixer - apply fixes
./libraries/vendor/bin/php-cs-fixer fix

# PHP CodeSniffer
./libraries/vendor/bin/phpcs --standard=./build/psr12/ruleset.xml .

# Phing build (lint + creates component zip)
./libraries/vendor/bin/phing build

# Phing lint only
./libraries/vendor/bin/phing lint
```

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
4. Run `./libraries/vendor/bin/phing build` to verify
5. Commit your changes with a descriptive message
6. Push to your fork and submit a pull request

**Important:** Make specific contributions. If fixing multiple bugs, create separate branches and pull requests for each fix.

## Packaging

The Proclaim extension includes components, modules, and plugins. Package them using:

```bash
# Full package (component, modules, plugins)
./libraries/vendor/bin/phing package
```

This creates `/build/packages/com.proclaim.zip`.