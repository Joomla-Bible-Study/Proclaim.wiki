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
