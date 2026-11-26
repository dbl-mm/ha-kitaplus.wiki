# Troubleshooting (English)

[Deutsch](Fehlerbehebung)

What you see and what it means:

- **Repair "Anmeldung abgelehnt" (sign-in rejected)**: KitaPlus rejected the stored session. Most common cause: you signed in to the KitaPlus app, because only one session per account is allowed (see [Setup](Setup-en)). Check your password in the KitaPlus app and sign in once more via **⋮ → Reconfigure**. Do not try several times.
- **Repair "Zugang gesperrt" (access locked)**: KitaPlus locked the account. Only **the Kita management** can unlock it. Home Assistant stops polling.
- **"Paused for 15 minutes"**: too many failed attempts. This protects your account. Check your credentials in the KitaPlus app and try afterwards.
- **Message about maintenance**: not a password problem. Home Assistant tries again automatically later.
- **"Unexpected response format"**: KitaPlus has probably changed. Share the diagnostics file in an [issue](https://github.com/dbl-mm/ha-kitaplus/issues).
- **Entities "unavailable"**: the last fetch failed (internet, maintenance). Look at the log; the next successful fetch brings them back.
- **New child is missing**: the list of children is refreshed daily. Reload the integration to refresh it right away.
- **Cannot sign in with a passkey**: set a password in the KitaPlus app.

**Share the diagnostics file:** Settings → Devices & services → KitaPlus → ⋮ → **Download diagnostics**. Names, texts, IDs, tokens and bank data are redacted. Still check the file before you upload it.

## Known limitations

- Read-only. Planned: sick notes and ordering and cancelling meals, each with an unambiguous report of success or failure.
- "Mailbox" counts all messages, not only unread ones.
- Guest children and multiple facilities are untested.
- The interface is undocumented and can change without notice.
- New children appear by themselves after 24 hours at the latest.

> This page mirrors the project documentation. The [README](https://github.com/dbl-mm/ha-kitaplus/blob/main/README.en.md) in the repository is authoritative.
