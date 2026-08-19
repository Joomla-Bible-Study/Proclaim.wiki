# Podcast (Edit)

## Description

The Podcast edit screen configures an RSS podcast feed. Podcasts aggregate published media files into an RSS feed suitable for submission to Apple Podcasts, Spotify, and other podcast directories.

## How to Access

**Components → Proclaim → Podcasts**, then click **New** or click an existing podcast title.

## Screenshot

![The podcast screen](images/help-podcast.png)

## What You Can Do Here

| I want to… | Go to |
|---|---|
| Set up a feed | [Fill in the essentials](#fill-in-the-essentials) |
| Get past Apple's checks | [Get the artwork right](#get-the-artwork-right) |
| Count downloads | [Download tracking](#download-tracking) |
| Look up one field | [Screen Reference](#screen-reference) |

## Fill in the essentials

1. **Podcast Title**, **Description** and **Subtitle** — directories show all
   three, so write them for a listener.
2. **Author**, **Editor Name** and **Editor Email**. Apple needs a working
   email address.
3. Set the category and explicit flag on the RSS settings.
4. **Save**.

## Get the artwork right

Artwork is the most common reason a feed is rejected.

- It must be **square**.
- At least 1400×1400 pixels, at most 3000×3000.

## Download tracking

**Track Downloads** is on by default. Episode files are served through a
Proclaim redirect that counts each download — de-duplicated per listener per 24
hours, bots excluded — then hands the app the file.

Turn it off if you already use a prefix service such as Podtrac or Blubrry.
Episode IDs do not change either way, so subscribers are unaffected.

Counts appear as **Podcast Downloads** on the Analytics dashboard.

Full detail: [[Guide-Set-Up-Podcasting]]

## Screen Reference

<details>
<summary><b>Toolbar</b></summary>

| Button | Action |
|--------|--------|
| **Save** | Saves and stays on the edit screen |
| **Save & Close** | Saves and returns to the podcasts list |
| **Save & New** | Saves and opens a blank form |
| **Cancel** | Discards changes and returns to the list |
| **Help** | Opens this help page |

</details>

<details>
<summary><b>General tab</b></summary>

![The General tab tab](images/help-podcast-general.png)

| Field | Description |
|-------|-------------|
| **Podcast Title** | Required. The name of the podcast feed. |
| **Description** | Full podcast description (editor). |
| **Subtitle** | Short description for directory listings. |
| **Website** | Ministry or podcast website URL. |
| **Podcast Link** | Direct URL to the podcast page. |
| **Author** | Podcast author name for feed metadata. |
| **Editor Name** | Managing editor name. |
| **Editor Email** | Managing editor email. |
| **Search Keywords** | Keywords for podcast discovery. |
| **Podcast Language** | Language of the podcast content. |
| **Track Downloads** | **On by default.** Routes each episode's enclosure through a Proclaim redirect that counts the download (deduplicated per listener per 24 hours, bots excluded) before sending the app to the media file. Works whether the media is on this server or an external host, and episode IDs (GUIDs) are unchanged so existing subscribers are not affected. Turn it off if you already use a tracking prefix such as Podtrac or Blubrry, or if you prefer apps to fetch the media directly. Each counted download is recorded against the episode's media file. |
| **Location** | Location assignment for multi-campus filtering. |
| **Status** | Published, Unpublished, or Trashed. |
| **Language** | Joomla language assignment. |

</details>

<details>
<summary><b>Feed Owner tab</b></summary>

![The Feed Owner tab](images/help-podcast-feed-owner.png)

Editor name and email. Apple requires a working address here.

</details>

<details>
<summary><b>Podcast Images tab</b></summary>

![The Podcast Images tab tab](images/help-podcast-podcast-images.png)

| Field | Description |
|-------|-------------|
| **Podcast Image** | Main artwork. Apple requires 1400x1400 min, 3000x3000 max, JPEG or PNG. |
| **Podcast Logo** | Logo image for feed metadata. |
| **Subscribe Button Image** | Image for the subscribe button on the frontend. |
| **Alternate Subscription Image** | Alternative subscription image. |

</details>

<details>
<summary><b>RSS Settings tab</b></summary>

![The RSS Settings tab tab](images/help-podcast-rss-settings.png)

| Field | Description |
|-------|-------------|
| **Category** | Primary Apple Podcasts category. |
| **Subcategory** | Secondary category for refined classification. |
| **Author** | iTunes author field. |
| **Owner Name** | Account owner name for Apple Podcasts Connect. |
| **Owner Email** | Account owner email. |
| **Explicit Content** | Whether the podcast contains explicit content. |

</details>

<details>
<summary><b>Podcasting 2.0 tab</b></summary>

![The Podcasting 2.0 tab](images/help-podcast-podcasting-2-0.png)

Newer podcast namespace tags — funding, ownership and similar — used by apps
that support them and ignored by those that do not.

</details>

<details>
<summary><b>Episode Options tab</b></summary>

![The Episode Options tab tab](images/help-podcast-episode-options.png)

| Field | Description |
|-------|-------------|
| **XML Filename** | Output filename for the RSS feed file. |
| **Items per Feed** | Maximum number of episodes in the feed. |
| **Episode Title** | Format for episode titles (7 options + custom with `{code}` substitution). |
| **Episode Subtitle** | Format for episode subtitles (8 options + custom). |
| **Link Type** | How episode links work: episode page, direct media, or media player. |

</details>

<details>
<summary><b>Subscription tab</b></summary>

![The Subscription tab tab](images/help-podcast-subscription.png)

| Field | Description |
|-------|-------------|
| **Subscribe Description** | Text displayed with the subscribe option. |
| **Show Subscribe** | Display options: No, Main, Alternate, or Both. |
| **Alternate Link** | URL for alternate subscription service. |

</details>

<details>
<summary><b>Access Control tab</b></summary>

![The Access Control tab](images/help-podcast-access-control.png)

Per-item access control.

</details>

<details>
<summary><b>Publishing tab</b></summary>

![The Publishing tab](images/help-podcast-publishing.png)

Created and modified details for this podcast.

</details>

## Quick Tips

- Assign media files to podcasts from the Media Files edit screen — select this podcast in the Podcast(s) field.
- Only published media files appear in the RSS feed.
- Apple Podcasts artwork must be square, between 1400x1400 and 3000x3000 pixels, in JPEG or PNG format.
- Create separate podcasts for different audiences, topics, or media types. Each generates its own RSS feed.
- The Feed URL (displayed on the form) is what you submit to podcast directories.

## Related Information

- [[Help-podcasts]] — Podcasts list view
- [[Help-mediafile]] — Media file entry (assign to podcasts)
