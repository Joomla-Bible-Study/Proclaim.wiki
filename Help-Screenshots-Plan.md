# Help Screenshots

Screenshots for the help pages are **generated, not collected**. They live in
`images/` in this wiki repository and are produced by a script in the Proclaim
repository.

## Regenerating them

```bash
# in the Proclaim repo
php build/seed-dev-data.php --site=j70-dev --demo
node build/capture-help-screenshots.js
php build/seed-dev-data.php --site=j70-dev --remove
```

Then commit the changed PNGs in this wiki repository.

To redo only some screens:

```bash
node build/capture-help-screenshots.js --only=messages,message
```

## Conventions

- **Naming** — `help-<helpkey>.png` for a whole screen, `help-<helpkey>-<tab>.png`
  for one tab of an edit form. The help key is the string passed to
  `ToolbarHelper::help()`, which is also the wiki page name after `Help-`.
- **Density** — follows Joomla core's own help screens: one image per screen,
  plus one per tab on edit forms.
- **Referencing** — `![Alt text](images/help-messages.png)`. Relative paths work:
  GitHub emits the `src` verbatim and `/wiki/images/…` redirects to
  `raw.githubusercontent.com`.

## ⚠️ Never capture from a site with real data

Capture from a site seeded with `seed-dev-data.php --demo`, which creates
fictional teachers and sermons.

`j5-dev` and `j6-dev` are copies of a real church's site — real people's names,
real contact details, real server credentials. These images are published on a
public wiki.

## Related Information

- [[Template-Customization-Guide]]
- [[Contributing-Workflow]]
