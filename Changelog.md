# Changelog

## ServerCraft — Fabric 26.2 Chaos Cubed

### 2026-09-11 — 1.4.9 AutoUpdater + 6-Face Ofen + Sync

- **1.4.9:** `CustomServerModServer.java` fehlender `import DedicatedServerModInitializer` Fix (Build 1.4.9 fail → jetzt ok)
- **AutoUpdater Wire:** `ServerLifecycleEvents.SERVER_STARTED.register(AutoUpdater::checkOnStartup)` — prüft `releases/latest`, lädt nach `mods/update/`, OP-Broadcast. Vorher existierte Klasse ungenutzt
- **6-Face Pizza-Ofen:** `models/block/pizza_oven.json` multipart (`front/up/down/back/left/right` → `textures/block/Front.png` etc., je 16×16), `pizza_oven.png` gelöscht. Texturen aus Downloads/Internet
- **Branches Sync:** `main` ↔ `dev` vollständig gesynct (PR #9-14), beide auf `bc3579a`/`c28422e`, `0 ahead/behind`. `AGENTS.md` neu
- **README/Wiki:** Fix Encoding (→ statt �), `environment:*` klar, Quickstart, 6-Face Doku, AutoUpdater Detail, Troubleshooting

### 2026-09-10 — 1.4.7 ServerCraft Rename & Fixes

- **Rename:** `Custom Server Mod` → **ServerCraft** (`fabric.mod.json` name, repo `Teufel2211/ServerCraft`)
- **1.4.7:** `recipe/mace.json` 3×3 (DiamondBlock/NetherStar/HeavyCore/BreezeRod/FlowArmorTrim)
- **1.4.6:** `category food→misc` + Ingredient-IDs als String (Fix `List is too short` auf 26.2)
- **1.4.5:** Pizza-Rezepte gefixt
- **1.4.4:** `TreeFeller` extra brace Fix
- **Enchantments Dual-Register (1.4.3):** `CustomServerMod.java` + `CustomServerModServer.java` beide mit `static registered` Guard, `environment:*` + 3 Entrypoints, Pizza-Registry nach `main` verschoben. `VersionChecker` + `MsgSpy` bleiben server-only. Fix PR #7, #8
- **Server-Only Versuch:** kurz `environment: server` (972b883) → zurück zu `*` für Client/Server-Pflicht
- **Debug:** `DebugCommand` / `VersionCheckerClient` BOM Fixes, `/servercraft debug` + `/servercraft version`

### 2026-09-10 — 1.4.3 Client+Server Pflicht

- `fabric.mod.json: environment server→*` + `main/client/server` entrypoints, `CustomServerMod.java` Pizza/Tomato/Cheese/Dough/Oven in common, `CustomServerModServer.java` nur Handler

### 2026-09-09 — MsgSpy & Vehicle Telekinesis

- **MsgSpy:** `/msgspy` / `/socialspy` (OP 4, `Permissions.COMMANDS_OWNER`), `MsgCommandMixin` leitet alle `/msg`/`/tell`/`/w` als `[Spy]` an Operatoren
- **Vehicle Telekinesis:** `VehicleTelekinesisMixin` für Minecarts/Boote

### 2026-09-05 — Infinite Totem, Auto Smelting, Bedrock Fix

- **Infinite Totem:** Vanilla `totem_of_undying` mit `custom_data:{InfiniteTotem:1b}`, Rezept 8× Netherite Block + Totem, `LivingEntity.checkTotemDeathProtection` Mixin, 30s Cooldown
- **Auto Smelting:** `auto_smelting` — nur Spitzhacke, Green, Weight 5, `RecipeType.SMELTING`, nicht mit Lumberjack
- **Bedrock Fix:** `isUnbreakable` für Lumberjack/Excavation

### 2026-09-04 — Excavation, Telekinesis Fixes

- **Excavation:** C1 3×3×1 gerichtet, 0 Haltbarkeit für 8 Nachbarn, Ancient City Treasure
- **Telekinesis:** `TelekinesisMixin` + `VehicleTelekinesisMixin` + `CombinedEnchantmentHandler`
- Fixes: `isClientSide`, `ItemEntity`, `Block.getDrops`/`hurtAndBreak` 26.2 Signaturen, `Identifier`

### 2026-09-03 — Telekinesis, Lumberjack, Mace, Trades

- **Telekinesis** Axt/Spitzhacke/Schaufel, **Lumberjack** nur Äxte Lv1-3, Mace-Rezept, `environment: server` initial

### 2026-08-29 — Initial

- Fabric 26.2 unobfuscated (Loom 1.17-SNAPSHOT, Gradle 9.5.0, Java 25), `loader 0.19.3`, `fabric 0.158.0+26.2`, CI `gradle/actions/setup-gradle`, `contents: write`, Branch Protection `main` (enforce_admins false, Merge Commit only)
