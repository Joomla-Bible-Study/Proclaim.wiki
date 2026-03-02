# Message (Edit)

## Overview

The Message edit screen is where you create or edit a sermon, Bible study, or teaching message. Messages are the core content entity in Proclaim, bringing together teachers, scripture references, media files, series, topics, and more.

## How to Access

**Components -> Proclaim -> Messages**, then click **New** or click an existing message title.

## Toolbar

| Button | Action |
|--------|--------|
| **Save** | Saves and stays on the edit screen |
| **Save & Close** | Saves and returns to the messages list |
| **Save & New** | Saves and opens a blank form |
| **Cancel** | Discards changes and returns to the list |
| **Help** | Opens this help page |

## Tabs

### Details Tab

| Field | Description |
|-------|-------------|
| **Title** | Required. The message title as it appears on the frontend. |
| **Alias** | URL-friendly slug. Auto-generated from the title if left blank. |
| **Study Date** | The date the message was delivered or published. |
| **Teachers** | Subform supporting up to 10 teachers per message. Each row selects a teacher from the dropdown. |
| **Series** | The sermon series this message belongs to. |
| **Message Type** | Classification (e.g., Sunday Sermon, Wednesday Study). |
| **Location** | Where the message was delivered (for multi-campus filtering). |
| **Topics** | Tag-based subject classification. Multiple topics can be selected. |
| **Study Number** | Optional reference number for the message. |
| **Status** | Published, Unpublished, Archived, or Trashed. |
| **Access** | Joomla view access level. |
| **Language** | Language assignment for multilingual sites. |

### Scripture Tab

| Field | Description |
|-------|-------------|
| **Scriptures** | Repeatable subform for scripture references. Each row includes book, chapter, and verse fields. |
| **Secondary Reference** | Free-text field for additional scripture references. |

### Content Tab

| Field | Description |
|-------|-------------|
| **Study Introduction** | Short introduction or summary (editor). |
| **Study Text** | Full message text/notes (editor). |

### Images Tab

| Field | Description |
|-------|-------------|
| **Image** | Message image via Joomla media picker. |

### Publishing Tab

Standard Joomla publishing fields: Created Date, Created By, Modified Date, Modified By, Publish Up/Down dates.

### Permissions Tab

Per-item access control for Delete, Edit, and Edit State permissions.

## Special Features

### AI Assist

When an AI provider is configured in Component Options (Claude, ChatGPT, or Gemini), the AI Assist button generates content suggestions including topic recommendations based on the message content.

### YouTube Sync

When a media file linked to this message uses a YouTube server, metadata (title, description, thumbnail) can be synced from YouTube. Enable auto-import of topics from YouTube video tags in Component Options.

## Tips

- Assign multiple teachers using the subform rows -- the first teacher is considered the primary speaker.
- Use Topics liberally to help visitors find related content through filtering.
- The Study Introduction appears in list views; the full Study Text appears on the detail page.
- Scripture references support multiple entries via the repeatable subform.

## Related

- [[Help-messages]] -- Messages list view
- [[Help-mediafile]] -- Media file entry (attach media to messages)
- [[Help-teacher]] -- Teacher entry
- [[Help-serie]] -- Series entry
- [[Help-topic]] -- Topic entry