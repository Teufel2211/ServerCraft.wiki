# Installation (Nitrado / Dedicated Server)

1. **Fabric Loader 0.19.3** für Minecraft 26.2 installieren
2. **Fabric API 0.158.0+26.2** + **ServerCraft.jar** (aus Releases) in `mods/` legen
3. Server starten — `Found new data pack custom-server-mod`

**Nur Server braucht Mod!** Client braucht nichts (Vanilla 26.2 reicht, Enchantments + Totem via NBT + Mixins).

Test:
```
/enchant @p custom-server-mod:lumberjack 3
/enchant @p custom-server-mod:telekinesis 1
/enchant @p custom-server-mod:excavation 1
/enchant @p custom-server-mod:auto_smelting 1
/give @p minecraft:totem_of_undying[custom_data={InfiniteTotem:1b}] 1
/msgspy
```
