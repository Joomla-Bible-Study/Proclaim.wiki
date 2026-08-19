# Show Proclaim on Your Site

## Description

Proclaim does not appear on your website until a Joomla menu item points at it.
This explains the menu item types on offer and which one to pick.

## How to Access

**Menus → [your menu] → Add New Menu Item**, then set **Menu Item Type** to
**Proclaim**.

## Which menu item type?

| Menu item type | What visitors get |
|---|---|
| **Landing Page Layout** | A front page for your whole sermon library — teachers, series, topics and more, in sections you choose |
| **Messages List Layout** | A browsable, filterable list of all messages. The most common choice |
| **Single Message Layout** | One specific message |
| **Latest Message Details Link** | Always shows the most recent message, without you updating the link |
| **Series List Layout** | All your series |
| **Single Series Layout** | One series and its messages |
| **Teachers List Layout** | All teachers |
| **Single Teacher Layout** | One teacher and their messages |
| **Podcast Options** | Podcast feed listing |
| **Series Podcasts List** | Podcasts grouped by series |
| **Series Podcast Display** | One series' podcast |

> [!TIP]
> If you only add one link, make it **Messages List Layout**. If you want
> something that looks like a proper sermon site front page, use
> **Landing Page Layout**.

## Set up the main sermons page

1. **Menus → Main Menu → Add New Menu Item**.
2. **Title**: *Sermons*, or whatever your congregation calls them.
3. **Menu Item Type** → **Proclaim** → **Messages List Layout**.
4. On the right, set **Template** to the Proclaim template you want this page to
   use. Leave it alone if you only have one.
5. **Save & Close**.

## Set up a landing page

The landing page is a stack of sections — recent messages, teachers, series,
topics, books, years, locations — each of which you can turn on or off and
reorder.

1. Create a menu item with type **Landing Page Layout**.
2. Go to **Components → Proclaim → Templates** and open your template.
3. Open the **Layout Editor** tab, then the **Landing Page** context.
4. Turn sections on or off and drag them into the order you want.
5. **Save & Close**.

Full detail: [[Guide-Control-How-Proclaim-Looks]]

## Quick Tips

- A menu item can point at a specific **Template**, so two menu links can show
  the same messages in two different styles.
- You do not have to show the menu link. A hidden menu can hold items you link
  to from elsewhere on the site.
- Multi-campus sites usually give each campus its own menu item and template —
  see [[Multi-Campus-Admin-Guide]].

## If Something Goes Wrong

| What you see | What to check |
|---|---|
| The page is empty | Are there any **Published** messages? Check the template's filters are not excluding everything |
| The page looks unstyled | The template assigned to the menu item may be unpublished |
| Landing page shows nothing | Its sections are all switched off — turn them on in the Layout Editor |

## Related Information

- [[Guide-Publish-Your-First-Message]] — the whole first-run sequence
- [[Guide-Control-How-Proclaim-Looks]] — templates and the Layout Editor
- [[Help-templates]] — the templates list
