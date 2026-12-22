# Einrichtung und Anmeldung

Felder der Einrichtung:

- **E-Mail-Adresse** — Die E-Mail deines KitaPlus-Eltern-Zugangs. Sie wird genau so gesendet, wie du sie eingibst.
- **Passwort** — Dein KitaPlus-Passwort. Es wird nur für die Anmeldung verwendet und **nie gespeichert**.
- **Code** — Nur wenn dein Konto Zwei-Faktor nutzt: der Code aus der Authenticator-App oder der E-Mail.

**Passkeys funktionieren nicht.** Wer sich bisher nur per Passkey anmeldet, setzt in der KitaPlus-App zusätzlich ein Passwort.

**Zum Schutz deines Kontos gilt:**
- Jeder Klick auf „Absenden“ ist **genau ein** Anmeldeversuch. Es gibt keine automatischen Wiederholungen.
- Nach **2 Fehlversuchen** bricht die Einrichtung ab und **pausiert 15 Minuten**, auch wenn du den Dialog neu öffnest. Grund: KitaPlus kann Konten nach zu vielen Fehlversuchen sperren. Eine Sperre kann **nur die Kita-Leitung** aufheben.
- Die Meldung von KitaPlus wird dir unverändert angezeigt, dazu der Zählerstand („Fehlversuch 1 von 2“).
- Serverfehler oder Wartungsarbeiten bei KitaPlus werden erkannt und **nicht** als Passwortfehler gezählt.
- Läuft die Sitzung später ab oder wird sie abgelehnt, **stoppt die Integration die Abfragen** und zeigt unter **Einstellungen → Reparaturen** genau an, was passiert ist. Sie meldet sich nicht von selbst neu an.

### Nur eine Sitzung pro Konto
**Empfehlung: Hol dir bei der Kita-Leitung einen eigenen Eltern-Zugang nur für Home Assistant** (er muss dieselben Kinder sehen). Mehr in den [häufigen Fragen](FAQ).

KitaPlus erlaubt pro Konto nur **eine aktive Sitzung**. Meldest du dich in der KitaPlus-App an, wirft das die Integration raus (Reparatur „Anmeldung abgelehnt“), und eine Anmeldung in Home Assistant wirft die App raus. Das lässt sich in der Integration nicht umgehen. **Abhilfe:** ein zweites Konto nur für Home Assistant. Die Kita-Leitung kann einen weiteren Elternzugang anlegen, er muss dieselben Kinder sehen.

### Optionen
**Einstellungen → Geräte & Dienste → KitaPlus → Konfigurieren:**

- **Abfrageintervall** (Standard: 30 Minuten) — Wie oft Home Assistant bei KitaPlus nachfragt (15 bis 240 Minuten). Weniger als 15 ist nicht erlaubt, um die Server zu schonen.
- **Wochenende als geschlossen zählen** (Standard: aus) — „Heute geschlossen“ und „Morgen geschlossen“ melden normalerweise nur Schließtage und Feiertage aus KitaPlus, am Wochenende also „Geöffnet“. Mit dieser Option melden sie samstags und sonntags „Geschlossen“ (Grund: „Wochenende“). Achtung: Automationen wie der Blueprint „Schließtag“ melden dann auch jedes Wochenende.

- **Speiseplan aus dem PDF lesen** (Standard: aus, experimentell) — Liest die Gerichte aus einem PDF am Schwarzen Brett, dessen Beitrag den **Suchbegriff** (Standard „Mittagessen“) in Titel, Text oder Anhangsname hat. Erwartet einen Plan mit Datum („23.-27. November“), dann „Mo.“, „Di.“ … mit dem Gericht. Wird der Aufbau nicht erkannt, bleibt der Sensor leer. Allergene stehen nur im Attribut `allergens` und nur, wenn der Plan eine Zeile pro Tag hat: **immer mit dem Original vergleichen**.
- **Projektgruppen anzeigen** — Zusätzliche Gruppen deines Kindes in KitaPlus (zum Beispiel für ein Projekt oder eine Telefonliste). Nur die gewählten stehen im Attribut `project_groups` des Sensors **Gruppe**; die Stammgruppe zeigt er immer.
- **Ansprechpartner der Kita anzeigen** (Standard: aus) — Zeigt Name, Funktion, Telefon und E-Mail der Ansprechpartner deiner Kita als Sensor **Ansprechpartner** und als Karte im Dashboard (mit Links zum Anrufen und Schreiben). Standardmäßig aus, weil es persönliche Daten der Mitarbeitenden sind: Ohne die Option werden sie gar nicht eingelesen. Mit Option landen sie nicht in der Datenbank und nicht in der Diagnose-Datei. Beim Ausschalten wird der Sensor entfernt. Das Dashboard danach mit der Aktion „KitaPlus: Dashboard erzeugen“ neu erzeugen.

### Neu konfigurieren
**⋮ → Neu konfigurieren** erlaubt, sich erneut anzumelden oder die E-Mail-Adresse zu ändern. Es wird nur **dasselbe KitaPlus-Konto** akzeptiert; ein anderes Konto wird abgelehnt und nichts verändert. Es gelten dieselben Schutzregeln wie bei der Einrichtung.

## Datenaktualisierung

Die Integration fragt KitaPlus im eingestellten Intervall ab (Standard alle 30 Minuten). Ein Durchlauf besteht aus wenigen Lese-Abfragen: Termine für diesen und den nächsten Monat, der Speiseplan der nächsten 14 Tage je Kind, Schwarzes Brett, Postfach und Konten. Die Kinderliste wird nur einmal pro Tag neu geladen. Vor dem ersten Abruf nach einem Neustart wird das Zugriffstoken mit dem gespeicherten Refresh-Token erneuert. Dabei ist **kein Passwort** nötig.

„Heute“- und „Morgen“-Werte werden um Mitternacht neu berechnet, ohne dass eine neue Abfrage nötig ist.

### Jetzt aktualisieren

1. Öffne **Entwicklerwerkzeuge → Aktionen** und wähle **Entität aktualisieren** (`homeassistant.update_entity`).
2. Wähle den KitaPlus-Sensor **Postfach** des gewünschten Kontos als Ziel und führe die Aktion aus.

Der Abruf aktualisiert auch die übrigen regelmäßig abgefragten Daten des Kontos, etwa das Schwarze Brett. Dieselbe Aktion funktioniert in Automationen.

> Diese Seite spiegelt die Projektdokumentation. Maßgeblich ist das [README](https://github.com/dbl-mm/ha-kitaplus/blob/main/README.md) im Repository.
