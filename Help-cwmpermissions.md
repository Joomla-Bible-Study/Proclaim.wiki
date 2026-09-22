# Section Permissions

## Description

Decide who may work with each part of Proclaim — messages, teachers, podcasts,
templates and so on — without giving them the run of the whole component.

## How to Access

**Components → Proclaim → Administration**, then **Section Permissions**.

> [!NOTE]
> Only a user with Proclaim's *Configure* permission can open this screen.

## Screenshot

![The section permissions screen](images/help-cwmpermissions.png)

## What You Can Do Here

| I want to… | Go to |
|---|---|
| Let a group manage one part of Proclaim only | [Grant access to one section](#grant-access-to-one-section) |
| Understand *Inherited* | [What Inherited means](#what-inherited-means) |
| Change permissions for all of Proclaim at once | Use **Component Permissions** in the toolbar |

## How It Fits Together

```mermaid
flowchart TD
  J[Joomla global permissions] --> C[Proclaim component permissions]
  C --> S[Section permissions, this screen]
  S --> R[Individual records]
```

Each level starts by inheriting from the one above it. You only set a value
here when a section should differ from Proclaim as a whole.

## Grant access to one section

1. Choose the section you want from the **Sections** list — Messages, Teachers,
   Locations, Playlists, Series, Topics, Podcasts, Comments, Media Files,
   Message Types, Servers, Templates, Template Codes or Administration.
2. Find the user group you want to change.
3. Set the actions that group should have. Leave everything else as *Inherited*.
4. **Save**.

> [!IMPORTANT]
> One section is edited at a time, and saving applies to the section you are
> looking at. Switch sections and save again to change another.

## What Inherited means

*Inherited* means "whatever Proclaim itself says". It is the starting value for
every setting on this screen, and it is usually the right one — you only change
a setting when that section should behave differently from the rest of Proclaim.

Changing Proclaim's own permissions, through **Component Permissions**, moves
every section that is still set to *Inherited* along with it.

## Template Codes is not an ordinary section

Template code is PHP. When you save a template code, Proclaim writes it into
the site as a `.php` file and the front end runs it.

That makes **Create**, **Edit** and **Edit Own** on the Template Codes section
as powerful as Super User. Somebody with them can run any code on the server,
whatever their other permissions say — read the configuration file, reach the
database, change other users. The permission is named "Edit" like every other
one on this screen, which is why it is worth saying plainly here.

Give those three to people you would be willing to make Super Users, and nobody
else. **Delete** and **Change Status** do not carry this: removing a layout is
destructive but runs nothing, and publishing only affects a layout that already
exists.

Proclaim's System Health screen reports every group that is not Super User and
can create or edit template code, including groups that reach it by inheritance
rather than by a grant made on this screen. If the list is not what you expect,
this is the screen to correct it on.

## Screen Reference

<details>
<summary><b>Toolbar</b></summary>

| Button | What it does |
|---|---|
| **Save** | Saves the section you are currently viewing |
| **Component Permissions** | Opens Proclaim's own permissions, which sections inherit from |
| **Help** | Opens this page |

</details>

<details>
<summary><b>Sections you can set</b></summary>

Messages · Teachers · Locations · Playlists · Series · Topics · Podcasts ·
Comments · Media Files · Message Types · Servers · Templates · Template Codes ·
Administration

</details>

## Quick Tips

- Start from *Inherited* everywhere and change as little as possible. It is far
  easier to reason about later.
- To give someone the run of Proclaim, use **Component Permissions** instead —
  this screen is for narrowing, not widening.
- Permissions on an individual message or teacher are set on that record's own
  **Access Control** tab.

## If Something Goes Wrong

| What you see | What it usually means |
|---|---|
| *No permissions were submitted, so nothing was changed* | The form posted nothing. Change a setting before saving |
| *Proclaim could not find the permissions record for the "…" section* | Run **Database Maintenance** from Administration to rebuild it |
| *No permission sections are available* | Proclaim's `access.xml` is missing. Reinstall Proclaim |

## Related Information

- [[Help-admin]] — Administration, where this screen lives
- [[Help-cwmassets]] — how records get their permissions
