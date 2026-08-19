# Template Codes

## Description

The Template Codes list screen displays all custom PHP template code files in Proclaim. Template codes provide advanced control over frontend rendering beyond the visual Layout Editor.

## How to Access

**Components → Proclaim → Template Codes**

## Screenshot

![The templatecodes screen](images/help-templatecodes.png)

## What You Can Do Here

| I want to… | Go to |
|---|---|
| Take full control of a page's HTML | [Create a template code file](#create-a-template-code-file) |
| Decide whether I need one at all | [Do you need this?](#do-you-need-this) |
| Look up a column or filter | [Screen Reference](#screen-reference) |

## Do you need this?

Probably not. The **Layout Editor** arranges elements without code, and
**Custom CSS** restyles them. Template codes are for cases neither can reach.

A template code file is a real PHP file that becomes yours to maintain, so reach
for it last rather than first. See [[Guide-Control-How-Proclaim-Looks]].

## Create a template code file

1. Select **New**.
2. Give it a **Filename** without the `.php` extension.
3. Choose the **Type** — which view it applies to.
4. Write your PHP and HTML, then **Save & Close**.
5. Select it in a template's **Template Overrides** to make it take effect.

Full detail: [[Help-templatecode]]

## Screen Reference

<details>
<summary><b>Toolbar</b></summary>

| Button | Action |
|--------|--------|
| **New** | Opens a blank template code form |
| **Actions** | Dropdown: Publish, Unpublish, Archive, Check In, Trash |
| **Help** | Opens this help page |

</details>

<details>
<summary><b>Columns</b></summary>

| Column | Description |
|--------|-------------|
| **Checkbox** | Select items for batch operations |
| **Status** | Publication status icon |
| **Filename** | Template code name (click to edit) |
| **Type** | Template type: Sermon List, Sermon, Teachers, Teacher, Series List, Series Display, or Module |
| **ID** | Unique database identifier |

</details>

<details>
<summary><b>Filters</b></summary>

| Filter | Description |
|--------|-------------|
| **Search** | Free-text search by filename |
| **Status** | Published, Unpublished, Archived, Trashed, or All |
| **Type** | Filter by template type |
| **Location** | Filter by location (multi-campus) |

</details>

## Quick Tips

- Editing template codes requires PHP and Joomla template knowledge. Use the visual Layout Editor in [[Help-template]] if you prefer a graphical approach.
- Template codes must be linked to a template to have any effect.
- Avoid modifying default template codes — create copies instead.

## Related Information

- [[Help-templatecode]] — Template code edit form
- [[Help-template]] — Template edit (Layout Editor)
- [[Help-templates]] — Templates list view
