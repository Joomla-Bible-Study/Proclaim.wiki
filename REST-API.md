# REST API

Proclaim includes a REST API built on Joomla's Web Services framework. It serves content in [JSON:API](https://jsonapi.org/) format at `/api/index.php/v1/proclaim/`.

## Access Control

The API has three modes, configured in **Proclaim > Administration > REST API Settings**:

| Mode | Description |
|------|-------------|
| **Disabled** | No routes registered. API returns 404. |
| **Public** | Read endpoints open, write endpoints still require API key. |
| **API Key Required** (default) | All operations require a Joomla API token via `Authorization: Bearer {token}` header. |

> **Note:** Write operations (POST, PATCH, DELETE) **always require an API key**, even when reads are set to Public.

### Generating an API Token

1. Go to **Users > Manage > [your user] > API Token** tab
2. Click **Generate** to create a token
3. Copy the token and use it in the `Authorization` header

```bash
curl -H "Authorization: Bearer YOUR_TOKEN" \
     https://example.com/api/index.php/v1/proclaim/sermons
```

## Endpoints

All resources support full CRUD. GET requests return only published and archived items (unpublished and trashed are excluded). Write operations require an API key and appropriate ACL permissions.

### Sermons (Messages)

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/api/index.php/v1/proclaim/sermons` | List all sermons |
| GET | `/api/index.php/v1/proclaim/sermons/{id}` | Get a single sermon |
| POST | `/api/index.php/v1/proclaim/sermons` | Create a sermon |
| PATCH | `/api/index.php/v1/proclaim/sermons/{id}` | Update a sermon |
| DELETE | `/api/index.php/v1/proclaim/sermons/{id}` | Delete a sermon |

**List fields:** `id`, `studytitle`, `alias`, `studydate`, `studyintro`, `series_id`, `access`, `published`, `hits`

**Detail fields:** adds `studytext`, `params`

### Teachers

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/api/index.php/v1/proclaim/teachers` | List all teachers |
| GET | `/api/index.php/v1/proclaim/teachers/{id}` | Get a single teacher |
| POST | `/api/index.php/v1/proclaim/teachers` | Create a teacher |
| PATCH | `/api/index.php/v1/proclaim/teachers/{id}` | Update a teacher |
| DELETE | `/api/index.php/v1/proclaim/teachers/{id}` | Delete a teacher |

**List fields:** `id`, `teachername`, `alias`, `title`, `image`, `short`, `access`, `published`

**Detail fields:** adds `description`, `website`, `email`, `phone`, `params`

### Series

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/api/index.php/v1/proclaim/series` | List all series |
| GET | `/api/index.php/v1/proclaim/series/{id}` | Get a single series |
| POST | `/api/index.php/v1/proclaim/series` | Create a series |
| PATCH | `/api/index.php/v1/proclaim/series/{id}` | Update a series |
| DELETE | `/api/index.php/v1/proclaim/series/{id}` | Delete a series |

**List fields:** `id`, `series_text`, `alias`, `description`, `series_thumbnail`, `teacher_id`, `access`, `published`

**Detail fields:** adds `params`

### Podcasts

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/api/index.php/v1/proclaim/podcasts` | List all podcasts |
| GET | `/api/index.php/v1/proclaim/podcasts/{id}` | Get a single podcast |
| POST | `/api/index.php/v1/proclaim/podcasts` | Create a podcast |
| PATCH | `/api/index.php/v1/proclaim/podcasts/{id}` | Update a podcast |
| DELETE | `/api/index.php/v1/proclaim/podcasts/{id}` | Delete a podcast |

**List fields:** `id`, `title`, `alias`, `description`, `podcast_image`, `language`, `access`, `published`

**Detail fields:** adds `params`

### Media Files

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/api/index.php/v1/proclaim/media` | List all media files |
| GET | `/api/index.php/v1/proclaim/media/{id}` | Get a single media file |
| POST | `/api/index.php/v1/proclaim/media` | Create a media file |
| PATCH | `/api/index.php/v1/proclaim/media/{id}` | Update a media file |
| DELETE | `/api/index.php/v1/proclaim/media/{id}` | Delete a media file |

**List fields:** `id`, `study_id`, `server_id`, `server_name`, `studytitle`, `createdate`, `plays`, `downloads`, `access`, `published`

**Detail fields:** adds `params`, `language`

## Pagination

List endpoints support JSON:API offset-based pagination:

```
?page[limit]=20&page[offset]=0
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `page[limit]` | 20 | Items per page |
| `page[offset]` | 0 | Starting offset |

The response includes pagination metadata and navigation links:

```json
{
  "links": {
    "self": "...?page[offset]=20&page[limit]=20",
    "next": "...?page[offset]=40&page[limit]=20",
    "prev": "...?page[offset]=0&page[limit]=20",
    "last": "...?page[offset]=80&page[limit]=20"
  },
  "meta": {
    "total-pages": 5
  }
}
```

## Filtering

List endpoints support query parameter filtering via `?filter[field]=value`. All filter values are sanitized server-side.

### Sermons

```
?filter[search]=keyword          Search in title/alias
?filter[teacher]=5               Sermons by teacher ID
?filter[series]=3                Sermons in series ID
?filter[messagetype]=1           Filter by message type ID
?filter[location]=2              Filter by location ID
?filter[year]=2026               Filter by study year
?filter[language]=en-GB          Filter by language
```

### Teachers

```
?filter[search]=keyword          Search in name/alias
?filter[language]=en-GB          Filter by language
```

### Series

```
?filter[search]=keyword          Search in title/alias
?filter[location]=1              Filter by location ID
?filter[language]=en-GB          Filter by language
```

