# Dashboard-Vorlagen

Ein bewusst ruhiges Dashboard im neuen Sections-Layout, nur mit eingebauten Karten, auf Deutsch und Englisch.

**Am einfachsten: Lass dir das Dashboard erzeugen.** Die Integration kennt deine Kinder und die echten Entity-IDs und baut das Dashboard fertig, ohne dass du etwas ersetzen musst:
1. *Entwicklerwerkzeuge → Aktionen → „KitaPlus: Dashboard erzeugen“* (`kitaplus.dashboard_yaml`) und **Aktion ausführen**.
2. Die **ganze Antwort** kopieren (alles, was rechts erscheint). Sie ist das Dashboard selbst, du musst nichts herauslösen.
3. *Einstellungen → Dashboards → Dashboard hinzufügen → öffnen → ⋮ → Bearbeiten → ⋮ → Raw-Konfigurationseditor*, alles löschen, einfügen, speichern.

Die Aktion gibt es nur lesend, sie legt nichts an und sendet nichts an KitaPlus. Die Sprache der Texte ist die von Home Assistant, im Feld *Sprache* kannst du Deutsch oder Englisch wählen. Kommt später ein Kind dazu, führst du sie einfach noch einmal aus. Nach der Einrichtung zeigt Home Assistant dir einmal einen Hinweis darauf.

Ohne die Aktion gibt es die Vorlagen zum Selbst-Anpassen:
**Heute** (eine Statuskarte, die das Wichtigste sagt; Kita; Essen pro Kind; Brett, Postfach, Termine, Guthaben), **Wand** (Tablet, drei Spalten) und
**Kalender**. Dazu einzelne Karten zum Einfügen in dein eigenes Dashboard. Einbau in zwei Minuten:
[dashboards/README.md](https://github.com/dbl-mm/ha-kitaplus/blob/main/dashboards/README.md). Die Gestaltungsregeln stehen in [docs/dashboards.md](https://github.com/dbl-mm/ha-kitaplus/blob/main/docs/dashboards.md). Wenn du es
von einem Designer gestalten lassen möchtest: [Briefing für Designer](https://github.com/dbl-mm/ha-kitaplus/blob/main/docs/designer-briefing.md).

## So sieht es aus

> Entwurf des Designs (Mockups mit erfundenen Daten). In deinem Home Assistant wirkt es etwas schlichter, weil Farben, Schriften und Rundungen von deinem Theme kommen. Echte Bildschirmfotos folgen.

![Heute: nichts zu tun](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-nichts-zu-tun-klein.png) ![Heute: Essen für ein Kind noch offen](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-essen-offen-klein.png) ![Heute: Frist verpasst, dunkles Theme](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-frist-verpasst-dunkel-klein.png) ![Heute: Kita geschlossen](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-kita-geschlossen-klein.png)

## Anhänge (zum Beispiel der Menüplan)

Ist an einem Beitrag am Schwarzen Brett oder an einer Nachricht eine Datei angehängt (oft der Menüplan als PDF), zeigt das Dashboard beim neuesten Beitrag „Anhang: …“ als Link. Er öffnet die Datei in einem neuen Tab, die Integration holt sie dafür mit deiner Anmeldung bei KitaPlus. Die Links sind von Home Assistant **signiert und laufen ab**, sie sind keine dauerhaften öffentlichen Adressen. Angezeigt werden PDF und Bilder, andere Dateitypen werden nur zum Download angeboten. Die Namen stehen auch im Attribut `attachments` der Sensoren **Schwarzes Brett** und **Postfach**.

**Bilder und PDFs herunterladen (ab v0.7.0b2)**

1. Öffne nach dem Update auf [v0.7.0b2](https://github.com/dbl-mm/ha-kitaplus/releases/tag/v0.7.0b2) oder neuer **Einstellungen → Geräte & Dienste → KitaPlus → Konfigurieren**.
2. Aktiviere **Anhänge immer herunterladen** und speichere. Die Option ist standardmäßig aus und gilt für das ausgewählte Konto.
3. Tippe den Anhang im bestehenden Dashboard erneut an. Öffne die heruntergeladene Datei auf Android aus den Downloads in einer Galerie oder PDF-App, um zu zoomen.

> Diese Seite spiegelt die Projektdokumentation. Maßgeblich ist das [README](https://github.com/dbl-mm/ha-kitaplus/blob/main/README.md) im Repository.
