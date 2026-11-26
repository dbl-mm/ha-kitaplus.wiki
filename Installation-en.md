# Installation (English)

[Deutsch](Installation)

## Marketplace (recommended)
1. In the **Marketplace** (built into Home Assistant since 2026.11, formerly HACS) search for **KitaPlus** and download it.
2. Restart Home Assistant.
3. **Settings → Devices & services → Add integration → KitaPlus** and sign in.

If you cannot find KitaPlus in the search yet (new entries appear with a delay), add it as a **custom repository**: Marketplace (or HACS) → ⋮ → **Custom repositories** → `https://github.com/dbl-mm/ha-kitaplus`, category **Integration**.

## Manual
Copy the folder `custom_components/kitaplus` to `<config>/custom_components/kitaplus` and restart Home Assistant.

## Updates
The Marketplace (or HACS) creates an **update entity**; install the update with one click under **Settings → System → Updates** and **restart Home Assistant** afterwards. Your stored sign-in stays, there is no new sign-in at KitaPlus. If you do not see an update, choose **⋮ → Reload data** on KitaPlus in the Marketplace (or HACS).

## Removal
**Settings → Devices & services → KitaPlus → ⋮ → Delete**, then in the Marketplace (or HACS) **⋮ → Remove** and restart Home Assistant.
