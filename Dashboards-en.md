# Dashboard templates (English)

[Deutsch](Dashboards)

A deliberately calm dashboard in the new sections layout, using only built-in cards, in German and English.

**Easiest: let the integration build the dashboard.** It knows your children and the real entity ids and builds a dashboard that needs no replacing:
1. *Developer tools → Actions → "KitaPlus: Create dashboard"* (`kitaplus.dashboard_yaml`) and **Perform action**.
2. Copy the **whole response** (everything shown on the right). It is the dashboard itself, there is nothing to pick out.
3. *Settings → Dashboards → Add dashboard → open it → ⋮ → Edit → ⋮ → Raw configuration editor*, delete everything, paste, save.

The action only reads: it creates nothing and sends nothing to KitaPlus. The language of the texts is the one of Home Assistant; the field *Language* lets you choose German or English. If a child joins later, run it again. After the setup Home Assistant shows you a hint about it once.

Without the action there are templates to adapt yourself: **Heute** (today: one status card that says what matters, Kita, meals per child, board, mailbox, appointments, balance), **Wand** (wall: tablet, three columns) and **Kalender** (calendar). Plus single cards to paste into your own dashboard. Setup in two minutes: [dashboards/README.md](https://github.com/dbl-mm/ha-kitaplus/blob/main/dashboards/README.md). The English file is [`kitaplus_en.yaml`](https://github.com/dbl-mm/ha-kitaplus/blob/main/dashboards/kitaplus_en.yaml). The design rules are in [docs/dashboards.md](https://github.com/dbl-mm/ha-kitaplus/blob/main/docs/dashboards.md) (German). If you want a designer to style it: [designer briefing](https://github.com/dbl-mm/ha-kitaplus/blob/main/docs/designer-briefing.md) (German).

## What it looks like

> Design draft (mockups with made-up data, in German). In your Home Assistant it looks a little plainer, because colours, fonts and corner radii come from your theme. Real screenshots will follow.

![Today: nothing to do](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-nichts-zu-tun-klein.png) ![Today: meal still open for one child](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-essen-offen-klein.png) ![Today: deadline missed, dark theme](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-frist-verpasst-dunkel-klein.png) ![Today: Kita closed](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-kita-geschlossen-klein.png)

## Attachments (for example the menu plan)

If a file is attached to a bulletin board post or a message (often the menu plan as a PDF), the dashboard shows "Anhang: …" (attachment) as a link on the latest post. It opens the file in a new tab; the integration fetches it with your KitaPlus sign-in. The links are **signed by Home Assistant and expire**, they are not permanent public addresses. PDFs and images are displayed, other file types are only offered as a download. The names are also in the attribute `attachments` of the **Bulletin board** and **Mailbox** sensors.

**Download images and PDFs (from v0.7.0b2)**

1. After updating to [v0.7.0b2](https://github.com/dbl-mm/ha-kitaplus/releases/tag/v0.7.0b2) or later, open **Settings → Devices & services → KitaPlus → Configure**.
2. Enable **Always download attachments** and save. This setting is off by default and applies to the selected account.
3. Tap the attachment again in your existing dashboard. On Android, open the downloaded file from Downloads in a gallery or PDF app to zoom in.

> This page mirrors the project documentation. The [README](https://github.com/dbl-mm/ha-kitaplus/blob/main/README.en.md) in the repository is authoritative.
