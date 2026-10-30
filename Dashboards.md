# Dashboard-Vorlagen

Ein bewusst ruhiges Dashboard im neuen Sections-Layout, nur mit eingebauten Karten, auf Deutsch und Englisch:
**Heute** (eine Statuskarte, die das Wichtigste sagt; Kita; Essen pro Kind; Brett, Postfach, Termine, Guthaben), **Wand** (Tablet, drei Spalten) und
**Kalender**. Dazu einzelne Karten zum Einfügen in dein eigenes Dashboard. Einbau in zwei Minuten:
[dashboards/README.md](https://github.com/dbl-mm/ha-kitaplus/blob/main/dashboards/README.md). Die Gestaltungsregeln stehen in [docs/dashboards.md](https://github.com/dbl-mm/ha-kitaplus/blob/main/docs/dashboards.md). Wenn du es
von einem Designer gestalten lassen möchtest: [Briefing für Designer](https://github.com/dbl-mm/ha-kitaplus/blob/main/docs/designer-briefing.md).

## So sieht es aus

> Entwurf des Designs (Mockups mit erfundenen Daten). In deinem Home Assistant wirkt es etwas schlichter, weil Farben, Schriften und Rundungen von deinem Theme kommen. Echte Bildschirmfotos folgen.

<p>
<img src="https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-nichts-zu-tun.png" alt="Heute: nichts zu tun" width="230">
<img src="https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-essen-offen.png" alt="Heute: Essen für ein Kind noch offen" width="230">
<img src="https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-frist-verpasst-dunkel.png" alt="Heute: Frist verpasst, dunkles Theme" width="230">
<img src="https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-kita-geschlossen.png" alt="Heute: Kita geschlossen" width="230">
</p>

## Anhänge (zum Beispiel der Menüplan)

Ist an einem Beitrag am Schwarzen Brett oder an einer Nachricht eine Datei angehängt (oft der Menüplan als PDF), zeigt das Dashboard beim neuesten Beitrag „Anhang: …“ als Link. Er öffnet die Datei in einem neuen Tab, die Integration holt sie dafür mit deiner Anmeldung bei KitaPlus. Die Links sind von Home Assistant **signiert und laufen ab**, sie sind keine dauerhaften öffentlichen Adressen. Angezeigt werden PDF und Bilder, andere Dateitypen werden nur zum Download angeboten. Die Namen stehen auch im Attribut `attachments` der Sensoren **Schwarzes Brett** und **Postfach**.

> Diese Seite spiegelt die Projektdokumentation. Maßgeblich ist das [README](https://github.com/dbl-mm/ha-kitaplus/blob/main/README.md) im Repository.

