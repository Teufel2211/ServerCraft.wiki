# Changelog

## ServerCraft — Fabric 26.2 Chaos Cubed

### 2026-09-10 — ServerCraft Rename & Server-Only
- **Rename:** `Custom Server Mod` → **ServerCraft** (`fabric.mod.json` name, repo `Teufel2211/ServerCraft`, description)
- **Server-only:** Infinite Totem jetzt **Vanilla `minecraft:totem_of_undying` mit `custom_data:{InfiniteTotem:1b}`** (kein Custom-Item, kein Client-Mod nötig), Rezept 8× Netherite Block + Totem → Gold-Name/Lore/Glint via `components`
- **Versioning:** Auto-bump `1.0.X` mit Rollover bei 10 (`1.0.10→1.1.0`, `1.10.10→2.0.0`), nur bei erfolgreichem Build gepusht

### 2026-09-09 — MsgSpy & Vehicle Telekinesis
- **MsgSpy:** `/msgspy` / `/socialspy` (OP 4, `Permissions.COMMANDS_OWNER`), `MsgCommandMixin` leitet alle `/msg`/`/tell`/`/w` als `[Spy]` an Operatoren mit aktivem Spy
- **Vehicle Telekinesis:** `VehicleTelekinesisMixin` für Minecarts/Boote (`VehicleEntity.destroy`), Telekinesis-Werkzeug → direkt ins Inventar
- **Wiki:** Home, Installation, Enchantments, Recipes, Commands angelegt

### 2026-09-05 — Infinite Totem, Auto Smelting, Bedrock Fix
- **Infinite Totem:** `InfiniteTotemItem` (1 Stack, fireResistant, Glint, Tooltip), Rezept 8× Netherite Block + Totem, `LivingEntity.checkTotemDeathProtection` Mixin, 30s Cooldown (600 ticks)
- **Auto Smelting:** `auto_smelting` — nur Spitzhacke, Level 1, Green, Weight 5, tradeable, schmilzt via `RecipeType.SMELTING` (`trySmelt`), nicht mit Lumberjack, mit Telekinesis/Excavation kombinierbar (Mixin + Handler)
- **Bedrock Fix:** `isUnbreakable` (BEDROCK, BARRIER, END_PORTAL, `getDestroySpeed <0`) für Lumberjack/Excavation

### 2026-09-04 — Excavation, Telekinesis Fixes, 3x3
- **Excavation:** `excavation` — nur Spitzhacke, Level 1, Dark Purple, Weight 1, Treasure (Ancient City ~5% via `weight 1`), **C1: 3×3×1 gerichtet** (XZ/XY/YZ nach LookAngle, 9 Blöcke, 0 Haltbarkeit für 8 Nachbarn)
- **Telekinesis:** `TelekinesisMixin` (`Block.dropResources` → Inventory, `ci.cancel()`), `VehicleTelekinesisMixin`, kombiniert mit Lumberjack/Excavation via `CombinedEnchantmentHandler` (AFTER, `pickupItemEntitiesAt` Radius 2.5/3.0, `isUnbreakable`)
- **Fixes:** `isClientSide()` (Level), `ItemEntity` Package, `Block.getDrops`/`hurtAndBreak` 26.2 `ServerLevel`/`ServerPlayer` Signaturen, `Identifier` statt `ResourceLocation`, `hurtAndBreak` etc.
- **Build:** `gradle --scan`, Loom 1.17.20, Java 25, Fabric Loader 0.19.3, Fabric API 0.158.0+26.2

### 2026-09-03 — Telekinesis, Lumberjack, Mace, Trades
- **Telekinesis:** `telekinesis` — Axt/Spitzhacke/Schaufel (`mining_tools`), Level 1, Aqua, Weight 50, tradeable
- **Lumberjack:** `lumberjack` — nur Äxte (`axes`), Level 1-3, Gold, Weight 50, `tradeable` via `minecraft:tradeable.json` Override, Holzfäller-Stamm, Blätter bleiben, Sneak deaktiviert
- **Mace Recipe:** 3×3 `DiamondBlock/NetherStar/DiamondBlock` + `FlowArmorTrim/HeavyCore/FlowArmorTrim` + `DiamondBlock/BreezeRod/DiamondBlock`
- **Server-only:** `environment: server`, `DedicatedServerModInitializer`, `Identifier` (ResourceLocation → Identifier in 26.2)

### 2026-08-29 — Initial
- Fabric 26.2 unobfuscated (Loom 1.17-SNAPSHOT, Gradle 9.5.0, Java 25), `minecraft_version=26.2`, `loader 0.19.3`, `fabric 0.158.0+26.2`
- CI: `gradle/actions/setup-gradle` + `setup-java` 25, `permissions: contents: write`, `gh release` via `gradle.properties` `version`
- **Branch Protection** `main` (1 Review, `enforce_admins: false` für Workflow-Bumps), **Merge Commit only** (sicherste)

