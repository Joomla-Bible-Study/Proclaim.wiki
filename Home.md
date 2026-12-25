## Welcome to the Proclaim Wiki!

**CWM Proclaim** is a Joomla 5.4+ component for managing and displaying Bible studies and sermons. Built by a team of web servants to further the teaching of God's Word.

| Branch | Version | Release Date | Joomla | PHP |
|--------|---------|--------------|--------|-----|
| Main | 10.7.17 | Dec 23, 2026 | 5.4+ | 8.3.0+ |
| Development | 10.7.18 | - | 5.4+ | 8.3.0+ |

### Features

- **Content Management** - Organize studies by series, teachers, locations, and topics
- **Media Support** - Audio playback, YouTube/Vimeo/Wistia embedding, video chapters, interactive transcripts
- **Podcasting** - Built-in podcast feed generation with multi-platform links
- **Social Sharing** - Share studies on social media with GDPR-compliant local option
- **Customizable Templates** - Visual drag-and-drop Layout Editor for custom displays
- **Multi-Campus** - Location-based content isolation for multi-site installations
- **Analytics** - Play/download tracking with drill-down dashboard and printable reports
- **AI Assist** - Topic suggestion, description generation, and chapter timestamps

### Quick Start

```bash
# Clone and install
git clone https://github.com/YOUR-USERNAME/Proclaim.git
cd Proclaim
composer install --dev
npm install

# Run interactive setup (configures paths, optionally installs Joomla)
composer setup

# Or manually set up symlinks
composer symlink
```

### Common Commands

| Command | Description |
|---------|-------------|
| `composer setup` | Interactive setup wizard |
| `composer joomla-install` | Download and install Joomla |
| `composer symlink` | Create symbolic links to Joomla |
| `composer test` | Run PHPUnit tests |
| `composer check` | Run syntax + lint + tests |
| `composer check:all` | Run all checks + all tests (PHP + JS) |
| `composer lint:fix` | Fix code style issues |
| `composer build` | Build component package (zip) |
| `composer build:full` | Run all checks then build |

See [Development Setup](Setting-up-your-development-environment) for full details.

### Documentation

| Document | Description |
|----------|-------------|
| [What's New v11.0](What's-New-v11.0) | In beta (11.0.0-beta1): PHP 8.4, updates from 10.5.8 or later, opt-in demo content, a credit line under the player, the 9.x upgrade path removed |
| [What's New v10.7](What's-New-v10.7) | Protected media storage, an address of its own for every message and series, the Access Web Services permission, podcast and old-link fixes; 10.7.10 fixes seven security problems; 10.7.11 in development |
| [What's New v10.6](What's-New-v10.6) | System Health, a safer uninstall, restore reports, permissions and Servers screen fixes |
| [What's New v10.5](What's-New-v10.5) | Per-area permissions, protected media files, custom CSS, podcast and update fixes |
| [What's New v10.4](What's-New-v10.4) | YouTube live broadcasts, WCAG 2.2 AA accessibility, non-drag reordering, REST API acceptance gate |
| [What's New v10.3](What's-New-v10.3) | Schema.org structured data, Setup Wizard, REST API, expanded debug mode, save-path fixes |
| [What's New v10.2](What's-New-v10.2) | Chapters, subtitles, transcripts, YouTube OAuth, Google Drive addon |
| [What's New v10.1](What's-New-v10.1) | Layout Editor, multi-campus, analytics, CSV import, scripture redesign |
| [Upgrading from 9.x](Upgrading-From-9x) | Step-by-step guide for migrating from Proclaim 9.x to 10.x |
| [B/C Breaks in 10.1](Backward-Compatibility-Breaks-10.1) | Backward compatibility breaks from 10.0.x to 10.1.0 |
| [Multi-Campus Admin Guide](Multi-Campus-Admin-Guide) | Set up and manage location-based campus separation |
| [Multi-Campus User Guide](Multi-Campus-User-Guide) | Day-to-day guide for campus content editors |
| [Location API Reference](Location-API-Reference) | Developer reference for `CwmlocationHelper` and the location system |
| [Requirements](Requirements) | Project requirements, goals, and success metrics |
| [Plan](Plan) | Implementation strategy and improvement roadmap |
| [Tasks](Tasks) | Actionable improvement tasks with progress tracking |
| [Development Setup](Setting-up-your-development-environment) | How to set up your development environment |
| [Standards and Conventions](Standards-and-Conventions) | Coding standards and conventions |
| [Roadmap](Proclaim-Code-Road-map) | Release schedule and versioning |

### Quick Links

- **GitHub Repository**: [Joomla-Bible-Study/Proclaim](https://github.com/Joomla-Bible-Study/Proclaim)
- **Issues**: [Report bugs or request features](https://github.com/Joomla-Bible-Study/Proclaim/issues)

### Contributing

Want to help develop Proclaim?

1. [Fork the repository](https://github.com/Joomla-Bible-Study/Proclaim/fork)
2. Run `composer install --dev && npm install` then `composer setup`
3. See [Development Setup](Setting-up-your-development-environment) for full details
4. Submit a [pull request](https://github.com/Joomla-Bible-Study/Proclaim/pulls)

Questions? [Email us your GitHub ID](mailto:info@christianwebministries.org) to join the project.