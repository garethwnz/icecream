# AGENTS.md

## Project Overview & Equipment

**Chilluxe & TM6 Ice Cream Studio** is a personal static ice cream recipe app hosted on GitHub Pages at `https://garethwnz.github.io/icecream/` (deployed directly from the root `/` of the `main` branch).

- **Equipment**:
  - **Russell Hobbs Chilluxe** ice cream maker with **3 tubs** (supports spinning, Re-Spin, and Mix-In).
  - **Thermomix TM6** for preparing, heating, infusing, and emulsifying bases.
- **Repository Files**:
  - `index.html` — Read-only single-page UI, tub-scaling engine, and interactive checklists. Fetches `./recipes.json` at runtime.
  - `recipes.json` — Source of truth for all published recipes.
  - `manifest.webmanifest`, `favicon.svg`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `favicon-32x32.png`, `favicon-16x16.png`, `favicon.ico` — Web app manifest and Safari/iOS Home Screen icon assets (keep all asset links relative with `./` for GitHub Pages subpath hosting).
  - `AGENTS.md` — Repository instructions and schema reference for agents.

---

## `recipes.json` Format & Schema

`recipes.json` is a **2-space indented, strict JSON top-level array** of recipe objects.

> **3-Tub Scale Rule:** Every quantity in `recipes.json` **must** be authored at **3-tub scale**, targeting **~400 ml poured per tub (~1,200 ml poured / ~1,215–1,225 ml made in the TM6)** so each tub sits cleanly just below the Chilluxe **Spoonable Max** line (the higher fill line used for Ice Cream, Light Ice Cream, Gelato, Sorbet, and Frozen Yoghurt — not the lower Milkshake `Frozen Max` line). In the UI, selecting 1 Tub or 2 Tubs automatically scales quantities by `tubs / 3`.

### Standard 3-Tub Philadelphia Base Reference

When creating or adapting Philadelphia-style (egg-free) recipes, start from this 3-tub dairy base (~1,199 ml base; ~400 ml/tub once flavouring is added):

- `600g` pouring/whipping cream
- `450g` full-cream milk
- `220g` white caster sugar
- `30g` full-cream milk powder (`~1 tbsp per tub`)
- `0.25 tsp` fine sea salt

### Recipe Object Fields

| Field | Required | Type | Notes |
| --- | --- | --- | --- |
| `id` | Yes | `string` | Unique kebab-case slug (e.g. `"mint-choc-chip"`). Must be unique across all recipes. |
| `name` | Yes | `string` | Display title in the sidebar and recipe header. Keep flavour titles concise and omit `"Ice Cream"` (e.g. `"Vanilla"`, `"Chocolate"`, `"Mint Choc Chip"`). |
| `tag` | No | `string` | Short sidebar pill badge (e.g. `"Classic"`, `"Rich"`, `"Mix-In"`, `"Fruit"`, `"Template"`). |
| `subtitle` | No | `string` | One-line summary under the recipe title. |
| `ingredients` | Conditional | `Ingredient[]` | Required for standard (single-version) recipes. Omit when using `variants`. |
| `steps` | Conditional | `string[]` | Ordered TM6 & Chilluxe preparation steps. Required for standard recipes; omit when using `variants`. |
| `variants` | Conditional | `Variant[]` | Use instead of top-level `ingredients` and `steps` for recipes with multiple variations (e.g. zest steep vs. extract). |
| `note` | No | `string` | Optional tip or serving note rendered below the steps. |
| `lite` | No | `object` | Optional lighter base override (`subtitle`, `ingredients` + `steps` OR `variants` with matching `id`s, and `note`) shown via the Regular/Lite toggle inside the flavour. |

### Variant Object Fields (inside `variants`)

| Field | Required | Type | Notes |
| --- | --- | --- | --- |
| `id` | Yes | `string` | Unique identifier within the recipe (e.g. `"zest"`, `"extract"`). |
| `label` | Yes | `string` | Button label shown in the variant switcher. |
| `ingredients` | Yes | `Ingredient[]` | 3-tub ingredient list for this variant. |
| `steps` | Yes | `string[]` | Ordered method steps for this variant. |

### Ingredient Object Forms

Each item in `ingredients` must use one of these three shapes:

1. **Fixed scaling quantity** (use decimals like `0.125`, `0.25`, `0.5`, `1.5`):
   ```json
   { "amount": 600, "unit": "g", "name": "pouring/whipping cream" }
   ```