### Podcasts

```
?filter[search]=keyword          Search in title/description
?filter[location]=1              Filter by location ID
?filter[language]=en-GB          Filter by language
```

### Media Files

```
?filter[search]=keyword          Search in study title
?filter[study_id]=42             Media files for a specific sermon
?filter[language]=en-GB          Filter by language
```

### Combining Filters

Filters can be combined with pagination:

```bash
curl -H "Authorization: Bearer TOKEN" \
     "https://example.com/api/index.php/v1/proclaim/sermons?filter[series]=3&filter[year]=2026&page[limit]=10"
```

## CORS

Cross-Origin Resource Sharing is built into Joomla's API application. Enable it in **System > Global Configuration > API > CORS**. No Proclaim-specific configuration is needed.

## Response Format

All responses follow the [JSON:API 1.0](https://jsonapi.org/format/) specification with content type `application/vnd.api+json`.

### List Response

```json
{
  "links": {
    "self": "https://example.com/api/index.php/v1/proclaim/sermons"
  },
  "data": [
    {
      "type": "sermons",
      "id": "42",
      "attributes": {
        "studytitle": "The Sermon on the Mount",
        "alias": "the-sermon-on-the-mount",
        "studydate": "2026-03-15",
        "studyintro": "An introduction to...",
        "series_id": 5,
        "access": 1,
        "published": 1,
        "hits": 128
      }
    }
  ],
  "meta": {
    "total-pages": 3
  }
}
```

### Item Response

```json
{
  "links": {
    "self": "https://example.com/api/index.php/v1/proclaim/sermons/42"
  },
  "data": {
    "type": "sermons",
    "id": "42",
    "attributes": {
      "studytitle": "The Sermon on the Mount",
      "alias": "the-sermon-on-the-mount",
      "studydate": "2026-03-15",
      "studyintro": "An introduction to...",
      "studytext": "<p>Full sermon content...</p>",
      "series_id": 5,
      "access": 1,
      "published": 1,
      "hits": 128,
      "params": {}
    }
  }
}
```

### Error Responses

| Status | Meaning |
|--------|---------|
| 201 | Resource created (POST) |
| 204 | Resource deleted (DELETE) |
| 401 | Missing or invalid API token |
| 403 | Authenticated but not authorized (missing ACL permission) |
| 404 | Resource not found, or API is disabled |

## Writing Data

Write operations send JSON in the request body. The `Content-Type` header must be `application/json`.

### ACL Permissions

Joomla ACL controls who can write:

| Operation | Permission Required |
|-----------|-------------------|
| POST (create) | `core.create` on `com_proclaim` |
| PATCH (update) | `core.edit` on `com_proclaim` |
| DELETE | `core.delete` on `com_proclaim` |

### Creating a Sermon

```bash
curl -X POST \
     -H "Authorization: Bearer TOKEN" \
     -H "Content-Type: application/json" \
     -d '{
       "studytitle": "The Sermon on the Mount",
       "studydate": "2026-04-01 10:00:00",
       "published": 1,
       "studyintro": "<p>Introduction text</p>",
       "studytext": "<p>Full sermon content</p>",
       "series_id": 5,
       "messagetype": 1,
       "location_id": 2,
       "scriptures": [
         {"reference_text": "John 3:16", "bible_version": "ESV"},
         {"reference_text": "Romans 8:28", "bible_version": "NIV"}
       ],
       "teachers": [
         {"teacher_id": 3}
       ]
     }' \
     https://example.com/api/index.php/v1/proclaim/sermons
```

**Required fields:** `studytitle`, `studydate`

### Updating a Sermon (PATCH)

Only send the fields you want to change:

```bash
curl -X PATCH \
     -H "Authorization: Bearer TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"studytitle": "Updated Title", "published": 2}' \
     https://example.com/api/index.php/v1/proclaim/sermons/42
```

### Deleting a Resource

```bash
curl -X DELETE \
     -H "Authorization: Bearer TOKEN" \
     https://example.com/api/index.php/v1/proclaim/sermons/42
```

Returns HTTP 204 (No Content) on success.

### Creating a Teacher

```bash
curl -X POST \
     -H "Authorization: Bearer TOKEN" \
     -H "Content-Type: application/json" \
     -d '{
       "teachername": "Pastor Smith",
       "title": "Senior Pastor",
       "short": "<p>Brief bio</p>",
       "published": 1
     }' \
     https://example.com/api/index.php/v1/proclaim/teachers
```

## Foreign Keys

Use these fields to link related resources:

| Field | On | References |
|-------|----|-----------|
| `series_id` | Sermons | `/proclaim/series/{id}` |
| `teacher_id` | Series | `/proclaim/teachers/{id}` |
| `study_id` | Media | `/proclaim/sermons/{id}` |
| `server_id` | Media | Server type (internal) |

## Examples

### Fetch recent sermons (newest first, page 1)

```bash
curl -H "Authorization: Bearer TOKEN" \
     "https://example.com/api/index.php/v1/proclaim/sermons?page[limit]=10"
```

### Fetch a specific teacher

```bash
curl -H "Authorization: Bearer TOKEN" \
     "https://example.com/api/index.php/v1/proclaim/teachers/3"
```

### Fetch media files for a specific sermon

```bash
# First get the sermon, note the ID
curl -H "Authorization: Bearer TOKEN" \
     "https://example.com/api/index.php/v1/proclaim/sermons/42"

# Then fetch media files (filter by study_id in your application)
curl -H "Authorization: Bearer TOKEN" \
     "https://example.com/api/index.php/v1/proclaim/media"
```
