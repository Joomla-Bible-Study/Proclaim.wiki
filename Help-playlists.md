# Playlists

## Description

Keep a YouTube playlist and a Proclaim series in step with each other, so new
videos become messages on your site without anyone retyping them.

## How to Access

**Components → Proclaim → Playlists**

> [!NOTE]
> You need a YouTube server set up first — see [[Help-servers]].

## Screenshot

![The Playlists list](images/help-playlists.png)

## What You Can Do Here

| I want to… | Go to |
|---|---|
| Pull my YouTube playlists into Proclaim for the first time | [Import your playlists](#import-your-playlists) |
| Turn a playlist's videos into messages automatically | [Turn on scheduled sync](#turn-on-scheduled-sync) |
| Send changes I made here back up to YouTube | [Push changes to YouTube](#push-changes-to-youtube) |
| Understand a column or a field | [Screen reference](#screen-reference) |


## How It Fits Together

```mermaid
flowchart LR
  Y[YouTube playlist] -->|Import| P[Playlist in Proclaim]
  P -->|Scheduled sync| M[New messages]
  M --> S[Linked series]
  P -.->|Push, if enabled| Y
```

Import brings the playlist across once. Sync keeps bringing new videos in.
Push is the only step that sends anything back to YouTube, and it is off unless
you turn it on.


## Import your playlists

Do this once, to get started.

1. Select **Import from YouTube** in the toolbar.
2. Proclaim reads the playlists on your YouTube server's channel and creates one
   Playlist record for each.
3. Read the message that appears. It tells you how many playlists were created
   and updated, how many videos matched media you already had, and how many are
   not in your library yet.

> [!TIP]
> "Not yet in the library" is normal on a first import. Those videos become
> messages the first time a sync runs.


## Turn on scheduled sync

This is what makes new videos appear as messages on their own.

1. Open a playlist by selecting its title.
2. Set **Scheduled Sync** to *Enabled*.
3. Choose a **Linked Series** if you want synced videos filed into a series.
4. Open the **Sync Defaults** section and set what new messages should look like:
   their status, their teacher, and a default description.
5. **Save & Close**.

> [!IMPORTANT]
> Set **Default Status** to *Unpublished* if you would rather check each message
> before visitors can see it. Synced messages go live immediately when the
> default is *Published*.

The **Sync** column on the list shows which playlists are enabled, and
**Last Synced** shows when each one last ran.


## Push changes to YouTube

Most sites never need this. Turn it on only if you want Proclaim to be the place
where playlist titles and membership are decided.

> [!WARNING]
> Push changes your real YouTube playlists. A title you edit in Proclaim
> overwrites the title on YouTube, and videos can be added to or removed from
> playlists on the platform.

1. Open the playlist and set **Push Changes to YouTube** to *Enabled*.
2. Back on the list, select **Preview Push**. Nothing is sent — you get a count
   of the changes that *would* go out.
3. Read that number. If it is larger than you expected, stop and check which
   playlist is responsible before going further.
4. When the preview looks right, select **Push to YouTube**.


## Screen Reference

<details>
<summary><b>Toolbar buttons</b></summary>

| Button | What it does |
|---|---|
| **New** | Creates a playlist record by hand, rather than importing one |
| **Import from YouTube** | Reads the channel and creates or updates playlist records |
| **Preview Push** | Counts what a push would send. Sends nothing |
| **Push to YouTube** | Sends your changes up to the platform |
| **Actions** | Publish, Unpublish, Archive, Check-in, Trash |
| **Help** | Opens this page |

Import and push buttons appear only when a server that supports playlists exists.

</details>

<details>
<summary><b>Columns</b></summary>

| Column | What it shows |
|---|---|
| **Ordering** | Drag handle for manual ordering |
| **Title** | The playlist name. Select it to edit |
| **Server** | Which media server hosts the playlist |
| **Sync** | *Enabled* or *Disabled* — whether scheduled sync runs |
| **Last Synced** | When sync last ran, or *Never* |
| **Access** | Joomla view level for the record |
| **ID** | Database identifier |

</details>

<details>
<summary><b>Fields on the playlist form</b></summary>

| Field | What it is for |
|---|---|
| **Title** | The display name for this playlist |
| **Alias** | URL-friendly version of the title |
| **Description** | Optional description |
| **Server** | The media server that hosts the playlist |
| **YouTube Playlist ID** | The value after `list=` in a YouTube playlist URL. **Browse Playlists** picks one for you |
| **Linked Series** | Synced videos are added to this series |
| **Scheduled Sync** | Whether the scheduled task syncs new videos |
| **Push Changes to YouTube** | Whether your edits are sent back to the platform |
| **Last Synced** | Read-only timestamp |
| **Default Status** | Status given to messages created by a sync |
| **Default Teacher** | Teacher assigned to messages created by a sync |
| **Default Description** | Description applied to messages created by a sync |
| **Access**, **Language** | Standard Joomla record settings |

</details>


## Quick Tips

- Run **Preview Push** before every push. It is the only way to see what would
  change without changing it.
- A playlist with **Scheduled Sync** disabled still imports and still shows its
  videos — it just never brings in new ones on its own.
- Set **Default Status** to *Unpublished* while you are setting things up, then
  switch it once you trust the results.

## If Something Goes Wrong

| What you see | What it usually means |
|---|---|
| *This server type does not support playlists* | The chosen server is not YouTube. Playlists only work with servers whose type supports them |
| *Select a server first, then browse its playlists* | Choose the **Server** field before selecting **Browse Playlists** |
| *No playlists found on this server's channel* | The channel has no playlists, or the server's credentials cannot see them |
| Import or push fails with a message | Usually the YouTube API quota or credentials. Check **Administration → YouTube Status** |


## Related Information

- [[Help-playlist]] — the playlist form, field by field
- [[Help-servers]] — setting up the YouTube server this depends on
- [[Help-series]] — the series synced videos are filed into
- [[Help-messages]] — where synced messages end up
