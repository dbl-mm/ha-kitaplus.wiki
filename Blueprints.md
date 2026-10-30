# Blueprints

Fertige Automationen: Du wählst nur aus, **was** du wissen willst und **wie** du benachrichtigt werden möchtest (Mitteilung aufs
Handy, Sprachausgabe …). Ein Klick auf den Knopf öffnet **deine** Home-Assistant-Instanz und importiert den Blueprint; vorher
wird nichts angelegt. Die Entities suchst du aus einer Liste aus. In Home Assistant heißen sie **„KitaPlus: …“**, genau wie unten.

**Welchen brauche ich?** Für die meisten Familien genügt **„Erinnerung kurz vor der Bestellfrist“**. Alles andere ist optional.

### Essen bestellen

| Blueprint | Wofür | Importieren |
|---|---|---|
| **Erinnerung kurz vor der Bestellfrist** *(empfohlen)* | Eine Nachricht kurz bevor die Bestellung schließt, aber nur, wenn noch nichts bestellt ist. Du stellst ein, wie viel früher (zum Beispiel 2 Stunden). Dafür trägst du einmal die Frist deiner Kita ein (siehe [Bestellfristen](Bestellfristen)). | <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdbl-mm%2Fha-kitaplus%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkitaplus%2Fbestellfrist_erinnerung.yaml"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Blueprint in Home Assistant importieren" width="280"></a> |
| **Erinnerung zu festen Uhrzeiten** | Dasselbe mit festen Uhrzeiten, zum Beispiel jeden Abend um 18:00 für morgen. Nur nötig, wenn du keine Frist eintragen möchtest. | <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdbl-mm%2Fha-kitaplus%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkitaplus%2Fessen_erinnerung.yaml"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Blueprint in Home Assistant importieren" width="280"></a> |

### Mitteilungen

| Blueprint | Wofür | Importieren |
|---|---|---|
| **Neue Mitteilung** | Eine Nachricht bei jedem neuen Beitrag am Schwarzen Brett oder jeder neuen Nachricht im Postfach, auf Wunsch nur bei bestimmten Stichwörtern. | <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdbl-mm%2Fha-kitaplus%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkitaplus%2Fneue_mitteilung.yaml"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Blueprint in Home Assistant importieren" width="280"></a> |
| **Offene Rückmeldungen** | Erinnert an Nachrichten, die du bestätigen oder beantworten musst, mit Titel und Frist. | <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdbl-mm%2Fha-kitaplus%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkitaplus%2Frueckmeldung_erinnerung.yaml"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Blueprint in Home Assistant importieren" width="280"></a> |

### Kita und Konto

| Blueprint | Wofür | Importieren |
|---|---|---|
| **Schließtag** | Am Vorabend ein Hinweis, dass die Kita morgen geschlossen ist (mit Grund). Am Morgen kann zusätzlich etwas passieren, zum Beispiel der Wecker ausgehen. | <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdbl-mm%2Fha-kitaplus%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkitaplus%2Fschliesstag.yaml"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Blueprint in Home Assistant importieren" width="280"></a> |
| **Niedriges Guthaben** | Eine Warnung, wenn das Verpflegungs-Guthaben unter einen Betrag fällt. | <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdbl-mm%2Fha-kitaplus%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkitaplus%2Fguthaben_niedrig.yaml"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Blueprint in Home Assistant importieren" width="280"></a> |
| **Tagesbriefing** | Eine einzige Nachricht am Morgen mit dem Wichtigsten: Schließtage, Essen, offene Rückmeldungen, Guthaben. | <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdbl-mm%2Fha-kitaplus%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkitaplus%2Ftagesbriefing.yaml"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Blueprint in Home Assistant importieren" width="280"></a> |
| **Anmeldung läuft ab** | Ein Hinweis einige Tage, bevor du dich bei KitaPlus neu anmelden musst. | <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fdbl-mm%2Fha-kitaplus%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fkitaplus%2Fsitzung_laeuft_ab.yaml"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Blueprint in Home Assistant importieren" width="280"></a> |

Mehr dazu, die verfügbaren Variablen und ein Beispiel: [docs/blueprints.md](https://github.com/dbl-mm/ha-kitaplus/blob/main/docs/blueprints.md). Funktioniert der Knopf bei dir nicht
(zum Beispiel ohne [My Home Assistant](https://my.home-assistant.io/)): *Einstellungen → Automatisierungen & Szenen → Blueprints →
Blueprint importieren* und die Adresse der Datei aus [`blueprints/automation/kitaplus/`](https://github.com/dbl-mm/ha-kitaplus/blob/main/blueprints/automation/kitaplus) einfügen.

> Diese Seite spiegelt die Projektdokumentation. Maßgeblich ist das [README](https://github.com/dbl-mm/ha-kitaplus/blob/main/README.md) im Repository.

