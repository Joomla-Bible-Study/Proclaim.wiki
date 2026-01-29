# Standards and Conventions

This document outlines the coding standards and conventions used in the Proclaim project.

## Code Style

### PHP Standards

- **PSR-12** coding standard with Joomla conventions
- **PHP 8.3+** features encouraged (typed properties, union types, match expressions)
- Configuration files:
  - PHP CS Fixer: `.php-cs-fixer.dist.php`
  - PHPCS ruleset: `build/psr12/ruleset.xml`

### Class Naming

- Use the `Cwm` prefix for component classes
- Examples: `CwmparamsModel`, `CwmteacherTable`, `CwmseriesHelper`

### Namespacing

- Administrator: `CWM\Component\Proclaim\Administrator`
- Site (Frontend): `CWM\Component\Proclaim\Site`

## Conventions

### Using the `@` Error Suppression Operator

The `@` operator suppresses error messages from function calls. While generally discouraged, there are cases where it's necessary when the error originates outside the component's logic.

**If using `@`, you MUST:**
- Thoroughly explain the need in a comment
- Document why the error cannot be handled through normal means

### Joomla 4 MVC Pattern

Follow Joomla 4's MVC structure:

| Directory | Purpose |
|-----------|---------|
| `Controller/` | Request handlers |
| `Model/` | Business logic and data access |
| `View/` | View classes (HtmlView.php) |
| `Helper/` | Utility classes |
| `Table/` | Database table classes |
| `Field/` | Custom form fields |

### Template Files

- Template files in `tmpl/` and `layouts/` are **excluded from linting**
- Keep business logic out of templates

## Validation Tools

Run these before submitting code:

```bash
# PHP syntax check
composer lint:syntax

# PHP CS Fixer - check style
composer lint

# PHP CS Fixer - auto-fix style
composer lint:fix

# PHP CodeSniffer
composer cs

# Run syntax + lint + PHP tests
composer check

# Run all checks + all tests (PHP + JS)
composer check:all

# Full build with all validations
composer build:full
```

## Database Queries

- Use prepared statements for all database queries
- Follow Joomla's database API conventions
- Optimize queries and use appropriate indexing

## Security

- Validate and sanitize all user input
- Use Joomla's built-in security features (CSRF tokens, input filtering)
- Never trust client-side validation alone

## Documentation

### Where to Put Documentation

All project documentation should be maintained in the **Proclaim.wiki** repository, not in the main Proclaim repository.

| Location | Content |
|----------|---------|
| **Proclaim.wiki** | All detailed documentation, guides, release notes, tasks, plans |
| **Main repo README.md** | Brief overview and quick-start only, link to wiki for details |
| **Main repo CLAUDE.md** | AI assistant guidance for development |

### Documentation Guidelines

- **Release Notes**: Create a new `Whats-New-X.X.md` file for each minor version
- **Tasks**: Update [Tasks](Tasks) when features are completed
- **Keep README minimal**: The main repository README should contain only essential quick-start information
- **Link don't duplicate**: Reference wiki pages rather than duplicating content

### Wiki Repository

The wiki is a separate Git repository:
- Location: `Proclaim.wiki/` (sibling to main Proclaim repo)
- GitHub: https://github.com/Joomla-Bible-Study/Proclaim/wiki
- Clone: `git clone https://github.com/Joomla-Bible-Study/Proclaim.wiki.git`