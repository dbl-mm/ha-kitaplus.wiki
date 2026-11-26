# Entwicklung

```bash
uv venv --python 3.13
uv pip install pytest-homeassistant-custom-component aioresponses pytest-cov mypy ruff
.venv/bin/python -m pytest
.venv/bin/mypy --strict custom_components/kitaplus
```

Die Tests laufen ausschließlich mit **anonymisierten** Beispieldaten (`tests/fixtures`) und machen **keine Netzwerkzugriffe**. Rohdaten gehören nie ins Repository; `docs/_raw/` ist per `.gitignore` ausgeschlossen. `scripts/anonymize_fixtures.py` erzeugt die Fixtures, `scripts/privacy_scan.py` prüft vor jedem Commit, dass keine echten Daten enthalten sind. API-Notizen stehen in [docs/api.md](https://github.com/dbl-mm/ha-kitaplus/blob/main/docs/api.md).

### Neue Version veröffentlichen
```bash
python3 scripts/bump_version.py 0.2.0        # setzt die Version in manifest.json, in den Blueprints und Dashboards
# CHANGELOG.md ergänzen, committen und pushen, dann:
git tag v0.2.0 && git push origin v0.2.0     # startet .github/workflows/release.yml
```
Der Workflow prüft, dass Tag und `manifest.json` übereinstimmen, lässt die Tests laufen, baut `kitaplus.zip` und erstellt das GitHub-Release. Erst damit erscheint das Update im Marktplatz (bzw. HACS).

### Versionen in Blueprints und Dashboards
Jeder Blueprint endet in seiner Beschreibung mit „Version X · benötigt KitaPlus ab Y · Home Assistant ab Z“, und jede Dashboard-Datei beginnt mit einem Kommentar „Version X · benötigt KitaPlus ab Y“. X ist die Version des Releases, aus dem die Datei stammt. Y ist die älteste Version der Integration, mit der die Datei funktioniert. Prüfe nach einem Update der Integration, ob du auch die Blueprints und das Dashboard neu importieren solltest: Steht dort eine neuere Version als bei dir, hilft ein erneuter Import. `bump_version.py` schreibt die Angaben, und die Tests schlagen fehl, wenn eine veraltet ist.

## Qualitätsstufe

Die Integration erfüllt nach eigener Prüfung alle Regeln der [Home Assistant Quality Scale](https://www.home-assistant.io/docs/quality_scale/) bis **Platinum**. Das ist eine **Selbsteinstufung**: Home Assistant vergibt die Stufen nur für Integrationen im Core, diese hier wird nur über den Marktplatz (früher HACS) verteilt. Jede Regel steht mit Status und Begründung in [`quality_scale.yaml`](custom_components/kitaplus/quality_scale.yaml). Die CI prüft `mypy --strict`, 95 % Abdeckung je Modul (aktuell 100 %), hassfest und die HACS-Validierung (Prüfung der Marktplatz-Metadaten) bei jeder Änderung.

## Lizenz

[MIT](LICENSE)

---

*English summary:* Unofficial, read-only Home Assistant integration for the kitaplus parent app. It uses the app's own endpoints, which can change at any time. Sign-in is one attempt per submit, pauses for 15 minutes after two failures, shows KitaPlus' own message, and never stores your password. Use at your own risk.

> Diese Seite spiegelt die Projektdokumentation. Maßgeblich ist das [README](https://github.com/dbl-mm/ha-kitaplus/blob/main/README.md) im Repository.
