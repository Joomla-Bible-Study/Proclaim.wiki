# Protected Media Storage

## Description

An access level on a media file controls the **link**, not the **file**.

If a recording is set to Registered, Proclaim will not show it to a visitor who is not logged in. But the file itself usually sits somewhere the web server will hand to anybody who types its address — and addresses leak, through browser history, a forwarded email, or a podcast feed. The restriction is real on the page and absent on the file.

Protected media storage closes that gap. Proclaim keeps a folder the web server is configured to refuse:

```
images/biblestudy/protected/
```

That folder ships with an `.htaccess` and a `web.config` that deny direct requests. A file in it cannot be fetched by its address at all — Proclaim serves it instead, after checking the same access level it would check before showing the link.

## ⚠️ Current state

> **You can put files in the folder. Proclaim cannot yet serve them back.**
>
> Placing a file there is straightforward — FTP, your host's file manager, or any tool that reaches the site's filesystem. That half has always worked. What is missing is the other half: Proclaim does not yet deliver a file from that folder to an authorised visitor, and it is **not yet released**.
>
> So until delivery ships, do **not** keep media there on a live site. Downloads would continue to work, but inline playback would break — the player asks the browser to fetch the file directly, and the web server will refuse it, which is exactly what the folder is for.
>
> Treat the health check meanwhile as a report on whether the deny rules work, which is worth knowing before you rely on them.

The rest of this page describes what the checks mean today, and how the per-server setting will work once delivery ships.

## What Proclaim checks

The **System Health** panel on the Administration screen carries two related findings.

### Protected media storage

Proclaim asks the web server for one file inside the protected folder and records whether it was refused. Nothing is changed by testing.

| State | What it means | What to do |
|---|---|---|
| **OK** | The web server refuses direct requests for the folder. | Nothing. |
| **Never tested** | The test has not run yet. | Open the media list, which runs it. |
| **Could not be tested** | The site could not reach itself over the network. Common on a local or firewalled install, and **not** evidence that the deny rules are wrong. | Check the site can request its own address. On a live site, ask your host whether outbound requests to your own domain are blocked. Treat the folder as unproven until it answers. |
| **Exposed** | The web server hands back files from the folder. | This is a **web server** setting, not a Proclaim one. The folder ships with deny rules; if they are ignored, the server is configured to override them. Ask your host to deny web access to that path. |
| **Not tested recently** | The result is older than Proclaim trusts. Server configuration changes without warning. | Open the media list to re-run it. |

### Restricted media reachable directly

Lists media files that are restricted in Proclaim but sit at an address this site serves directly — the gap described at the top of this page.

The finding's button opens the media list filtered to **restricted** files, so you are not left searching thousands of rows. That filter answers *which files are restricted*; whether each one is genuinely reachable depends on where its address resolves to, so treat the list as the set worth checking rather than a precise answer.

## Configuring a server (once delivery ships)

Protected storage is **opt-in per server**, and off by default. Nothing about an existing server changes unless you turn it on.

1. **Components → Proclaim → Servers**, and open a **Local Server**.
2. On the **Server Settings** tab, set **Offer protected storage** to **Yes**.
3. Save.

That setting governs whether media on that server may be **kept** in the protected folder — that is, whether Proclaim will serve its files from there. It does not move anything on its own, and it does not change how existing files are delivered.

### Why per server

A server describes where media lives. Only media Proclaim can reach on this machine's filesystem can be kept in a folder on this machine — a file on YouTube or Vimeo is served by someone else and the setting has no meaning for it. Making it a per-server choice keeps the option where the answer differs, instead of asking the question once for a site whose media is spread across several places.

### What it does not change

- **Existing files stay where they are.** Turning the option on moves nothing.
- **Existing links keep working.** Delivery is decided by where a file actually is, not by the setting, so a file outside the protected folder keeps the address it has always had.
- **Podcast feeds.** A file in protected storage is served through Proclaim; think carefully before moving anything a public feed points at.

## How delivery works

For a file **outside** the protected folder, nothing changed: the page links straight to it, and the web server serves it.

For a file **inside** it:

1. The player asks Proclaim for the file rather than linking to it directly.
2. Proclaim checks the access level on the media file, its message, and its series — the same check that decides whether to show the link.
3. If the visitor may see it, Proclaim sends the file, supporting seeking within long recordings.
4. If not, they are refused.

Direct requests for the file still fail, for everyone, which is the point.

⚠️ Only audio and video types are ever played in the page. Anything else is sent as a download, so a file with a misleading name cannot be turned into something the browser will execute on your site's address.

## Related

- [[Help-mediafiles]] — the media list, and the restricted filter
- [[Help-server]] — server settings, including the protected storage option
- [[Content-Security-Policy]] — the other half of restricting what a page may load
