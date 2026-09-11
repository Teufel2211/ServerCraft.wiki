# Installation (Nitrado / Dedicated Server)

## Voraussetzungen

| Komponente | Version |
|---|---|
| Minecraft | 26.2 |
| Fabric Loader | 0.19.3 |
| Fabric API | 0.158.0+26.2 |
| Java | 25 |
| ServerCraft | 1.4.9 (aktuell) |

## Schritte

1. **Fabric Loader 0.19.3** für Minecraft 26.2 installieren (Client + Server)
2. **Fabric API 0.158.0+26.2** + **ServerCraft-1.4.9.jar** (aus Releases) in `mods/` auf **beiden Seiten**
3. Server starten → Log: `Found new data pack custom-server-mod` und `[ServerCraft] Server initialized: Lumberjack + ... + AutoUpdater + VersionCheck`

> **Wichtig:** `environment: "*"` — Client und Server müssen **exakt gleiche Version** nutzen, sonst `Registry remapping failed: custom-server-mod` beim Joinen. Bei `Version Mismatch! Server: x Client: y` → gleiche Jar neu laden, F3+T für Texturen.

## Test

```
/enchant @p custom-server-mod:lumberjack 3
/enchant @p custom-server-mod:telekinesis 1
/enchant @p custom-server-mod:excavation 1
/enchant @p custom-server-mod:auto_smelting 1
/give @p minecraft:totem_of_undying[custom_data={InfiniteTotem:1b}] 1
/give @p custom-server-mod:pizza_oven 1
/msgspy
```

JEI (U) → `misc` zeigt Pizza-Rezepte. Ofen mit 6 Texturen (Front/Up/Down/Back/Left/Right) via `models/block/pizza_oven.json` multipart.

## Update

Server prüft bei `SERVER_STARTED` via AutoUpdater GitHub Releases und lädt nach `mods/update/` (siehe [[AutoUpdater]]). Client muss neues Release manuell laden. Nach Update beide Seiten neu starten.
