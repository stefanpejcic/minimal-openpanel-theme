# Minimal theme for OpenPanel

Minimal is a theme for the [OpenPanel](https://openpanel.com) user panel with the look of the illustrations on openpanel.com: an icon rail instead of the sidebar, no header bar, one column, thin 1px lines instead of shadows, and dark by default.

![OpenPanel dashboard with the Minimal theme: icon rail on the left, Overview and Tools tabs, plan limits, websites, usage and account in one column](screenshot.png)

By [Stefan Pejcic](https://pejcic.rs). How it was built: [Minimal: building an OpenPanel theme with an icon rail, two templates and one CSS file](https://pejcic.rs/blog/openpanel/openpanel-minimal-theme/).

## Install

Needs OpenPanel 2.0.36 or newer.

In **OpenAdmin > Settings > OpenPanel > Theme & layout** click **Install** on Minimal, select it and save. Or from the terminal, as root:

```bash
git clone https://github.com/stefanpejcic/minimal-openpanel-theme /etc/openpanel/openpanel/templates/minimal
opencli config update template minimal
```

The second command restarts the panel. To go back to the default theme run `opencli config update template ""`.

## What it changes

- **Menu:** an icon rail, one icon per page with the name as a tooltip and a 2px bar on the active page. Favorites and the account menu open from the bottom of the rail. Sub pages are tabs above the content.
- **No header bar:** search, AI and favorites sit at the right end of the tabs row.
- **Dashboard:** Overview is one column with plan limits, websites, usage, account and quick actions. Tools is one row per section.
- **Style:** neutral grays, thin frames, pill buttons, tinted chips, green switches and meters, Inter.
- **Notifications:** at the bottom right, closed after 5 seconds, hover or focus pauses the countdown.
- **Dark by default:** users can still pick Light or Split in the account menu.

## Files

- `static/css/minimal.css`: all the styling, loaded after the panel's own CSS so it only overrides.
- `static/fonts/inter/`: Inter Variable (SIL Open Font License, see `LICENSE` there).
- `base.html`: the rail, the tabs row and the notifications.
- `dashboard/dashboard.html`: Overview and Tools.

Every other page comes from the panel's built-in templates, so those keep following panel updates.
