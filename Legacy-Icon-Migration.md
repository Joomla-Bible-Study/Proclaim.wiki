# Legacy Icon Migration Strategy

## Overview

Proclaim currently ships with 82 icon files in `media/images/`, many of which are legacy assets from the BibleStudy era (pre-2015). Most of these icons are no longer actively used in the codebase but are retained for backward compatibility with user customizations and v9.x migrations.

**Important**: `media/com_proclaim/images/` is a **core component storage location** for icons and default images shipped with Proclaim. This is NOT a user storage location for uploaded images or media files. User-uploaded content is stored in structured folders under `images/biblestudy/{type}/{alias}-{id}/` (see `CwmImageMigration` helper).

## Current State Analysis

### Actively Used Icons (9 files - 11%)

These icons are directly referenced in current PHP code, XML forms, CSS, or the database install script:

| Icon | Usage | Location |
|------|-------|----------|
| `billy_sunday11.jpg` | Default teacher image in seed data | `admin/sql/install.mysql.utf8.sql` |
| `openbible.png` | Default study thumbnail fallback | `site/src/Helper/Cwmimages.php` |
| `showhide.gif` | Show/hide toggle icon | `site/src/Helper/Cwmimages.php` |
| `progress-bar.gif` | Progress bar background | `media/css/general.css` |
| `speaker24.png` | Default media file icon | `modules/site/mod_proclaim/mod_proclaim.xml`, `admin/forms/template.xml` |
| `textfile24.png` | Text file media type icon | `admin/sql/install.mysql.utf8.sql` |
| `pdf24.png` | PDF file media type icon | `admin/sql/install.mysql.utf8.sql` |
| `mp3.png` | Audio file media type icon | `admin/sql/install.mysql.utf8.sql` |
| `download.png` | Toolbar download icon | `admin/src/View/Cwmadmin/HtmlView.php` |

### Legacy Icons (73 files - 89%)

No direct code references found, but potentially used in:
- User template overrides
- Custom CSS
- Old database records from v9.x migrations
- Third-party extensions

#### Categories

**Social Media Icons (6 files)**
- facebook.png, twitter.png, myspace.png, delicious.png, vimeo24.png, youtube24.png
- *Note: MySpace and Delicious are defunct platforms*

**Podcast Icons (8 files)**
- podcast-audio16.{gif,png}, podcast-audio24.{gif,png}
- podcast-video16.{gif,png}, podcast-video24.{gif,png}

**Media Player Icons (16 files)**
- realplayer16/24.{gif,png} - RealPlayer is largely obsolete
- windows-media16/24.{gif,png} - Windows Media Player is legacy
- streamingaudio16/24.{gif,png}
- streamingvideo16/24.{gif,png}

**Progress Bar Variants (7 files)**
- progressbg_{black,green,orange,red,yellow}.gif
- progress-bar-back.gif, progress-bar-finish.png, progressbar.gif

**Miscellaneous Legacy Icons (36 files)**
- UI elements: 1bad.png, bar.gif, blank.gif, go.png, good.png, square.gif, trans16/24.gif
- Media types: cd.png, dvd.png, video16/24.{gif,png}, textfile16.{gif,png}
- Actions: emailButton.png, printButton.png, pdf_button.png
- Branding: bible2015.png, biblemenu.png, logo.png, proclaim.jpg, openbible.gif, openbible_1.png
- Other: images.jpg, loading.gif, done-icon.jpg, m4v-icon24.jpg, multiple.png, pdf16.png

## Problems with Current Approach

1. **Outdated Formats**: Mix of GIF and PNG, no SVG support
2. **Inconsistent Sizing**: 16px and 24px variants, no responsive scaling
3. **Maintenance Burden**: 73 unused files add to distribution size
4. **Accessibility**: No semantic meaning, hard to theme for dark mode
5. **Dead Platforms**: Icons for MySpace, Delicious, RealPlayer, Windows Media Player
6. **Duplicate Formats**: Many icons exist in both .gif and .png

## Proposed Migration Strategy

### Phase 1: Audit & Document (v10.2.0)
**Goal**: Identify actual usage in the wild

1. Add deprecation notices to release notes
2. Create admin diagnostic tool: **"Icon Usage Scanner"**
   - Scans `#__bsms_studies`, `#__bsms_mediafiles`, `#__bsms_templates` for legacy icon paths
   - Checks template params for media image references
   - Reports which legacy icons are actually in use
3. Document findings in GitHub Discussion
4. Survey users about icon usage

### Phase 2: Provide Modern Alternatives (v10.3.0)
**Goal**: Give users a migration path

