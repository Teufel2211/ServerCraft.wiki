# Enchantments

## Lumberjack (Holzfäller) — `custom-server-mod:lumberjack`

- **Nur Äxte**, Level 1-3, Gold, Weight 50, **nicht Treasure**, tradeable (Bibliothekar jedes Level ~15-20% pro Slot) + Zaubertisch + Amboss
- 6-Richtungen Flood-Fill, Cap 256, Blätter bleiben, Sneak deaktiviert, 1 Haltbarkeit pro Log, schützt `isUnbreakable` (Bedrock etc.)
- `TreeFeller.java` mit `static registered` Guard gegen Doppel-Listener bei `environment:*`

## Telekinesis — `custom-server-mod:telekinesis`

- **Axt, Spitzhacke, Schaufel**, Level 1, Aqua, Weight 50, nicht Treasure
- Drops direkt ins Inventar. Blöcke via `TelekinesisMixin` (`Block.dropResources` → Inventory, `ci.cancel()`), Vehicles via `VehicleTelekinesisMixin`, weitere Blöcke via `CombinedEnchantmentHandler` (`Block.getDrops`)

## Excavation — `custom-server-mod:excavation`

- **Nur Spitzhacke**, Level 1, Dark Purple, Weight 1, **Treasure: nur Ancient City ~5%** (5-10 Rolls → ~6-11%)
- **3×3×1 gerichtet nach Blick**: UP/DOWN → XZ-Ebene, NORTH/SOUTH → XY, EAST/WEST → YZ. 9 Blöcke, 8 Nachbarn kosten **0 Haltbarkeit** (nur Origin via Vanilla)
- Kombinierbar mit Telekinesis/Auto Smelting

## Auto Smelting — `custom-server-mod:auto_smelting`

- **Nur Spitzhacke**, Level 1, Grün, Weight 5, nicht Treasure
- Schmilzt Erze via `RecipeType.SMELTING` (`trySmelt`), **nicht mit Lumberjack kombinierbar**, mit Telekinesis/Excavation kombinierbar
- Anmeldung in `CustomServerMod.java` + `CustomServerModServer.java` beide mit Guard

## Kombi & Mixins

- `CombinedEnchantmentHandler` sammelt Telekinesis+Excavation+AutoSmelting nach `AFTER` Event, `pickupItemEntitiesAt` Radius 2.5/3.0
- Lumberjack + Excavation prüfen `isUnbreakable` (getDestroySpeed<0)
