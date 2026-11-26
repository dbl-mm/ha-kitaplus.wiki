# Fehlerbehebung

Was du siehst und was es bedeutet:

- **Reparatur „Anmeldung abgelehnt“** — KitaPlus hat die gespeicherte Sitzung abgelehnt. Häufigste Ursache: Du hast dich in der KitaPlus-App angemeldet, denn pro Konto gilt nur eine Sitzung (siehe [Einrichtung](Einrichtung)). Prüfe dein Passwort in der KitaPlus-App und melde dich über **⋮ → Neu konfigurieren** einmal neu an. Nicht mehrfach probieren.
- **Reparatur „Zugang gesperrt“** — KitaPlus hat das Konto gesperrt. Nur die **Kita-Leitung** kann entsperren. Home Assistant fragt nichts mehr ab.
- **„Pausiert für 15 Minuten“** — Zu viele Fehlversuche. Das schützt dein Konto. Prüfe die Zugangsdaten in der KitaPlus-App und versuche es danach.
- **Meldung über Wartungsarbeiten** — Kein Passwortproblem. Home Assistant versucht es später automatisch erneut.
- **„Unerwartetes Antwortformat“** — KitaPlus hat sich vermutlich geändert. Teile die Diagnose-Datei in einem [Issue](https://github.com/dbl-mm/ha-kitaplus/issues).
- **Entities „nicht verfügbar“** — Der letzte Abruf ist fehlgeschlagen (Internet, Wartung). Schau ins Protokoll; beim nächsten erfolgreichen Abruf sind sie wieder da.
- **Neues Kind fehlt** — Die Kinderliste wird täglich aktualisiert. Zum sofortigen Aktualisieren die Integration neu laden.
- **Anmeldung mit Passkey nicht möglich** — Setze in der KitaPlus-App ein Passwort.

**Diagnose-Datei teilen:** Einstellungen → Geräte & Dienste → KitaPlus → ⋮ → **Diagnose herunterladen**. Namen, Texte, IDs, Token und Bankdaten sind geschwärzt. Prüfe die Datei trotzdem, bevor du sie hochlädst.

## Bekannte Einschränkungen

- Nur lesend. Geplant: Krankmeldung sowie Essen bestellen und abbestellen, jeweils mit eindeutiger Rückmeldung über Erfolg oder Fehler.
- „Postfach“ zählt alle Nachrichten, nicht nur ungelesene.
- Gastkinder und mehrere Einrichtungen sind nicht getestet.
- Die Schnittstelle ist nicht dokumentiert und kann sich ohne Vorwarnung ändern.
- Neue Kinder erscheinen spätestens nach 24 Stunden von selbst.

> Diese Seite spiegelt die Projektdokumentation. Maßgeblich ist das [README](https://github.com/dbl-mm/ha-kitaplus/blob/main/README.md) im Repository.