1. **Icon System Redesign**
   - Adopt icon font or SVG sprite system (Bootstrap Icons, Font Awesome, or Tabler Icons)
   - Create `media/com_proclaim/icons/` directory
   - Implement `CwmiconHelper` for rendering

2. **New Icon Mapping**
   ```php
   // Example: Semantic icon names instead of file paths
   'audio'     => 'bi-file-music',      // Replaces speaker24.png, mp3.png
   'video'     => 'bi-file-play',       // Replaces video24.png
   'pdf'       => 'bi-file-pdf',        // Replaces pdf24.png
   'download'  => 'bi-download',        // Replaces download.png
   'facebook'  => 'bi-facebook',        // Replaces facebook.png
   'twitter'   => 'bi-twitter-x',       // Replaces twitter.png (rebranded to X)
   ```

3. **Migration Assistant**
   - Admin tool to convert legacy icon references to new system
   - Batch update database records
   - Preview changes before applying

### Phase 3: Deprecation Period (v10.4.0 - v10.6.0)
**Goal**: Grace period for users to migrate

1. Move legacy icons to `media/com_proclaim/images/legacy/`
2. Add fallback in `Cwmimages` helper to still load from legacy folder
3. Log warnings when legacy icons are accessed
4. Update all default templates to use new icon system
5. Provide migration guide in documentation

### Phase 4: Removal (v11.0.0)
**Goal**: Clean break in major version

1. Remove legacy icon files
2. Remove fallback code
3. Require new icon system

## User Impact Assessment

### Low Risk Users
- Fresh v10.x installations
- Users who haven't customized templates
- **Action Required**: None

### Medium Risk Users
- Upgraded from v9.x
- Use default templates with minor CSS tweaks
- **Action Required**: Run Icon Usage Scanner, use Migration Assistant

### High Risk Users
- Heavy template customization
- Custom modules/plugins
- Hardcoded icon paths in overrides
- **Action Required**: Manual audit, update custom code

## Benefits

1. **Smaller Distribution**: Remove unused files from package
2. **Better UX**: Scalable vector icons, dark mode support
3. **Modern Standards**: Align with Joomla 5/6 best practices
4. **Accessibility**: Semantic icons with ARIA labels
5. **Maintainability**: Single icon system instead of scattered images
6. **Performance**: Icon sprites load faster than individual images

## Risks & Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| Breaking user customizations | High | Long deprecation period, scanner tool |
| Third-party extension conflicts | Medium | Document breaking change, provide fallback |
| Migration tool bugs | Medium | Extensive testing, rollback capability |
| User resistance to change | Low | Clear benefits, optional migration |

## Timeline Proposal

| Version | Release | Milestone |
|---------|---------|-----------|
| v10.2.0 | Q2 2026 | Icon Usage Scanner, deprecation notice |
| v10.3.0 | Q3 2026 | New icon system, migration assistant |
| v10.4.0 | Q4 2026 | Move to legacy folder, add warnings |
| v10.5.0 | Q1 2027 | Final deprecation warnings |
| v11.0.0 | Q2 2027 | Remove legacy icons |

## Open Questions

1. **Icon Library Choice**: Bootstrap Icons (Joomla default), Font Awesome (popular), or Tabler Icons (modern)?
2. **Backward Compatibility**: Should we provide a "Legacy Icon Pack" as optional download?
3. **User Communication**: Email notification to registered users about migration?
4. **Template Override Detection**: Can we scan user's template overrides automatically?

## Implementation Checklist

- [ ] Create GitHub Discussion for community feedback
- [ ] Build Icon Usage Scanner tool
- [ ] Survey users about icon usage patterns
- [ ] Select modern icon library
- [ ] Create `CwmiconHelper` class
- [ ] Build Migration Assistant UI
- [ ] Write migration documentation
- [ ] Update all core templates
- [ ] Test with sample v9.x migrations
- [ ] Create "Legacy Icon Pack" fallback (optional)
- [ ] Prepare release notes and upgrade guide

## References

- **Icon Usage Analysis**: This document
- **CwmImageMigration Helper**: `admin/src/Helper/CwmImageMigration.php` (line 37: CORE_IMAGE_DIR)
- **Joomla Icon Best Practices**: [Joomla Docs - Web Assets](https://docs.joomla.org/J4.x:Web_Assets)
- **Bootstrap Icons**: https://icons.getbootstrap.com/
- **Font Awesome**: https://fontawesome.com/
- **Tabler Icons**: https://tabler-icons.io/

---

**Last Updated**: 2026-02-17
**Author**: Claude Code Analysis
**Status**: Proposal - Awaiting Community Feedback