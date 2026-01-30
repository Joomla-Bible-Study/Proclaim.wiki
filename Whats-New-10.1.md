# What's New in Proclaim 10.1

This document summarizes the new features and improvements in Proclaim version 10.1.

## New Features

### Archived Messages Display
Proclaim now supports displaying archived messages on the frontend. This allows you to archive older messages while still making them available to visitors.

- **Template Settings**: Each template has new settings to control archived message display
- **Display Options**: Choose to show Published Only, Archived Only, or Both
- **Archive Badge**: Optional badge indicator for archived messages

### Visual Layout Editor
A new drag-and-drop Layout Editor for templates makes it easy to arrange display elements:

- **Drag-and-Drop Interface**: Visually arrange elements across 6 rows
- **Element Settings**: Click the gear icon to configure colspan, element type, link type, and custom CSS
- **Context Tabs**: Separate layouts for Messages, Details, Teachers, and Series views
- **Classic Compatibility**: Changes sync with the traditional dropdown configuration

### Improved Control Panel
The administrative Control Panel has been redesigned with improved interactions:

- **Hover Effects**: Visual feedback when hovering over CPanel buttons
- **Dark Mode Support**: Full compatibility with Joomla's dark mode theme
- **Improved Layout**: Better organization of navigation elements

### Batch Processing
New batch processing capabilities for bulk operations:

- Servers batch processing
- Podcasts batch processing
- Templates batch processing

### Local Help Files
Added comprehensive help documentation directly within the admin interface for all views.

## Improvements

### Accessibility Enhancements
Significant improvements to meet WCAG 2.1 Level A standards:

- Improved screen reader support
- Better keyboard navigation
- Enhanced focus management
- ARIA attributes for interactive elements

### Modern JavaScript
Complete migration from jQuery to vanilla JavaScript:

- Reduced dependencies
- Improved performance
- Better compatibility with modern browsers
- Native DOM manipulation

### Joomla 6 Compatibility
Codebase updates for forward compatibility with Joomla 6:

- Updated deprecated API calls
- Modern session handling
- Updated cache management
- Dependency injection improvements

### PHP 8.3 Modernization
Complete codebase modernization for PHP 8.3:

- **Return Type Declarations**: All methods now have explicit return types
- **Typed Properties**: Class properties use PHP 8.3 typed declarations
- **Typed Constants**: Class constants with type declarations
- **#[\Override] Attributes**: Methods overriding parent classes use the `#[\Override]` attribute
- **Modern Syntax**: Uses match expressions and other PHP 8.3+ features

### Code Quality
- Full PSR-12 coding standards compliance
- Expanded unit test coverage (335 tests, 1118 assertions)
- PHP CS Fixer integration
- JavaScript testing with Jest

## Guided Tour
A new guided tour is available after updating to help you discover the new features. Access it from the Joomla Guided Tours menu or it will appear automatically after installation.

## Upgrade Notes
- Minimum PHP version: 8.3.0
- Minimum Joomla version: 4.0
- Recommended: Clear cache after updating
