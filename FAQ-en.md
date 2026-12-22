# FAQ

### Sign-in

**Why am I signed out of Home Assistant again and again ("sign-in expired or was rejected")?**
KitaPlus allows only **one active session** per account. Every new sign-in ends the previous one, whatever the device. So when you sign in to the KitaPlus app, the integration's session is no longer valid. This is a KitaPlus rule and the integration cannot work around it.

**And the other way round: why does the app sign out when I sign in to Home Assistant?**
For the same reason. Signing in in Home Assistant ends the app's session.

**What is the best solution?**
A **second parent login just for Home Assistant**. Ask the Kita management for it. It must see the same children (for example your partner's login). Sign the integration in with that login and keep using the app with your own. Then they never get in each other's way.

**Do I have to sign in again after every sign-out?**
Yes, via **Settings → Devices & services → KitaPlus → "Sign in again"**. The integration never signs in by itself, so your account does not get locked. Every click is exactly **one** sign-in attempt.

**Can I use several passkeys (one for the app, one for Home Assistant)?**
That probably does not help, because the rule applies to the account, not to the way you sign in. The integration does not support passkeys anyway. The second login is the safe way.

**I get signed out although I did not use the app.**
Then look under **Settings → Repairs** for the message from KitaPlus and open an [issue](https://github.com/dbl-mm/ha-kitaplus/issues) with the text and the log (filter `kitaplus`). Without passwords and names.

### Data, dashboard and widget

**How do I fetch new data right now?**
Run the action **Update entity** (`homeassistant.update_entity`) under **Developer tools → Actions** and pick any KitaPlus entity, for example **Mailbox**. The action belongs to Home Assistant itself, so you will not find it by searching for "KitaPlus". It also works in automations.

**Does that only update the entity I picked?**
No, always the whole account: bulletin board, mailbox, appointments, meals and balance. Group, opening hours, contacts and order deadline are read only once a day. Reload the integration if you need them right away.

**How often does Home Assistant ask KitaPlus on its own?**
Every 30 minutes. Under **Settings → Devices & services → KitaPlus → Configure** you can set 15 to 240 minutes.

**Can I order meals or report my child sick?**
No. The integration only reads and changes nothing at KitaPlus. Keep using the KitaPlus app for that.

**How do I get a notification, for example for new posts or before the order deadline?**
With the ready-made [blueprints](https://github.com/dbl-mm/ha-kitaplus/blob/main/docs/blueprints.md) (German texts): new post or message, reply needed, order deadline, meals, closure day, daily briefing, low balance and expiring session.

**The "Menu today" and "Menu tomorrow" sensors are missing or empty.**
They exist only if you switch on the experimental menu plan PDF option under **Configure**. The PDF has to be on the bulletin board, with the configured search word in the title, text or attachment name (default: "Mittagessen"). If the layout is not recognised, nothing is shown. The diagnostics file gives the reason in the `menu` section.

**How do I get a ready-made dashboard, and how do I update it?**
Run the action **KitaPlus: Create dashboard** and paste the response into the raw configuration editor of a new dashboard. A pasted dashboard does not change by itself after an update. Create it again if you want new cards; your own changes in it are lost then. See [dashboard templates](https://github.com/dbl-mm/ha-kitaplus/blob/main/dashboards/README.md).

**I cannot zoom into attachments on Android.**
Switch on **Always download attachments** under **Configure** (from 0.7.0). Then open the file from your downloads in your gallery or PDF app.

**Is there a home screen widget?**
For iPhone and iPad yes, with the Scriptable app (German texts): [instructions](https://github.com/dbl-mm/ha-kitaplus/blob/main/dashboards/scriptable/README.md).

Next: [Troubleshooting](Troubleshooting-en) · [Setup](Setup-en)
