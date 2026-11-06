# Dashboard templates (English)

[Deutsch](Dashboards)

A deliberately calm dashboard in the new sections layout, using only built-in cards, in German and English: **Heute** (today: one status card that says what matters, Kita, meals per child, board, mailbox, appointments, balance), **Wand** (wall: tablet, three columns) and **Kalender** (calendar). Plus single cards to paste into your own dashboard. Setup in two minutes: [dashboards/README.md](https://github.com/dbl-mm/ha-kitaplus/blob/main/dashboards/README.md). The English file is [`kitaplus_en.yaml`](https://github.com/dbl-mm/ha-kitaplus/blob/main/dashboards/kitaplus_en.yaml). The design rules are in [docs/dashboards.md](https://github.com/dbl-mm/ha-kitaplus/blob/main/docs/dashboards.md) (German). If you want a designer to style it: [designer briefing](https://github.com/dbl-mm/ha-kitaplus/blob/main/docs/designer-briefing.md) (German).

## What it looks like

> Design draft (mockups with made-up data, in German). In your Home Assistant it looks a little plainer, because colours, fonts and corner radii come from your theme. Real screenshots will follow.

![Today: nothing to do](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-nichts-zu-tun-klein.png) ![Today: meal still open for one child](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-essen-offen-klein.png) ![Today: deadline missed, dark theme](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-frist-verpasst-dunkel-klein.png) ![Today: Kita closed](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-kita-geschlossen-klein.png)

## Attachments (for example the menu plan)

If a file is attached to a bulletin board post or a message (often the menu plan as a PDF), the dashboard shows "Anhang: …" (attachment) as a link on the latest post. It opens the file in a new tab; the integration fetches it with your KitaPlus sign-in. The links are **signed by Home Assistant and expire**, they are not permanent public addresses. PDFs and images are displayed, other file types are only offered as a download. The names are also in the attribute `attachments` of the **Bulletin board** and **Mailbox** sensors.

> This page mirrors the project documentation. The [README](https://github.com/dbl-mm/ha-kitaplus/blob/main/README.en.md) in the repository is authoritative.
