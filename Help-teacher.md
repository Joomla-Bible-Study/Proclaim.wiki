# Teacher (Edit)

## Description

The Teacher edit screen manages a speaker/teacher profile. Teachers are assigned to messages and can appear in teacher lists on the frontend with biographies, images, contact information, and social media links.

## How to Access

**Components → Proclaim → Teachers**, then click **New** or click an existing teacher name.

## Screenshot

![The teacher screen](images/help-teacher.png)

## What You Can Do Here

| I want to… | Go to |
|---|---|
| Create a speaker record | [Add the basics](#add-the-basics) |
| Give them a proper page on the site | [Fill out the profile](#fill-out-the-profile) |
| Check what they have preached | Open the **Messages** tab |
| Look up one field | [Screen Reference](#screen-reference) |

## Add the basics

Only **Teacher Name** is required. Enter it and **Save & Close** — you can come
back and fill in the rest whenever you like.

## Fill out the profile

A fuller record makes a better teacher page for visitors.

1. **Biography** tab — a paragraph or two about them.
2. Add a photo. A square image works best in listings.
3. **Links** tab — website and social profiles, if they want them public.

> [!IMPORTANT]
> Only publish contact details the person has agreed to have on a public
> website.

## Screen Reference

<details>
<summary><b>Toolbar</b></summary>

| Button | Action |
|--------|--------|
| **Save** | Saves and stays on the edit screen |
| **Save & Close** | Saves and returns to the teachers list |
| **Save & New** | Saves and opens a blank form |
| **Cancel** | Discards changes and returns to the list |
| **Help** | Opens this help page |

</details>

<details>
<summary><b>Details tab</b></summary>

![The Details tab](images/help-teacher-details.png)

| Field | Description |
|-------|-------------|
| **Teacher Name** | Required. The teacher's display name. |
| **Alias** | URL-friendly slug. Auto-generated if left blank. |
| **Title** | Optional honorific or title (e.g., Pastor, Dr., Rev.). |
| **Status** | Published, Unpublished, or Trashed. |
| **Access** | Joomla view access level. |
| **Language** | Language assignment for multilingual sites. |
| **List Show** | Toggle whether this teacher appears in teacher list views. |
| **Landing Page** | Controls visibility on the Proclaim landing page. |

</details>

<details>
<summary><b>Biography tab</b></summary>

![The Biography tab](images/help-teacher-biography.png)

| Field | Description |
|-------|-------------|
| **Short Description** | Brief biography shown in list views (editor). |
| **Full Biography** | Complete biography shown on the teacher detail page (editor). |

</details>

<details>
<summary><b>Links tab</b></summary>

![The Links tab](images/help-teacher-links.png)

| Field | Description |
|-------|-------------|
| **Social Links** | Subform supporting up to 50 social media profiles. Each row selects a platform (42+ options including Facebook, X/Twitter, Instagram, YouTube, LinkedIn, TikTok, Threads, Bluesky, and more) and enters the profile URL. |
| **Legacy Links** | Accordion section with older fields: Facebook, Twitter, Blog, and 3 custom links with labels. These are preserved for backward compatibility. |

</details>

<details>
<summary><b>Messages tab</b></summary>

![The Messages tab](images/help-teacher-messages.png)

Everything attributed to this teacher. Read-only, and the quickest way to
check a message went to the right person.

</details>

<details>
<summary><b>Schema.org tab</b></summary>

![The Schema.org tab](images/help-teacher-schema-org.png)

Structured data describing this teacher as a `Person` for search engines.

</details>

<details>
<summary><b>Publishing tab</b></summary>

![The Publishing tab](images/help-teacher-publishing.png)

Created Date, Created By, Created By Alias, Modified Date, Modified By.

</details>

<details>
<summary><b>Access Control tab</b></summary>

![The Access Control tab](images/help-teacher-access-control.png)

Per-item access control for Delete, Edit, and Edit State.

</details>

<details>
<summary><b>Contact fields, on the Details tab</b></summary>

| Field | Description |
|-------|-------------|
| **Phone** | Phone number with intl-tel-input international formatter (auto-detects country, validates format). |
| **Email** | Contact email address. |
| **Address** | Physical mailing address. |
| **Website** | Personal or ministry website URL. |
| **Joomla Contact** | Link to a Joomla Contact component record (modal picker). |

</details>

<details>
<summary><b>Image fields, on the Details tab</b></summary>

| Field | Description |
|-------|-------------|
| **Teacher Image** | Profile photo via Joomla media picker. |

</details>

## Quick Tips

- The Social Links subform supports 42+ platforms — add as many profiles as needed.
- Use the Short Description for list views and the Full Biography for the detail page.
- The intl-tel-input phone field validates international phone numbers automatically.
- Set List Show to "No" for teachers who should appear on messages but not in standalone teacher lists.

## Related Information

- [[Help-teachers]] — Teachers list view
- [[Help-message]] — Message edit form (assign teachers)
- [[Help-serie]] — Series edit form (default teacher)
