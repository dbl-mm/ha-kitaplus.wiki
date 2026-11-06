# Blueprints (English)

[Deutsch](Blueprints)

Ready-made automations: you only choose **what** you want to know and **how** you want to be notified (phone notification, speech output, …). A click on the button opens **your** Home Assistant instance and imports the blueprint; nothing is created before that. You pick the entities from a list.

> The blueprints are written in **German**: their names (all start with "KitaPlus: …") and the texts of their fields are German. They work the same regardless of your Home Assistant language. The English explanations below help you find the right one.

**Which one do I need?** For most families **"Erinnerung kurz vor der Bestellfrist"** is enough. Everything else is optional.

### Ordering meals

- **Erinnerung kurz vor der Bestellfrist** (reminder shortly before the order deadline, *recommended*): a message shortly before ordering closes, but only if nothing is ordered yet. You set how much earlier (for example 2 hours). For this you enter your Kita's deadline once (see [Order deadlines](Order-deadlines-en)).
  **[Import into Home Assistant](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdbl-mm%2Fha-kitaplus%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkitaplus%2Fbestellfrist_erinnerung.yaml)**

- **Erinnerung zu festen Uhrzeiten** (reminder at fixed times): the same with fixed times, for example every evening at 18:00 for tomorrow. Only needed if you do not want to enter a deadline.
  **[Import into Home Assistant](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdbl-mm%2Fha-kitaplus%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkitaplus%2Fessen_erinnerung.yaml)**

### Notifications

- **Neue Mitteilung** (new notice): a message for every new bulletin board post or new mailbox message, optionally only for certain keywords.
  **[Import into Home Assistant](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdbl-mm%2Fha-kitaplus%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkitaplus%2Fneue_mitteilung.yaml)**

- **Offene Rückmeldungen** (pending replies): reminds you of messages you have to confirm or answer, with title and deadline.
  **[Import into Home Assistant](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdbl-mm%2Fha-kitaplus%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkitaplus%2Frueckmeldung_erinnerung.yaml)**

### Kita and account

- **Schließtag** (closure day): a heads-up the evening before that the Kita is closed tomorrow (with the reason). In the morning something else can happen too, for example the alarm clock stays off.
  **[Import into Home Assistant](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdbl-mm%2Fha-kitaplus%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkitaplus%2Fschliesstag.yaml)**

- **Niedriges Guthaben** (low balance): a warning when the meal account balance falls below an amount.
  **[Import into Home Assistant](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdbl-mm%2Fha-kitaplus%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkitaplus%2Fguthaben_niedrig.yaml)**

- **Tagesbriefing** (daily briefing): a single message in the morning with the essentials: closures, meals, pending replies, balance.
  **[Import into Home Assistant](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdbl-mm%2Fha-kitaplus%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkitaplus%2Ftagesbriefing.yaml)**

- **Anmeldung läuft ab** (sign-in expires): a notice a few days before you have to sign in to KitaPlus again.
  **[Import into Home Assistant](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdbl-mm%2Fha-kitaplus%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkitaplus%2Fsitzung_laeuft_ab.yaml)**

More on this, the available variables and an example: [docs/blueprints.md](https://github.com/dbl-mm/ha-kitaplus/blob/main/docs/blueprints.md) (German). If the button does not work for you (for example without [My Home Assistant](https://my.home-assistant.io/)): *Settings → Automations & scenes → Blueprints → Import blueprint* and paste the address of the file from [`blueprints/automation/kitaplus/`](https://github.com/dbl-mm/ha-kitaplus/blob/main/blueprints/automation/kitaplus).

> This page mirrors the project documentation. The [README](https://github.com/dbl-mm/ha-kitaplus/blob/main/README.en.md) in the repository is authoritative.
