# Publish Your First Message

## Description

Start here if Proclaim is newly installed. This walks the whole way from an
empty component to a sermon a visitor can see, in the order the pieces actually
depend on each other.

Allow about twenty minutes.

## How It Fits Together

```mermaid
flowchart LR
  T[Teacher] --> M[Message]
  S[Server] --> F[Media file]
  F --> M
  M --> N[Menu item]
  N --> V[Visitors see it]
```

A message needs a teacher. A media file needs a server. Nothing appears on your
website until a menu item points at Proclaim. That is the whole dependency
chain, and it is why the steps below are in this order.

## Step 1 — Add a teacher

Every message is attributed to at least one teacher, so this comes first.

1. Go to **Components → Proclaim → Teachers**.
2. Select **New**.
3. Enter the **Teacher Name**. Everything else is optional for now.
4. **Save & Close**.

Full detail: [[Help-teacher]]

## Step 2 — Add a server

A server tells Proclaim where your audio and video live. Even files on your own
website need one.

1. Go to **Components → Proclaim → Servers**.
2. Select **New** and choose a **Server Type** from the picker.
3. Choose **Local** if your files sit on your own website. Choose **YouTube** if
   your sermons are on YouTube.
4. Give it a **Server Name** you will recognise, fill in the fields the chosen
   type asks for, and **Save & Close**.

> [!TIP]
> You can skip this step if you only want text messages for now, and come back
> when you have audio or video to add.

Full detail: [[Help-server]] · [[Guide-Add-Audio-and-Video]]

## Step 3 — Create the message

1. Go to **Components → Proclaim → Messages** and select **New**.
2. Fill in the **Title** and the **Message Date**.
3. Under **Teachers**, select the **+** button and choose the teacher you made.
4. Add a **Study Introduction** — this is the summary shown in lists.
5. Add **Scriptures** if you want references shown. Type a book name and pick
   from the suggestions.
6. **Save**. Do not close it yet.

Full detail: [[Help-message]]

## Step 4 — Attach the audio or video

The **Media Files** card sits at the top of the message you just saved.

1. Select **Add Media File**.
2. Choose the **Server** you created.
3. Fill in what that server asks for — a file for Local, a video ID or URL for
   YouTube.
4. **Save & Close**, then **Save & Close** the message too.

> [!IMPORTANT]
> Media files can only be added to a message that has been saved at least once.
> If you do not see **Add Media File**, save the message first.

Full detail: [[Help-mediafile]]

## Step 5 — Put it on your website

Nothing you have done so far is visible to visitors yet. A Joomla menu item is
what puts it there.

1. Go to **Menus → Main Menu → Add New Menu Item**.
2. Give it a **Title**, such as *Sermons*.
3. For **Menu Item Type**, select **Proclaim**, then **Messages List Layout**.
4. **Save & Close**.

Visit your website and select the new menu link. Your message should be there.

Full detail: [[Guide-Show-Proclaim-on-Your-Site]]

## Quick Tips

- If a message does not appear on the site, check its **Status** is *Published*
  and its **Message Date** is not in the future.
- **Simple Mode**, in Proclaim's Options, gives a reasonable display without any
  template work. Good while you are finding your feet.
- Nothing here is permanent. Messages, teachers and servers can all be renamed
  or deleted later.

## If Something Goes Wrong

| What you see | What to check |
|---|---|
| The menu link shows nothing at all | Is the message **Published**? Is its date in the past? |
| *No teacher selected* when saving | A message needs at least one teacher — add one under **Teachers** |
| **Add Media File** is missing | Save the message first; the card only works on a saved message |
| The media button appears but nothing plays | The server settings or file path are wrong — see [[Help-server]] |

## Related Information

- [[Guide-Add-Audio-and-Video]] — servers and media in depth
- [[Guide-Organise-Your-Messages]] — series, topics and message types
- [[Guide-Control-How-Proclaim-Looks]] — templates and styling
- [[Help-proclaim]] — what each part of Proclaim is for
