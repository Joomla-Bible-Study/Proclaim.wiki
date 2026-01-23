# Standards and Conventions

This document outlines the coding standards and conventions used in the Proclaim project.

## Code Style

### PHP Standards

- **PSR-12** coding standard with Joomla conventions
- **PHP 8.1+** features encouraged (typed properties, union types, match expressions)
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
# PHP CS Fixer - check
./libraries/vendor/bin/php-cs-fixer fix --dry-run

# PHP CS Fixer - auto-fix
./libraries/vendor/bin/php-cs-fixer fix

# PHP CodeSniffer
./libraries/vendor/bin/phpcs --standard=./build/psr12/ruleset.xml .

# Full build validation
./libraries/vendor/bin/phing build
```

## Database Queries

- Use prepared statements for all database queries
- Follow Joomla's database API conventions
- Optimize queries and use appropriate indexing

## Security

- Validate and sanitize all user input
- Use Joomla's built-in security features (CSRF tokens, input filtering)
- Never trust client-side validation alone