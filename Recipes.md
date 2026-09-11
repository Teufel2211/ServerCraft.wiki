# Recipes

## Infinite Totem

- **8× Netherite Block** um 1× **Totem of Undying** (Mitte) in 3×3
- Ergebnis: **Vanilla Totem** mit `custom_data:{InfiniteTotem:1b}`, Gold-Name „Infinite Totem“, Lore, Glint (`enchantment_glint_override`)
- **Unendlich**, 30s Cooldown (600 Ticks), prüft Hand/Offhand/Inventar via `LivingEntity.checkTotemDeathProtection` Mixin

```
NNN
NTN
NNN
N = netherite_block, T = totem_of_undying
```
`data/custom-server-mod/recipe/infinite_totem.json` — `crafting_shaped`, `components` als Component-Objekte.

## Mace

Vanilla-Stats, alternatives 3×3 (siehe README):
```
DiamondBlock | NetherStar | DiamondBlock
FlowArmorTrim| HeavyCore  | FlowArmorTrim
DiamondBlock | BreezeRod  | DiamondBlock
```
`data/custom-server-mod/recipe/mace.json`

## Pizza-Kette

| Item | Rezept | Nahrung |
|---|---|---|
| **tomato** | `beetroot` → 2 | 2 / 0.3 |
| **cheese** | `milk_bucket` → 3 | 3 / 0.4 |
| **pizza_dough** | 3× `wheat` + `water_bucket` → 2 (shapeless) | — |
| **pizza** | `pizza_dough` + `tomato` + `cheese` → 1 | 8 / 0.8, 16 Stack |

Alle Pizza-Rezepte `category: "misc"` (26.2 Fix `food→misc`), Ingredient-IDs als String.

## Pizza-Ofen

- **Block:** `pizza_oven` — `2.0/6.0`, `requiresCorrectToolForDrops`, `bricks` 8× um `furnace` → Ofen
- **Nutzung:** Rechtsklick prüft Inventar auf je 1× Teig/Tomate/Käse → verbraucht, gibt Pizza (Inventar oder `popResource`), Sound `SMOKER_SMOKE`
- **Texturen:** 6× `textures/block/Front.png`, `Up.png`, `Down.png`, `Back.png`, `Left.png`, `Right.png` (je 16×16) via `models/block/pizza_oven.json` multipart (`custom-server-mod:block/front` etc.). `blockstates/pizza_oven.json` + `loot_table`. Fallback `pizza_oven.png` entfernt seit 1.4.8.
- **Model:** `parent` entfällt, `multipart` mit 6 `context` Einträgen (front/up/down/back/left/right)

Weitere Rezepte in `data/custom-server-mod/recipe/` und `assets/custom-server-mod/recipes/` (legacy, nicht nutzen).
