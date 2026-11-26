# Installation

[English](Installation-en)

1. Im **Marktplatz** von Home Assistant nach **KitaPlus** suchen und herunterladen, dann Home Assistant neu starten. (Erscheint es noch nicht in der Suche: [Installation](Installation).)
2. **Einstellungen → Geräte & Dienste → Integration hinzufügen → KitaPlus**, mit deinem KitaPlus-Zugang anmelden (E-Mail und Passwort, bei Bedarf Zwei-Faktor-Code).
3. Unter **Konfigurieren** die **Bestellfrist deiner Kita** eintragen, damit „Frist verpasst“ und Erinnerungen stimmen. [Wie das geht](Bestellfristen).
4. Ein [Blueprint](Blueprints) importieren und das [Dashboard](Dashboards) einfügen.

## Marktplatz und manuell

### Marktplatz (empfohlen)
1. Im **Marktplatz** (ab Home Assistant 2026.11 fest eingebaut, früher HACS) nach **KitaPlus** suchen und herunterladen.
2. Home Assistant neu starten.
3. **Einstellungen → Geräte & Dienste → Integration hinzufügen → KitaPlus**.

Findest du KitaPlus in der Suche noch nicht (neue Einträge erscheinen mit Verzögerung), füge es als **benutzerdefiniertes Repository** hinzu: Marktplatz (bzw. HACS) → ⋮ → **Benutzerdefinierte Repositories** → `https://github.com/dbl-mm/ha-kitaplus`, Kategorie **Integration**.

### Manuell
Den Ordner `custom_components/kitaplus` nach `<config>/custom_components/kitaplus` kopieren und neu starten.

## Updates

Über den Marktplatz (bzw. HACS) bekommst du Updates wie bei jeder anderen Integration: Er legt eine **Update-Entität** an, Home Assistant zeigt unter **Einstellungen → System → Updates** ein Update an, und du installierst es mit einem Klick. Danach ist ein **Neustart von Home Assistant** nötig. Die gespeicherte Anmeldung bleibt erhalten, es gibt **keine neue Anmeldung** bei KitaPlus.

> **Wichtig: nach jedem Update neu starten.** Erst nach dem Neustart läuft der neue Code, und neue Entitäten (zum Beispiel
> **Nächste Termine**) erscheinen erst dann. Solange nicht neu gestartet wurde, zeigt Home Assistant weiter die alte Version.
> Siehst du das Update nicht: im Marktplatz (bzw. HACS) bei KitaPlus **⋮ → Daten neu laden** bzw. **Neu herunterladen** wählen, die Version
> auswählen und danach Home Assistant neu starten. Welche Version läuft, steht unter *Einstellungen → Geräte & Dienste → KitaPlus*.

Was jede Version ändert, steht im [Changelog](CHANGELOG.md) und in den [GitHub-Releases](https://github.com/dbl-mm/ha-kitaplus/releases). Versionen folgen [SemVer](https://semver.org/lang/de/).

## Entfernen

1. **Einstellungen → Geräte & Dienste → KitaPlus → ⋮ → Löschen.** Damit werden alle Geräte und Entities entfernt.
2. Im Marktplatz (bzw. HACS): KitaPlus → ⋮ → **Entfernen**, danach Home Assistant neu starten (oder bei manueller Installation den Ordner `custom_components/kitaplus` löschen).
3. Die gespeicherte Anmeldung wird mit dem Eintrag gelöscht. Falls die KitaPlus-App eine Geräteliste zu deinem Konto anzeigt, kannst du dort den Eintrag „Home Assistant“ entfernen (nicht geprüft).

> Diese Seite spiegelt die Projektdokumentation. Maßgeblich ist das [README](https://github.com/dbl-mm/ha-kitaplus/blob/main/README.md) im Repository.
