# Media File (Edit)

## Overview

The Media File edit screen creates or edits a media file record. Media files are the content resources (audio, video, documents) attached to messages. The form dynamically adapts based on the selected server type, showing different fields for each hosting platform.

## How to Access

**Components -> Proclaim -> Media Files**, then click **New** or click an existing resource name.

## Toolbar

| Button | Action |
|--------|--------|
| **Save** | Saves and stays on the edit screen |
| **Save & Close** | Saves and returns to the media files list |
| **Save & New** | Saves and opens a blank form |
| **Cancel** | Discards changes and returns to the list |
| **Help** | Opens this help page |

## Fields

### General Tab

| Field | Description |
|-------|-------------|
| **Study** | Required. The message this media file belongs to (modal picker). |
| **Create Date** | Date the media file was created or uploaded. |
| **Server** | Required. The hosting platform. Changing this reloads the form with server-specific fields. |
| **Podcast(s)** | Multi-select to include this media file in one or more podcast RSS feeds. |
| **Content Origin** | Ministry content or externally sourced. |
| **Status** | Published, Unpublished, or Trashed. |
| **Access** | Joomla view access level. |
| **Language** | Language assignment. |
| **Comment** | Optional description shown near the media button on the frontend. |

### Server-Specific Fields

Fields below the Server dropdown change based on the selected addon:

| Server Type | Key Fields |
|-------------|------------|
| **Local** | Filename (file picker), File Size, Duration (HH:MM:SS) |
| **YouTube** | Video ID or URL, Duration (auto-detected via API) |
| **Vimeo** | Video URL (oEmbed auto-detection of title, duration, thumbnail) |
| **Wistia** | Video URL (oEmbed auto-detection) |
| **Facebook** | Page video URL, Watch URL, fb.watch, Reels URL |
| **Rumble** | Rumble video URL or embed code |
| **Dailymotion** | Dailymotion video URL |
| **SoundCloud** | Audio track URL |
| **Resi** | OAuth-authenticated stream or VOD |
| **Direct Link** | Full URL to media resource, MIME type |
| **Embed Code** | Raw HTML embed code |
| **Article** | Joomla article reference |
| **VirtueMart** | VirtueMart product reference |
| **DOCman** | DOCman document reference |
| **Legacy** | Path-based file reference (older installations) |

### Media Options Tab

Server-addon-specific display and player settings:

| Field | Description |
|-------|-------------|
| **Media Image** | Thumbnail/poster image for this media file |
| **Button Display** | None, Button, Button + Icon, or Icon only |
| **Button Text** | Custom label for the media button |
| **Button Type** | Bootstrap style (Primary, Success, Info, etc.) |
| **Button Color** | Custom color via ColorPicker |
| **Icon Type** | Icon to display alongside the button |
| **Player Width/Height** | Dimensions of the embedded player |
| **Popup** | Open media in a popup window |
| **Autostart** | Begin playing automatically |

### Publishing Tab

Created Date, Created By, Modified Date, Modified By.

### Permissions Tab

Per-item access control for Delete, Edit, Edit State.

## Tips

- **Select the server first** -- the form fields change entirely based on server type.
- For YouTube, entering a valid video ID enables auto-detection of duration and metadata.
- For Vimeo, paste the video URL and metadata is fetched automatically via oEmbed.
- A single media file can belong to multiple podcasts via the multi-select field.
- The Access level on a media file is separate from its parent message -- both must allow access.

## Related

- [[Help-mediafiles]] -- Media files list view
- [[Help-messages]] -- Messages that media files attach to
- [[Help-server]] -- Server configuration
