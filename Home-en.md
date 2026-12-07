![KitaPlus logo](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/logo-112.png)

# KitaPlus for Home Assistant (English)

[Deutsche Startseite](Home)

Unofficial, read-only Home Assistant integration for the **kitaplus parent app** (eltern.kitaplus.de), used by many German day-care centres (Kitas). It shows the bulletin board, the mailbox, appointments and closure days, the meal plan and orders, and the meal account balance in Home Assistant. Every wiki page has an English counterpart, see the sidebar.

> **Important, please read**
> - This project is **not** made by kitaplus and has no connection to kitaplus or your Kita.
> - There is no public API. The integration uses the same endpoints as the parent app in the browser. It can **stop working at any time after a kitaplus update**.
> - You use it **at your own risk**. Check whether the terms of your Kita or of kitaplus allow this kind of use.
> - The integration is **read-only**. It never orders, books, cancels or reports anything.

## Quick start

1. In the **Marketplace** of Home Assistant search for **KitaPlus**, download it and restart Home Assistant. (If it does not show up in the search yet: [Installation](Installation-en).)
2. **Settings → Devices & services → Add integration → KitaPlus** and sign in with your KitaPlus account (e-mail and password, plus the two-factor code if needed).
3. Under **Configure** enter **your Kita's order deadline** so that "deadline missed" and the reminders are right ([Order deadlines](Order-deadlines-en)).
4. Import a [blueprint](Blueprints-en) and add the [dashboard](Dashboards-en). The blueprints are in German, the dashboards come in German and English.

## What you get

- **Bulletin board** and **mailbox** with the latest posts and messages, including text, deadlines, an attached appointment and the options you chose in a survey; **pending replies** with their deadline
- **Calendars** for appointments, closure days (including public holidays) and ordered meals, **upcoming dates** (with the description of each appointment)
- **Kita closed today / tomorrow** with the reason
- **Meals** per child: today, tomorrow, order status (ordered, open, deadline missed, no meal), next order deadline; the **meal account balance**
- **Events** for new posts, new messages and an approaching order deadline, to build automations
- Eight **blueprints** and calm **dashboard templates** (phone, wall tablet, calendar)

**Supported:** accounts with e-mail and password, including two-factor. **Not supported:** accounts that sign in with a passkey only, and any write function.

## Your account is protected

Every click on "Submit" is exactly one sign-in attempt, there are no automatic retries, and after two failed attempts the setup pauses for 15 minutes. The password is never stored. If the session expires, the integration stops polling and tells you under **Settings → Repairs**.

## More

- [Repository](https://github.com/dbl-mm/ha-kitaplus) and [releases](https://github.com/dbl-mm/ha-kitaplus/releases)
- [Report an issue](https://github.com/dbl-mm/ha-kitaplus/issues)
