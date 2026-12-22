# Setup and sign-in (English)

[Deutsch](Einrichtung)

Fields of the setup:

- **E-mail address**: the e-mail of your KitaPlus parent account. It is sent exactly as you type it.
- **Password**: your KitaPlus password. It is used only to sign in and is **never stored**.
- **Code**: only if your account uses two-factor: the code from the authenticator app or the e-mail.

**Passkeys do not work.** If you have only signed in with a passkey so far, set a password in the KitaPlus app as well.

**To protect your account:**
- Every click on "Submit" is **exactly one** sign-in attempt. There are no automatic retries.
- After **2 failed attempts** the setup stops and **pauses for 15 minutes**, even if you reopen the dialog. Reason: KitaPlus can lock accounts after too many failed attempts, and only **the Kita management** can unlock one.
- KitaPlus' own message is shown to you unchanged, together with the counter ("Failed attempt 1 of 2").
- Server errors or maintenance at KitaPlus are recognised and **not** counted as wrong passwords.
- If the session later expires or is rejected, **the integration stops polling** and shows exactly what happened under **Settings → Repairs**. It does not sign in again by itself.

### Only one session per account
**Recommendation: ask the Kita management for a separate parent login just for Home Assistant** (it must see the same children). More in the [FAQ](FAQ-en).

KitaPlus allows only **one active session** per account. Signing in to the KitaPlus app ends the integration's session (repair "Sign-in rejected"), and signing in in Home Assistant ends the app's. The integration cannot work around this. **Workaround:** a second account just for Home Assistant. The Kita management can create another parent login; it must see the same children.

### Options
**Settings → Devices & services → KitaPlus → Configure:**

- **Polling interval** (default: 30 minutes): how often Home Assistant asks KitaPlus (15 to 240 minutes). Less than 15 is not allowed, to go easy on the servers.
- **Count weekends as closed** (default: off): "Closed today" and "Closed tomorrow" normally report only closure days and public holidays from KitaPlus, so they say "Open" on a weekend. With this option they say "Closed" on Saturdays and Sundays (reason: "Weekend"). Note: automations such as the "Schließtag" blueprint then also report every weekend.

- **Read the menu from the PDF** (default: off, experimental): reads the dishes from a PDF on the bulletin board whose post has the **search word** (default "Mittagessen") in its title, text or attachment name. Expects a plan with a date ("23.-27. November"), then "Mo.", "Di." … with the dish. If the layout is not recognised the sensor stays empty. Allergens are only in the attribute `allergens`, and only if the plan has one line per day: **always compare with the original**.
- **Show project groups**: additional groups of your child in KitaPlus (for example for a project or a phone list). Only the chosen ones appear in the `project_groups` attribute of the **Group** sensor; the main group is always shown.
- **Show the Kita's contact persons** (default: off): shows name, role, phone and e-mail of your Kita's contact persons as the sensor **Contacts** and as a card in the dashboard (with links to call and write). Off by default, because these are personal data of the staff: without the option they are not even read. With it they are kept out of the database and the diagnostics file. Switching it off removes the sensor. Run the action "KitaPlus: Create dashboard" again afterwards.

### Reconfigure
**⋮ → Reconfigure** lets you sign in again or change the e-mail address. Only **the same KitaPlus account** is accepted; a different account is rejected and nothing is changed. The same protection rules apply as in the setup.

## Data updates

The integration asks KitaPlus at the set interval (every 30 minutes by default). One run consists of a few read requests: appointments for this and the next month, the meal plan for the next 14 days per child, bulletin board, mailbox and accounts. The list of children is reloaded only once a day. Before the first fetch after a restart, the access token is renewed with the stored refresh token. **No password** is needed for that.

"Today" and "tomorrow" values are recalculated at midnight, without a new request.

### Refresh now

1. Open **Developer tools → Actions** and select **Update entity** (`homeassistant.update_entity`).
2. Select the KitaPlus **Mailbox** sensor for the account as the target and run the action.

This also refreshes the other regularly polled data for the account, such as the bulletin board. You can use the same action in automations.

> This page mirrors the project documentation. The [README](https://github.com/dbl-mm/ha-kitaplus/blob/main/README.en.md) in the repository is authoritative.
