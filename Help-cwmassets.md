# Assets in JBS Tables

## Description

A maintenance screen that reports how Proclaim's records get their permissions,
and cleans up leftovers from older versions.

Proclaim no longer keeps a separate permissions record for every message,
teacher and series. Records inherit from Proclaim itself unless someone has
deliberately given one its own rules. This screen tells you whether that is
actually the case on your site.

## How to Access

**Components → Proclaim → Administration**, then **Check Assets**.

## Screenshot

![The asset status screen](images/help-cwmassets.png)

## What You Can Do Here

| I want to… | Go to |
|---|---|
| Understand the numbers on this screen | [What the counts mean](#what-the-counts-mean) |
| Tidy up leftovers from an older version | [Run a cleanup](#run-a-cleanup) |

## What the counts mean

| Count | What it means | Is it a problem? |
|---|---|---|
| **Inherited** | Records taking their permissions from Proclaim | No — this is the normal, wanted state |
| **Custom Rules** | Records an administrator gave their own permissions | No, as long as you meant to |
| **Needs Cleanup** | Leftover permission records with nothing in them | Harmless, but they slow permission checks down |
| **Parent Drifted** | A permission record pointing at the wrong parent | Yes — **Clean Up** repoints these |
| **Orphans** | A permission record whose message or teacher was deleted | Yes — **Clean Up** removes these |

> [!NOTE]
> A large **Inherited** number is good news. It means almost every record is
> using Proclaim's own permissions, which is what you want unless you have a
> specific reason otherwise.

## Run a cleanup

1. Select **Check Assets** and let the counts finish loading.
2. If **Needs Cleanup**, **Parent Drifted** or **Orphans** are anything other
   than zero, select **Clean Up**.
3. Wait for *Asset cleanup complete*.
4. Select **Refresh** to confirm the counts have dropped.

> [!TIP]
> Cleanup only removes records that contribute nothing, and repoints ones that
> have drifted. Permissions you deliberately set are in **Custom Rules** and are
> left alone.

## Screen Reference

<details>
<summary><b>Toolbar</b></summary>

| Button | What it does |
|---|---|
| **Home** | Returns to the Proclaim control panel |
| **Back** | Returns to Administration |
| **Clean Up** | Removes empty and orphaned records, repoints drifted ones |
| **Refresh** | Re-counts without changing anything |
| **Help** | Opens this page |

</details>

## Quick Tips

- Worth running after upgrading from an older Proclaim, which is where most
  leftovers come from.
- **Refresh** never changes anything, so it is always safe to select.
- If you want a record to have its own permissions, set them on the record's own
  **Access Control** tab rather than here.

## Related Information

- [[Help-admin]] — Administration, where this screen lives
- [[Help-cwmpermissions]] — setting permissions per section
