# Print-Friendly Sermon View

Proclaim includes a built-in print feature that creates clean, paper-optimized output from any sermon detail page. This makes it easy for church members to print sermon notes for personal study or small group discussions.

## How It Works

When viewing any sermon detail page, a **Print** button appears in the top-right corner of the content area.

### Screen View (Normal)

```
+---------------------------------------------------------------+
| [Site Header / Navigation]                                     |
+---------------------------------------------------------------+
| Home > Sermons > Walking in Faith                              |
+---------------------------------------------------------------+
|                                            [ Print ]           |
|                                                                |
| Subscribe: Apple Podcasts | Spotify | Google Podcasts          |
|                                                                |
| Walking in Faith: Trusting God Through Uncertainty  [Archived] |
| ______________________________________________________________ |
|                                                                |
| Teacher: Pastor James Mitchell                                 |
| Scripture: Hebrews 11:1-6                                      |
| Published: February 2, 2026                                    |
|                                                                |
| [Share] [Tweet] [Email]                                        |
|                                                                |
| +----------------------------------------------------------+  |
| |  [>]  ====|==========  12:34 / 36:15                     |  |
| |       Download MP3 (24.5 MB)                              |  |
| +----------------------------------------------------------+  |
|                                                                |
| "Now faith is the substance of things hoped for..."            |
| ______________________________________________________________ |
|                                                                |
| In this passage, the author of Hebrews provides us with one   |
| of the most profound definitions of faith found anywhere in    |
| Scripture. Faith is not merely intellectual agreement...        |
|                                                                |
| Three Principles of Walking in Faith                           |
| 1. Faith begins with hearing God's Word...                     |
| 2. Faith requires action...                                    |
| 3. Faith is rewarded...                                        |
|                                                                |
| Comments (2)                                                   |
| +----------------------------------------------------------+  |
| | Sarah Johnson - Feb 3, 2026                               |  |
| | What a wonderful message!                                  |  |
| +----------------------------------------------------------+  |
| | David Park - Feb 4, 2026                                   |  |
| | Thank you Pastor James.                                    |  |
| +----------------------------------------------------------+  |
|                                                                |
| <- Return to Sermon List                                       |
+---------------------------------------------------------------+
| [Site Footer]                                                  |
+---------------------------------------------------------------+
```

### Print View (What Prints)

When the user clicks **Print** (or presses Ctrl+P / Cmd+P), the browser print dialog opens. The following elements are **automatically hidden** in print:

```
+---------------------------------------------------------------+
|                                                                |
| Walking in Faith: Trusting God Through Uncertainty  [Archived] |
| ______________________________________________________________ |
|                                                                |
| Teacher: Pastor James Mitchell                                 |
| Scripture: Hebrews 11:1-6                                      |
| Published: February 2, 2026                                    |
|                                                                |
| "Now faith is the substance of things hoped for..."            |
| ______________________________________________________________ |
|                                                                |
| In this passage, the author of Hebrews provides us with one   |
| of the most profound definitions of faith found anywhere in    |
| Scripture. Faith is not merely intellectual agreement...        |
|                                                                |
| Three Principles of Walking in Faith                           |
| 1. Faith begins with hearing God's Word...                     |
| 2. Faith requires action...                                    |
| 3. Faith is rewarded...                                        |
|                                                                |
+---------------------------------------------------------------+
```

## What Gets Hidden in Print

| Element | Reason |
|---------|--------|
| Site header and navigation | Not relevant on paper |
| Print button | Circular - no need to print the print button |
| Podcast subscribe links | Not clickable on paper |
| Social sharing buttons | Not functional on paper |
| Audio/video media players | Cannot play on paper |
| Download buttons | Not clickable on paper |
| Comments section | Keeps printout focused on sermon content |
| Footer navigation links | Not needed on paper |
| Breadcrumbs | Navigation aid, not content |

## What Stays Visible in Print

| Element | Notes |
|---------|-------|
| Sermon title | Full heading with archive badge if applicable |
| Teacher name | Who delivered the message |
| Scripture reference | Book, chapter, and verse |
| Publication date | When the sermon was published |
| Scripture passage text | Full passage quotation |
| Sermon study text | Complete sermon notes and content |
| Section headings | Properly formatted for paper |
| Images | Scaled to fit page width |
| External links | URLs shown in parentheses after link text |

## Print Optimization Details

The print stylesheet (`proclaim-print.css`) applies these paper-optimized styles:

- **Typography**: 12pt body text, 18pt headings, 1.5 line spacing
- **Colors**: Forced black text on white background for readability
- **Page breaks**: Headings won't break across pages; paragraphs have orphan/widow control (minimum 3 lines)
- **Link URLs**: External links show their full URL in parentheses (e.g., "Visit our site (https://example.com)")
- **Images**: Scaled to fit within page margins, won't break across pages
- **Archive badge**: Shown as a simple bordered label instead of colored background

## Template Compatibility

The print feature works with all sermon detail templates:

| Template | Print Support |
|----------|---------------|
| Default (main) | Full - social sharing, podcast, media players hidden |
| Simple | Full - media players hidden via CSS |
| Fluid Detail | Full - social sharing hidden, legacy echo bug fixed |
| Custom templates | Partial - CSS hides standard elements; custom elements may need `proclaim-no-print` class |

### Adding Print-Hide to Custom Templates

If you have custom template code with elements that should not print, add the `proclaim-no-print` CSS class:

```html
<div class="proclaim-no-print">
    <!-- This content will be hidden when printing -->
    <a href="#">Download Study Guide PDF</a>
</div>
```

## Browser Support

The print feature uses standard CSS `@media print` rules and works in all modern browsers:

- Chrome / Edge (Chromium)
- Firefox
- Safari

Users can also use their browser's built-in **Print to PDF** feature to save sermon notes as a PDF file.
