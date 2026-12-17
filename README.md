# minimal-openpanel-theme

Minimal is a theme for the OpenPanel 2.x user panel with the look of the illustrations on [openpanel.com](https://openpanel.com): neutral grays, thin 1px lines instead of shadows, pill buttons and chips, ink primary buttons, soft tinted status colors and Inter. Light and dark both follow the website's palettes.

## Install

```bash
git clone https://github.com/stefanpejcic/minimal-openpanel-theme /etc/openpanel/openpanel/templates/minimal
opencli config update template minimal
```

The command restarts the panel so the theme loads right away. You can also pick **Minimal** in **OpenAdmin > Settings > OpenPanel > Theme**.

## What it changes

- Dark by default, the light mode follows the website's light palette. Users can still pick Light or Split in the account menu.
- The menu is an icon rail on the left, like the panel windows in the website illustrations: one icon per page, the name shows as a tooltip, a 2px bar marks the page you're on, the account menu opens from the avatar at the bottom. `Menu Style: modern` in readme.txt keeps the menu flat, the sub pages are tabs above the content.
- No header bar: the page trail (`Email / Accounts`) and the tools sit on the page.
- Cards are a thin 1px frame with no fill or shadow, section titles are grey labels.
- Pill buttons with an ink primary, tinted chips, thin green switches and meters, no shadows.
- The dashboard opens with the account name, status and plan chips, then the plan limits with thin meters.

Files:

- `static/css/minimal.css`: all the styling. Loaded after the panel's own CSS, so it only overrides.
- `static/fonts/inter/`: Inter Variable (SIL Open Font License, see `LICENSE` there).
- `base.html`: the panel's built-in one with the icon rail instead of the sidebar, dark by default, plus the stylesheet link.
- `dashboard/dashboard.html`: the panel's built-in one with the Minimal header.

Every other page comes from the panel's built-in templates, so those keep following panel updates.
