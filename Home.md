![KitaPlus Logo](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/logo-112.png)

# KitaPlus für Home Assistant

Inoffizielle Home-Assistant-Integration für die **kitaplus Eltern-App** (eltern.kitaplus.de). Sie zeigt Schwarzes Brett, Postfach, Termine und Schließtage, Speiseplan und Bestellungen sowie den Verpflegungs-Kontostand in Home Assistant an.


> **Wichtig, bitte lesen**
> - Dieses Projekt ist **nicht** von kitaplus und steht in keiner Verbindung zu kitaplus oder deiner Kita.
> - Es gibt keine öffentliche API. Die Integration nutzt dieselben Schnittstellen wie die Eltern-App im Browser. Sie kann **jederzeit nach einem Update von kitaplus aufhören zu funktionieren**.
> - Die Nutzung geschieht **auf eigene Verantwortung**. Prüfe, ob die Nutzungsbedingungen deiner Kita bzw. von kitaplus eine solche Nutzung erlauben.
> - Die Integration ist **nur lesend**. Es wird nichts bestellt, gebucht, abbestellt oder gemeldet.

[English version](Home-en)

## Wo geht es weiter?

- [Installation](Installation)
- [Einrichtung und Anmeldung](Einrichtung)
- [Häufige Fragen (Abmeldungen, zweiter Zugang)](FAQ)
- [Bestellfristen](Bestellfristen)
- [Blueprints](Blueprints)
- [Dashboards](Dashboards)
- [Fehlerbehebung](Fehlerbehebung)
- [Datenschutz und Sicherheit](Datenschutz-und-Sicherheit)
- [Entwicklung](Entwicklung)

## So sieht es aus

> Entwurf des Designs (Mockups mit erfundenen Daten). In deinem Home Assistant wirkt es etwas schlichter, weil Farben, Schriften und Rundungen von deinem Theme kommen. Echte Bildschirmfotos folgen.

![Heute: nichts zu tun](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-nichts-zu-tun-klein.png) ![Heute: Essen für ein Kind noch offen](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-essen-offen-klein.png) ![Heute: Frist verpasst, dunkles Theme](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-frist-verpasst-dunkel-klein.png) ![Heute: Kita geschlossen](https://raw.githubusercontent.com/dbl-mm/ha-kitaplus/main/docs/img/heute-kita-geschlossen-klein.png)

## Schnellstart

1. Im **Marktplatz** von Home Assistant nach **KitaPlus** suchen und herunterladen, dann Home Assistant neu starten. (Erscheint es noch nicht in der Suche: [Installation](Installation).)
2. **Einstellungen → Geräte & Dienste → Integration hinzufügen → KitaPlus**, mit deinem KitaPlus-Zugang anmelden (E-Mail und Passwort, bei Bedarf Zwei-Faktor-Code).
3. Unter **Konfigurieren** die **Bestellfrist deiner Kita** eintragen, damit „Frist verpasst“ und Erinnerungen stimmen. [Wie das geht](Bestellfristen).
4. Ein [Blueprint](Blueprints) importieren und das [Dashboard](Dashboards) einfügen.

## Funktionen

- **Schwarzes Brett:** neuester Titel, die letzten 5 Beiträge als Attribut `posts` (mit Text, Anhängen, angehängtem Termin und `ende`, bis wann der Beitrag hängt)
- **Postfach:** Anzahl der Nachrichten, die letzten 5 als Attribut `messages` (mit Text, Rückmeldefrist, „beantwortet“ und bei Umfragen den Optionen mit deiner Auswahl); **Offene Rückmeldungen**: Nachrichten, die bestätigt werden müssen, mit Frist
- **Kalender:** **Termine**, **Schließtage** (inkl. Feiertage) und pro Kind **Bestelltes Essen**; **Nächste Termine**: die nächsten Termine und Schließtage in einer Liste (Attribut `entries`, mit der Beschreibung des Termins)
- **Kita:** **Heute geschlossen**, **Morgen geschlossen** (Attribut `reason` nennt den Grund, zum Beispiel „Brückentag“); pro Kind **Öffnungszeiten heute**
- **Speiseplan** (optional, experimentell): Gerichte pro Tag aus dem Speiseplan-PDF am Schwarzen Brett als **Speiseplan heute** und **Speiseplan morgen**, mit Alternative und Allergenen im Attribut (ohne Gewähr)
- **Gruppe:** pro Kind die Stammgruppe, dazu wählbare Projektgruppen im Attribut
- **Ansprechpartner** (optional, Option unter **Konfigurieren**): Name, Funktion, Telefon und E-Mail der Ansprechpartner deiner Kita
- **Verpflegung:** pro Kind **Essen heute**, **Essen morgen**, **Bestellstatus heute**, **Bestellstatus morgen** (Bestellt, Offen, Frist verpasst, Kein Essen), **Nächste Bestellfrist**, **Morgen nicht bestellt**; pro Konto **Kontostand Verpflegung** (EUR)
- **Diagnose:** **Sitzung gültig bis** (standardmäßig deaktiviert): bis wann die gespeicherte Anmeldung gilt
- **Ereignisse:** `kitaplus_new_board_post`, `kitaplus_new_message` (mit `id` und `title`; nicht beim ersten Abruf), `kitaplus_order_deadline` (vor der Bestellfrist, siehe unten)

Jedes Kind erscheint als eigenes Gerät, dazu ein Gerät „KitaPlus“ für das Konto. Neue Kinder erscheinen ohne Neustart (spätestens nach 24 Stunden), Kinder, die KitaPlus nicht mehr nennt, werden als Gerät entfernt.

**Unterstützt:** Eltern-Zugänge der kitaplus Eltern-App mit E-Mail und Passwort, auch mit Zwei-Faktor (Authenticator-App oder E-Mail-Code). Getestet wurde mit einem Konto, einer Einrichtung und einem Kind. **Nicht unterstützt:** Konten, die sich nur per Passkey anmelden, sowie jede schreibende Funktion.
