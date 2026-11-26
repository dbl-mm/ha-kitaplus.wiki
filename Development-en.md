# Development (English)

[Deutsch](Entwicklung)

```bash
uv venv --python 3.13
uv pip install pytest-homeassistant-custom-component aioresponses pytest-cov mypy ruff
.venv/bin/python -m pytest
.venv/bin/mypy --strict custom_components/kitaplus
```

The tests run only with **anonymised** sample data (`tests/fixtures`) and make **no network requests**. Raw data never belongs in the repository; `docs/_raw/` is excluded via `.gitignore`. `scripts/anonymize_fixtures.py` creates the fixtures, `scripts/privacy_scan.py` checks before every commit that no real data is included. API notes are in [docs/api.md](https://github.com/dbl-mm/ha-kitaplus/blob/main/docs/api.md) (German).

### Publish a new version
```bash
python3 scripts/bump_version.py 0.2.0        # sets the version in manifest.json, the blueprints and dashboards
# extend CHANGELOG.md, commit and push, then:
git tag v0.2.0 && git push origin v0.2.0     # starts .github/workflows/release.yml
```
The workflow checks that the tag matches `manifest.json`, runs the tests, builds `kitaplus.zip` and creates the GitHub release. Only then does the update appear in the Marketplace (or HACS).

### Versions in blueprints and dashboards
Every blueprint ends its description with "Version X · benötigt KitaPlus ab Y · Home Assistant ab Z" (needs KitaPlus from Y, Home Assistant from Z), and every dashboard file starts with a comment "Version X · benötigt KitaPlus ab Y". X is the version of the release the file comes from. Y is the oldest version of the integration the file works with. After updating the integration, check whether you should re-import the blueprints and the dashboard too: if the file shows a newer version than yours, importing again helps. `bump_version.py` writes these details, and the tests fail if one is out of date.

## Quality scale

By its own assessment, the integration meets all rules of the [Home Assistant Quality Scale](https://www.home-assistant.io/docs/quality_scale/) up to **Platinum**. This is a **self-assessment**: Home Assistant only awards the tiers to integrations in core, and this one is distributed through the Marketplace (formerly HACS) only. Every rule is listed with status and reasoning in [`quality_scale.yaml`](https://github.com/dbl-mm/ha-kitaplus/blob/main/custom_components/kitaplus/quality_scale.yaml). CI runs `mypy --strict`, 95 % coverage per module (currently 100 %), hassfest and the HACS validation (a check of the Marketplace metadata) on every change.

## License

[MIT](https://github.com/dbl-mm/ha-kitaplus/blob/main/LICENSE)

> This page mirrors the project documentation. The [README](https://github.com/dbl-mm/ha-kitaplus/blob/main/README.en.md) in the repository is authoritative.
