# Häufige Fragen (FAQ)

### Anmeldung

**Warum werde ich in Home Assistant immer wieder abgemeldet („Anmeldung abgelaufen oder abgelehnt“)?**
KitaPlus erlaubt pro Konto nur **eine aktive Sitzung**. Jede neue Anmeldung beendet die vorherige, egal von welchem Gerät. Meldest du dich also in der KitaPlus-App an, ist die Sitzung der Integration ungültig. Das ist eine Regel von KitaPlus und lässt sich in der Integration nicht umgehen.

**Und umgekehrt: Warum fliegt die App raus, wenn ich mich in Home Assistant anmelde?**
Aus demselben Grund. Die Anmeldung in Home Assistant beendet die Sitzung der App.

**Was ist die beste Lösung?**
Ein **zweiter Eltern-Zugang nur für Home Assistant**. Bitte die Kita-Leitung darum. Er muss dieselben Kinder sehen (zum Beispiel der Zugang des Partners oder der Partnerin). Melde die Integration mit diesem Zugang an, und nutze die App weiter mit deinem eigenen. Dann stören sich beide nie.

**Muss ich mich nach jedem Rauswurf neu anmelden?**
Ja, über **Einstellungen → Geräte & Dienste → KitaPlus → „Erneut anmelden“**. Die Integration meldet sich nie von selbst neu an, damit dein Konto nicht gesperrt wird. Jeder Klick ist genau **ein** Anmeldeversuch.

**Kann ich mit mehreren Passkeys arbeiten (einer für die App, einer für Home Assistant)?**
Das hilft vermutlich nicht, weil sich die Regel auf das Konto bezieht, nicht auf die Anmeldeart. Passkeys werden von der Integration außerdem nicht unterstützt. Der zweite Zugang ist der sichere Weg.

**Ich werde abgemeldet, obwohl ich die App nicht benutzt habe.**
Dann schau unter **Einstellungen → Reparaturen** nach der Meldung von KitaPlus, und öffne ein [Issue](https://github.com/dbl-mm/ha-kitaplus/issues) mit dem Text und dem Protokoll (Filter `kitaplus`). Ohne Passwörter und Namen.

### Daten, Dashboard und Widget

**Wie frage ich sofort neue Daten ab?**
Führe unter **Entwicklerwerkzeuge → Aktionen** die Aktion **Entität aktualisieren** (`homeassistant.update_entity`) aus und wähle eine KitaPlus-Entität, zum Beispiel **Postfach**. Die Aktion gehört zu Home Assistant selbst, deshalb findest du sie nicht, wenn du nach „KitaPlus“ suchst. Sie funktioniert auch in Automationen.

**Wird dabei nur die gewählte Entität aktualisiert?**
Nein, immer das ganze Konto: Schwarzes Brett, Postfach, Termine, Essen und Kontostand. Gruppe, Öffnungszeiten, Ansprechpartner und Bestellfrist werden nur einmal am Tag neu gelesen. Brauchst du sie sofort, lade die Integration neu.

**Wie oft fragt Home Assistant von selbst bei KitaPlus nach?**
Alle 30 Minuten. Unter **Einstellungen → Geräte & Dienste → KitaPlus → Konfigurieren** kannst du 15 bis 240 Minuten einstellen.

**Kann ich Essen bestellen oder mein Kind krankmelden?**
Nein. Die Integration liest nur und ändert bei KitaPlus nichts. Dafür nutzt du weiter die KitaPlus-App.

**Wie bekomme ich eine Benachrichtigung, zum Beispiel bei neuen Beiträgen oder vor der Bestellfrist?**
Mit den fertigen [Blueprints](https://github.com/dbl-mm/ha-kitaplus/blob/main/docs/blueprints.md): neue Mitteilung, Rückmeldung, Bestellfrist, Essen, Schließtag, Tagesbriefing, niedriges Guthaben und ablaufende Sitzung.

**Die Sensoren „Speiseplan heute“ und „Speiseplan morgen“ fehlen oder sind leer.**
Sie gibt es nur, wenn du unter **Konfigurieren** die experimentelle Option zum Menüplan-PDF einschaltest. Das PDF muss am Schwarzen Brett hängen und das eingestellte Suchwort im Titel, Text oder Anhangsnamen stehen (Standard: „Mittagessen“). Erkennt die Integration den Aufbau nicht, zeigt sie nichts an. Den Grund nennt die Diagnose-Datei im Abschnitt `menu`.

**Wie bekomme ich ein fertiges Dashboard, und wie aktualisiere ich es?**
Führe die Aktion **KitaPlus: Dashboard erzeugen** aus und füge die Antwort im Raw-Konfigurationseditor eines neuen Dashboards ein. Ein eingefügtes Dashboard ändert sich bei einem Update nicht von selbst. Willst du neue Karten, erzeuge es erneut; eigene Anpassungen darin gehen dabei verloren. Siehe [Dashboard-Vorlagen](https://github.com/dbl-mm/ha-kitaplus/blob/main/dashboards/README.md).

**Auf Android kann ich in Anhängen nicht zoomen.**
Schalte unter **Konfigurieren** die Option **Anhänge immer herunterladen** ein (ab 0.7.0). Öffne die Datei dann aus den Downloads in deiner Galerie oder PDF-App.

**Gibt es ein Widget für den Home-Bildschirm?**
Für iPhone und iPad ja, mit der App Scriptable: [Anleitung](https://github.com/dbl-mm/ha-kitaplus/blob/main/dashboards/scriptable/README.md).

Weiter: [Fehlerbehebung](Fehlerbehebung) · [Einrichtung](Einrichtung)
