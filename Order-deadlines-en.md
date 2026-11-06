# Order deadlines (English)

[Deutsch](Bestellfristen)

Every Kita decides **until when** meals can be ordered or cancelled. Some use "1 day before the meal at 11:00", others "until 9:00 on the same day". KitaPlus only gives the time in the help text of the app, not as a number. The integration therefore works with **two pieces of information**:

1. **What KitaPlus reports:** per meal, the server says whether it can **still be ordered**.
2. **What you enter (recommended):** your Kita's deadline, once. Then everything is accurate to the minute.

The four states of the order status:

- **Ordered**: something is ordered.
- **Open**: there is a meal, nothing is ordered, and it can **still** be ordered.
- **Deadline missed**: there is a meal, nothing is ordered, and the deadline is **over**. Nothing can be changed any more.
- **No meal**: no meal is offered that day.

### Enter your Kita's deadline
The deadline is in the KitaPlus app under *Verpflegung → Hilfe → Bestellfristen*, for example:

> Bestellfrist (Einzelbestellungen): **1 Tage vor Essenausgabe um 11:00 Uhr**. Einzelbestellungen für den heutigen Tag (Freitag) müssen bis spätestens Donnerstag, 05.11.2026 um 11:00 Uhr vorgenommen worden sein.
>
> (Order deadline for single orders: **1 day before the meal at 11:00**. Single orders for today (Friday) must be placed by Thursday, 05.11.2026 at 11:00 at the latest.)

Enter it under *Settings → Devices & services → KitaPlus → Configure*:

- **Order deadline: days before the meal** (example: `1`): `0` means on the day itself. Leave empty if you do not know it.
- **Order deadline: time** (example: `11:00`): the time at which ordering closes.
- **Count only weekdays (Monday to Friday)** (example: off): switch on if your Kita does not count Saturdays and Sundays (a Monday meal then closes on Friday). You can see whether that applies to you in the example sentence of the app on a Monday.
- **Reminder before the deadline (minutes)** (example: `120`): how long before the deadline the reminder fires. `0` turns it off.

With the deadline entered:
- The **order status** switches to "Deadline missed" **exactly at the deadline**, even if the last fetch is older.
- The sensor **Next order deadline** shows when the next order closes.
- **Before the deadline** the integration fires the event `kitaplus_order_deadline`, but only if the day is not ordered yet. It fetches **fresh data first**. The blueprint "Erinnerung kurz vor der Bestellfrist" (reminder shortly before the order deadline) turns that into a notification.
- The integration does not know public holidays. If your Kita counts them for the deadline, the status relies on what KitaPlus reports.

**Without a deadline entered**, only what KitaPlus reports counts. It is as current as the last fetch (every 30 minutes by default). The blueprint "Erinnerung zu festen Uhrzeiten" (reminder at fixed times) therefore fetches fresh data before every reminder, and you set its time **well before** your deadline.

After a missed deadline, blueprints and dashboard do **not** ask you to order. The integration **never orders or cancels by itself**. Future ordering functions may also only act while KitaPlus reports the meal as orderable, and must report success or failure unambiguously.

**Event `kitaplus_order_deadline`:** `child`, `child_id`, `day`, `days_ahead`, `weekday` (0 = Monday), `deadline`, `minutes_left` and `fresh` (`false` if KitaPlus was not reachable and the last known state was used).

> This page mirrors the project documentation. The [README](https://github.com/dbl-mm/ha-kitaplus/blob/main/README.en.md) in the repository is authoritative.
