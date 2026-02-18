# Multi-Campus User Guide

This guide explains how Proclaim's **Location System** works from a day-to-day user perspective — what you see, why you see it, and how to work with location-tagged content.

---

## Why Am I Seeing Only Certain Messages?

If your Proclaim installation serves multiple campuses, your administrator may have enabled **Location Filtering**. When it is active:

- You see messages (and series, podcasts, etc.) that belong to **your campus**
- You also see content that has **no location assigned** (shared content)
- You do *not* see content assigned to a different campus

This is by design. It prevents campus teams from accidentally editing or publishing content that belongs to another congregation.

> **Super administrators always see all campuses.** If you are a site super admin, you always see everything regardless of location settings.

---

## Creating a New Message

When you create a new message, a **Location** dropdown appears in the edit form (under the **Details** or **Publishing** tab, depending on your template).

- Select your campus to tag the message as campus-specific
- Leave it blank if the message should be visible to all campuses

The dropdown only shows locations you are authorized to access. You cannot assign content to a campus you are not a member of.

---

## The Location Field vs. The Access Level Field

These two fields control different things:

| Field | Controls |
|-------|----------|
| **Location** | Which *admin users* can see and edit this record in the backend |
| **Access Level** | Which *website visitors* can see this content on the frontend |

Most of the time, your administrator will have already configured sensible defaults. If you are unsure which to use, ask your site administrator.

---

## Editing Permissions — Who Can Edit What?

Your ability to edit a record depends on:
1. **Your Joomla user group permissions** (set by the administrator)
2. **The record's location** — you can only edit records assigned to a location you are authorized for

If you open a message and the Location field is pre-selected, it means the record already belongs to a campus. If the campus shown is *not* yours, you may not have permission to change it.

---

## CSV Import with Locations

If you use the **CSV Import** tool (Admin Center → CSV Import tab) to bulk-import messages, you can include a `location` column:

- Enter the exact location name as it appears in the Locations list
- If the name matches a known location, the imported message is automatically assigned to that campus
- If the name does not match, the message is imported without a location (shared)

Multiple locations per message are not supported in CSV import. Assign a single campus or leave the field blank for shared content.

---

## Common Questions

### I can see a message but someone else says they can't — why?

They are probably assigned to a different campus. The message has been tagged with your campus's location, so only users from your group (and super admins) can see it.

### I added a message but it doesn't appear in my list — why?

Check the Location filter at the top of the list. If it is set to a specific campus and your new message was saved with no location (or a different campus), it will be filtered out. Clear the Location filter to see all records.

### I don't see a Location field on the edit form

Location filtering is either disabled on your installation, or your administrator has not published any locations yet. Contact your site administrator.

### Can I move a message from one campus to another?

Yes — open the message edit form, change the **Location** dropdown to the new campus, and save. You will need permission to edit records for both campuses to do this.

### Why do I see content from no specific location?

Content with no location assigned is "shared" — visible to all campus users. This is intentional for organization-wide announcements or general content that all campuses should see.