2. **Range scaling quantity**:
   ```json
   { "min": 3, "max": 4, "unit": "tsp", "name": "pure vanilla extract (added after warming)" }
   ```
3. **Non-scaling literal quantity** (never scaled across 1–3 tubs):
   ```json
   { "rawQty": "to taste", "name": "flaky sea salt" }
   ```

### Unit Formatting Rules (`index.html`)

- **`g` and `ml`**: rounded to whole numbers with no space (e.g. `600g`, `200g`).
- **`tsp` and `tbsp`**: formatted as Unicode fractions (`⅛`, `¼`, `⅓`, `½`, `⅔`, `¾`) with a space before the unit (e.g. `1½ tsp`). Scaled values below `0.06` display as `"pinch"`.
- **Other units** (e.g. `"large"`, `"whole"`): formatted with up to 1 decimal place and a space before the unit (e.g. `3–4 large`). Leave `"unit": ""` for unitless counts.

### Examples

#### Standard Recipe

```json
{
  "id": "mint-choc-chip",
  "name": "Mint Choc Chip",
  "tag": "Mix-In",
  "subtitle": "Crisp peppermint Philadelphia base with dark chocolate shards",
  "ingredients": [
    { "amount": 600, "unit": "g", "name": "pouring/whipping cream" },
    { "amount": 450, "unit": "g", "name": "full-cream milk" },
    { "amount": 220, "unit": "g", "name": "white caster sugar" },
    { "amount": 30, "unit": "g", "name": "full-cream milk powder (~1 tbsp per tub)" },
    { "amount": 0.25, "unit": "tsp", "name": "fine sea salt" },
    { "min": 1.5, "max": 2, "unit": "tsp", "name": "pure peppermint extract" },
    { "min": 120, "max": 150, "unit": "g", "name": "dark chocolate (50%–70%), chopped 3–5 mm (~40–50g per tub for Mix-In)" }
  ],
  "steps": [
    "Add cream, milk, caster sugar, milk powder, and salt to the TM6 bowl. Warm 5–6 min / 60°C / Speed 2.5 until dissolved.",
    "Add peppermint extract and mix 10 sec / Speed 3.",
    "Divide evenly across Chilluxe tubs (~400 ml per tub, just below the Spoonable Max line). Cool uncovered 20–30 minutes, lid, and freeze flat for 24 hours.",
    "Spin each tub on Ice Cream (Re-Spin if powdery). Dig a center well, add ~40–50g chopped dark chocolate per tub, and run Mix-In."
  ],
  "note": "Peppermint strength varies by brand — start at 1½ tsp and taste the chilled base before freezing."
}
```

#### Multi-Variant Recipe

```json
{
  "id": "example-variant-recipe",
  "name": "Coffee",
  "tag": "Rich",
  "subtitle": "Choice of whole-bean steep or espresso powder",
  "variants": [
    {
      "id": "beans",
      "label": "Whole Bean Steep",
      "ingredients": [
        { "amount": 600, "unit": "g", "name": "pouring/whipping cream" },
        { "amount": 80, "unit": "g", "name": "whole coffee beans, lightly cracked" }
      ],
      "steps": [
        "Warm dairy with cracked beans, steep 20 minutes, strain, chill, and freeze."
      ]
    },
    {
      "id": "instant",
      "label": "Espresso Powder",
      "ingredients": [
        { "amount": 600, "unit": "g", "name": "pouring/whipping cream" },
        { "amount": 4, "unit": "tbsp", "name": "instant espresso powder" }
      ],
      "steps": [
        "Dissolve espresso powder into warm dairy base, chill, and freeze."
      ]
    }
  ],
  "note": "Strain carefully when using cracked beans."
}
```

---

## Editing & Publishing Workflow

1. **Before committing**:
   - Validate that `recipes.json` is strict valid JSON (2-space indented, no trailing commas or comments) and satisfies the schema: unique `id` on every recipe, 3-tub scale quantities, and either (`ingredients` + `steps`) or non-empty `variants` (and if `lite` is present, its structure is valid and any `variants` match the regular variant `id`s).
   - If you modify `index.html`, keep all fetch/asset paths **relative** (e.g. `./recipes.json`, never `/recipes.json`) because GitHub Pages hosts this site under `/icecream/`. Verify JavaScript syntax before committing.
2. **Commit and push directly to `main`**:
   - Do **not** create feature branches or pull requests unless explicitly requested by the user.
   - Stage changes, commit directly on `main` with a clear commit message, and push with `git push origin main` so GitHub Pages publishes updates automatically.
