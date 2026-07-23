# Nourished — Food Overrides

`food_overrides.json` lets you override nutrient values and calories for any specific item, regardless of how Nourished classified it elsewhere.

## Schema

```json
[
  {
    "item": "minecraft:steak",
    "nutrients": {
      "proteins": 0.8,
      "fats": 0.2
    },
    "calories": 60,
    "enabled": true
  }
]
```

- `item` — the item's registry id (e.g. `minecraft:steak`, `farmersdelight:onion`)
- `nutrients` — nutrient key to weight (matches the keys shown in `/marieslib status` or your registered nutrients)
- `calories` — integer calorie value for this item
- `enabled` — set to `false` to disable an override without deleting it

## Getting starting values

**Categorized export (recommended for overrides):** use the "Export All Foods" button in the Scanner tab of the config screen, or run `/nourished export_all` (op 2). Both write `nourished_nutrients_export/` — a folder of read-only reference files, one per nutrient category (`fruits.json`, `proteins.json`, `vegetables.json`, etc.), each listing every item Nourished currently resolves into that category, with its live nutrient values and calories.

**Single-file export (MarieLib):** `/marieslib dump nourished_nutrients` writes one file, `nourished_nutrients_export.json`, with the same live data in MarieLib's `id`/`data` export format. Use this for tooling or quick inspection; the categorized folder above is easier to copy from when building `food_overrides.json`.

To turn an export entry into an override, copy it from the relevant category file in `nourished_nutrients_export/` into `food_overrides.json` and reshape it from:

```json
{ "item": "minecraft:steak", "nutrients": { "proteins": 0.8 }, "calories": 60 }
```

to:

```json
{ "item": "minecraft:steak", "nutrients": { "proteins": 0.8 }, "calories": 60, "enabled": true }
```

(the export entries already include the `item` field — just add `"enabled": true`)

The export files are reference only — editing them does nothing on their own. Only entries actually present in `food_overrides.json` take effect.
